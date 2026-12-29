---
name: wrong-3d-stack
description: >-
  wrong-nebula 3D 栈 MCP 的分工与 SOP。触发：3D 实体建模/watertight CAD→sculta；
  扫描或 GenAI 网格调理（重拓扑/UV/烘焙/减面/LOD/凸包碰撞）→hullyeah；骨骼绑定/运动学/程序化动画→bonedry；
  程序化地形/植被/环境→rootcause；光照/渲染出图→jolteon；2D 矢量轮廓/SVG/AI→clipen；
  多引擎编排/交付物 DAG/产物缓存→planner；浏览器 WebGPU 交互→three/webgpu WebGPURenderer（默认，自动回退 WebGL 2），百万–亿级静态流式→webgpu-virtual-mesh（见 references）。
---

# wrong-3d-stack：wrong-nebula 3D 栈 MCP 分工与 SOP

wrong-nebula 的 6 个纯 Rust 无头引擎 MCP（`clipen`/`sculta`/`hullyeah`/`bonedry`/`jolteon`/`rootcause`）+ 编排网关 `planner`。本 skill 回答三件事：**做某类 3D 活儿用哪个引擎、按什么顺序串、怎么声明多引擎产线。**

## 分工：每个引擎管一段产线

| 引擎 | 职责（权威定义见各引擎官方 README） | 输出 |
|---|---|---|
| `sculta` | 3D B-rep 实体建模（watertight CAD）；clipen 缺时可直出 2D SVG；`map_surface`/`extrude2d(plane=)`/逐角 `fillet2d`；`--profile visual` 道具 lint | `.glb` `.step` `.3mf` `.stl` `.obj` `.svg` |
| `hullyeah` | 网格调理：`quadrify(retopo=true, all_quads=true)` 纯 quad 重拓扑、`uv_pack`、`bake_maps` AO/ORM、减面/LOD、`decompose` UCX 凸包 | 调理网格 + 碰撞凸包 |
| `bonedry` | 绑定、运动学、程序化动画、RL | 骨架/clip `.glb` `.mjcf` `.urdf` `.usda` |
| `rootcause` | 程序化地形、植被、自然世界 | 环境场景 `.glb` |
| `jolteon` | 光照 + 渲染出图（`realtime`/`fast`/`pt`）；`denoise="oidn3"`/`"oidn3_temporal"` 需运行时权重 | 渲染 PNG / EXR |
| `clipen` | 2D 矢量 CAD（NURBS + Illustrator 栈），喂 sculta | `.svg` `.ai` `.pdf` `.dxf` `.sculta`/`.forma` |

## 决策：任务 → 引擎

| 你要做什么 | 用哪个引擎 |
|---|---|
| 设计稿 / 2D 轮廓 | `clipen` |
| 实体零件 / watertight 建模 | `sculta` |
| 扫描 / GenAI 网格 / 减面 / UV / 凸包 | `hullyeah` |
| 骨架 / 动作 / 机械机构 | `bonedry` |
| 地形 / 树 / 植被 / 环境 | `rootcause` |
| 最终光照 / 渲染 / 预览图（离线出图） | `jolteon`（原生 GPU：`--backend gpu`/`vulkan` 或 macOS Metal） |
| 浏览器 WebGPU 交互（模型查看 / 动画 / 拾取 / 运行时编辑） | `three/webgpu` `WebGPURenderer`（默认；自动回退 WebGL 2） |
| 百万–亿级静态大场景 WebGPU 流式展示 | `webgpu-virtual-mesh`（外部集成，见下） |
| 多引擎产线 / 产物缓存 | `planner` |

## SOP：多引擎产线 = `planner` 声明式 DAG（唯一编排网关）

**多引擎任务必须先声明 DAG 走 `planner.achieve`；直连 `*_eval` 只用于单引擎最小回路验证**（多引擎直连 = 绕过编排，拿不到并发与 CAS；实测有执行者绕过——虽完成但无声明式确定性顺序与缓存复用，被评委标为差）。

声明交付物，网关反推执行序。`${name}` 引用上游产物，`engine` 选引擎，`code` 是该引擎 DSL：

```json
{ "goals": ["poster"],
  "products": {
    "poster": { "engine": "jolteon", "code": "import(\"${shape}\")\ncamera(fov=36) | frame(fill=0.62,az=32,el=25)\nenv(\"studio_3point\")\nrender(engine=\"fast\",res=(128,128),tone=\"agx\")", "output": "poster.png" },
    "shape":  { "engine": "sculta",  "code": "part = box(1, 2, 0.5) | bevel(all, 0.08)", "output": "shape.glb" } } }
```

