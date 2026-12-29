# wrong-3d-stack 官方最佳实践调研（wrong-nebula 组织）

> 调研对象：wrong-nebula（GitHub: https://github.com/wrong-nebula）
> 用途：供本地 `wrong-3d-stack` 技能吸收官方 SOP / 约定 / 参数约定。

---

## 调研范围与来源

只从 primary sources 取证：官方仓库 README、官方文档（`docs/`）、源码、官方 skill（`SKILL.md`）、官方示例（`examples/`）、官方 DX 配置（`grammar/*.gbnf`、`plugin/hooks/rules.yaml`、`llms.txt`、`AGENTS.md`、`bench/`）。未使用二手博客或汇总文章。

覆盖仓库（7 个核心 + 组织内关联）：

| 仓库 | 角色 | 主要来源 |
| --- | --- | --- |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 3D 实体建模 / B-rep / CAD | README · docs/agent-setup.md · skills/sculta/SKILL.md · AGENTS.md · grammar/sculta_pipe.gbnf · examples/goal-planner/README.md |
| [wrong-nebula/hullyeah](https://github.com/wrong-nebula/hullyeah) | 网格调理 / 重拓扑 / UV / 凸包碰撞 | README · SKILL.md · AGENTS.md · docs/PHASE1_ARCHITECTURE_AUDIT.md · docs/PHASE2_LANGUAGE_ABLATION.md |
| [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) | 光照 / 渲染 | README · SKILL.md · crates/ 布局 · llms.txt |
| [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) | 绑定 / 运动学 / 动画 | README · SKILL.md · docs/architecture.md · docs/research/ · addons/ |
| [wrong-nebula/rootcause](https://github.com/wrong-nebula/rootcause) | 程序化地形 / 植被 / 世界 | README · plugin/skills/rootcause/SKILL.md · plugin/ · grammar/rootcause_pipe.gbnf |
| [wrong-nebula/clipen](https://github.com/wrong-nebula/clipen) | 2D 矢量 / SVG / .ai / DXF | README · SKILL.md · plugin/skills/clipen/SKILL.md · grammar/clipen_pipe.gbnf · bin/ |
| [wrong-nebula/planner](https://github.com/wrong-nebula/planner) | 跨引擎 Goal Planner（achieve） | README · plugin/hooks/rules.yaml |
| [wrong.systems/planner](https://wrong.systems/planner) | planner 文档站 | 官网 |

> `forma` 是 Sculta 的旧仓库/旧包名：Clipen/Planner/旧文档里仍可能出现 `forma`、`forma-mcp`、`.forma`，planner 已将 `forma` 映射为 `sculta` 别名；npm 现用 `sculta-3d`（v0.4.7 起，不再用 `forma-3d`）。本技能以 sculta 为准。

---

## 跨引擎共识约定（多个仓库共同声明）

以下约定在多个仓库 README 中一致出现，可视为组织级惯例：

1. **统一坐标/单位**：3D 引擎默认 **Z-up 米**（`sculta`、`hullyeah`、`jolteon`、`rootcause`、`bonedry` 3D 管线均为 Z-up meters）；`bonedry` 2D 用右手系 **Y-up 米**，或 `units("px", ppu=100)`（bonedry README "2D pipelines" 节）。单位用 `units("mm")` / `--unit` / `--from-unit`/`--to-unit` 声明（sculta README "Units" 节）。
2. **共享 DSL 动词**：`align_z0`、`move`、`scale`、`units`、`rot` 是跨引擎共享动词（hullyeah README "Unix Streaming & Shared Forma Conventions" 节）。
3. **Forma 对齐退出码 0/1/2/3**：CLI 退出码与 Forma 家族一致（hullyeah README 同上节）。
4. **strict 默认开、失败回滚**：`--strict` / `strict: true` 默认启用，失败自动回滚、不写输出（sculta、hullyeah、jolteon、bonedry、clipen、rootcause 的 README 均声明；详见各节）。
5. **事务快照 `tx`**：每个引擎的 MCP 都提供 `tx`（O(1) copy-on-write checkpoint / rollback / undo / reset）——sculta(4 工具)、hullyeah、jolteon、bonedry、clipen、rootcause 全部一致。
6. **stdin/stdout 零临时文件流式**：`--in -` / `--out -`，magic-byte `.glb/.stl/.obj` 自动探测（hullyeah README "Unix Streaming" 节；jolteon `cat part.glb | jolteon render -`）。
7. **原生 == WASM bit-exact**：`scripts/verify_parity.mjs` 验证（rootcause、clipen 11 格式 bit-exact SHA-256、sculta 均声明）。
8. **GBNF 受限解码**：每引擎提供 `spec --gbnf` / `grammar/<engine>_pipe.gbnf`（sculta、hullyeah、jolteon、bonedry、rootcause、clipen 全有）。

---

## Sculta（sculta）

**官方推荐操作顺序（建模 → 校验 → 导出）**
- 声明单位 → 建模 → 校验（`assert` / `lint`）→ 导出。官方示例：
  `sculta eval --strict --critique --out out.glb script.sculta`（事务化 eval + 0-token 干净 critique）。
  （sculta README "MCP Server Setup / 直接 CLI 调用" 节）
- 校验层：`sculta lint --json`（Layer A 几何 lint + contact graph）；`sculta render --mode section`（诊断模式 shaded|section|wire|scale）；`sculta draw --out blueprint.svg`（尺寸标注工程蓝图）。
- 转换：`sculta convert in.fbx -o out.glb,out.usdz,out.step,preview.png`（20 格式、单位、Y/Z-up、2D↔3D、voxel）；`sculta convert logo.svg --extrude 5 -o sign.3mf`（2D SVG/DXF → 水密 3D 挤出含孔）。

**最佳实践 / 约定**
- **单位默认米**；`units("mm")` 或 `sculta eval --unit mm`；单位带格式自动携带（`docs/reference/language-and-formats.md#what-survives-a-glb-import--export-round-trip`）。
- **strict 默认开**：布尔结果若依赖工具移位会以 `SCULTA_BOOLEAN_APPROXIMATE` 回滚；CLI 默认 strict，exit code 3 且不写输出。`--no-strict` 或 `strict:false` 仅用于**检查**结果；要恢复 strict 需撤销移位操作、恢复干净 checkpoint 或 reset scene。（sculta README 同节）
- **`assert` 空间/运动学契约**：`== != < <= > >=` 内联断言，失败自动回滚并带 delta 诊断、CLI exit code 3；`| on(base)`、`| align(axis,min|center|max,val)`、`clearance(a,b)`、`grounded(part,z=0)`、`connected([part])`、`section(part,z)`、`features(part)`（几何事实提取，懒缓存）。（sculta README "assert" 节）
- **B-rep 语义选择器**：`[6:k*60deg]`、`[vertical|top_rim|bottom_rim|outer_rim|sharp|seam|between(a,b)|all]`、`extrude(faces,d)`、`inset(faces,amt,depth=0)` 等（sculta-Pipe 语义 edge/face 选择器）。
- **平滑布尔**：`smooth_add/smooth_cut/smooth_intersect` 保证 `WT=ok NM=0 B=0` 且材质保留。
- **网格修复**：`| repair()` / `--repair` 焊接、T-junction 拆分、非流形剪枝、绕向修复、孔洞封盖，不破坏硬 CAD 边。

- **v0.5.1 新增建模能力**：`map_surface(...)` 把滚花/格栅/`text3d` 等细节网格按 `mode="project"|"wrap"|"radial"` 贴合曲面；`extrude2d(..., plane="xy"|"xz"|"yz")` 直接在侧/端面挤出；逐角圆角 `fillet2d([(x,y,r),...], segs=...)`；多行 `+` 续行；`--profile visual`（`LintProfile::Visual`，别名 prop/asset）保留接触图并抑制小型装配重叠的阻塞告警，适合道具资产；`patterns` progressive spec topic 与 Mode A Exact-Spec CAD / Mode B Open-Ended Hero Prop 两模式文档。
- **v0.6.0 变更**：改为 **MIT** 许可；同一脚本输出跨运行可重复（`hull`/`imprint`/薄板 strict 布尔确定性）；修复 GLB 极薄三角形被丢导致的 open edges；**UV 布局与 v0.5.1 不同**（旧烘焙/贴图需重做）；部分错误/警告文案变化（按错误码如 `SCULTA_BOOLEAN_APPROXIMATE` 匹配）；预览字体变化。
- **npm 名称**：`sculta-3d`（v0.4.7 起；`forma-3d` 弃用），MCP 用 `npx -y -p sculta-3d sculta-mcp`。

**常见坑**
- **近似布尔**：工具移位导致结果近似 → 默认回滚；用 `--no-strict` 检查后必须撤销/恢复才能继续。（见上）
- **MCP `--root`**：`--root`（可重复，或 `SCULTA_MCP_ROOT`）把 `eval.out`、`export`、`load()` 限制在项目目录内 —— **agent 读取不可信内容时推荐**。（sculta README MCP 节）

---

## Hullyeah（hullyeah）

**官方推荐操作顺序（调理管线）**
官方示例（README "Run via CLI" / JS pipeline 示例）：
```
weld(eps=1e-4) | keep_largest(1) | fix_normals() | fill_holes(max_edges=64)
| normalize(height=2.3, center=true, ground=true)
| remesh(tris=500, iters=2) | decimate(tris=400)
| uv_pack(angle=45, margin=0.01) | bake_maps(res=256, samples=16, ao="sdf")
| decompose(max_hulls=6, concavity=0.05, max_verts=32)
assert watertight; assert grounded; assert components == 1
assert tris <= 420; assert hulls <= 6; assert concavity <= 0.15
assert uv_coverage >= 0.45; assert texel_cv <= 0.25
```
批处理示例：
```
hullyeah batch --out-dir ./ready --out-fmt glb --jobs 8 \
  -e '| weld(eps=1e-4) | keep_largest(1) | fix_normals() | fill_holes() | decimate(tris=1500) | uv_pack() | decompose(max_hulls=6) | assert(watertight)' \
  ./raw_scans/*.glb
```
（hullyeah README "Run via CLI" 节）

**最佳实践 / 约定**
- **纯四边形重拓扑 → OpenSubdiv Catmull-Clark**：`weld(preserve_parts=true) | fix_normals() | quadrify(retopo=true, all_quads=true) | uv_pack() | assert(watertight) | assert(quad_ratio == 1.0)`（README 同节；`all_quads=true` 才能保证 100% quads，缺省可能只到 91–98.5%）。12-21 起新增解析 quadric + 4-RoSy motorcycle 重拓扑、目标密度、Cube-Sphere/quad UVs（`uv_pack` 自动分派）、倒角多孔 CAD 板结构化网格铺展（pave）。
- **MCP 名称**：`hullyeah-3d` npm 包，MCP 二进制 `hullyeah-3d-mcp`（或 `hullyeah-mcp`）。
- **与 Sculta 的 handshake**：`load_scene("${conditioned}")` 保留命名部件并跳过 `UCX_*`/LOD；标准流式 Scan→CAD 见下条。
- **扫描转 CAD（Hullyeah → Sculta）毫米**：`weld() | voxel_remesh(res=64) | align_principal() | flatten_base() | simplify_planar(angle=2.0) | assert(watertight) | assert(stable) | assert(self_intersections == 0)`（stdin→stdout 流式，README 同节）。
- **`uv_pack` 自动分派**：`quad_report` 激活时自动切到结构化 quad-chart UV 展开（6-chart 打孔 cube-sphere、极坐标纸锥、Mercator/Coons 可展开柱/环、Tissot 角畸变 `omega_p95_deg`）。
- **材质/ORM 保留**：逐材质 baseColorFactor/metallic/roughness/emissive 全保留；bake 单 draw-call glTF 2.0 Packed ORM（R=AO,G=Rough,B=Metal），`--orm-map` / `map:"orm"`。
- **UCX 约定**：`decompose(max_hulls=…)` 产出 `UCX_*` 凸包，导出到 `.glb`、`.mjcf`（contype="0" visual+convex mesh geoms）、`.urdf`（`<collision name="UCX_...">`）、`.usda`（PhysicsMeshCollisionAPI+convexHull）；`bonedry` 自动把 `UCX_<part>_<idx>` 归类为 `Link::collision_hulls`（bonedry README "Forma Multi-Part .glb / Hullyeah UCX_*" 节）。
- **LOD 约定**：`<part>_LOD1/2` 网格自动归类为 `Link::lod_meshes`（bonedry 同节）。

**常见坑 / 审计证据**
- 官方有 Phase-1 架构审计与 Phase-2 语言消融：`docs/PHASE1_ARCHITECTURE_AUDIT.md`、`docs/PHASE2_LANGUAGE_ABLATION.md`，可复现 `bench/eval_ablation.py`（README "audits" 节）。
- MCP schema 预算严格 `<650 o200k tokens`（README 基准表）。

---

## Jolteon（jolteon）

**官方推荐操作顺序（场景 → 灯光 → 相机 → 渲染）**
Jolteon-Pipe 顺序：`import("asset.glb")` → 灯光 `env(...)`/`area_light`/`sun_light` → `camera(fov=…) | frame(fill=…,az=…,el=…)` → `render(engine=…,res=…,tone=…)`。官方示例：
```
import("${shape}")
camera(fov=36) | frame(fill=0.62,az=32,el=25)
env("studio_3point")
render(engine="fast",res=(128,128),tone="agx")
```
（sculta examples/goal-planner/README.md；jolteon README "Solo & Composed Usage" 节）

**最佳实践 / 约定**
- **OIDN 3 降噪（12-25 新增）**：`denoise="oidn3"`（空间 9 通道，适合 path-traced/单帧）与 `denoise="oidn3_temporal"`（时序 + 1×–3× 超分，`rt_scale` 可低至 0.34）；CLI `--denoise oidn3 [--oidn3-weights ...]` / `--denoise oidn3_temporal --oidn3-temporal-weights ...`；权重运行时加载，放 `~/Library/Caches/jolteon/oidn3/`（macOS）、`~/.cache/jolteon/oidn3/`（Linux），或用 `JOLTEON_OIDN3_WEIGHTS` / `JOLTEON_OIDN3_TEMPORAL_WEIGHTS` / `JOLTEON_OIDN3_WEIGHTS_DIR`；缺权重时退回 `fast` 或无降噪。另有 city-scale far clip、Brown-Conrady 畸变、零重载 flight paths。
- **9-invariant `--strict` 数学渲染 oracle**：内置 oracle，`strict=PASS`；CLI `--strict`、MCP `strict:true`。
- **三种引擎**：`realtime`、`fast`、`pt`（物理路径追踪）；OpenPBR v1.1.2；`MetalRR`（7080 B 神经射线重建）；`MetalSR`（552 B）神经超分。
- **场景文件与代码合并**：`eval({"code":"import(\"animated.glb\")","script_path":"lights.jolt","strict":true})` —— 先导入资产再逐字应用灯光文件，**两步一起提交**（jolteon README MCP 节）。
- **可编程表面**：`shader="grain=noise(pos*6); base=mix(base,rgb(...),grain); rough=...; ..."` 内联，或 `shader_file="veined_ceramic.surface"` 复用文件；材质 `jolteon_shader` 自定义属性、`jolteon_dispersion` 数字色散。表达式最多 64 条编译指令。（jolteon README "Programmable surfaces" 节）
- **`mat("paint_variant", from="Paint", shader="base=base*0.7")`**：从导入材质自定义并复用其贴图，源名必须唯一标识一个材质。
- **色散玻璃**：`mat("glass", ior=1.55, dispersion=0.35)`；路径追踪用 12 波长带 + Cauchy IOR 曲线 + D65 响应；`KHR_materials_dispersion` 从 glTF 导入；0 关闭。
- **相机光学**：`camera(fov=…)`、`frame(hero,fill=…,az=…,el=…)`；`| hero(false)` 用于背景地形（让 strict `CLIP=0` 通过，见 planner rules.yaml）。
- **IBL**：`env(studio.hdr, ev=…, rot=…)`；`--env-rot`、`--exr`（OpenEXR 2.0 Cryptomatte）。
- **`.blend` 桥接**：`jolteon render asset.blend`；`--eval-blender` 桥；原生 SDNA 读静态几何；导入材质用 Jolteon 自己的光照/BSDF 近似（README "Evaluated GLB" 节）。
- **MCP Codex 配置**：`startup_timeout_sec=90`、`required=true`（冷沙箱启动）；标 required 会在任务开始前暴露不可用渲染器。（jolteon README MCP 节）

**常见坑**
- **Codex 冷启动**：jolteon-mcp 冷沙箱启动需给足 `startup_timeout_sec`（90s）。（同上）

---

## BoneDry（bonedry）

**官方推荐操作顺序（绑定 → 动画 → 导出）**
```
rig = biped_rig("hero", res=32, mode="cor")
clip = rig | animate(name="walk", duration=1.0, fps=30, loop=true) | walk_cycle()
```
（bonedry README "npm Package" 节）
常用：`assembly | rig_from_parts(root="base",name="hinge") | joint("pin",parent=…,child=…,type="hinge",anchor=…,axis=(0,-1,0))` → `animate(...) | actuate("pin",from=0,to=90)`（planner rules.yaml 刚性配方模板）。

**最佳实践 / 约定**
- **lint 0-token-when-clean**：`bonedry eval --strict --deny-warnings` —— 干净时 lint 零 token；含 QUAT_FLIP、LOOP_CLOSURE、LOOP_SEAM_VEL/ROT、LDLJ_JERK_SPIKE、FOOT_SLIDE、SKIN_COLLAPSE 等轨道卫生检查，加 swept CCD 精确碰撞（用 Hullyeah `UCX_*` 凸包加速）。（bonedry README "lint" 节）
- **2D/3D 分离**：3D 用 Z-up 米；2D 管线 `assembly_2d/load_svg/biped_2d/quadruped_2d/ragdoll_2d/car_2d/plant_2d` 用 Y-up 米或 `units("px",ppu=100)`；2D XPBD 物理（revolute max_torque 钳制、prismatic、weld、distance、wheel suspension、gear coupler、SAT/GJK/EPA、闭环 `<1e-4 m` 残差）。
- **多角色同步 / 布娃娃 / 面部**：`pair_scene(..., sync_hitbox=true)`（B 的 `ragdoll_death` 在 A 的武器 hitbox 时间戳自动触发）；`blink_cycle`、`lip_sync("...")` → glTF 2.0 面部 morph target（3D）/ viseme slot swap（2D）；`cloth_hair` XPBD 马尾。
- **IK/分层/多剪辑**：`two_hand_grip`、`look_at`、`foot_lock` + `polish_motion`（C²）、`additive_layer(...)` 遮罩上层叠加、`pack_clips([slash,idle,walk,run])`、`root_motion` 提取/清零、`swap_slot(...)`、`state_machine(...)` → Godot 4 `.godot.tscn`（AnimationTree）/ Unity / UE5。
- **导出契约（addons）**：`addons/bonedry-usd`（.usda UsdPhysics+mjcPhysics+UsdSkel）、`bonedry-ue`（.ue.glb/.ue.usda cm、SOCKET_*、swing-twist 烘焙、Mannequin retarget）、`bonedry-godot`（.godot.glb+.bonemap.tres+.godot.tscn、2D .godot2d.tscn Skeleton2D/Polygon2D/Area2D/Marker2D）、`bonedry-unity`（.unity.glb+.unity_avatar.json、2D .unity2d.json）、`bonedry-spine`（Spine 4.2 .spine.json）。
- **外部格式验证**：`bench/verify_external.py` 用 headless Blender 5.3 独立验证 `.glb/.usda/.mjcf/.urdf/.spine.json/.godot2d.tscn/.unity2d.json/.anim.svg`。

**常见坑**
- **UCX 不转 bogus link**：`UCX_*` 凸包自动归类为 `Link::collision_hulls`（转到所属 link 局部系），**绝不**变成假 link；`<part>_LOD1/2` 归类为 `Link::lod_meshes`。（bonedry README）
- **Forma 多部件 .glb**：保留每个命名 CAD 部件（base/drive_gear/pinion_gear/output_arm），烘焙非单位缩放，Blow & Binstock 精确惯性，Z-up 米动画。

---

## RootCause（rootcause）

**官方推荐操作顺序（世界组合）**
```
units("m"); seed(42); target("unreal5");
pine = tree("scots_pine", height=13.5, age=0.85) | guide_blueprint(demo=true)
     | auto_rig(buckling_margin=4.0) | wind(mode="pivot_painter_2", gust_mps=12.0)
     | impostor(views=64, proxy="strips8", parallax=true)
alpine = uplift_ridge(size=80, cell_m=8.0, peak_m=260.0) | erode_analytical(time_myr=0.9, stages=16)
       | detail_zero_drift(amp_m=2.0) | stamp_pad(x=12.0,y=-8.0,width_m=20.0,length_m=14.0,age_years=120.0) | geomorph()
cliffs = extract_cliffs(terrain="alpine", lithology="limestone", min_slope=35.0)
forest = ecosystem(terrain="alpine", biome="temperate", years=70, cliffs="cliffs")
snow = snow_field(terrain="alpine", depth_m=1.5, wind_deg=35.0, whiteout=0.65)
sky  = neural_clouds(coverage=0.52, sun_elev=24.0)
' --out glb,lookdev6_png,terrain_bundle,world_bundle,manifest --out-dir ./out
```
（rootcause README "Quickstart" 节）

**最佳实践 / 约定**
- **先 `units("m"); seed(N); target("…")`**：单位、随机种子、目标引擎（unreal5/godot/threejs…）在脚本开头声明。
- **`rootcause population` 种子一致性检查**：默认 `--seeds 100`（seeds 1..=100），成熟时度量，任一性状 >5% 偏离物种档案即失败；检查 height(±25%)、crown spread(±30%)、conical/spire 锥形、weeping 垂枝、水密木、附着叶、lint_skeleton。协议遵循 PlantWeaver 种群检查（arXiv:2611.36896）。（rootcause README "Seed-Population Consistency" 节）
- **`rootcause lint` / `population` 干净时静默**：全部通过则零输出，成功检查不耗上下文。
- **`target(...)` 目标引擎**：导出到 UE5/Godot/Unity/Three.js 的打包差异。
- **生长两模式**：`tree(...)`（蓝图引导空间占领）vs `grow_tree(...)`（年度模拟：12.5cm 阴影网格取样光、分叉处分配生长预算、缺光枝条脱落、按子树重量+30m/s 风+屈曲定木材尺寸、重力下垂）。
- **与 Jolteon 协作**：`rootcause jolteon --which`；`rootcause jolteon -e '...' --mode pt --spp 48`。通过 `JOLTEON_BIN`、`PATH` 或同级 `../jolteon` 检出发现二进制，把 `.glb` 字节管道给 Jolteon —— **Jolteon 升级无需重建 rootcause**。

**常见坑**
- **屈曲/稳定性**：`auto_rig(buckling_margin=4.0)`；`rootcause-physics` 屈曲 lint、锥形梁、谱风、逆静力学、阵风求解器。
- 世界渲染需 `| hero(false)`（背景地形）让 strict `CLIP=0` 通过（planner rules.yaml planner-world-composite 提醒）。

---

## Clipen（clipen）

**官方推荐操作顺序（2D 轮廓）**
```
artboard(w=220, h=160, units="mm", bleed=5, bg="#0d1322");
plate = rect(162,102, at=(29,29)) | fillet(all,18, shape="g2") | diff(circle(18), at=(110,80))
      | fill(linear(...)) | stroke("$mint", width=1.6);
```
（clipen README "Build from Source" 节）

**最佳实践 / 约定**
- **先 `artboard(w,h,units,bleed,bg)`**：声明画板（尺寸/单位/出血/背景）；颜色用 `swatch("mint","#76e891")` 定义。
- **MoI3D × Illustrator 圆角套件**：`fillet` 五种形状 `circular|const_dist|g1|g2|g3 + bulge`，加 Illustrator `inverted` 凹角、非对称 `chamfer`、`g1/g2/g3` blend。
- **strict 自动回滚**：`eval(..., {strict:true})`，致命 lint 错误（`SI`,`OPEN_FILL`,`SLIVER`,`OOB`）自动回滚；`clipen eval --strict`。
- **导入/修复/描摹**：`clipen import artwork.ai --out ...`；`clipen repair messy_export.svg --svg clean.svg --ai clean.ai --png preview.png`；`clipen trace logo.png --colors 4 --svg ... --ai ... --forma ...`（纯 Rust 光栅→矢量：PNG 解码 + 量化 + marching squares + RDP + 角保贝塞尔）。
- **11 格式 bit-exact 原生==WASM**（含 PNG 光栅、4-panel audit、现代 .ai、AI8、SVGOMG CSS、PDF、DXF、Forma 2D）。
- **Forma 交接**：`extrude2d(..., holes=[...]) | mat(...)` 直接给 Forma 水密 3D CAD 挤出（`--scene --strict`）再给 Jolteon —— **阶段间零手工编辑**。（clipen README "Live 3-Engine Pipeline" 节）

**常见坑**
- **Clipen→Sculta 勿再 `load()`**：Clipen 的 `.sculta` 导出**已含** `extrude2d(...)`，直接 `"code":"${profile:sculta}"`（或 `"script"`）交给 Sculta，**绝不要 `load()`**（planner rules.yaml planner-clipen-to-sculta 提醒）。
- **槽名规则（v0.2.2 起）**：Clipen 的 `output` 写命名槽 `{"sculta":"profile.sculta","svg":"profile.svg"}`，下游才能引用 `${profile:sculta}`；若 `output` 只写单字符串，默认槽只有 `file`，必须用 `${profile}` 或 `${profile:file}`，写 `${profile:sculta}` 会报 `select an output of profile from ['file']`。两者要前后一致。
- **SVG 不是交接格式**：`.svg` 直接交给 Sculta 会报 `line 1: unexpected '<'`；导出 `.sculta` 或 `.forma` 脚本。

---

## Planner / achieve（跨引擎编排）

**职责**：零依赖跨引擎 MCP 网关，从请求输出**反向**解析可交付 DAG，独立分支在持久 MCP worker 池上**并发**执行，用 early-cutoff SHA-256 收据**缓存**产物。（planner README 简介）

**DAG 约定（sculta examples/goal-planner/README.md，权威指南）**
- **`achieve` 单工具**：`goals`（目标列表）+ `products`（生产者 map：`engine` + `code`/`calls` + `output`）。引用上游用 `"${goal}"` / `"${goal:slot}"`；`${shape}` 让 planner 先跑 Sculta。
- **`kind`/`requires` 类型化交接**：生产者声明 `kind`（`cad`/`conditioned`/`skinned`…），消费者用 `requires:{"source":"cad"}`；外部输入用 `{"path":"/data/fixture.glb","kind":"cad"}`。planner 选生产者时检查声明，原生操作仍验证几何。
- **备选路由**：同一目标给有序生产者数组，planner 选第一条输入与生产者都可用的路径。
- **增量修订**：同一连接内改定义+目标；复用匹配结果，重建受影响下游。`"receipt":"changed"` 返回本次重建的产品；省略的缓存产品保留原收据。
- **文件收据**：检查存在、非零大小、内容摘要；PNG 收据读尺寸，`png_size:[w,h]` 拒绝不匹配渲染；原生文本收据保留引擎响应。
- **`inputs` 声明变化输入**：引用文件以纳入缓存决策；`refresh:true` 当原生代码读其他变化状态（如 sidecar）；写操作相对产品私有工作目录。
- **`plan_only:true`**：只查所选生产者和依赖，不动 revision/定义；执行时 `ran` 列操作，`products.X` 含绝对路径+SHA-256。
- **失败原子性**：失败请求丢弃 staged 输出、定义与缓存更新；传最后 `revision` 拒绝陈旧编辑。

**并行/池/CAS（planner README）**
- 并行波执行：独立分支经无死锁 Kahn ready-queue 并发，`ran` 保留确定拓扑序。
- 持久 MCP worker 池：每后端保持热引擎进程（checkout 时 `tx` reset，出错自动 teardown），单节点冷启动开销最高省 15×。
- Early-cutoff 多修订 CAS：缓存键指纹规范 spec、引擎二进制、引用的上游 `sha256` 摘要（排除临时路径），上游重建产生相同字节时跳过下游渲染，A→B→A 切换 0ms 命中。
- 启动：`python3 gateway.py --output /tmp/goal-planner`；`--max-workers`（默认 `min(8,cpu_count)`）、`--pool-size`（0 禁用池）。
- **mote 集成**：`python3 gateway.py mote-init --dir ~/.mote --variant planner-only|mote-serve|locked-down|hybrid|per-engine-direct`；`locked-down` 只 `tools:["mcp","read"]`，约 1368 固定 token/步。
- **发现顺序（v0.2.2 / engines.py）**：`{ENGINE}_MCP_BIN` → `STACK_REPOS` 或 planner 上上级目录的 `target/release/*`（同时接受 `sculta/`、`forma/`、`angelo/bin/`）→ PATH（`sculta-mcp`/`forma-mcp`、`clipen-mcp`/`clipen mcp`、`hullyeah-mcp`/`hullyeah-3d-mcp`、`bonedry-mcp`/`bonedry mcp`、`jolteon-mcp`、`rootcause-mcp`/`rootcause mcp`）→ Node/WASM wrapper 回退（`bin/<engine>-mcp.mjs`）。
- **取回产物**：planner 的 staging 目录在 `products.<goal>` 的返回收据里给出绝对路径 + sha256；把它复制到你的交付目录后再做回读核验。

**JIT AX plugin 配置（planner `plugin/hooks/rules.yaml`，schema_version 1.3.2）**
- 顶层：`scope:"asset-authoring"`、`cooldown_turns:4`、`max_rules:2`、`max_cards:3`、`domain_anchors`（引擎名 + 3D/CAD/CSG/UV/动画/渲染关键词）。
- 每条 rule：`id` + `keywords` + `min_keyword_hits`/`min_engine_hits` + `weight` + `excludes` + `reminder`（注入 agent 的 REQUIRED 指令）。内置 7 条：
  1. `planner-route-multistage`（weight 2）：多阶段 2D/3D 管线必须调 `achieve`，**禁止**手写 `<svg>` 或 shell 起 Python `trimesh`/`bpy`/`PIL`；每阶段入 `products`，用 `goals` 声明交付，勿用顶层 `geometry`/`motion`/`world_source`，仅上游设 `kind` 时才设 `requires`。
  2. `planner-rigid-mechanism`（weight 6）：铰链/机构/齿轮/UCX/ORM/动画 → 用 achieve 内置刚性配方；**只传 `goals`,`geometry`,`motion`,`frames`**，省略 `products`,`inputs`,`catalog`,`plan_only`，**禁止 shell Python**；`bind_clip` 保留 PBR 贴图与凸包。
  3. `planner-clipen-to-sculta`（weight 5）：2D SVG → 3D 挤出 → 渲染；Clipen `.sculta` 已含 `extrude2d`，直接 `"code":"${profile:sculta}"`，**绝不 `load()`**。
  4. `planner-world-composite`（weight 5）：地形+结构+渲染；3 个都在 `products`（勿用顶层 `world_source`）；地形经 `| hero(false)` 使 strict `CLIP=0` 通过。
  5. `planner-lossy-cad-reedit`（weight 5）：CAD→Hullyeah 调理/凸包→Sculta `load_scene` 干净重导入→Jolteon；`load_scene` 保留命名部件、剥离 `UCX_*`；材质用 `| mat(...)`，**绝不用 `part.material=...`**。
  6. `planner-typed-alternatives`（weight 5）：`products.<goal>` 为带 `kind` 的 JSON 数组，下游 `requires:{"<goal>":"<kind>"}` 剪枝不可满足备选。
  7. `planner-incremental-revision`（weight 9）：增量修订直接调 `achieve`（勿在 prose 里贴 JSON）；会话状态与 SHA-256 CAS 持久，**只发修改/新增的 product 键**，传 `revision` + `receipt:"changed"`。
- `cards`：每引擎一张 trigger card（`clipen/sculta/hullyeah/bonedry/jolteon/rootcause`），给出最小可运行片段；含 `Sculta card (Z-up m)` 明确写 **"never `part.material=...`"**。

**官方推荐配方**：刚性装配配方 `cad`,`visual`,`animated`,`preview`（+ RootCause 可选 `world`,`scene_preview`）——绑定采样刚体运动到调理网格，检查贴图、凸包、姿态、strict 渲染。（sculta examples/goal-planner/README.md "Optional rigid assembly recipe"）

---

## 官方 skill / 示例工程 / 工作流模板 / DX 配置

| 类别 | 路径 | 要点 |
| --- | --- | --- |
| Agent Skill | sculta `skills/sculta/SKILL.md`（`npx skills add wrong-nebula/sculta`） | 零配置 Agent Skill |
| Agent Skill | jolteon `SKILL.md` | 零配置 Jolteon-Pipe/MCP/CLI/--strict 工作流 |
| Agent Skill | bonedry `SKILL.md` | 同上 |
| Agent Skill | hullyeah `SKILL.md` | 同上 |
| Agent Skill | clipen `SKILL.md` + `plugin/skills/clipen/SKILL.md` | 同上 |
| Agent Skill | rootcause `plugin/skills/rootcause/SKILL.md`（plugin/ 可安装 bundle） | 同上 |
| 示例工程 | 各仓库 `examples/`（sculta `examples/goal-planner/`、`examples/rigid-stack/`；jolteon `examples/programmable_glass.jolt`；hullyeah `examples/concave_arch.hull`；bonedry `examples/biped_walk.bd`；clipen 10 例；rootcause 场景） | 官方示例 |
| 工作流模板 | planner `plugin/hooks/rules.yaml`（JIT AX plugin）+ `gateway.py mote-init` | 跨引擎 DAG 模板 / mote 配置 |
| DX 配置 | 各仓库 `grammar/<engine>_pipe.gbnf`（`spec --gbnf`）；`llms.txt` 机器可读索引；`AGENTS.md`（sculta/hullyeah）agent 集成指南；sculta `docs/agent-setup.md` agent runbook | 受限解码 + 索引 + 集成 |
| DX 配置 | sculta `SCULTA_MCP_ROOT` / `--root`；planner `STACK_REPOS`、`JOLTEON_BIN` | 路径/发现环境变量 |
| 基准/验证 | 各仓库 `bench/`（sculta `bench/stress_matrix_100.py`；bonedry `bench/verify_external.py`；rootcause `bench/bench_readme.py`；hullyeah `bench/eval_ablation.py`） | 官方复现基准 |

---

## 未取证到 / 不确定

- **`forma` 名称**：已并入/改名为 `sculta`（旧仓库 `wrong-nebula/forma` 与 `sculta` 共享 release；`.forma` 文件与 `forma` 引擎别名保留兼容）。不再作为独立引擎维护。
- **`planner` 具体 `gateway.py` 内部实现**：仅从 README + rules.yaml 取证；`gateway.py` 源码逻辑（Kahn 队列、CAS 键构造细节）未逐行核对。
- **各引擎 MCP 工具/参数 schema 全量**：未逐字段列出（各引擎 4 工具 `eval/inspect/tx/export`，token 预算见各 README：sculta ~900、jolteon 509、bonedry 981-token core spec、rootcause ~376、clipen ~450）。
- **版本差异**：planner rules.yaml 在 README 中同时出现 `v1.2`（基准表）与 `schema_version:"1.3.2"`（当前文件）——以仓库当前文件为准，README 基准表保留 v1.2 标签。
- **组织内其他项目**：未逐个盘点（`wrong-nebula/wrong-nebula` 个人 README 提及 Clay、Variadic 等非 3D 栈工具；未纳入）。
