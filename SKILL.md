---
name: wrong-3d-stack
description: >-
  wrong-nebula 3D 栈 MCP 的分工与 SOP。触发：3D 实体建模/watertight CAD→sculta；
  扫描或 GenAI 网格调理（重拓扑/UV/烘焙/减面/LOD/凸包碰撞）→hullyeah；骨骼绑定/运动学/程序化动画→bonedry；
  程序化地形/植被/环境→rootcause；光照/渲染出图→jolteon；2D 矢量轮廓/SVG/AI→clipen；
  多引擎编排/交付物 DAG/产物缓存→planner。
---

# wrong-3d-stack：wrong-nebula 3D 栈 MCP 分工与 SOP

wrong-nebula 的 6 个纯 Rust 无头引擎 MCP（`clipen`/`sculta`/`hullyeah`/`bonedry`/`jolteon`/`rootcause`）+ 编排网关 `planner`。本 skill 回答三件事：**做某类 3D 活儿用哪个引擎、按什么顺序串、怎么声明多引擎产线。**

## 分工：每个引擎管一段产线

| 引擎 | 职责（权威定义见各引擎官方 README） | 输出 |
|---|---|---|
| `sculta` | 3D B-rep 实体建模（watertight CAD）；clipen 缺时可直出 2D SVG | `.glb` `.step` `.3mf` `.stl` `.obj` `.svg` |
| `hullyeah` | 网格调理：纯 quad 重拓扑、UV/PBR 烘焙、减面、LOD、凸包碰撞 | 调理网格 + 碰撞凸包 |
| `bonedry` | 绑定、运动学、程序化动画、RL | 骨架/clip `.glb` `.mjcf` `.urdf` `.usda` |
| `rootcause` | 程序化地形、植被、自然世界 | 环境场景 `.glb` |
| `jolteon` | 光照 + 渲染出图（`realtime`/`fast`/`pt`） | 渲染 PNG / EXR |
| `clipen` | 2D 矢量 CAD（NURBS + Illustrator 栈），喂 sculta | `.svg` `.ai` `.pdf` `.dxf` `.sculta`/`.forma` |

## 决策：任务 → 引擎

| 你要做什么 | 用哪个引擎 |
|---|---|
| 设计稿 / 2D 轮廓 | `clipen` |
| 实体零件 / watertight 建模 | `sculta` |
| 扫描 / GenAI 网格 / 减面 / UV / 凸包 | `hullyeah` |
| 骨架 / 动作 / 机械机构 | `bonedry` |
| 地形 / 树 / 植被 / 环境 | `rootcause` |
| 最终光照 / 渲染 / 预览图 | `jolteon` |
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

官方推荐 `unified_jit`（JIT AX plugin，`plugin/hooks/rules.yaml` v1.2+）：唯一全通过配置（4/4 任务、MCP 错误 1、12.96 s/回合）。`planner-only` 1 个 stdio server 覆盖 6 引擎，比 6 个直连引擎 MCP 少约 15 个调用/产线。

## 前置检查：引擎 MCP 是否就位

开工前确认用到的引擎 MCP 已配置：`opencode mcp list`（等价的 MCP 清单命令亦可），对应 server 须为 connected；缺哪个就按该引擎官方 README 装上，再确认 list 里出现。

planner 自己按序发现每个引擎的 MCP worker，无需逐一手动配：
1. 环境变量 `{ENGINE}_MCP_BIN`（绝对路径到文件）
2. `STACK_REPOS` 下的源码 checkout `target/release/*`（未设则 planner 同级目录）
3. **PATH**：`sculta-mcp`、`clipen-mcp` 或 `clipen`、`hullyeah-mcp`、`jolteon-mcp`、`bonedry-mcp` 或 `bonedry`、`rootcause-mcp` 或 `rootcause`

## `achieve` 用法要点

planner 只暴露一个工具 `achieve`：
- `{"catalog":"cards"}` 取全部引擎的 Pipe 语法卡片；`{"catalog":["sculta","jolteon"]}` 取指定引擎的工具 schema
- 依赖用 `"${goal}"` 内联声明，网关反推 DAG
- `output` 必须相对路径（绝对路径会被拒，报 `output must be a relative product file`）；相对路径落到 planner 自己的 staging 目录（按 goal 名分目录）
- clipen 喂 sculta：用 `"script": "${profile:file}"`（注意槽名是 `file`，不是 `sculta`——实测 `:sculta` 会报 `select an output of profile from ['file']`），且 closed shape 必须带 `fill(...)` 才能导出 `.sculta`

## 验证

- 引擎就位：`opencode mcp list` 确认用到的几个 server 为 connected
- 直连 `*_eval` 前先 `*_tx reset`（每引擎有 CoW `*_tx`）：上个会话残留部件/旧渲染会污染本次——实测未 reset 导致渲染被旧 box 遮挡（OCCLUDED 0%）、导出被迫 `part=` 隔离
- 单引擎快速回路：用 `sculta_eval` / `hullyeah_eval` / `bonedry_eval` / `jolteon_eval` / `rootcause_eval` / `clipen_eval` 跑一个最小场景，`strict=true` 断言通过即健康
- 成品回读核验：产物用对应引擎的 inspect / 回读确认符合预期（实测：`.glb` 回读 WT=ok、F 数与导出记录一致，零件尺寸/中心与声明吻合）

各引擎操作顺序、参数约定、坑位细节见 `references/best-practices.md`（细节只下沉一层，正文不回灌）。