网关机制（不需要自己写调度）：
- `${name}` 引用 → **反向解析 DAG**
- Kahn 拓扑 + 死锁自由 ready-queue：独立分支**并行**，`ran` 保确定性顺序
- 持久化 MCP worker 池：每引擎保活热进程（`tx` reset on checkout），冷启动开销降最多 15×
- **early-cutoff SHA-256 CAS**：缓存键 = spec + 引擎二进制 + 上游 sha256；上游重生成同字节 → 跳过下游渲染

完整产线：`clipen` → `sculta` → `hullyeah` → `bonedry` → `rootcause` → `jolteon`

官方推荐 `unified_jit`（JIT AX plugin，`plugin/hooks/rules.yaml` v1.3+）；`planner-only` 用 1 个 stdio server 覆盖 6 引擎。

## 前置检查：引擎 MCP 是否就位

开工前确认用到的引擎 MCP 已配置：`opencode mcp list`（等价的 MCP 清单命令亦可），对应 server 须为 connected；缺哪个就按该引擎官方 README 装上，再确认 list 里出现。

planner 自己按序发现每个引擎的 MCP worker，无需逐一手动配：
1. 环境变量 `{ENGINE}_MCP_BIN`（绝对路径到文件）
2. `STACK_REPOS` 下的源码 checkout `target/release/*`（未设则 planner 同级目录）
3. **PATH**：`sculta-mcp`/`forma-mcp`、`clipen-mcp`/`clipen`、`hullyeah-mcp`/`hullyeah-3d-mcp`、`jolteon-mcp`、`bonedry-mcp`/`bonedry`、`rootcause-mcp`/`rootcause`（还支持 Node/WASM wrapper 回退）

## `achieve` 用法要点

planner 只暴露一个工具 `achieve`：
- `{"catalog":"cards"}` 取全部引擎的 Pipe 语法卡片；`{"catalog":["sculta","jolteon"]}` 取指定引擎的工具 schema
- 依赖用 `"${goal}"` 内联声明，网关反推 DAG
- `output` 必须相对路径（绝对路径会被拒，报 `output must be a relative product file`）；结果落到 planner staging（按 goal 名分目录），完成后的 `products.<goal>` 收据带绝对路径与 sha256，从那里取回/复制交付物
- **Clipen → Sculta 交接**（`.sculta`/`.forma` 已是 `extrude2d(...) | mat(...)` 脚本，**绝不要 `load()` 当网格**）：
  1. Clipen 的 `output` 用**命名槽**：`"output": {"sculta":"profile.sculta","svg":"profile.svg"}`；闭合轮廓按官方卡片带 `fill(...)`（无 fill 可能导出为空/开口，需回读确认）
  2. Sculta 用 `"code": "${profile:sculta}"`（或 `"script"`）直接接收该脚本；**槽名必须与 output 的键一致**
  - 若 Clipen 的 `output` 是单字符串（默认槽只有 `file`），用 `"${profile:file}"` 或 `"${profile}"`；此时写 `${profile:sculta}` 会报 `select an output of profile from ['file']`。修法是给 output 声明 `sculta` 槽，或统一用 `:file`，二选一且前后一致
  - `catalog` 卡片是参考；槽名以你声明/返回的 output 键为准；旧版 planner 若不支持命名槽则退回单字符串 + `:file`
  - SVG 不能直接喂 Sculta（报 `unexpected '<'`）；必须走 `.sculta`/`.forma` 导出脚本

## WebGPU 优先交付

**浏览器内交互默认走 Three.js `WebGPURenderer`（`three@0.188.0`，`import * as THREE from 'three/webgpu'`）：自动回退 WebGL 2，支持 TSL、compute shader、`GLTFLoader` + `AnimationMixer` 骨骼动画、拾取与运行时编辑。** 离线出图/静帧/EXR 仍走 Jolteon（原生 Vulkan/Metal GPU，不是 WebGPU）。wrong 六引擎本身无 WebGPU 后端，不能替代。

