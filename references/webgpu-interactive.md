# WebGPU 交互式交付 × wrong-3d-stack

wrong 六引擎是离线/CPU 无头工具，没有 WebGPU 后端。产物的 WebGPU 交互渲染分两条路：

- **Three.js WebGPURenderer（默认，通用交互）**：`three@0.188.0`，`three/webgpu` 导出 `WebGPURenderer`；自动回退 WebGL 2；支持 TSL 节点材质、compute shader、`GLTFLoader` + `AnimationMixer`（骨骼/蒙皮/动画）、对象拾取与运行时编辑。适合绝大多数网页交互场景。
- **webgpu-virtual-mesh（超大规模静态场景）**：https://github.com/ericflo/webgpu-virtual-mesh （Apache-2.0，v0.1.0，最后提交 2026-12-05）。浏览器 WebGPU 1.0 微簇流式渲染器，百万–亿级静态三角；需离线 C++20 编译 + `.vmesh2` 转换 + 静态 HTTP Range 托管；无骨骼/动画。

调研来源：Three.js 0.188.0 文档（Context7 `/mrdoob/three.js`：`manual/pages/webgpurenderer.html`、`docs/llms.txt`、GLTF+AnimationMixer 示例）；webgpu-virtual-mesh 的 README / ARCHITECTURE / `tools/vgm-builder/main.cpp` / `mesh_gen.hpp` / `tools/pack-static.mjs` / `src/engine/scene-types.ts`。

## 定位边界（先判断能不能用）

| 需求 | 走哪条路 |
|---|---|
| 普通网页交互：静态模型、可点选、动画、改参数、几万–几百万三角 | **Three.js `WebGPURenderer`**（`three/webgpu`，自动回退 WebGL 2） |
| 浏览器内实时浏览超大规模静态场景（百万–亿级三角，流式按需加载） | `webgpu-virtual-mesh`：离线编译 → 静态 HTTP/2 Range 托管 → 浏览器 WebGPU 1.0 |
| 离线静帧 / PBR 棚拍 / 路径追踪 / EXR / 降噪 | `jolteon`（原生 GPU 用 Vulkan/Metal：`--backend gpu|vulkan|auto`，不是 WebGPU） |
| 建模 / 网格调理 / 绑定动画 / 程序化地形 / 2D | 仍由 sculta / hullyeah / bonedry / rootcause / clipen 负责（纯 CPU 无头 Rust，无 WebGPU 后端） |

- Sculta WASM 可导出索引三角缓冲（`exportIndexedTriangles`，"for direct WebGL/WebGPU upload #820"），只是几何数据；喂给 Three.js `BufferGeometry` 或自写 WebGPU 渲染器。
- `webgpu-virtual-mesh` 是静态实例化场景（TRS 实例 + WGSL `shaderHooks`），**不支持蒙皮/骨骼动画、B-rep、动态 CSG、地形生成**；带动画交付走 Three.js WebGPU（GLB）或 Jolteon 离线渲染。
- webgpu-virtual-mesh 是 `private: true` 的 v0.1.0 原型，未发布 npm；按源码 vendoring 引入 `src/engine/index.ts`。

## wrong 产物能不能 WebGPU 交互

| wrong 产物 | 能否 WebGPU 交互 | 路径 / 限制 |
|---|---|---|
| Sculta 静态 CAD `.glb/.obj` | 能 | Three.js `GLTFLoader`/`OBJLoader` + `WebGPURenderer`；要 PBR 贴图先 Hullyeah `uv_pack`/`bake_maps`。超大静态场景才转 `.vmesh2` → vgm-builder |
| Hullyeah 调理网格（UV + AO/ORM） | 能，最合适 | `.glb` 直接进 Three.js WebGPURenderer；要超大规模流式再走 `.vmesh2`（带 uvs/ao，贴图 diff/nor/arm 走 URL） |
| Rootcause 世界 `.glb` | 能 | Three.js 加载交互；若百万–亿级静态且不需动画/编辑，走 `.vmesh2` + vgm-builder（多组件植被加 `--merge-disconnected`） |
| Clipen 2D 矢量 | 否（非 3D 资产） | 只能作为 Sculta 的输入或贴图来源 |
| Jolteon PNG/EXR 出图 | 仅作图片/贴图 | 不是可交互 3D 几何 |
| Bonedry 绑定/动画 `.glb` | 能 | Three.js `WebGPURenderer` + `GLTFLoader` + `AnimationMixer` 播放蒙皮动画；webgpu-virtual-mesh 不支持动画 |
| 运行时编辑（改参数→重建→看结果） | 能 | 浏览器内跑 Sculta/Hullyeah WASM（CPU），Sculta WASM `exportIndexedTriangles` → `BufferGeometry` → Three.js `WebGPURenderer` 重新渲染 |

