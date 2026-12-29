# WebGPU 交互式交付：webgpu-virtual-mesh × wrong-3d-stack

调研来源：https://github.com/ericflo/webgpu-virtual-mesh （Apache-2.0，v0.1.0，最后提交 2026-12-05；README / ARCHITECTURE / `tools/vgm-builder/main.cpp` / `mesh_gen.hpp` / `tools/pack-static.mjs` / `src/engine/scene-types.ts`）。只作为下游 WebGPU 实时可视化层，不是 wrong 六引擎的替代品。

## 定位边界（先判断能不能用）

| 需求 | 走哪条路 |
|---|---|
| 浏览器内实时浏览超大规模静态场景（百万–亿级三角，流式按需加载） | `webgpu-virtual-mesh`：离线编译 → 静态 HTTP/2 Range 托管 → 浏览器 WebGPU 1.0 渲染 |
| 离线静帧 / PBR 棚拍 / 路径追踪 / EXR / 降噪 | `jolteon`（原生 GPU 用 Vulkan/Metal：`--backend gpu|vulkan|auto`，不是 WebGPU） |
| 建模 / 网格调理 / 绑定动画 / 程序化地形 / 2D | 仍由 sculta / hullyeah / bonedry / rootcause / clipen 负责（纯 CPU 无头 Rust，无 WebGPU 后端） |
| 中小网格（约 <10 万三角）的普通网页展示 | 普通 Three.js/WebGL 更简单；wgpu-virtual-mesh 的优势在多百万三角以上 |

- Sculta WASM 可导出索引三角缓冲（`exportIndexedTriangles`，"for direct WebGL/WebGPU upload #820"），只是几何数据，不含渲染器。
- `webgpu-virtual-mesh` 是静态实例化场景（TRS 实例 + WGSL `shaderHooks`），**不支持蒙皮/骨骼动画、B-rep、动态 CSG、地形生成**；带动画交付仍走 bonedry/GLB 或 Jolteon 离线渲染。
- 包是 `private: true` 的 v0.1.0 原型，未发布 npm；按源码 vendoring 引入 `src/engine/index.ts`。

## wrong 产物能不能 WebGPU 交互

| wrong 产物 | 能否 WebGPU 交互 | 路径 / 限制 |
|---|---|---|
| Sculta 静态 CAD 模型 | 能 | 高密度网格 + UV（无 UV 先 Hullyeah `uv_pack`/`bake_maps`）→ `.vmesh2` → vgm-builder；交互为相机漫游/缩放/书签/调试视图，不能编辑几何 |
| Hullyeah 调理网格（UV + AO/ORM） | 能，最合适 | 直接 `.vmesh2` 带 uvs/ao，贴图 diff/nor/arm 走 `VirtualMeshAssetSpec` 的 URL |
| Rootcause 世界 `.glb` | 能（静态场景） | 转 `.vmesh2` + 输入贴图；多组件植被可加 `--merge-disconnected` |
| Clipen 2D 矢量 | 否（非 3D 资产） | 只能作为 Sculta 的输入或贴图来源 |
| Jolteon PNG/EXR 出图 | 仅作图片/贴图 | 不是可交互 3D 几何 |
| Bonedry 绑定/动画 clip | 否 | webgpu-virtual-mesh 没有 skeleton/skin/animation 支持；需 Three.js WebGPU、Babylon 或游戏引擎播放 GLB，或 Jolteon 逐帧渲染成视频 |
| 需要运行时编辑（改参数→重建→看结果） | 另一条路 | 浏览器内跑 Sculta/Hullyeah WASM（CPU），Sculta WASM `exportIndexedTriangles` 可拿索引三角缓冲喂自写 WebGPU 渲染器（Three.js WebGPU / 原生 WebGPU）；wrong 栈不自带该渲染器，需自行开发 |

## 集成管线

```
sculta / hullyeah / rootcause  →  .glb / .obj + 贴图
        ↓ 转换为 VMS2 (.vmesh2)（带 UV + AO 的二进制）
vgm-builder --vmesh2 x.vmesh2 --out assets/x.vgm
        ↓
npm run pack:static  →  dist-static/（.vgs + wmeta + 贴图）
        ↓ 任意支持 HTTP Range 206 的静态托管 / CDN
浏览器 WebGPU：VirtualMeshRenderer（src/engine/index.ts）
```

### 1. 网格准备