- 通用路线：wrong 出的 `.glb`（Sculta/Hullyeah/Rootcause/Bonedry）→ `GLTFLoader` → `WebGPURenderer` + `AnimationMixer`；要贴图先 Hullyeah `uv_pack`/`bake_maps`。
- 运行时编辑：浏览器内跑 Sculta/Hullyeah WASM（CPU），Sculta WASM `exportIndexedTriangles` 输出索引三角缓冲 → `BufferGeometry` → `WebGPURenderer`。
- 仅当**百万–亿级静态场景**（不要动画/编辑）时改用 `webgpu-virtual-mesh`：高密度带 UV 网格 → `.vmesh2`（VMS2）→ `vgm-builder` → `pack:static` → 静态 HTTP Range 206 托管 → `VirtualMeshRenderer`；`--input x.obj` 会丢 UV/法线（带贴图必须 `.vmesh2`），不要提前减面（micro-LOD DAG 由它从高模构建），仅静态 TRS 实例 + WGSL `shaderHooks`，无动画/动态 CSG。
- planner 不认识渲染端：上游可用 `planner.achieve`，`.vmesh2` 转换/编译/打包在 planner 外执行。
- 完整格式、脚本与场景定义见 `references/webgpu-interactive.md`（含可运行的 Three.js 交互模板：`await renderer.init()`、Raycaster 拾取、逐部件材质 clone/改参、resize、AnimationMixer 与 UCX_/LOD 过滤）。

## 版本要点（2026-12 官方最新）

- **Sculta v0.6.0**：MIT 许可；同脚本输出可重复；修复 GLB 极薄三角形丢面；**UV 布局相对 v0.5.1 有变**（贴图/烘焙需重做）。v0.5.1 新增 `map_surface(...)` 曲面贴合细节、`extrude2d(..., plane="xz"|"yz")`、逐角 `fillet2d([(x,y,r),...])`、`LintProfile::Visual`（`--profile visual`）；npm 用 `sculta-3d`（旧 `forma` 已并入）。
- **Hullyeah**：纯 quad 重拓扑用 `quadrify(retopo=true, all_quads=true)` + `assert(quad_ratio == 1.0)`；烘焙 `bake_maps(...)` 产 Normal/AO/ORM；碰撞 `decompose(...)` 产 `UCX_*`；MCP 二进制 `hullyeah-mcp` 或 `hullyeah-3d-mcp`。
- **Jolteon**：`denoise="oidn3"`（空间）/`"oidn3_temporal"`（时序+超分）；权重运行时加载，路径经 `JOLTEON_OIDN3_WEIGHTS*`/`--oidn3-weights` 提供，缺权重时退回 `fast` 或无降噪。
- **Planner v0.2.2**：槽命名规则、`STACK_REPOS`/PATH 自动发现、`kind`/`requires` 备选生产者、`revision`+`receipt:"changed"` 增量修订；rules.yaml 当前 schema v1.3.2。

## 验证

- 引擎就位：`opencode mcp list` 确认用到的几个 server 为 connected
- 直连 `*_eval` 前先 `*_tx reset`（每引擎有 CoW `*_tx`）：上个会话残留部件/旧渲染会污染本次——实测未 reset 导致渲染被旧 box 遮挡（OCCLUDED 0%）、导出被迫 `part=` 隔离
- 单引擎快速回路：用 `sculta_eval` / `hullyeah_eval` / `bonedry_eval` / `jolteon_eval` / `rootcause_eval` / `clipen_eval` 跑一个最小场景，`strict=true` 断言通过即健康
- **单引擎交付**：eval 与 export 放在同一引擎会话/同一融合调用里（导出参数随 eval 提交）。若 export 得到空文件、`load` 报 `accessor start past end of BIN chunk`，或 inspect 回到原始 fixture：说明 eval 状态未跨调用保留 → 同会话重跑 eval+export，再回读
- **成品回读核验**：用对应引擎 inspect / 回读。GLB 硬边会拆分顶点，直接 audit 可能显示 `WT=open`；先 `weld(eps=1e-5) | audit()` 应得 `WT=ok` 且单连通、F 数与导出记录一致，才对尺寸/中心下结论
- **缺 OIDN3 权重**：Jolteon `denoise="oidn3"` / `"oidn3_temporal"` 需运行时权重（`JOLTEON_OIDN3_WEIGHTS*` 或 `--oidn3-weights`）；权重不在时退回 `fast` 或无降噪，别把 pt 噪声门禁失败当模型错误

各引擎操作顺序、参数约定、坑位细节见 `references/best-practices.md`（文件约 27 KB，读取被截断时分段读）；WebGPU 集成细节见 `references/webgpu-interactive.md`（细节只下沉一层，正文不回灌）。