## 路线 A：Three.js WebGPURenderer（默认）

```js
import * as THREE from 'three/webgpu';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const host = document.getElementById('viewer');
const renderer = new THREE.WebGPURenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(host.clientWidth, host.clientHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
host.appendChild(renderer.domElement);
await renderer.init();   // 异步确定后端；WebGPU 不可用时自动回退 WebGL 2
const usingWebGPU = renderer.backend.isWebGPUBackend === true;

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(35, host.clientWidth / host.clientHeight, 0.01, 100);
camera.position.set(1.6, 1.2, 2.4);
const controls = new OrbitControls(camera, renderer.domElement);
scene.add(new THREE.HemisphereLight(0xffffff, 0x222233, 1.2));
const key = new THREE.DirectionalLight(0xffffff, 2.5);
key.position.set(3, 5, 2);
scene.add(key);

const pickables = [];
let mixer = null;
new GLTFLoader().load('/models/product.glb', (gltf) => {
  gltf.scene.traverse((o) => {
    if (!o.isMesh) return;
    if (/^UCX_/.test(o.name) || /_LOD[12]$/.test(o.name)) { o.visible = false; return; }   // 跳过碰撞/低模
    if (o.isSkinnedMesh) o.frustumCulled = false;
    o.material = Array.isArray(o.material) ? o.material.map((m) => m.clone()) : o.material.clone(); // 逐部件改材质
    pickables.push(o);
  });
  scene.add(gltf.scene);
  mixer = new THREE.AnimationMixer(gltf.scene);
  if (gltf.animations.length) mixer.clipAction(gltf.animations[0]).play();
  controls.target.set(0, 0.5, 0);
});

const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();
let selected = null;
renderer.domElement.addEventListener('pointerdown', (e) => {
  const r = renderer.domElement.getBoundingClientRect();
  pointer.set(((e.clientX - r.left) / r.width) * 2 - 1, -((e.clientY - r.top) / r.height) * 2 + 1);
  raycaster.setFromCamera(pointer, camera);
  selected = raycaster.intersectObjects(pickables, false)[0]?.object ?? null;
  // selected.material.color.set('#ff8800') / selected.material.metalness = 1 实时改材质
});
function setMaterial(partName, patch) {   // 示例：改指定部件材质参数
  const m = pickables.find((o) => o.name === partName)?.material;
  if (m) Object.assign(m, patch);
}
let last = performance.now();
renderer.setAnimationLoop(() => {
  const now = performance.now();
  mixer?.update((now - last) / 1000);
  last = now;
  controls.update();
  renderer.render(scene, camera);
});
addEventListener('resize', () => {
  camera.aspect = host.clientWidth / host.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(host.clientWidth, host.clientHeight);
});
```

- 导入说明符必须用 `'three/webgpu'`（不是 `'three'`）；先 `await renderer.init()` 再判断后端（`renderer.backend.isWebGPUBackend`）。
- TSL 节点材质/`MeshStandardNodeMaterial` 可替换 `material`；`compute shader` 用于 GPU 计算。
- 拾取用 `Raycaster`；共享材质必须按部件 `clone()` 后再改，否则一处改动影响全部部件。
- **实时改材质 × Hullyeah 烘焙贴图**：Hullyeah `bake_maps()` 的 ORM 是 AO=R、Roughness=G、Metalness=B，PBR 材质里 `roughness` / `metalness` 标量是贴图乘子（0–1），实时调参只改这些标量或 `color`，**不要删 `roughnessMap`/`metalnessMap`**（删了就丢烘焙细节，金属/粗糙变成全表面常量）。`GLTFLoader` 已给 glTF 贴图设好色彩空间；手动换贴图时 baseColor 设 `texture.colorSpace = THREE.SRGBColorSpace`，ORM/normal 保持线性不动。`material.needsUpdate = true` 仅在增删 map/改 shader 定义时需要，改标量不用逐一触发。
- 离线渲染仍是 Jolteon：Three.js 是交互浏览器渲染器，不做无头 EXR/降噪/严格 oracle。

## 路线 B：webgpu-virtual-mesh（超大规模静态场景）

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

渲染特性：硬件 Visibility Buffer、compute 三角剔除 + 乒乓 Hi-Z 遮挡剔除、微簇 DAG 流式页、XeGTAO、软阴影、可选 WGSL `shaderHooks` 定制材质/天空/体积光。交互仅相机漫游/书签/X-Ray 调试视图。

## 配套 / 同类生态（2026-12-29 调研）