- 官方 OBJ 入口 `vgm-builder --input x.obj` 只读取 `v` 与 `f`，**丢弃 UV/法线**（重新计算法线/腔体，`hasUvs=false`）→ 只能得到无贴图灰模。要贴图必须走 `.vmesh2`。
- `.vmesh2`（`VMS2`）格式（见 `tools/fetch_canyon_sanctum.py` 的 `save_vmesh2`）：
  - magic `VMS2`（4B）
  - `u32 flags`（bit0 = hasUvs）、`u32 nv`、`u32 nt`（小端）
  - `f32[3*nv]` positions、`f32[3*nv]` normals、`f32[2*nv]` uvs、`f32[nv]` ao（腔体/AO 标量，可填 1.0）、`u32[3*nt]` indices
- 工作流：Hullyeah 负责清理/修复、`uv_pack()`、`bake_maps()`（AO/ORM），保留高密度 LOD0——**不要提前减面成低模**，micro-LOD DAG 由 vgm-builder 自己构建（它是为高模输入设计的）。导出 `.glb` 或 `.obj` 后用约 20 行脚本把 positions/normals/uvs/ao/indices 写成 `.vmesh2`。
- Sculta 的 CAD 零件可直接导出高密度网格（或先细分/`map_surface` 细节）再转换；材质贴图另存 diff/nor/ARM 三张。
- Rootcause 的世界 `.glb` 可作为场景资产；多组件植被编译时可加 `--merge-disconnected`。

### 2. 编译与打包

```bash
g++ -O3 -std=c++20 -fopenmp tools/vgm-builder/main.cpp -o tools/vgm-builder/vgm-builder
./tools/vgm-builder/vgm-builder --vmesh2 data/x.vmesh2 --out assets/x.vgm
npm run pack:static   # 生成 dist-static/，依赖 Node 20、Python Pillow + pillow-avif-plugin
```

- 运行环境：Node.js 20+、g++（C++20 + OpenMP）、Python 3（Pillow、pillow-avif-plugin）、支持 WebGPU 的浏览器。
- 托管必须支持 HTTP `Range`（206），如 Cloudflare Pages/R2、S3 + CloudFront、Netlify、Vercel 或自带 `tools/static-server.mjs`。
- `pack:static` 的 WTX1 AVIF 压缩面向它自带的 5 个世界场景；自定义资产把 diff/nor/ARM 贴图作为静态文件放 `assets/`，在场景定义里用 URL 引用即可。贴图可选按仓库的 `compress-textures.py` 流程压 AVIF。

### 3. 浏览器侧场景定义

```ts
import { VirtualMeshRenderer, setStaticBasePath } from './engine/index.ts';
setStaticBasePath('/static-assets');
const renderer = new VirtualMeshRenderer(canvas);
await renderer.init();
renderer.registerSceneFactory('my_scene', () => ({
  id: 'my_scene', title: 'My Scene',
  assets: [{
    id: 'asset_id',                 // 对应 assets/asset_id.vgm → vgs/asset_id.vgs
    diffUrl: '/assets/asset_diff.png', norUrl: '/assets/asset_nor.png', armUrl: '/assets/asset_arm.png',
    hasUvs: true, poolBudgetMB: 56, albedoTint: [1,1,1], roughnessScale: 1, triScale: 1, materialClass: 0,
  }],
  instances: [{ assetId: 'asset_id', pos: [0,0,0], rot: [0,0,0], scale: [1,1,1] }],
  // 其余字段（sunDir、floorY、bookmarks、shaderHooks 等）按 VirtualMeshSceneDefinition 补齐
}));
await renderer.loadAsset('my_scene');
```

渲染特性：硬件 Visibility Buffer、compute 三角剔除 + 乒乓 Hi-Z 遮挡剔除、微簇 DAG 流式页、XeGTAO、软阴影、可选 WGSL `shaderHooks` 定制材质/天空/体积光。

## 性能与默认策略

- 适用判据：**交付目标是浏览器内可交互大场景**时，默认优先 `webgpu-virtual-mesh`（WebGPU 路径）；**离线出图/视频/静帧默认仍是 Jolteon**（原生 Vulkan/Metal GPU 加速；WebGPU 不参与离线 CLI 渲染）。
- 其公开数据来自单个测试平台（AMD Radeon 8060S，Chrome，1440×840）：6 视角稳态 787 FPS、107.48M 三角世界、VRAM 36–56 MB、以 4 KB 页从静态 CDN 流式加载；只能当量级参考，不是通用保证。
- 若浏览器不支持 WebGPU 或静态托管不支持 Range：回退到预渲染图/视频（Jolteon）或导出 GLB 给普通 WebGL 查看器。
- planner 只认识 6 个引擎，不识别 webgpu-virtual-mesh：上游（sculta/hullyeah/rootcause → 导出）可用 `planner.achieve` 编排，`.vmesh2` 转换 + `vgm-builder` + `pack:static` 作为后续 shell 步骤在 planner 外执行。
