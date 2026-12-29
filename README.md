# wrong-3d-stack

wrong-nebula 3D 栈 MCP 的 **分工与 SOP** 技能（Agent Skill）。

6 个纯 Rust 无头引擎 MCP + 1 个编排网关 `planner`，本 skill 回答三件事：

1. **做某类 3D 活儿用哪个引擎**
2. **按什么顺序串**
3. **怎么声明多引擎产线（DAG）**

## 引擎分工

| 引擎 | 职责 | 典型输出 |
|---|---|---|
| `sculta` | 3D B-rep 实体建模（watertight CAD）；`clipen` 缺位时可直出 2D SVG | `.glb` `.step` `.3mf` `.stl` `.obj` `.svg` |
| `hullyeah` | 网格调理：纯 quad 重拓扑、UV/PBR 烘焙、减面、LOD、凸包碰撞 | 调理网格 + 碰撞凸包 |
| `bonedry` | 绑定、运动学、程序化动画、RL | `.glb` `.mjcf` `.urdf` `.usda` |
| `rootcause` | 程序化地形、植被、自然世界 | 环境场景 `.glb` |
| `jolteon` | 光照 + 渲染出图（`realtime` / `fast` / `pt`） | PNG / EXR |
| `clipen` | 2D 矢量 CAD（NURBS + Illustrator 栈），喂 `sculta` | `.svg` `.ai` `.pdf` `.dxf` `.sculta` `.forma` |
| `planner` | 多引擎产线编排、DAG、产物缓存 | 声明式产线执行结果 |

## 任务 → 引擎速查

| 你要做什么 | 用哪个引擎 |
|---|---|
| 设计稿 / 2D 轮廓 | `clipen` |
| 实体零件 / watertight 建模 | `sculta` |
| 扫描 / GenAI 网格 / 减面 / UV / 凸包 | `hullyeah` |
| 骨架 / 动作 / 机械机构 | `bonedry` |
| 地形 / 树 / 植被 / 环境 | `rootcause` |
| 最终光照 / 渲染 / 预览图（离线出图） | `jolteon`（原生 GPU：Vulkan/Metal） |
| 浏览器 WebGPU 交互（模型 / 动画 / 拾取 / 运行时编辑） | `three/webgpu` `WebGPURenderer`（默认，自动回退 WebGL 2） |
| 百万–亿级静态大场景 WebGPU 流式展示 | `webgpu-virtual-mesh`（外部集成） |
| 多引擎产线 / 产物缓存 | `planner` |

## 核心 SOP

- **多引擎任务必须先声明 DAG，走 `planner.achieve`**；直连 `*_eval` 只用于单引擎最小回路验证。
- `${name}` 引用上游产物，网关反推 DAG：Kahn 拓扑 + ready-queue 并行、持久化 worker 池、early-cutoff SHA-256 CAS 缓存。
- 完整产线：`clipen` → `sculta` → `hullyeah` → `bonedry` → `rootcause` → `jolteon`。
- 开工前用 `opencode mcp list` 确认所需引擎 MCP 为 connected。
- 直连 `*_eval` 前先 `*_tx reset`，避免上个会话残留状态污染。
- `clipen` 喂 `sculta`：优先给 Clipen 的 `output` 声明命名槽 `{"sculta":"profile.sculta"}`，Sculta 用 `"code": "${profile:sculta}"` 直接接收；单字符串 output 时默认槽只有 `file`，用 `${profile:file}`。绝不 `load()` 脚本，`.svg` 不能直接喂 Sculta；闭合轮廓带 `fill(...)` 并回读确认。
- **WebGPU 优先**：浏览器交互默认走 Three.js `WebGPURenderer`（`three/webgpu`，自动回退 WebGL 2，支持 GLB 动画/拾取/运行时编辑）；仅百万–亿级静态场景用 `webgpu-virtual-mesh`（`.vmesh2` → `vgm-builder` → 静态 Range 托管）；离线出图仍走 Jolteon 原生 GPU。详见 `references/webgpu-interactive.md`。

## 仓库内容

```
SKILL.md                     技能主文件（Agent Skill 入口）
README.md                    本文件
references/best-practices.md 各引擎操作顺序、参数约定、坑位细节
references/webgpu-interactive.md WebGPU 交互式交付集成指南（Three.js + webgpu-virtual-mesh）
test-prompts.json            技能问答测试用例（dev / holdout）
trigger-tests.json           触发/不触发测试集
```

## 使用

在支持 Agent Skills 的环境中加载本目录（`SKILL.md` 为入口）。本 skill 只负责**路由与 SOP**，各引擎的权威 DSL 语法以引擎官方 README 及 `planner.achieve` 的 `catalog` 为准。

## License

未指定。