**没有**第二个“wrong 式六引擎 MCP + planner”套装围绕 webgpu-virtual-mesh：它只有同仓库工具链（`vgm-builder`、`pack-static`、`compress-textures.py`、`fetch_*.py`、`src/engine`），作者 ericflo 其他仓库与 3D 无关。可配套的第三方项目：

| 项目 | 星/许可/更新 | 定位 | 与 wrong 的配合 |
|---|---|---|---|
| `zeux/meshoptimizer` | 9.7k★ / MIT / 活跃 | 网格简化、meshlet、`clusterlod.h`、`gltfpack`、WASM/npm | 通用预处理库；被多个 cluster LOD 项目采用，不是渲染器 |
| `elad12390/three-virtual-geometry` | 5★ / MIT / 2026-10 | three.js **WebGPU** 虚拟几何库（npm `three-virtual-geometry`，`vg.add(gltf.scene)` 自动转换，`npx vg-bake` 预烘 `.vgeo`，GPU compute 剔除/LOD） | 最接近“GLB 直进 three.js WebGPU”；但 0.1 很新，仅静态网格（无蒙皮/morph，实例可动） |
| `apekshik/three-nanite` | 94★ / MIT / 2026-11 | 离线 GLB 预处理器（Node，meshoptimizer WASM）+ three.js 运行时 | 输入就是 wrong 的 `.glb`；但运行时是 **WebGL2**（`WEBGL_multi_draw`），不是 WebGPU，作者建议 WebGPU 用 three-virtual-geometry |
| `SamG-Coder/solstice` | 121★ / MIT / 2026-11 | Rust + WebGPU 完整渲染器：Nanite 风格虚拟几何 + 动态 GI + 程序化天气；`bake --gltf model.glb` → `.solstice` | 可吃 wrong 的 `.glb`；但场景/光照自成系统，不支持透明/动画/蒙皮/第二 UV |
| `Scthe/nanite-webgpu` | 1.1k★ / MIT / 2026-05 | 浏览器 WebGPU Nanite 参考实现：meshlet LOD、软件光栅、impostor；浏览器内 WASM 预处理（meshoptimizer+METIS），支持 OBJ 或自有格式 | 研究/演示型独立应用，不是 npm 库；适合参考或改源码 |
| `VictorZakharov/threejs-nanites` | 195★ / MIT / 2026-12 | three.js WebGPU 集群 LOD 技术演示（森林/雕像，软件光栅+impostor+阴影），带 `AGENTS.md` | 演示专用，不是通用库 |
| `apollo-2006/colossus` | 26★ / MIT / 2026-12 | 从零 C++20 虚拟几何（Vulkan + WebGPU 端口），builder + 流式 + 渲染器 | 新项目，规模小 |
| `nvpro-samples/nv_cluster_lod_builder` | 322★ / Apache-2.0 / 已归档 | NVIDIA cluster LOD 构建库（仅 builder） | 已停止维护；NVIDIA 推荐改用 meshoptimizer `demo/clusterlod.h` |

选型：Three.js 内接 GLB 并要 WebGPU 虚拟几何 → `three-virtual-geometry`；要独立 WebGPU 渲染器 + 户外场景 → `solstice`；要自研/参考 → `Scthe/nanite-webgpu`、`threejs-nanites`；离线预处理 → `meshoptimizer`。wrong 自身仍负责 CAD/调理/UV/烘焙/地形/绑定，配合 planner。

## 性能与默认策略

- **通用浏览器交互默认 Three.js `WebGPURenderer`**（含动画、拾取、运行时编辑；自动回退 WebGL 2）。
- **超大规模静态场景（百万–亿级三角、无需动画/编辑）优先 webgpu-virtual-mesh**；其中小场景没必要上它。
- **离线出图/视频/静帧默认仍是 Jolteon**（原生 Vulkan/Metal GPU 加速；WebGPU 不参与离线 CLI 渲染）。
- webgpu-virtual-mesh 公开数据来自单个测试平台（AMD Radeon 8060S，Chrome，1440×840）：6 视角稳态 787 FPS、107.48M 三角世界、VRAM 36–56 MB；只当量级参考。
- 若浏览器不支持 WebGPU：Three.js 自动回退 WebGL 2；webgpu-virtual-mesh 无回退，改用 Jolteon 预渲染图/视频或 GLB 给 Three.js。
- planner 只认识 6 个引擎：上游（sculta/hullyeah/rootcause → 导出 `.glb`）可用 `planner.achieve` 编排；`.vmesh2` 转换 + `vgm-builder` + `pack:static` 作为后续 shell 步骤在 planner 外执行。
