# CHU-World 2.0 全面微调修复与新特性实施计划（AI 直接可执行版）

> **目标代码仓库**：[CodeVoyager-docx/CHU-World](https://github.com/CodeVoyager-docx/CHU-World)（`Vite 6` + `ESM` + `Three.js 0.160.0` + `three-mesh-bvh` + `Vitest`）
> **配图目录**：`./微调修复与优化/`（相对本 Plan，共 **16 张**。保留 `图01`–`图15`，新增 `图16` 对应原文件 `蜘蛛侠图标.png`）
> **执行方式**：本 Plan 已汇总原 11 项微调优化 + 第一轮新增 8 项 + 第二轮新增 8 项关键修复（含最高优先级无边界自由视角 Pointer Lock、全校空气墙系统性根治与品牌车真实 3D 物理模型）+ 本轮飞行与蜘蛛侠入口联动 `T14b` + 收口打包同步，共计 **33 项任务**【修改 R01：原 29 项，新增 `T00b`、`T02c`、`P01`、`P02`】。**【修改 R38】** 本轮 9 项需求新增 12 项任务（`T19`–`T30`），`T12b` 整节重写；扣除取消的 `T00b`，现有 **44 项**，划分为 **4 个解耦且可独立回归验证的实施阶段（Stage 1–4）**。各阶段按第 0.1 节完成测试、打包及三个本地入口验收，再进入下一阶段。


## 修订说明（本版相对原 Plan 的改动）

> 底稿是 12-27 15:21 版的原 Plan。正文中每处改动都带 **【修改 Rxx】**、**【新增 Rxx】** 或 **【删除 Rxx】** 标记，按编号搜索即可定位。没有标记的内容与原文一致。

| 编号 | 位置 | 改了什么 | 原因 |
| :---: | :--- | :--- | :--- |
| R01 | 开头、§2 | 任务数 29 → 33 | 新增 4 项收尾与性能任务 |
| R02 | §0 | 增加行号漂移提醒 | Stage 1 落地后部分行号已偏移 |
| R03 | §0.1 | 离线 HTML 提交需 `git add -f` | 该文件在 `.gitignore` 中，约 43 MB |
| R04 | §0.5 | 同步第 4、13 项的结论 | 与 R11、R12、R13 一致 |
| R05 | `T02` | 标明车行道规则实测 0 命中 | 原文写约 109 辆 |
| R06 | Stage 1 收尾（新章节） | `T00b` 提示补漏、`T02c` 单车过滤、`P01`/`P02` 性能 | 实测发现的缺口与性能热点 |
| R07 | `T06` | 12 棵 → 13 棵；铺装改为整块薄盖板 | 列表实为 13 棵；草面是跨约 2 km 的大三角面，不能裁剪 |
| R08 | `T07` | 不写死深灰色，改用场景原生材质 | 白板与周围顶点色相同，差别在材质 |
| R09 | `T08b` | 删除面数 10 → 22 | 按原规则实际命中 22 个面 |
| R10 | `T09` | 补 `main.js`；瑞幸店员仅进店可见（已确认）；按店铺区分台词 | 直接复用 `barista` 会显示「明远创客咖啡」 |
| R11 | `T09` | 删除「参照 J11C」，改为手写条目 | J11C 由数据驱动生成，无法照抄 |
| R12 | `T10` | 第 3、4 处地标换坐标 | 原点位撞纪念装置、落在坡道上 |
| R13 | `T10b` | 补锚点上限与默认优先级 | 现有代码截断在 36 处 |
| R14 | `T11` | 定死起跳公式约束；低速落崖不给无敌 | 原公式常量未定，1.35 倍可能达不到 |
| R15 | `T12b` | 删除不存在的字段和状态名 | `waitingBus`、`waiting_shuttle` 代码里没有 |
| R16 | `T12d` | 车面高度不进 `elevation.sample`；风挡改为只挡左右 | 低矮车会被 NPC/车辆踩上；原风挡实际走不上去 |
| R17 | `T13` | 补第 888 行引用与检查单测 | 漏删会在运行时抛错，现有 CI 抓不到 |
| R18 | `T14` | 删除 `×` 关闭按钮 | 指针隐藏时点不到 |
| R19 | `T15` | 蓝色标签改「2.0版」，日期改「正式版」（已确认） | 原文两种写法互相矛盾 |
| R20 | `T16` | 主按钮改链接；剪贴板写法兼容 Safari | `await` 后 `window.open` 会被拦 |
| R21 | `T17` | 按阶段拆测试；修正阈值、棵数、日期字段 | 与正文对齐 |
| R22 | `T18` 发布 | 先补 `deploy` 脚本和远端 | `package.json` 没有 `deploy`，`origin` 指向本地仓库 |
| R23 | §0、§0.1、`T18` | 对齐 `main` 的 CI 自动发布：取代 R03、R22；各阶段分支验收后合并 `main` 即自动上线 | 提交 `3eeb192` 起 `CHU-World.html` 已移出 git 追踪，`deploy` 脚本与 `release-and-pages.yml` 已存在 |
| R24 | `T00`、`T00b`、`T10b` | `T00` 换回 `main` 现行实现（取代 R02）；取消 `T00b`；`T10b` 标记已实现并换回实施记录（取代 R13） | 原写法会带回 PR #1 反馈的视角漂移；新需求第 4 项与 `T00b` 相反；`T10b` 已合入 `main`（基于 `bf71d40` 核对） |
| R25 | `T19`（新增） | 附近没有可交互目标时只提示「附近没有可交互目标」 | 本轮第 3 项需求 |
| R26 | `T20`（新增）、`T00`、`T14` | 召唤指针只说一句，隐藏后不提示；删去与之冲突的提示语；浏览器横幅不处理（已确认） | 本轮第 4 项需求；横幅是浏览器强制提示，网页无法关闭 |
| R27 | `T12b`（整节重写） | 减速设上限；60% 开口并盯人；回原路线；台词分文明与轻度粗口两档（默认文明，已确认）；改正 `isSpecialState` 行号与挂接方式 | 本轮第 2 项需求 |
| R28 | `T22`（新增） | 进建筑时保留身边行人；教学楼用门内落点 | 本轮第 8 项需求 |
| R29 | `T21`（新增） | 挪开挡步行线的单车；NPC 6 秒无进展就重新选路 | 本轮第 5 项需求 |
| R30 | `T23`（新增） | 墙体碰撞三角上限 1,600,000 → 1,800,000，并重测 `T05`/`T05b` | 本轮第 1、6 项；实测预算耗尽，86 个模型丢了墙体 |
| R31 | `T24`（新增） | 图书馆阅览桌加阻挡盒，座位挪到椅子上 | 本轮第 1 项 |
| R32 | `T25`（新增） | 传送到台阶时按台阶高度落点 | 本轮第 1 项；实测会陷进台阶 |
| R33 | `T26`（新增） | 可穿越/不可穿越分类表；补齐无碰撞家具 | 本轮第 1 项 |
| R34 | `T27`（新增） | 1951 商业街补墙体细节、重写下沉区高程、放开坡道出口、封楼板外缘；改两条旧断言 | 本轮第 1 项；9 张截图逐一对应 |
| R35 | `T28`（新增） | 收窄 21B 门豁免和触发范围、修正进楼轮廓和一处坠落地面 | 本轮第 6 项 |
| R36 | `T29`（新增） | 裁掉教学楼实例里开着的那扇资产前门，只留动态木门（非教学楼实例不动） | 本轮第 9 项需求 |
| R37 | `T30`（新增） | 背景音乐 15 首，按时间和场景切换，设置页可选 | 本轮第 7 项；只用 CC0 和 CC BY 曲目 |
| R38 | 开头、阶段总览、`T17` | 任务数改为 44；补本轮任务与测试清单 | 与正文对齐 |

---

## 0. 全局架构红线与防返工守则（每阶段执行前必核）

1. **只读资产严禁修改**：绝对不要直接修改 `public/assets/` 下的任何二进制 `.gz`/贴图或原始源 HTML；所有几何剔除、补强、改色、去树与新地标/门店均须在 `src/` 运行时纯内存完成（原生网格局部裁剪必须采用退化三角形原地替换或 `src/world/meshCarver.js` 分桶裁剪，严禁破坏 `spec.cuts` 的 LOD 阶梯与离散 `paint[3]` 材质码）。
2. **坐标与朝向不变量**：三维世界严格采用 **Z 轴向上**（`+X` 东、`+Y` 北、`+Z` 上），主角身高 `1.68m`，局部朝向 `+Y`（`root.rotation.z = -heading`）。
3. **既有硬规范零回归**：
   - 永不恢复 `21A B1` 逻辑层；严守「零绿标」纯 3D 门洞进出原则；
   - 保持 `PERSONA_TYPES.length === 12`、`CHANGELOG_ENTRIES[0].version === '2.0.0'`、`index.sites.length === 130`（`campusIndex.test.js`）、室外建筑碰撞体数 `>= 115`（`collision.test.js`）等既有单测契约；
   - 所有弹窗统一纳入 `src/main.js` 的 `anyModalOpen()` / `closeOtherModals()` / `handleEscape()` 优先级链；
   - 所有非弹窗 HUD 按钮点击后必须调用 `hud._releaseFocus(btn)` 防 `Space` 误触；
   - 动态对象复用共享几何/材质/贴图，`dispose()` 严禁销毁全局共享资源（共享资源使用 `Set` 去重释放）；纯静态群组冻结 `matrixAutoUpdate = false`；
   - 所有新功能（含搜索整合、毛玻璃提示条、内置拍照/录屏反馈）在 GitHub Pages 在线版与 `file://` 双击离线单文件 `CHU-World.html` 下均零报错。
4. **【修改 R23】行号只作参考**：Stage 1 与 `T10b` 已合入 `main`（PR #1、#2，本次核对基于 `bf71d40`），文中 `main.js`、`movement.js`、`elevation.js` 等行号可能偏移。以函数名和代码片段定位，不要按行号盲改。

---

## 0.1 每阶段交付与最终发布

**Stage 1–4 每次收尾都同步三个本地入口。**

1. 以本阶段最终源码为准，执行 `npm run build:single`。该命令先执行 `npm run build` 生成 `dist/`，再将脚本、样式和资产内联到根目录 `CHU-World.html`。运行 `npm test`，完成本阶段回归。若验收后又改动源码，重新打包和验收。
2. 断网双击 `CHU-World.html` 验证可进入漫游。Windows 的 `启动 CHU-World.bat` 与 macOS 的 `启动 CHU-World.command` 都从各自所在目录调用 `node scripts/serve-dist.mjs --rebuild`，构建成功后打开本目录的服务。保留 .bat 的 CRLF、.command 的 LF 和可执行权限。
3. 比对三种入口的欢迎页、操作提示、HUD 和本阶段代表功能。检查已有服务和旧缓存不会打开其他目录或旧版页面。记录测试环境与未实测的平台。阶段 PR 只提交源码、测试和必要的启动器改动。**【修改 R23，取代 R03】** `CHU-World.html` 已移出 git 追踪，由 `.github/workflows/release-and-pages.yml` 在推送 `main` 后自动构建并上传到 `latest` Release。本地仍要打包验收，但不要再 `git add -f` 提交它。

**【修改 R23】每个阶段在独立分支上开发，通过门禁后才合并到 `main`。** 推送 `main` 会自动跑单测、打包、更新网站和 Release（只改 `.md` 或 `微调修复与优化/` 时不触发），所以合并就等于上线。`README.md` 与 `项目开发介绍与规范.md` 仍在 Stage 4 统一更新，不手动推 `gh-pages`。

---

## 0.5 双 Agent 并行深度审查发现与纠偏总表（已全部融入下文）

> [!CAUTION]
> 以下 **10 项 P0 级必现冲突/方案失效点** 与 **多处既有单测硬契约破坏** 均经两名只读审查子 Agent 对照真实源码、`geo*.bin.gz` 解码实测与全部 23 个 Vitest 单测核实，已全部提前纠偏写入对应任务，施工时严禁退回旧写法：
> 1. **`T05` 屋顶空气墙与飞行落地跨端瞬移两处真正元凶**：`movement.js:409` 室外防掉回拉（`z > 1.25 && groundZ < state.z - 0.95`）会继续死拦屋顶边界；`movement.js:308-320` 用数字 OSM `hitBld.id` 去查字符串 `ENTERABLE_ID_SET` 恒为 `false`，把全校 60+ 开放建筑低空落地误当封闭建筑甩飞！已双双补齐根治方案，同时守住 `collision.test.js:102` 的 `>= 115` 建筑底线与 `LIB/WX2/GYM` 高挑空中庭不被误判为露天屋顶。
> 2. **`T04` `D23B` 1F 被 `extraStops` 覆盖 & 双座门厅交界闪退**：`isDorm23` 注入 `1F` 必须放在 `extraStops` 循环**之后**（否则被 `D23B` 原 stop 覆盖），且 1F 共享门厅内跨 `y = 366.625 / 335.365` 需原地无缝切换 `D23A <-> D23B` 避免闪退室外。
> 3. **`T02` 原生单车跨 24 个 Spec 过滤陷阱**：按单 spec 算 6.5m 邻居 `< 2` 会误删 **82%（903/1105 辆）** 正常混停单车！已改为在解码 chunk 前跨 24 个 spec 全局预建坐标索引与黑名单，并在 `for (ti)` 开头直接 `continue` 跳过；同步补改 `main.js:1367` 文案与 `isSummoned` 提示分支。
> 4. **`T09 & T10` `campusIndex.test.js` `sites.length === 130` 契约 + 瑞幸室内 OBB 失效 + 雕塑坐标撞树**：瑞幸与 75 周年地标一律仅注入 `searchItems`（不改 `sites.length`）；瑞幸背墙/吧台必须同步进 `bvhCollider`（因 `constrainInsideBuilding` 与 `IndoorNavGrid` 不读 `obstacles`）**【修改 R04】** 店员仅进店后可见（见 `T09`）；`T10` 4 处坐标已全部通过脚本重新校准为 **0 撞树、0 占路、0 压单车集群** 实测坐标。**【修改 R04】** 复核发现第 3、4 处仍有问题，已换点（见 `T10`）。
> 5. **`T11` `[579]` 过滤颜色写错 + `elevation.js` 漏东西弯道 + `stepCar` 无敌分支截断 `<=0.55m`**：`[579]` 的 `cuts[0]` 挡路三角面是 **934 个草坡竖坎/混凝土挡沿**（非 `cuts[1..5]` 护栏），须整项免进 `wallOut`；`inProvingZone` 须扩至 `x∈[-725,412]`；`stepCar` 缺 `vz/onGround/airborne/pitch` 且旧无敌早退把小白/无敌车锁死 `<=0.55m` 爬不上坡！已拆分为 **3 个正交无敌标志**（`manualCarInvincible`/`shuttleDefaultInvincible`/`stuntInvincible`）并统一 4 类载具垂直抛物线与 `pitch` / `FirstPersonCockpitRig` 同步。
> 6. **`T12` 汽车 1P 双指针状态机互搏 + 三处 `vh-sub` 覆写**：显示指针（`canvas pointermove`）与隐藏指针（`document pointermove`）及 `rotateKeys`、`wheel` 切 1P 须在 `CameraController` 内统一接管，并用共用函数统一 `main.js:1005,1281,2741` 副标题；文案用「按住左键环视」避开 `round3_controls.test.js:198`。
> 7. **`T12b` 字段名错误 + 多圆重复撞击 + LOD 冻结半空 + 既有单测冲突**：汽车 NPC 是 `behavior === 'drive_car'`（无 `isDriver`），须排除 `seated`/抢车态；`moveMultiCircle` 需按 NPC 引用去重 + 减速冷却；`npc.knockback` 须入 `isSpecialState` 并在 `lodTier >= 2` 继续推进落地；特效放 `src/entities/teleportBeam.js` 池化实现；同步更新 `round9_fix_r1.test.js:235-248`。
> 8. **`T13` 大地图搜索 3 处断链**：补通 `main.js:682` `focusSearch` 透传、`main.js:3443` 3 参 `onEnterIndoor`、及 `fullMapModal.js` 的 `selectedSearchItem`/`indoor-stop` 卡片迁移；与 `T16` 配对满足 `ui_smoke.test.js:11` 4 按钮断言并同步 `round3_controls.test.js:196`。
> 9. **`T14` `handleEscape()` 拍照穿透 & 顶部多浮条防重叠**：`#cursor-hint-banner` 响应 `Esc` 必须附加 `!app.photoHidden` 条件；同步更新 `round3_controls.test.js:193`；`T11` 卡死复位条移至中下方 `bottom: 102px`、与顶部提示条/录屏条零重叠。
> 10. **`T16` 隐藏指针锁死录屏条 + WebGL 黑屏 + Safari 编码坑 + 剪贴板图片兼容**：彻底弃用海外邮箱/FormSubmit，改用**国内飞书多维表格收集表单（免登录匿名，线上与离线 `CHU-World.html` 统一）**；录屏条与预览层放 `#hud` 外（避开 `body.is-cursor-hidden .hud * { pointer-events: none }`）；拍照在 `renderer.present()` 同帧同步截高清 PNG；`MediaRecorder` 动态探测 `webm/mp4`；支持**一键复制 Bug 文本**与**一键复制图片到剪贴板（`ClipboardItem('image/png')`，`file://` 或不支持时自动降级一键保存文件）**及视频一键保存。
> 11. **`T00` Pointer Lock 4 大并发竞态 & 旧单测禁令 + `Esc` 零冲突定调**：`round3_controls.test.js:170,173` 显式禁止 `requestPointerLock` / `edgeTurnRate`（已改正向契约并避开旧名）；`requestPointerLock()` Promise 需配单调代际令牌 `plEpoch` + `.catch()` + `pointerlockchange` 即时重校验（防弹窗打开后异步锁死光标）；**应用层取消 `Esc` 控制指针显隐**（仅 `Alt/Option` 控制 `cursorVisible`；浏览器内核因安全策略按 `Esc` 释放 Pointer Lock 时不切 `cursorVisible = true`，下次单击画面自动重锁，区分 `Alt+Tab` 失焦与 `Esc` 退锁并防 `150ms` 双触发）；Pointer Lock 期间严禁混用 `setPointerCapture`（改由 `lockedLeftBtnDown` 接管并与 `T12` 汽车/小白 1P 兼容），同步在 `welcome-start` 同步手势锁、Win `Alt` `keyup` 禁菜单抢焦与 `35ms` 1000Hz 鼠标毛刺窗。
> 12. **`T10b` `[969]` 巨型合批假点 + 线性截断挤掉图书馆 + 灌木埋贴花**：`[969] 中心广场 · 小叶绿篱侧面` 为 `t=[[]], r=62.09` 会把 `(0,0,0)` 纯石板再注为假浇水点！已加 `transforms[ti]?.length >= 3 && spec.r <= 12 && pz <= 2.0` + 滤除 135 处建筑内绿植 + **40–50m 空间网格轮询抽样**（`yard` 优先）+ 贴花向玩家外移 `0.35m` + 水珠按真实距离动态算水平初速。
> 13. **`T08b` 保留原生透明门厅不移外门防雨棚 Z-fighting**：实测 `[66] WH1` 在 `y∈[-76.86,-74.47]` 自带完整透明玻璃门厅与 `z=3.83` 雨棚，若移动 `campusAdditions.js:1191` 外门至 `y=-77.0` 会与雨棚严重穿插！已改为仅在 `campusRenderer.js ~L1250` 精准退化 **22** 个黑板三角面【修改 R04：原 10 个】，不动外门位置（南门/WH2 已实测无黑板）。
> 14. **`T12c` / `T02b` / `T03c` 细节并发收口**：`T12c` 兼容左右 Shift 同按松一侧（仅 `e.shiftKey === false` 清双侧）并在 `document pointermove` 补调 `syncShiftFromEvent`、`prepareForVehicleMount` 清 `doubleTapSprint`；`T02b` 加 `0.35m` 直线偏移上限且单测分层断言（`extra-* < 0.20`、原版 `< 0.65` 避误杀 83 对斜停）；`T03c` 修正真实符号 `zoneAnchors.sports`/`classifyDialogueTopic`、放宽体育场路网搜边至 `130m`、3 条跑道分道错峰防 32 人双双叠生。

---

## 一、全部 16 张配图与任务总索引

| 图号 | 文件路径（相对本 Plan 所在目录） | 对应任务 | 所属阶段 | 核心视觉证据 |
| :---: | :--- | :---: | :---: | :--- |
| **图01** | [微调修复与优化/图01-需求04-修远三区共享大厅入口白盖板.png](./微调修复与优化/图01-需求04-修远三区共享大厅入口白盖板.png) | `T07` | Stage 2 | 修远三区 1F 共享大厅脚下多余白色叠层地板 |
| **图02** | [微调修复与优化/图02-需求04-树蕙园西侧楼梯入口白盖板与白色楼梯.png](./微调修复与优化/图02-需求04-树蕙园西侧楼梯入口白盖板与白色楼梯.png) | `T07` | Stage 2 | 树蕙园 2F/3F 西侧楼梯口高亮补洞板 + 门外白色楼梯 |
| **图03** | [微调修复与优化/图03-需求04-树蕙园立面补实白条与白色楼梯色差.png](./微调修复与优化/图03-需求04-树蕙园立面补实白条与白色楼梯色差.png) | `T07` | Stage 2 | 「树蕙园」金字上下两道亮灰白封槽横条 `f1UpperSlot1/2` 与楼梯色差 |
| **图04** | [微调修复与优化/图04-需求05-711便利店楼梯处残留灯管标注.png](./微调修复与优化/图04-需求05-711便利店楼梯处残留灯管标注.png) | `T08` | Stage 2 | 双红箭头标注 7-11 楼梯通道中上/中下 2 根灯管（店内 2 根保留） |
| **图05** | [微调修复与优化/图05-需求06-汽车试验场高速环道与阶梯草坡待升级物理坡道.png](./微调修复与优化/图05-需求06-汽车试验场高速环道与阶梯草坡待升级物理坡道.png) | `T11` | Stage 3 | 1951 旁「汽车试验场 · 双向变坡高速环道 `[579]`」弯道与阶梯草坡 |
| **图06** | [微调修复与优化/图06-需求09-v2.0版本更新记录精简对照.png](./微调修复与优化/图06-需求09-v2.0版本更新记录精简对照.png) | `T15` | Stage 4 | 设置页 v2.0.0 更新记录（需精简短句、标签改 `2.0版`、留彩蛋句） |
| **图07** | [微调修复与优化/图07-需求11-1951商业街瑞幸咖啡待放置空铺位与后方肯德基.png](./微调修复与优化/图07-需求11-1951商业街瑞幸咖啡待放置空铺位与后方肯德基.png) | `T09` | Stage 2 | 1951 一号楼拐角无招牌空玻璃铺位（背后紧贴肯德基内窗/门洞） |
| **图08** | [微调修复与优化/图08-新增01-23号宿舍楼右下角缺失1F按钮.png](./微调修复与优化/图08-新增01-23号宿舍楼右下角缺失1F按钮.png) | `T04` | Stage 1 | 北门 23 号公寓 A 座 1F 门厅内，右下角楼层栏仅 `2F`–`13F` 缺 `1F` |
| **图09** | [微调修复与优化/图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙.png](./微调修复与优化/图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙.png) | `T04` `T05` | Stage 1 | 23 号楼东侧矮层共享门厅 `[209]` 玻璃大门（进门误切 2F + 矮层屋顶空气墙） |
| **图10** | [微调修复与优化/图10-新增05-长安大学75周年校庆地标实拍参考.jpg](./微调修复与优化/图10-新增05-长安大学75周年校庆地标实拍参考.jpg) | `T10` | Stage 2 | 长安大学 75 周年校庆地标雕塑实景（公路学院草坪原址实拍参考） |
| **图11** | [微调修复与优化/图11-新增06-鸿渐园21号楼一站式社区入口树木草丛圈选.png](./微调修复与优化/图11-新增06-鸿渐园21号楼一站式社区入口树木草丛圈选.png) | `T06` | Stage 2 | 红圈标注配电间西侧至鸿渐园 21 号楼「一站式学生社区」入口阻路树带与草丛 |
| **图12** | [微调修复与优化/图12-新增07-图书馆门口草丛浇水点偏离实况.png](./微调修复与优化/图12-新增07-图书馆门口草丛浇水点偏离实况.png) | `T10b` | Stage 2 | 图书馆门口站在石板空地对着空气浇「步道绿植花坛」，实际绿植在右上数米外 |
| **图13** | [微调修复与优化/图13-新增08-公路学院门口运动服NPC抱团聚堆.jpg](./微调修复与优化/图13-新增08-公路学院门口运动服NPC抱团聚堆.jpg) | `T03c` | Stage 1 | 公路学院门口草坪上数十名红黄蓝运动服跑步 NPC 抱团挤成一圈 |
| **图14** | [微调修复与优化/图14-新增09-鸿远一区大门内部黑墙遮挡.png](./微调修复与优化/图14-新增09-鸿远一区大门内部黑墙遮挡.png) | `T08b` | Stage 2 | 鸿远教学楼一区 1F 共享研讨区室内回看大门，正中为一整块死黑实心墙 |
| **图15** | [微调修复与优化/图15-新增10-修远湖景观桥两侧2D水域空气墙.png](./微调修复与优化/图15-新增10-修远湖景观桥两侧2D水域空气墙.png) | `T05b` | Stage 1 | 修远湖景观桥 `[586]` 南北两端引桥在 `z=0.26–0.51m` 被 2D 水域多边形封成空气墙 |
| **图16** | [微调修复与优化/蜘蛛侠图标.png](./微调修复与优化/蜘蛛侠图标.png) | `T14b` | Stage 4 | 飞行高度达标时的红蓝渐变、白色描边与外发光，文字右侧另加粗体大写 **Z** |

**【新增 R38】** 本轮需求另有 11 张现场截图（图书馆桌椅、图书馆楼梯传送、商业街位置 1–9），没有放进仓库。正文用坐标描述这些位置；如需入库，放到 `微调修复与优化/`。

---

## 二、分阶段实施总览（4 Stages）

| 阶段 | 主题 | 包含任务 | 预计改动模块 | 阶段门禁 |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1** | **【最高优先】无边界 PUBG 自由视角**、载具生态并排归置、NPC 分流/防抱团 & 23 号楼与**全校空气墙系统性根治** | **`T00` 原生 Pointer Lock 无限 360° 自由视角（必优先）**、`T01` 小白减至 5 辆、`T02` 单车集中管理与 15s 归位、`T02b` 全校自行车/电动车严格并排（禁止首尾相接）、`T03` NPC 身份/对话/电控更名、`T03b` NPC 人车分流、`T03c` 公路学院与朝晖 12 号公寓跑步 NPC 抱团修复、`T04` 23 号楼补 1F 与东门进 1F、`T05` 23 号楼屋顶空气墙与飞行落地瞬移根治、`T05b` 修远湖景观桥两端 & 全校亲水桥/台阶/步道 5 大系统性空气墙根治 **【新增 R01】** 收尾：`T02c` 单车过滤、`P01`/`P02` 性能（`T00b` 已取消，见 R24） **【新增 R38】** `T19` 空目标提示、`T20` 指针提示精简、`T21` 修远三单车卡死、`T22` 进楼 NPC 消失 | `cameraController.js`, `main.js`, `hud.js`, `constants.js`, `shuttleManager.js`, `vehicleManager.js`, `campusRenderer.js`, `campusAdditions.js`, `campusWalkGraph.js`, `npcManager.js`, `npcDialogues.js`, `indoorManager.js`, `collision.js`, `bvhCollider.js`, `movement.js`, `campusLifeManager.js`, `pointerLook.js`, `stylizedCharacter.js`, `campusCatManager.js`【新增 R01】, `bikeClearance.js`(新), `npcNavigation.js`, `index.html`, `main.css`【新增 R38】 | 第 0.1 节测试、打包与三个入口验收 |
| **Stage 2** | 3D 校园场景精细修复、鸿远黑墙摘除、全校真实绿植浇水、瑞幸门店与 75 周年地标 | `T06` 清鸿渐园 21 号楼入口阻路树木草丛并还原空地、`T07` 修远/树蕙园白盖板与立面/楼梯色差统一、`T08` 7-11 楼梯 2 根残留灯管清除、`T08b` 鸿远一区大门内部黑墙摘除还原通透大门、`T09` 1951 瑞幸咖啡门店与肯德基隔离、`T10` 全校 4 处 75 周年校庆地标、`T10b` 全校花坛/草丛浇水锚点精准绑定真实绿植 **【新增 R38】** `T23` 墙体预算（最先做，之后按 `T27` → `T28` 的顺序）、`T24` 图书馆桌椅、`T25` 台阶传送、`T26` 碰撞分类与家具、`T27` 1951 商业街穿模、`T28` 21B 大门穿模、`T29` 教室双门 | `campusRenderer.js`, `campusAdditions.js`, `bvhCollider.js`, `campusIndex.js`, `indoorManager.js`, `collision.js`, `campusLifeManager.js`, `npcManager.js`, `npcDialogues.js`, `elevation.js`, `dormAndClassroom.js`, `main.js`【新增 R38】 | 第 0.1 节测试、打包与三个入口验收 |
| **Stage 3** | 核心驾驶物理与相机系统升级（坡道飞跃 + 汽车/小白 1P + 撞 NPC + 电动车 Shift 卡死 + 品牌车真实 3D 物理模型） | `T11` 汽车试验场东西双侧物理坡道 + 分人称特写/保视角 + 空中无敌智能退出 + 卡死 3s 按 `R` 复位、`T12` 汽车 & 小白代班司机第一人称默认朝前跟随车头 + 按住左键拖动环视 + UI 提示、`T12b` 开车撞击步行 NPC 撞开动作/特效/音效/车辆微减速与吐槽对话、`T12c` 修复电动车长按 Shift 松开后一直显示「冲刺中」（全载具 Shift 键粘滞根治）、`T12d` 全校 33 款品牌车真实 3D 阶梯物理模型（支持跳跃登引擎盖/沿风挡上车顶与飞行降落车顶） | `elevation.js`, `bvhCollider.js`, `movement.js`, `collision.js`, `cameraController.js`, `stylizedCharacter.js`, `npcManager.js`, `npcDialogues.js`, `teleportBeam.js`, `vehicleManager.js`, `shuttleManager.js`, `vehicleCatalog.js`, `main.js`, `hud.js`, `settingsModal.js`【新增 R38】 | 第 0.1 节测试、打包与三个入口验收 |
| **Stage 4** | HUD/UI 重构、飞书表单反馈系统与全量交付同步 | `T13` 搜索集成进大地图并取消右上角搜索键、`T14` 还原引导后顶部毛玻璃光标提示条、`T14b` 飞行时显示蜘蛛侠按钮，达标后点亮并启用 Z、`T15` 精简 v2.0 版本更新记录、`T16` 右上角反馈按钮（Canvas 拍照/录屏 + 附件追加 + 一键复制 Bug 内容/附件 + 飞书多维表格表单统一提交）、`T17` 补齐专项单测、`T18` 同步 `CHU-World.html`、`README.md` 与 `项目开发介绍与规范.md` **【新增 R38】** `T30` 背景音乐 | `index.html`, `main.css`, `constants.js`, `fullMapModal.js`, `hud.js`, `changelogData.js`, `feedbackModal.js`(新), `main.js`, `tests/unit/*`, `tests/e2e/smoke.mjs`, `CHU-World.html`, `README.md`, `项目开发介绍与规范.md`, `public/music/`(新), `src/audio/`(新), `settingsModal.js`, `scripts/build-single-html.mjs`, `scripts/serve-dist.mjs`【新增 R38】 | 第 0.1 节验收，统一更新文档和 Pages |

---

# Stage 1 · 【最高优先】无边界 PUBG 自由视角、载具生态、NPC 精准匹配 & 23 号楼根治

### T00 · 【最高优先】彻底根治隐藏指针受浏览器边界限制：原生 Pointer Lock 无限 360° 自由视角（Win/Mac Chrome/Edge/Safari + 离线单文件全兼容）
- **改动文件**：`src/main.js`、`src/camera/cameraController.js`、`src/ui/hud.js`、`src/styles/main.css`、`tests/unit/round3_controls.test.js`。
- **已查明根因**：当前 `main.js:2482-2514` 的「隐藏鼠标指针模式」仅用 CSS `cursor: none` 视觉隐身，再计算 `e.clientX - prevX`；操作系统底层指针仍在窗口内真实移动，一旦撞到屏幕/浏览器四边（Chrome/Edge/Firefox 撞边 `clientX` 锁死不动、macOS Safari 撞左边还会强行拉出侧边栏），就彻底转不动视角！
- **浏览器最优解架构（W3C 原生 Pointer Lock API 为主 + 跨浏览器异常防坑 + 边缘自动兜底）**：
  1. **原生 Pointer Lock 核心锁定 + Promise 异步竞态防护（真正 PUBG / CS 级无限 360° 旋转）**：
     - 维护单调递增代际令牌 `let plEpoch = 0` 与 `let plReqEpoch = 0`；**凡调用 `exitCanvasPointerLock()`、打开任意弹窗、`setCursorVisible(true)`、`window blur`、`visibilitychange(hidden)` 均立即 `plEpoch++`**；
     - 封装 `requestCanvasPointerLock()`：记 `const myEpoch = ++plEpoch; plReqEpoch = myEpoch;`；优先尝试 `canvas.requestPointerLock({ unadjustedMovement: true })`（Win/Chrome 禁用鼠标加速），并用 **`Promise.resolve(ret).catch(...)`** 捕获异步 rejection（Safari/Firefox 不支持 options 时无报错降级无参 `canvas.requestPointerLock()`；Chrome `Esc` 后 1.25s 冷却期 `SecurityError` 或无 user activation `NotAllowedError` 静默吞掉绝不抛 `Uncaught (in promise)`！）；
     - 锁定后 OS 光标由内核冻结在画布中心，**永不触碰屏幕或浏览器边界、Safari 左划 0 触发侧边栏**；
     - 封装 `exitCanvasPointerLock()`：递增 `plEpoch++`，若 `document.pointerLockElement === canvas` 安全调用 `document.exitPointerLock()`，并清 `lastFreeMouse = null` 与 `lockedLeftBtnDown = false`。
  2. **用户手势触发、Windows `Alt` 防抢焦与 `Esc` 吞键/双触发/切窗竞态隔离**：
     - 触发时机（全部在同步用户手势内，**早于任何 `setTimeout`**）：
       1. 桌面端点击「开始漫游」时同步申请锁定。macOS Safari 仅在用户单击画布时申请，避免进入游戏就弹出浏览器原生横幅。【修改 R24】
       2. 桌面端隐藏指针态（`!cursorVisible && !anyModalOpen()`）且当前未锁定时，**单击 3D 画布任意处立即重新锁定**（当次点击只负责锁定，不叠加启动 `pointerDrag`）；
       3. 用 `Alt` / `Option` 切回隐藏指针时，macOS Safari 提示单击画面开启无限环视，其他桌面浏览器尝试直接锁定。Safari 原生 Esc 横幅由浏览器管理，游戏内提示始终以平台显隐键为准。【修改 R24】【修改 R26：本条中的文字提示全部取消，见 `T20`】
       4. **`onKeyUp` 防 Windows `Alt` 菜单抢焦**：对 `AltLeft`/`AltRight` 补 `if (app.ready && !anyModalOpen()) e.preventDefault()` 确保焦点稳留画布。
     - **监听 `document` `pointerlockchange` 与 `pointerlockerror`（严格防 3 类并发竞态）**：
       - **竞态 1（异步迟到锁定）**：变为 `document.pointerLockElement === canvas` 时，**即时重校验** `if (!app.ready || anyModalOpen() || cursorVisible || document.hidden || isTouchPrimaryDevice() || plReqEpoch !== plEpoch)`，任一命中当场 `document.exitPointerLock()`，100% 杜绝弹窗内锁死光标；
       - **竞态 2（`Alt+Tab` 切窗误杀录屏/室内）**：变为未锁定且非主动 `exitCanvasPointerLock()` 引起时，先判 `const isWindowLost = document.hidden || !document.hasFocus();` —— **失焦/切窗仅清输入、不切 `cursorVisible`、绝不执行任何 `Esc` 关闭语义**（保护 `T16` 录屏、`indoor-roam`、`seated`/`resting`）；
       - **竞态 3（取消 `Esc` 控制鼠标指针 + 防 Chrome 吞 `Esc` / Firefox 双触发）**：
         * **【终审硬规范】应用层绝不将 `Esc` 绑定为指针显隐键**（仅有 `Alt/Option` 键和弹窗开关控制 `cursorVisible`！）；
         * 当浏览器内核因安全策略在玩家按 `Esc` 时强制释放 Pointer Lock（窗口仍聚焦）时，**不将 `cursorVisible` 翻为 `true`**（维持隐藏指针自由视角语义，依托软兜底 + 轻量提示「点击画面恢复无限自由视角」，下次单击画布瞬间重锁），并记录 `lastExternalUnlockAt = performance.now()`（规避 1.25s 冷却报错）与 `lastPlEscAt = performance.now()`；【修改 R26：本条中的文字提示全部取消，见 `T20`】
         * 若当前存在应由 `Esc` 关闭的最高优先级业务态（如 `#cursor-hint-banner`、`T16` 录屏、`resting`/`seated`、`indoor-roam` 等），仅当聚焦且浏览器吞掉 `keydown('Escape')` 时由 `pointerlockchange` 兜底触发单层 `handleEscape()`，并让 `onKeyDown('Escape')` 在 `performance.now() - lastPlEscAt < 150` 内直接 `return` 彻底消灭双触发！
     - 在资源加载前同步键帽，引导页、加载页、操作栏和临时提示均显示当前平台的显隐键。【修改 R24】
  3. **`setPointerCapture` 互斥隔离 + `movementX / movementY` 尖峰与高刷屏滤波**：
     - **【P0 严禁与 Pointer Lock 混用 `setPointerCapture`】** 仅在 `!isPointerLocked()` 时走原有 `hiddenCaptureId` / `canvas.setPointerCapture`；**`isPointerLocked() === true` 时严禁调用 `setPointerCapture`**，左键按下态改由独立变量 `lockedLeftBtnDown`（监听 `window` `pointerup`/`pointercancel` 并以 `(e.buttons & 1)` 实时校验）维护，与 `T12` 汽车 1P 左键环视共享同一干净状态，零 `InvalidStateError`、零粘滞！
     - **高刷屏（1000Hz）+ 归中毛刺双滤波 + 高 DPI 鼠标灵敏度校准**：Pointer Lock 激活时设 `plWarmupFrames = 2` 且记录 `plLockedAt = performance.now()`，丢弃锁定后前 2 帧事件，并在锁定后 `35ms` 窗口内丢弃 `|mx| > 80 || |my| > 80` 的归中跳变；常态下丢弃 `|mx| > 350 || |my| > 350` 硬件尖峰，对 `unadjustedMovement` 原始硬件增量做平滑基础系数校准并限幅 `[-140, 140]` 传入 `controller.rotateFreeLook(dx, dy)`；同步将设置页灵敏度滑块下限（`main.js:810`、`index.html`、`settingsModal.js`）由 `0.5×` 放宽至 **`0.25×`**（上限维持 `1.8×`），兼顾高 DPI 游戏鼠标与 Mac 触控板；
     - 每次退出 Pointer Lock 同步重置 `lastFreeMouse = null` 防退锁首帧视角跳变；`probeWebTarget()` 纯走相机视线，右键飞丝与 Pointer Lock 100% 兼容。
  4. **未锁定软兜底 & 既有单测更新**：
     - 未锁定时按本次坐标差旋转。到达边界后只接受新增的向外位移，禁止按边缘位置逐帧续转。锁定和未锁定状态均丢弃延迟超过 100 ms 的位移，未锁定时同步更新坐标基准。【修改 R24：原写法「贴近四边 20px 持续平滑旋转」会让视角停手后继续漂移，已在 PR #1 反馈后去掉，不要恢复】
     - 同步更新 `tests/unit/round3_controls.test.js:168-174`：将 `L170` 的 `not.toContain('requestPointerLock')` 改造为正向契约断言（校验 `requestPointerLock`、`pointerlockchange`、`pointerlockerror`、代际校验与降级保护存在，继续守住无 `triggerGroundClick`/`Comma` 与无 `edgeTurnRate`）。
- **验收**：
  - [ ] 在 Windows/macOS 桌面浏览器中开始漫游。Safari 须单击画面开启无限环视。锁定后可连续旋转超过 1080°，停手后视角保持不变。退锁后快速移到四边或角落，静止半秒，偏航和俯仰均不得变化。【修改 R24】
  - [ ] 按 `Alt/Option` 释放锁定并显示指针，再按一次隐藏指针。Safari 在这两次操作中均不得自动请求锁定。单击画布后验证原生锁定。【修改 R24】
  - [ ] 打开/关闭弹窗、拍照、录屏、汽车第一人称左键环视、离线 `CHU-World.html` 下均零报错零视角甩飞。

---

### T01 · 将小白通勤车数量减至 5 辆
- **改动文件**：`src/world/constants.js`、`src/entities/shuttleManager.js`、`tests/unit/round4_experience.test.js`、`tests/unit/round6_life_and_hijack.test.js`。
- **精确执行步骤**：
  1. 将 `src/world/constants.js` 中 `SHUTTLE_SCHEDULE.BUS_COUNT` 由 `7` 改为 `5`。
  2. 检查 `src/entities/shuttleManager.js:613-615` 中 `_parkBusAtDepot(bus, idx)` 在 `idx ∈ [0..4]` 时的停库坐标偏移，将 `(Math.floor(idx / 2) - 1.5) * 6.5` 按 5 辆微调居中（如 `-1.0`），确保回库整齐居中不重叠，同步顶部注释。
  3. 同步更新全部 4 处既有测试行（推荐引用 `SHUTTLE_SCHEDULE.BUS_COUNT`）：
     - `tests/unit/round4_experience.test.js:201-202`：`expect(SHUTTLE_SCHEDULE.BUS_COUNT).toBe(5)` 与 `expect(mgr.buses).toHaveLength(5)`；
     - `tests/unit/round6_life_and_hijack.test.js:304, 324`：将 `L304` 模拟构造数组 `length: 7` 与 `L324` 断言 `toBe(7)` 同步改为 `SHUTTLE_SCHEDULE.BUS_COUNT`（`5`）。
- **验收**：`shuttleManager.buses.length === 5`，环线等距 `totalLength / 5` 发车，大地图同步显示 5 个小白标记。

---

### T02 · 自行车与电动车集中停放管理 + 下车 15s / 15m 自动归位
- **改动文件**：`src/world/campusRenderer.js`、`src/world/campusAdditions.js`、`src/entities/vehicleManager.js`、`src/main.js`。
- **精确执行步骤**：
  1. **原生马路孤立散车跨 Spec 全局过滤（`campusRenderer.js`）**：
     - **【P0 防误删红线】** 实测 1,105 辆原生单车分散在 **24 个不同颜色/车型的独立 `spec`**（`[692..1063]`），若在 `_addSpec()` 内按单 spec 计算 6.5m 邻居数会误删 **82%（903/1105 辆）** 正常混停车棚！
     - 必须在 `CampusRenderer.init()` 解码几何 chunk **之前**，统一扫描 `this.meta.items` 中所有 `isRideableBikeSpec(it)` 的 `it.t` 构建全校静态单车统一坐标索引，预算全局过滤黑名单 `Set<"${specIdx}:${ti}">`：
       - **车行道入侵过滤**：距离 OSM 车行道中心线 `< 3.2m` 且不紧贴 `BIKE_STATIONS` 的实例（实测约 109 辆）；
     - **【修改 R05】** 实测上面第一条（车行道 `< 3.2m`）在当前数据上命中 **0** 辆，不是约 109 辆；孤立过滤单独排除了 174 辆。处理方式见 `T02c`。
       - **孤立单车过滤**：全校跨 spec 半径 `6.5m` 内静态单车邻居数 `< 2` 且距离全部 `BIKE_STATIONS` `> 12m` 的实例（实测约 174 辆，0 辆电动单车误删）。
     - 在 `_addSpec()` 的 `for (ti)` 循环开头命中黑名单**直接 `continue` 跳过**（参考 `[606] ti=794` 银杏树写法，绝不用 0 矩阵污染 `InstancedMesh` 实例槽位，同步不入 `vehicleRegistry.bikes`、不注 OBB、不建 `parkedCatalogProxies`）。
  2. **增补集群复核（`campusAdditions.js` `EXTRA_VEHICLE_CLUSTERS`）**：确认全部 10 处集群严格排列在硬化广场边沿、统一朝向、等距 `1.38m`，0 压占机动车道/草坪/门洞。
  3. **下车超时归位收紧与文案同步（`vehicleManager.js` & `main.js`）**：
     - 自行车/电动车（含 `F` 骑走静态车、`B` 键召唤 7MA、`isHijacked` 被弃车辆）滑行停稳（`< 0.15 m/s`）后，自动归位阈值统一调整为 **`maxAge = 15` 秒** 或 **`maxDist = 15` 米**（汽车保持 `30s / 22m`）；
     - 同步修改 `src/main.js:1367` 硬编码文案为 `'已落锁停放 · 远离或 15 秒后自动归位'`；
     - 在 `vehicleManager.js:932` `_returnRecord()` 中增加 `rec.isSummoned` 分支，输出 `'7MA 共享单车已自动回收'`；对抢来的被弃 NPC 单车/电驴（`rec.isHijacked`）触发 `onReturn` 归位时，确认若原 NPC 处于 `chase_hijacker` 态可干净恢复骑行、不与 `hijackSystem` 重入冲突。
- **验收**：巡检全校主干道 0 辆孤立单车横在马路上；静态车整齐集中停放于各广场停放区；下车停稳 15s 或走远 15m 必自动归位。

---

### T02b · 修复全校自行车/电动车首尾相接乱象，统一严格并排整齐摆放
- **改动文件**：`src/world/campusAdditions.js`、`src/world/campusRenderer.js`。
- **已查明根因（100% 定位）**：
  - 实测全校 1,105 辆原版资产静态单车/电动车本身全部并排（`sideBySide = 843, headToTail = 0`）；
  - **全部首尾相接乱象 100% 源自 `campusAdditions.js:1087-1122` 的 `EXTRA_VEHICLE_CLUSTERS`（10 处共 ~100 辆增补单车/电动车）！**
    - 队列沿数学角排布：`rx = cl.x + Math.cos(cl.dir) * offset, ry = cl.y + Math.sin(cl.dir) * offset`（如 `dir = 0` 沿 `+X` 东西向排布）；
    - 但第 `1104` 行却写了 `const heading = cl.dir + Math.PI * 0.5;` —— 按本项目 Z-up 指南针约定（`euler(0, 0, -heading)`，车头局部 `+Y` 映射为 `(sin(heading), cos(heading))`），`heading = +π/2` 指向 **`(+1, 0)` 即 `+X`，与队列方向完全平行！** 导致全部 10 处集群、近百辆单车/电动车每一辆都车头顶前车车尾首尾相接！
- **精确执行步骤**：
  1. **修正朝向公式（数学保证车头严格垂直于队列轴）**：
     - 队列轴单位向量 `rowDir = (cos(dir), sin(dir))`，车头单位向量 `bikeFwd = (sin(heading), cos(heading))`，二者严格垂直等价于 `rowDir · bikeFwd = sin(dir + heading) = 0`，即 **`heading = -cl.dir`**（或 `Math.PI - cl.dir`，可按各广场面向人行道方向选定朝外统一整齐方向）：
       - `dir = 0`（东西向排成一排）→ `heading = 0`（全部车头朝北）或 `Math.PI`（全部车头朝南），严格并排！
       - `dir = Math.PI / 2`（南北向排成一排）→ `heading = -Math.PI / 2`（全部车头朝西）或 `+Math.PI / 2`（全部车头朝东），严格并排！
  2. **优化并排车距、直线偏移守卫与 OBB 校验**：
     - 单车/电动车 OBB 宽 `0.72m`（`halfW = 0.36m`），将 `campusAdditions.js:1089` 同排相邻间距由 `1.38m` 微调为更真实紧凑美观的并排间距 **`1.15m`**（`isTooClose` 阈值同步调整为 `1.00m`，左右留足 `0.43m` 间隙、绝不穿模）；
     - **【P1 防推歪队列 & 清理空产集群】** 在 `addExtraParkedFleet` 中增加直线偏移上限校验：`if (Math.hypot(safe.x - rx, safe.y - ry) > 0.35) continue;`，防止 `findNearestSafeGround` 把单车螺旋推偏离队列轴破坏笔直并排；同时排查并微调或清理实测产出为 `0` 辆的两处僵尸集群（`cluster[7] (-78,-90)` 明远湖东路与 `cluster[9] (14,-192)` 南门内东），确保配置全部有效；
     - 确认原版烘焙单车、烘焙电动车与 `createMergedStaticEbikeMesh` 局部前向轴全为 `+Y` 且统一采用 `-heading` 约定（已二进制解码实测一致，无需二次偏转）。
  3. **全校防回归分层硬校验**：在 `T17` 专项单测中分层断言——**全部增补单车/电动车（`extra-*`）严格 `|dot(rowDir, bikeFwd)| < 0.20`**（绝对笔直并排）；全校原版保留车按「禁止首尾相接」断言 **`|dot| < 0.65`**（避免误杀原版 83 对合法微斜/双排停放车）。
- **验收**：巡检全校 10 处增补集群（图书馆门前、鸿远、修远、明远、树蕙园、采芹苑、乾健体育馆、南门等）及原版车棚，100% 自行车与电动车均并排整齐停放，0 首尾相接、0 穿模叠放。

---

### T03 · 全面审查并修复 NPC 身份、学院与对话精准匹配（电控更名）
- **改动文件**：`src/entities/npcDialogues.js`（及全仓检索 `电控|电子与控制` 同步清理）。
- **已查明根因**：
  1. `COLLEGES` 同时保留 `'机器人与具身智能学院'` 与旧名 `'电子与控制工程学院'`；
  2. `getNpcProfile()` 用 `GRADES[index % 4]` 分配年级，而 `createNpcPersistentProfile()` 用 `['freshman_stem', 'senior_grad', 'postgrad_lab'][index % 3]` 分配人设，导致大量 `大一` 拿到 `senior_grad`（大四毕业）或 `postgrad_lab`（研二开题）；
  3. `TOPIC_DIALOGUES.teaching` 硬编码 `'你在哪个学院？我公路的，经常在明远和修远之间折返跑。'`，致使信息工程学院等任意学院同学自称公路学院；`ROLE_DIALOGUES.international`、`TOPIC_DIALOGUES.dorm21` 等也存在未做身份约束的硬编码。
- **精确执行步骤**：
  1. **学院名单去重与更名**：从 `COLLEGES` 删除 `'电子与控制工程学院'`（注释同步改为 20 个学院），全仓统一为 `'机器人与具身智能学院'`（检查无任何旧名残留）。
  2. **单一身份档案源 + 强绑定映射（守护 `round8.test.js:304-322`）**：
     - 保持 `PERSONA_TYPES.length === 12`（守护 `tests/unit/round8.test.js:284`）；
     - 重构 `createNpcPersistentProfile(role, rng, index, homeAnchor)`：先确定唯一 `college = COLLEGES[index % COLLEGES.length]` 与 `personaType`，再由 `personaType` 严格决定 `grade`、`activity` 与 `roleBadge`：
       - `freshman_stem` → `grade` 必为 `'大一'` 或 `'大二'`（对话仅含高数/大物/四级/社团/适应校园）；
       - `senior_grad` → **严格绑定 `'大四'`**（杜绝混入 `'大三'` 再过滤导致 `round8.test.js:304` 缺失 `grade` 的 `fakeNpc` 测试桩链条清空、15 轮防重失败；且 `getNpcDialogue()` 在 `npc.profile?.grade` 缺失时按 `personaType` 提供安全默认 `grade`）；
       - `postgrad_lab` → `grade` 必为 `'研一'` 或 `'研二'`，`roleBadge` 显示 `${grade} · ${college}`（匹配课题组/实验室/开题/论文台词）；
       - 其余 9 类角色（`professor`、`intl_student`、`couple_student`、`foodie_squad`、`athlete_runner`、`commuter_cyclist`、`cafe_barista`、`dorm_warden`、`shuttle_driver`）全部保持自身身份、年级与 `college` 一致，不跨级串戏。
  3. **消除全部硬编码学院与 4 处已查明错配语料**：
     - 将 `'你在哪个学院？我公路的...'` 改为 `'你在哪个学院？我{college}的，经常在明远和修远之间折返跑。'`，并在 `getNpcDialogue()` 出口统一执行 `.replace(/\{college\}/g, npc.profile?.college || '信息工程学院')`；
     - 清理审查发现的 4 处具体错配：
       1. `npcDialogues.js:274`：`ROLE_DIALOGUES.lecture_prof` 中的 `'工程机械与智能装备学院'` 统一更正为 `COLLEGES[2]` 的 `'机械工程与智能装备学院'`；
       2. `npcDialogues.js:267`：`ROLE_DIALOGUES.warden[3]` 删除违背红线的 `'下到 B1 就是地下书廊和生活荟！'`，改为 1F/广场相关生活台词；
       3. `npcDialogues.js:70, 89`：`library[16]`（高数下册）与 `teaching[13]`（大物实验）加年级限制（仅 `大一/大二` 触发）或改为全年级通用教学楼/自习台词；
       4. `npcDialogues.js:224`：`ROLE_DIALOGUES.international[9]` 去除硬编码 `'Highway & Bridge Engineering'`，改为通用校园交流或动态匹配学院；
     - 审查净化其余 `TOPIC_DIALOGUES`、`ROLE_DIALOGUES`、`PERSONA_CHAINS` 台词，确保年级/人设/学院零串戏。
- **验收**：全仓搜 `电子与控制|电控学院` 为 0；自动化遍历 200+ 样本与 12 类 `personaType` 多轮对话 0 错配；`round8.test.js` 全绿。

---

### T03b · NPC 交通人车分流：绝大多数步行 NPC 走人行道，自行车/电动车/汽车 NPC 上马路
- **改动文件**：`src/entities/campusWalkGraph.js`、`src/entities/npcManager.js`。
- **已查明根因**：`campusWalkGraph.js:11` 将 `footway` / `pedestrian` / `path`（人行道/步道）与 `residential` / `service`（机动车道）混入同一 `WALK_HIGHWAYS` 等权采样且无侧边人行道偏移；`npcManager.js:634` 步行路由同样等权混用机动车道，导致大量普通步行 NPC 走在校内马路中央，频繁挡车与占用机动车道。
- **精确执行步骤**：
  1. **边级道路属性分级（`campusWalkGraph.js`）**：
     - 给 `CampusWalkGraph` 每条边增加 `roadKind: 'sidewalk' | 'road'` 字段：`footway`、`pedestrian`、`path`、`steps` 标记为 `'sidewalk'`；`residential`、`service`、`unclassified` 标记为 `'road'`。
     - 保留 `edges` 总表兼容既有单测，同时暴露 `sidewalkEdges` 列表；`nextEdgeFrom(nodeId, prevEdgeId, prevDirX, prevDirY, rng, { preferSidewalk = true })` 在 `preferSidewalk === true` 时给 `'sidewalk'` 出边 **`8×–10×` 权重加成**，使步行 NPC 在路口自然优先走人行道/步行道，仅在必要过街或局部无人行道路段短距离借道。
     - **马路边肩人行道偏移（双点安全校验）**：当步行 NPC 落于 `'road'` 边时，在 `samplePointOnEdge` 与 `npcManager.js:3064` `_advanceRoute` 推进目标上均施加合法垂直路肩偏移（`±2.6m–3.3m` 靠路沿侧），并严格经过 `pointSafeForWalkEdge`（含 `containsBuilding`、`containsWater`、`isInGrass`、`bvh.resolveCapsule`）校验，不安全则回退缩小偏移，严守 `round8.test.js:241` 的 `inWater === 0 && inBuilding === 0` 断言。
  2. **步行 vs 载具 NPC 分流 + Water-Filling 防单格爆满（`npcManager.js`）**：
     - **同步改造 `_extractWalkRoutes()`（`npcManager.js:620-640`）**：将供约 280 名情侣/小队/老师/留学生/学生使用的 `walkRoutes` 优先按 `footway/pedestrian/path/steps` 提取，保留独立 `bikeRoutes`（`residential/service/unclassified/tertiary/secondary`）专供 120 名骑行与 25 名汽车 NPC；
     - **防单格超限回退（守护 `round7_8_fix_b2.test.js:138`）**：实测纯 `sidewalkEdges` 仅覆盖 140 个 60m 网格，若硬塞 1,000 名室外 NPC 的 85% 易破 `max 60m cell <= 18`！因此在 `npcManager.js:1285` Water-Filling 补足时优先选 `sidewalkEdges`，一旦某 60m 格人数达到 `cellCap`（如 `<= 10`）即回退至带合法路肩侧偏的 `'road'` 边，同时确保 `occupied 60m cells >= 80` 且 `max 60m cell <= 18`；
     - **骑行 NPC（自行车/电动车 `_spawnCyclist`）与巡航汽车 NPC（`_spawnCarDriver`）**：继续专走机动车道/非机动车道，不受人行道过滤影响；
     - 同步核查 `tests/unit/round8.test.js`、`tests/unit/round7_8_fix_b2.test.js` 与 `tests/unit/npcSchedule.test.js`（空路网 `{ features: [] }` 兜底正常）。
- **验收**：全校主干机动车道（问远路、修远大道、南门中轴、1951 门前等）普通步行 NPC 占用显著减少，绝大部分行人在人行道/步道/广场行走，骑行与汽车 NPC 正常行驶在马路上，无穿墙/卡死。

---

### T03c · 修复公路学院门口（及朝晖园 12 号公寓）运动服 NPC 抱团聚堆
- **对应配图**：![图13-新增08-公路学院门口运动服NPC抱团聚堆](./微调修复与优化/图13-新增08-公路学院门口运动服NPC抱团聚堆.jpg)
- **改动文件**：`src/entities/npcManager.js`。
- **已查明双料真凶（实测坐实！）**：
  1. `npcManager.js:1117-1119` 中 `sportsCenters` 把「西区体育场」写成了 **`{ cx: -1028, cy: -38, rx: 32, ry: 52, count: 32 }`** —— 实测 **`公路学院` 大楼**位于 `x ∈ [-1075.6, -1018.6], y ∈ [-38.7, 25.2]`，`(-1028, -38)` 正好落进公路学院大楼内部！导致 32 名红黄蓝运动服 `athlete` NPC 出生时被 `findNearestSafeGround` 集体推到公路学院门口草坪同一处，且后续跑道航点全在楼内，全部挤成图13 的圆球死循环抱团！
  2. 连带查明同处「东区运动场」也被错写成 **`{ cx: 560, cy: 195, rx: 28, ry: 48, count: 24 }`** —— 正落进 **`朝晖园 12 号公寓`**（`x ∈ [468.7, 588.6], y ∈ [182.0, 212.5]`）内，造成另外 24 名跑步 NPC 异常聚堆！
- **精确执行步骤（经 `geo*.bin.gz` 红色塑胶跑道解码实测校准）**：
  1. **修正 `npcManager.js` 两大真实体育场标准跑道坐标、多道错峰与真实符号名**：
     - **西区 · 鸿翔体育场 `[555]`**：实测塑胶跑道 `x ∈ [-778.0, -666.1], y ∈ [-204.7, -18.0]`，改为 **`{ cx: -722.0, cy: -111.4, rx: 42, ry: 74, count: 32 }`**；
     - **东区 · 朝晖体育场 `[561]`**：实测塑胶跑道 `x ∈ [679.8, 779.2], y ∈ [168.0, 345.3]`，改为 **`{ cx: 729.5, cy: 256.7, rx: 38, ry: 72, count: 24 }`**（经实测两椭圆 0 撞 3D BVH，叠加非 athlete 后各 60m 格最多仅 8 人，远低于 `<= 18` 契约）；
     - **【P1 防 32 人双双叠生】** 原代码 `oval` 仅 16 点却放 32 名 athlete 导致每 2 人同坐标叠生互推！改为按 **`sp.count` 独立生成出生点并分 3 条同心跑道**（`lane ∈ {-1, 0, 1}`, 半径偏移 `lane * 2.2m`），均匀错峰慢跑；
     - **【P1 修正真实符号名与搜边半径】** 同步更新 **`npcManager.js:352` `zoneAnchors.sports`**（设在两大体育场外围真实道路入口旁，或将 `L376` `sports` 搜索半径由 `75m` 放宽至 **`130m`**，因实测 `findNearestEdge(-722,-111,75)` 返回 `null` 会导致作息派人失效！），以及 **`npcManager.js:126` `classifyDialogueTopic(x, y)`** 改为精确匹配鸿翔体育场 `Math.hypot(x + 722, y + 111.4) < 95`、朝晖体育场 `Math.hypot(x - 729.5, y - 256.7) < 95` 与乾健体育馆 `x < -960 && y < -90 && y > -210`（不再把公路学院南沿错划为 `sports`！）。
  2. **通用防抱团安全阀（根治全校任何潜在聚堆）**：
     - 为跑道 `oval` 航点在生成时增加安全校验：剔除任何撞入建筑/看台/水域的异常点；
     - 在 `NpcManager` 出生与 `stepOutdoorNpcMove` 中增加聚堆检测：若某步行/跑步 NPC 周围 `2.5m` 内同向聚集 `>= 5` 名 NPC 且自身连续停滞 `> 2.5s`，对其施加带随机切向角的速度扰动与安全分散步进，彻底杜绝任何地点出现图13 式“人形肉球”。
- **验收**：巡视公路学院门前草坪与朝晖园 12 号公寓周边，0 运动服 NPC 抱团聚堆；前往鸿翔体育场与朝晖体育场，56 名运动服同学沿真实红色塑胶跑道均匀分散慢跑热身。

---

### T04 · 修复 23 号宿舍楼缺失 `1F` 按钮 & 东侧玻璃大门误进 `2F` 宿舍
- **对应配图**：
  
  - ![图08-新增01-23号宿舍楼右下角缺失1F按钮](./微调修复与优化/图08-新增01-23号宿舍楼右下角缺失1F按钮.png)
  - ![图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙](./微调修复与优化/图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙.png)
- **改动文件**：`src/world/indoorManager.js`、`src/main.js`、`tests/unit/round9_fix_r2.test.js`。
- **已查明根因**：
  - `meta.data.info.D23A` / `D23B` 的 `rooms` 仅包含 `2F`–`13F`（1F 是双座共享门厅 `[209]`，无居住单元），而 `indoorManager.js:645` 仅对 `isDorm21` 手动补了 `byLevel.set(1, ...)`，漏掉了 `D23A` / `D23B`！
  - 结果 `getBuildingFloors('D23A'|'D23B')` 返回 `[2F..13F]`、`defaultIndex = 0`（`2F`, `z = 4.60`）；从东侧大门步入后 `checkAutoEnter` 调用 `enterBuilding(..., { transition: true, door: enterDoor })`（`seamlessInPlace: false`），直接把玩家传进 `2F` 宿舍且右下角按钮没有 `1F`。
- **精确执行步骤**：
  1. **【P0 防覆写】** 在 `src/world/indoorManager.js` `getBuildingFloors()` 的 `access.kind === 'rooms'` 分支中，将 `const isDorm23 = siteId === 'D23A' || siteId === 'D23B';` 注入逻辑**放在 `extraStops` 循环（`L658-674`）之后**（参考 `WX3` 在 `L677` 的写法！因 `meta.json.gz` 中 `D23B` 自带一条 `level: 1` 的楼内 stop `(565.81, 368.80, z=0.45)`，若写在 `extraStops` 之前会被当场覆写）：
     ```js
     if (isDorm23) {
       byLevel.set(1, {
         level: 1,
         label: '1F',
         name: siteId === 'D23A' ? '北门 23 号公寓 A 座 · 1F 共享门厅' : '北门 23 号公寓 B 座 · 1F 共享门厅',
         x: 588.5,
         y: siteId === 'D23A' ? 348.5 : 353.3,
         z: 0.31,
         yaw: -Math.PI / 2,
         walkPolygon: FLOOR_1F_POLYGONS[siteId] ?? site.polygon,
         walkInset: 0.35,
         isHall: true,
       });
     }
     ```
  2. `indoorManager.js:253-264` 东侧大门已含 `entryLevel: 1`；在 `src/main.js:2942` 命中 `checkAutoEnter` 时，对 `D23A`/`D23B` 共享门厅大门优先采用 `seamlessInPlace: true`（落于 `1F` 门厅 `z = 0.31` 紧贴门内），确保从图09 东侧玻璃门走入后原地无缝留在 **1F 共享大厅**，右下角楼层列表完整显示 **`1F`–`13F`** 且高亮 `1F`。
  3. **【P0 共享门厅跨座防闪退】** 因 `D23A`/`D23B` 共享东门（`(591.85, 350.9)` 总是先命中 `D23A`），当玩家在 `D23A` 1F 共享门厅内向北步入 B 座（越过 `y = 366.625`）或从 `D23B` 1F 向南步入 A 座（越过 `y = 335.365`）时，在 `main.js` 触发 `exitIndoor` 前检测是否进入相邻另一座 `D23B`/`D23A` 的 `FLOOR_1F_POLYGONS`，若命中则**原地无缝切换 `app.indoor` 归属楼座**而不闪退回室外第三人称。
- **验收**：从图09 东侧玻璃大门走进 23 号楼，保持在 1F 共享门厅 (`z ≈ 0.31`)，右下角清晰显示 `1F` 至 `13F` 按钮且 `1F` 为当前激活态，可自由切换各层及走楼梯上楼。

---

### T05 · 根治 23 号楼矮层门厅 `[209]` 屋顶空气墙 & 23 号楼附近飞行落地跨端瞬移
- **对应配图**：![图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙](./微调修复与优化/图09-新增02-23号楼东侧共享门厅入口误进2F与屋顶空气墙.png)
- **改动文件**：`src/physics/collision.js`、`src/physics/movement.js`、`src/physics/bvhCollider.js`、`src/world/indoorManager.js`、`src/main.js`。
- **已查明五重根因（双 Agent 补全 2 条 P0 隐藏主干根因！）**：
  1. **巨型 71m×71m 粗糙 2D 建筑多边形作祟**：GeoJSON 中存在未拆分多边形 `23号宿舍楼`（OSM `id = 255697337`，`x ∈ [532.66, 604.03], y ∈ [314.78, 385.90]`），把 23A、23B、中庭和 `[209]` 全包死。
  2. **【P0 飞行落地跨端瞬移真正头号元凶】`movement.js:308-320` ID 类型失配**：室外飞行落地且 `state.z < 2.0` 时执行 `const hitBld = collision.containsBuilding(state.x, state.y); const isOpen = hitBld && options.enterableIds?.has?.(hitBld.id);`——但 `collision.js:1098` 存的是**数字 OSM ID**（如 `255697337`），而 `ENTERABLE_ID_SET` 存的是**字符串站点 ID**（`'D23A'`/`'LIB'` 等），导致 **`isOpen` 在全校 60+ 栋开放建筑上恒为 `false`**！落地瞬间直接调用 `findNearestSafeGround` 把玩家跨端甩飞出楼外！
  3. **【P0 屋顶空气墙真正头号元凶】`movement.js:409-415` 室外高处防掉回拉**：室外贴地步行存在 `if (state.onGround && !input.jumpPressed && state.z > 1.25 && groundZ < state.z - 0.95)` 直接把玩家回拉至 `(prevX, prevY)` 并清零速度——即使删光 `[209]` 女儿墙，在屋顶走近边缘照样撞空气墙！
  4. **`[209]` 屋面未全量进 `floorBvh` + 屋顶女儿墙入 `wallBvh`**：`[209]`（`g: 'wall'`）不匹配 `/屋面|屋顶|屋冠/` 正则，导致 `useFullLodForRoof`（`L194`）和 `isRoofSurface`（`L370`）双漏，且 `z ∈ [4.95, 5.86]` 女儿墙进入 `wallBvh`。
  5. **飞行落地同帧无门洞防抖 + 门厅屋顶误吸进楼**：`flightExited` 同帧 `doorCooldown === 0` 触发 `checkAutoEnter`，且落在 `[209]` 屋顶（`z ≈ 5.0m`）容易被误吸进楼。
- **精确执行步骤**：
  1. **`collision.js:1098` 移除粗糙 `23号宿舍楼` + 映射 `siteId`（守住 `>= 115` 建筑单测红线）**：
     - 在 `createCollisionWorldFromMeta()` 遍历 `features` 时，显式跳过 `feature.id === 255697337`（`23号宿舍楼` 71m×71m 粗糙轮廓；实测跳过后 `buildings.length` 从 `116` 变为 `115`，正好守住 `tests/unit/collision.test.js:102` 的 `>= 115` 断言，**严禁再多删其他建筑**）；
     - 同时根据 `meta.data.info` 中各站点的 `osmid` 将对应开放站点 ID 挂到 `collider.siteId`（例如 `siteId: 'LIB'`），或在 `movement.js:310` 中同时比对 `options.enterableIds?.has?.(hitBld.id) || options.enterableIds?.has?.(hitBld.siteId)`（保留 `tests/unit/round2_physics.test.js:222` `P2-15` 封闭非开放建筑推出单测全绿），彻底根治全校开放建筑低空落地误瞬移！（注：`collision.js:559` 原本已有 `footZ >= 3.0` 的 `skip2dBuildings`，无需重复追加。）
  2. **`movement.js:409-415` 解除屋顶边缘回拉空气墙**：
     - 放开室外屋顶走落：当玩家站在高处屋顶/平台边缘（如 `state.z >= 3.8` 或处于 `[209]` 屋顶区域）走向边界导致 `groundZ < state.z - 0.95` 时，**不再回拉至 `(prevX, prevY)` 形成空气墙**，而是允许自然走出边界转入重力下落（滞空满 `AUTO_FLIGHT_AIR_TIME` 自动起飞），仅对低矮台阶/护栏（`1.25 < state.z < 3.8`）保留防误坠保护。
  3. **`bvhCollider.js:194, 370, 383` 两处联动放通 `[209]` 矮层门厅屋顶**：
     - 将 `isDorm23Lobby = spec.name === '23号公寓 · 双座共享门厅与入口'` 同时纳入 `useFullLodForRoof`（`L194`）和 `isRoofSurface`（`L370`，用 `Math.abs(nzn)` 收录可能法线反转的屋面），确保屋顶全量 LOD 进 `floorBvh` 零漏洞；
     - 在 `wallOut.push`（`L383`）前过滤 `isDorm23Lobby && mz >= 4.65` 的屋顶女儿墙/檐口不进入 `wallBvh`（`1F` 高度 `z < 4.5` 的正常玻璃幕墙与实墙完整保留碰撞）。
  4. **`indoorManager.js` & `main.js` 封死落地瞬移链路（保护高挑空中庭不误伤！）**：
     - 在 `indoorManager.js:500-523` `findEnterableSiteContaining(x, y, z)` 中：
       - 精准豁免 `D23A`/`D23B` 共享门厅屋顶：若 `x ∈ [579.4, 597.6], y ∈ [334.8, 367.0]` 且 `pz >= 3.5`，直接返回 `null`；
       - 通用露天屋顶判定**严禁用短距检测**（避免把 `LIB` 2F、`WX2` 天光中庭、`GYM` 挑空区误判为露天屋顶！）：必须仅当 `pz >= maxFloorZ + 1.5` 或向上长距 `25m` 射线 `bvh` + `floorBvh` 均无命中时才判定为露天屋顶并返回 `null`；
     - 在 `src/main.js` 检测到 `app.player.flightExited` 时，设置 **`doorCooldown = Math.max(doorCooldown, 0.9)`**，并严查全部 `exitFlightState` 调用点绝不改写 `(app.player.x, app.player.y)`。
- **验收**：
  - [ ] 登上图09 所示 23 号楼矮层共享门厅屋顶，向东/南/北/西自由走到边缘并越过边界，0 空气墙、0 漏洞。
  - [ ] 在 23A、23B 及门厅之间多次跨端飞行并落地（庭院、屋顶、南北两侧、门前广场），100% 原地平稳落地，**0 瞬移**。

---

### T05b · 修复修远湖景观桥 `[586]` 两侧空气墙 & 全校 5 大系统性空气墙彻底根治
- **对应配图**：![图15-新增10-修远湖景观桥两侧2D水域空气墙](./微调修复与优化/图15-新增10-修远湖景观桥两侧2D水域空气墙.png)
- **改动文件**：`src/physics/bvhCollider.js`、`src/physics/collision.js`、`src/entities/campusLifeManager.js`。
- **全校空气墙普查实测结论（已用真实 `CampusBvhCollider + CollisionWorld` 跑完全校 3 大湖泊、116 栋建筑与全部步道！）**：
  1. **系统性根因 1（本次主凶 · 2D 水域硬门槛 `footZ < 0.55` 盲杀全校亲水桥与亲水台阶）**：
     - 实测 `[586] 修远湖 · 景观桥 1208298164` 3D `bvhPush` 全程为 **`0.00`**，但南北两端桥头坡面高度为 `z = 0.24 → 0.35 → 0.47m`，正好压在修远湖 2D 水域多边形上且 `< 0.55m`，被 `collision.js:509` 推出的 2D 水域空气墙死死拦住（南端 `colPush = 1.30m`、北端 `colPush = 0.75m`）！
     - 全校 2m 网格普查顺藤摸瓜揪出**另外 15 处同源空气墙**，包括整片 **`[595] 修远湖 · 亲水台阶与观景廊`（14 格，`z = 0.50m`）** 及 **明远湖多处亲水石阶（`z = 0.22–0.52m`）**！
  2. **系统性根因 2（2D 粗糙包围框覆盖开放建筑）**：全校 116 栋建筑普查证实，唯独 `23号宿舍楼` (`255697337`) 包死开放双塔与门厅（已由 `T05` 清除），其余 115 栋无同类开放建筑包死问题。
  3. **系统性根因 3（无限高 2D 障碍物 OBB）**：33 款品牌车无限高空气柱（已由 `T12d` 升级为高度感知 3D 阶梯 OBB）。
  4. **系统性根因 4（室外硬编码防掉回拉）**：`movement.js:409` `state.z > 1.25 && groundZ < z - 0.95` 锁死屋顶与 SUV/MPV 车顶边缘（已由 `T05` & `T12d` 统一放通）。
  5. **系统性根因 5（静态装饰/草坡竖坎误入 `wallBvh`）**：全校所有 OSM 步道经真实 `wallBvh` 普查，**阻挡 `> 0.45m` 的步道数为 `0`**；`[579]` 试验场 934 个草坡竖坎与 `[209]` 屋顶女儿墙已分别由 `T11` 与 `T05` 精确清除。
- **精确执行方案（治本零硬编码，全校永久免疫水域桥头空气墙且绝不“水上漂”！）**：
  1. **`bvhCollider.js` 净化湖泊水面/莲叶不混入 `floorBvh`（【P0 防“水上漂”关键前置】）**：
     - 实测 `[592] 明远湖 · 绿岸、水面与莲叶`、`[593] 修远湖 · 绿岸、水面与莲叶`、`[594] 东侧园林水面 · 绿岸、水面与莲叶` 因属 `g = 'park'` 把湖面与莲叶（`z <= 0.19m`）也写进了 `floorBvh`；
     - 在 `bvhCollider.js` 收录 `floorOut` 时，对名含 `绿岸、水面与莲叶` 的 3 个湖泊 spec **跳过 `mz <= 0.20` 的水面、浅水莲叶与泥岸三角面**（保留真石阶与亲水平台），确保开阔湖面在 `floorBvh` 中严格返回 `null`，而所有真实硬质桥梁/亲水台阶/折廊（`[586]`、`[595]`、`[585]`、`[587]`、`[542]`）完整保留精确 `floorZ`！
  2. **`collision.js:509` 用真实 3D 硬质桥面动态取代死阈值 `footZ >= 0.55`**：
     - 在 `resolvePoint()` 处理 `collider.type === 'water'` 时，除原有 `footZ >= 0.55` 外，当 `this.bvh?.floorReady` 时动态检测目标点 `(x, y)` 是否存在高于水面的真实 3D 硬质行走面：
       ```js
       const dryDeckZ = this.bvh.sampleWalkableFloor(x, y, Math.max(footZ, 0.05), { maxStepUp: 0.75, maxStepDown: 0.45 });
       if (Number.isFinite(dryDeckZ) && dryDeckZ >= 0.18) continue;
       ```
     - 效果：全校任何跨水桥梁引桥（修远湖景观桥 `0.24–1.09m`）、亲水台阶（`0.50m`）、明远湖折廊与临水栈道 **100% 丝滑上下通行、0 空气墙**；同时开阔湖面 `dryDeckZ === null`，步行严密拦截、起跳落水正常触发游泳！
  3. **`campusLifeManager.js` `findPoolContaining()` 防桥头/亲水台误触发游泳**：
     - 当玩家位于室外且 `this.elevation?.floorBvh?.floorReady` 时，若当前 `(x, y)` 上存在 `dryDeckZ >= 0.18` 且 `pz >= dryDeckZ - 0.12`（即脚踩在真实桥面或亲水台阶上），`findPoolContaining` 直接返回 `null`，杜绝在修远湖桥两端或亲水台阶上走着走着突然切换成游泳动画！
- **验收**：
  - [ ] 从南北两端自由步行/跑步/骑车往返穿越图15「修远湖 · 景观桥 `[586]`」，全程 `z = 0.24 ↔ 1.09m` 丝滑无阻、0 空气墙、0 误触发游泳；
  - [ ] 步入修远湖亲水台阶 `[595]` 与明远湖折廊/亲水岸沿，全部顺畅可达；
  - [ ] 走到三座湖泊的真水面岸边仍正常受水域阻挡（起跳落入湖中正常开始自由泳），绝不出现“水上行走”。
- **Stage 1 门禁**：完成第 0.1 节的构建、单测及三个本地入口验收后，**【修改 R06】** 先做下面的 Stage 1 收尾，再进入 Stage 2。


## Stage 1 收尾（【新增 R06】整节为新增内容）

> Stage 1 主体已实现。以下 4 项是审查实测发现的缺口和性能热点（其中 `T00b` 已取消，见 R24）。修复代码已在仓库的临时副本上验证：全量单测 261/261 通过。仓库本身未改。浏览器画面与 GPU 帧率未实测。

### T00b · 【删除 R24】老玩家与切窗返回时补「单击锁定」提示
- **取消原因**：本轮需求要求隐藏指针后左侧不显示任何内容，也不提示「单击画面环视」。这项与新需求正好相反，不再执行。看过引导页的老玩家启动时补提示这一半已在 `main` 实现（`main.js` 启动末尾的 `showLockHint()`），由 `T20` 一并去掉。

### T02c · 让单车车行道过滤真正生效
- **改动文件**：`src/world/campusRenderer.js`、`tests/unit/stage1_vehicles.test.js`。
- **做法**：`CAR_ROAD_HIGHWAYS`（`campusRenderer.js:226`）加入 `'pedestrian'`。排除数 174 → 180，保留单车 931 → 925，同步改测试中的这两个数。
- **效果有限**：步行街与自行车道 3.2 m 内的保留单车从 48 辆降到 42 辆。再加 `'cycleway'` 可降到 0（总排除 222），但会多删成组停放的车。加之前先在浏览器里看这些车是否真的挡路。
- **验收**：单测通过；主干道目视无横在路上的单车。

### P01 · 隐藏的 NPC/猫不再每帧算矩阵
- **改动文件**：`src/entities/stylizedCharacter.js`、`src/entities/campusCatManager.js`。
- **问题**：约 13.9 万个场景节点里约 13.6 万个是隐藏的，`scene.updateMatrixWorld` 仍逐个计算。
- **做法**：在 `createStylizedCharacter()` 的 `root`（`root.name = 'CHU-World 像素学生'` 处）和 `makeCatMesh()` 的 `root` 上覆盖方法。只设 `matrixWorldAutoUpdate = false` 无效。

```js
root.updateMatrixWorld = function (force) {
  if (this.visible) THREE.Group.prototype.updateMatrixWorld.call(this, force);
};
```

### P02 · 远处跟随队员移动超过 0.5 m 才重新采样地面高度
- **改动文件**：`src/entities/npcManager.js`（`_syncFollowOffscreen`）。
- **做法**：位置仍每帧同步，只节流地面采样。**不要**改成隔帧同步位置，实测会让 `round8.test.js` P2-30 失败（队员落后 8.57 m，上限 3 m）。

```js
if (!this._indoorMode && !(Math.hypot(npc.x - npc._followZX, npc.y - npc._followZY) < 0.5)) {
  npc.z = this.elevation?.sample?.(npc.x, npc.y, npc.z) ?? 0;
  npc._followZX = npc.x;
  npc._followZY = npc.y;
}
```

- **P01 + P02 实测（Node，无 GPU）**：`npcManager.update` 4.34 → 1.83 ms；`scene.updateMatrixWorld` 29.05 → 0.72 ms。
- **验收**：全量单测通过；浏览器里远处 NPC/猫走近后位置、动作正常，帧率对比改前记录。

### T19 · 【新增 R25】附近没有可交互目标时，提示只说一句
- **改动文件**：`src/main.js`。
- **现状**：`handleInteractAction()` 的空目标分支（约 `main.js:2030-2038`）按室内、室外各弹一句长提示；触屏交互键走同一函数。
- **做法**：删掉室内/室外判断，统一为：
  ```js
  hud.toast('附近没有可交互目标', { tone: 'warn', duration: 2000 });
  ```
  文案逐字一致，不加句号和任何补充说明。
- **验收**：室外空地、室内走廊按 `F` 和触屏交互键，左侧都只出现这一句。新增单测读取 `src/main.js` 源码，断言包含该字符串，且不含 `门、座位、电梯` 和 `按 B 召唤 7MA`。现有单测没有断言旧文案。

---

### T20 · 【新增 R26】指针提示精简：召唤时只说一句，隐藏后不显示任何内容
- **改动文件**：`src/main.js`、`src/camera/pointerLook.js`、`index.html`、`src/ui/hud.js`、`src/styles/main.css`、`tests/unit/pointerLook.test.js`。
- **浏览器横幅（已由用户决定：保留默认指针锁定）**：「你的鼠标指针已经隐藏。请按一次 ESC（Escape）键来关闭此横幅…」是浏览器对 Pointer Lock 的强制安全提示，网页代码无法关闭或改写。要彻底去掉只能默认不锁定指针，会失去无限环视。**本任务不实现"取消横幅"**，这一条按上述决定放弃。
- **现状**：左侧提示栏（`.toast-stack`）里的指针文案有三个来源：
  1. `setCursorVisible(..., { announce: true })` 的召唤、隐藏两条（约 `main.js:412-417`）。
  2. `showLockHint()`（约 `main.js:374-379`）：关闭引导页、窗口重新聚焦（`window.addEventListener('focus', showLockHint)`）、老玩家启动完成时弹出；Safari 上按 Option 隐藏指针时也走它。
  3. `pointerLook.js` 的三处提示：锁定请求失败、`pointerlockerror`、浏览器自行退锁（按 Esc）之后，经 `main.js` 的 `hint` 回调拼成「X 显隐指针 · …」。
- **做法**：
  1. 召唤指针：toast 改为逐字 `已召唤鼠标指针，可点击界面或按左键拖移视角`（去掉括号内容）。
  2. 隐藏指针：不弹任何 toast（`announce` 分支在 `!cursorVisible` 时直接返回）。
  3. 删除 `showLockHint()` 和它的三处调用；`enterFreeLook()` 在 `clickToLock`（Safari）下什么都不做，其他浏览器照旧请求锁定。单击画布锁定指针的现有逻辑不动。
  4. 删除 `pointerLook.js` 的三处非空 `hint(...)`。`hint` 回调、`hud.setPointerLockHint()` 和 `.toast-pointer` 样式没有其他使用者后一起删掉。
  5. `index.html` 指针徽章 `#cursor-visible-badge` 的 `title` 改为「当前已显示鼠标指针（可点击界面或按左键拖移视角），点击或按快捷键重新隐藏」。
- **保留**：欢迎页「显隐指针 · 单击画面开启无限环视」是进入游戏前的静态说明，不是隐藏指针后的提示，不改。
- **已知后果**：Safari 用户按 Option 隐藏指针后没有任何提示，需要单击画面才能环视。这是本项要求的直接结果。
- **单测**：`pointerLook.test.js` 中「浏览器拒绝锁定时只提示，等待下次手势」断言 `hint` 收到含「单击画面」的文字，改为断言不重试且不提示。`round3_controls.test.js` 禁止出现「左键拖拽环视」，新文案「按左键拖移视角」不冲突。`tests/e2e/smoke.mjs` 只断言锁定状态，不受影响。
- **验收**：按 `Alt/Option` 召唤指针，左侧只出现指定那一句；再按一次隐藏，左侧无任何内容。启动、关闭引导页、切窗返回、按 `Esc` 退锁后，左侧都没有指针提示；单击画布仍能锁定。

---

### T21 · 【新增 R29】修远三区西南角的步行 NPC 卡在单车前
- **依赖**：`T02c` 之后做（它改了单车过滤集合）。`T12d` 改车辆碰撞盒后要重跑本任务的验收。
- **改动文件**：新增 `src/world/bikeClearance.js`、`src/world/campusRenderer.js`、`src/world/campusAdditions.js`、`src/main.js`、`src/entities/campusWalkGraph.js`、`src/entities/npcManager.js`、`src/entities/npcNavigation.js`、新增单测。
- **根因（脚本已证实）**：
  1. 7 辆原生单车在 `y≈20` 横成一排（`x ∈ [-297.9, -293.2]`），压住步行路网的边 `(-296.48, 33.90) → (-296.46, 10.29)`。全校共有 17 条步行边与车辆冲突，其中 7 条整条路宽被挡；92 条步行路线有 16 条受影响。
  2. `stepOutdoorNpcMove`（`npcNavigation.js`）让 NPC 贴着车左右滑动。每帧都有位移，受阻计时只累加 `dt*0.25`，一直触发不了重新选路。
- **是否旧资产问题**：一部分是。资产里的车位和步行道数据本身就重叠；NPC 卡住后不换路是代码问题。
- **做法 1：把挡路的单车挪开**。`bikeClearance.js` 导出 `planBikeClearance(meta, collision, excluded)`，返回 `Map("specIdx:ti" → {x, y})`：
  - 对象：`g === 'bike'` 且名称匹配 `/^(共享单车|助力单车|电动单车)/`，跳过 `buildBikeExclusions` 已排除的实例。车身按半宽 0.36、半长 0.92 的矩形算，中心取实例的 `t[0], t[1]`（不叠加 `spec.c`），朝向 `-t[3]`。
  - 步行线：`walkRoadKind === 'sidewalk'` 的道路线段，加锚点步行路线：把 `npcManager.js:670` 方法内的局部数组 `anchorRoutes` 提取到 `campusWalkGraph.js`，以 `WALK_ANCHOR_ROUTES` 导出，两处共用。
  - 挡路：车身到步行线的距离小于 0.98 m（步行者最大靠边偏移 0.61 + 身体半径 0.36 = 0.97，取 0.98）。
  - 先整排挪：把间距 ≤1.5 m 的车连成一排，沿所挡线段的法线两个方向，以 0.25 m 递增、最多 8 m，取第一个全部合法的位置（同一距离先左法线后右法线）。
  - 合法：不挡任何步行线；不进建筑和水域；不从铺装挪进草地（`isInGrass` 余量 0.6）；`collision.isSafe(x, y, 0.95, { ignoreObstacles: true })`；与本排以外的单车中心距 ≥0.75 m（已挪的按新位置，汽车不参与）。
  - 整排挪不开时只挪挡路的几辆，方向依次为法线、车身左右、车身前后。挪不开的记入 `moves.unresolved`。
  - 完整实现（原型代码，下面的数字都由它得出；与上面文字有出入时以代码为准）：

```js
import { walkRoadKind, WALK_ANCHOR_ROUTES } from '../entities/campusWalkGraph.js';

const HALF_W = 0.36;
const HALF_L = 0.92;
// 步行者最大靠边偏移 0.61 m 加身体半径 0.36 m
export const WALK_BIKE_CLEARANCE = 0.98;
const CLUSTER_GAP = 1.5;
const RIDEABLE = /^(共享单车|助力单车|电动单车)/;

function walkSegments(data) {
  const segs = [];
  for (const f of data?.features ?? []) {
    if (f?.geometry?.type !== 'LineString' || walkRoadKind(f.properties?.highway) !== 'sidewalk') continue;
    const p = f.geometry.coordinates;
    for (let i = 1; i < p.length; i++) segs.push([p[i - 1][0], p[i - 1][1], p[i][0], p[i][1]]);
  }
  return segs;
}

function pointObb(x, y, b) {
  const c = Math.cos(b.heading), s = Math.sin(b.heading), dx = x - b.x, dy = y - b.y;
  return Math.hypot(Math.max(0, Math.abs(dx * c - dy * s) - HALF_W), Math.max(0, Math.abs(dx * s + dy * c) - HALF_L));
}

function segObbDist(seg, b) {
  const [ax, ay, bx, by] = seg;
  const dx = bx - ax, dy = by - ay, l2 = dx * dx + dy * dy || 1;
  const t = Math.max(0, Math.min(1, ((b.x - ax) * dx + (b.y - ay) * dy) / l2));
  const len = Math.sqrt(l2);
  let best = Infinity;
  for (let d = -1.6; d <= 1.6001; d += 0.1) {
    const u = Math.max(0, Math.min(1, t + d / len));
    best = Math.min(best, pointObb(ax + dx * u, ay + dy * u, b));
  }
  return best;
}

export function planBikeClearance(meta, collision, excluded = new Set()) {
  const segs = walkSegments(meta.data);
  for (const r of WALK_ANCHOR_ROUTES) for (let i = 1; i < r.length; i++) segs.push([r[i - 1][0], r[i - 1][1], r[i][0], r[i][1]]);
  const bikes = [];
  for (const [j, spec] of (meta.items ?? []).entries()) {
    if (spec.g !== 'bike' || !RIDEABLE.test(spec.name || '')) continue;
    for (const [ti, t] of (spec.t ?? []).entries()) {
      const id = `${j}:${ti}`;
      if (excluded.has(id)) continue;
      bikes.push({ id, x: t[0], y: t[1], heading: -(Number(t[3]) || 0) });
    }
  }
  const nearSegs = (b, r) => segs.filter(([ax, ay, bx, by]) => b.x > Math.min(ax, bx) - r && b.x < Math.max(ax, bx) + r
    && b.y > Math.min(ay, by) - r && b.y < Math.max(ay, by) + r);
  const blocks = (b, list) => list.find(s => segObbDist(s, b) < WALK_BIKE_CLEARANCE);

  const moves = new Map();
  const unresolved = [];
  const seen = new Set();
  for (const seed of bikes) {
    if (seen.has(seed) || !blocks(seed, nearSegs(seed, 3))) continue;
    const group = [seed];
    seen.add(seed);
    for (let k = 0; k < group.length; k++) {
      for (const o of bikes) {
        if (!seen.has(o) && Math.hypot(o.x - group[k].x, o.y - group[k].y) <= CLUSTER_GAP) { seen.add(o); group.push(o); }
      }
    }
    const members = new Set(group);
    const others = bikes.filter(o => !members.has(o));
    const axes = [];
    for (const b of group) {
      const s = blocks(b, nearSegs(b, 3));
      if (!s) continue;
      const L = Math.hypot(s[2] - s[0], s[3] - s[1]) || 1;
      const nx = -(s[3] - s[1]) / L, ny = (s[2] - s[0]) / L;
      if (!axes.some(a => Math.abs(a[0] * nx + a[1] * ny) > 0.98)) axes.push([nx, ny]);
    }
    const spotOk = (b, from, keepOut) => {
      if (blocks(b, nearSegs(b, 3))) return false;
      if (collision.containsBuilding?.(b.x, b.y) || collision.containsWater?.(b.x, b.y)) return false;
      // 多个原生车棚本身就落在 OSM 草地面内，只禁止从铺装挪进草地
      if (collision.isInGrass?.(b.x, b.y, 0.6) && !collision.isInGrass?.(from.x, from.y, 0.6)) return false;
      if (collision.isSafe && !collision.isSafe(b.x, b.y, 0.95, { ignoreObstacles: true })) return false;
      return !keepOut.some(o => {
        const cur = moves.get(o.id) ?? o;
        return Math.hypot(cur.x - b.x, cur.y - b.y) < 0.75;
      });
    };
    const search = (members2, dirs, keepOut) => {
      for (let d = 0.25; d <= 8; d += 0.25) {
        for (const [ax, ay] of dirs) {
          for (const sign of [1, -1]) {
            const next = members2.map(b => ({ ...b, x: b.x + ax * sign * d, y: b.y + ay * sign * d }));
            if (next.every((b, k) => spotOk(b, members2[k], keepOut))) return next;
          }
        }
      }
      return null;
    };
    const done = search(group, axes, others);
    if (done) {
      for (const b of done) moves.set(b.id, { x: b.x, y: b.y });
      continue;
    }
    // 整排挪不开时只挪挡路的那几辆
    for (const b of group.filter(o => blocks(o, nearSegs(o, 3)))) {
      const h = b.heading;
      const one = search([b], [...axes, [Math.cos(h), -Math.sin(h)], [Math.sin(h), Math.cos(h)]], bikes.filter(o => o !== b));
      if (one) moves.set(b.id, { x: one[0].x, y: one[0].y });
      else unresolved.push(b.id);
    }
  }
  moves.unresolved = unresolved;
  return moves;
}
```

- **做法 2：接线**。
  - `campusRenderer.init(onProgress, options)` 读 `options.collision`，在解码前算好 `this._bikeMoves`；没传时为空，行为不变：`this._bikeMoves = options.collision ? planBikeClearance(this.meta, options.collision, this._excludedBikes) : null;`
  - `_addSpec` 里单车实例用挪后的 `px/py`（按 `this._bikeMoves?.get(`${bikeSpecIdx}:${ti}`)` 取，没有则用原值）。画面矩阵、车辆登记和碰撞都从这两个值取，不会错位。
  - `main.js` 调 `renderer.init` 时多传一个 `collision`。
- **做法 3：增补车队改三个中心**（`EXTRA_VEHICLE_CLUSTERS`）：`(-186, 59) → (-186, 65)`、`(-184, 106) → (-182, 106)`、`(16.5, 34) → (11, 34)`。车辆总数仍为 102。
- **做法 4：卡住看门狗**。`stepOutdoorNpcMove` 里算出 `dist` 之后加：
  ```js
  // 沿停放车左右滑动时每帧都有位移，_blockedTime 到不了阈值，须按离目标的进展另行判定
  if (!fastOffscreen) {
    if (npc._goalX == null || Math.hypot(targetX - npc._goalX, targetY - npc._goalY) > 1 || dist < npc._goalBest - 0.5) {
      npc._goalX = targetX; npc._goalY = targetY; npc._goalBest = dist; npc._noProgress = 0;
    } else if (dist > 1.35 && (npc._noProgress += dt) > 6) {
      npc._goalX = null; npc._blockedTime = 0;
      return { moved: false, speed: 0, blocked: true, reroute: true, arrived: false };
    }
  }
  ```
- **脚本结果**（Node 仿真 420 秒，数结束时仍卡住的 NPC）：

| 方案 | 仍卡住 | 其中因车辆 | 修远三西南角 |
|---|---|---|---|
| 现在 | 140 | 46 | 9 |
| 只挪车 | 99 | 0 | 0 |
| 只加看门狗 | 82 | 6 | 0 |
| 两者都做 | 78 | 1 | 0 |

  挪车共 155 辆（中位 2.0 m，最大 6.0 m），无未解决项；西南角那排整排东移 3.00 m。原型上 242 个单测全过。
- **仿真条件**：默认人数和完整 BVH，30 fps 跑 420 s，玩家放在远处，并把 `_lodDistances` 的 `t1`、`t2` 调到极大，让远处 NPC 不降为远景代理。“卡住”指步行或骑行 NPC 在 30 s 内没离开 2.5 m 半径，只数最后 60 s 内仍卡住的；“因车辆”指最后位置 0.5 m 内最近的障碍是车；“西南角”指 `(-296, 20)` 周围 8 m。
- **验收**：
  - [ ] 新单测：用真实资产调 `planBikeClearance`，`unresolved` 为空；挪后没有车挡步行线。
  - [ ] 浏览器：修远三区西南角观察几分钟，路人能通过；抽查挪过的车排没有浮空、压花坛或堵门（未实测）。
- **不在本项**：仍卡住的约 70 个是固定路线 NPC 撞草地、树等，与车辆无关。

---

### T22 · 【新增 R28】进修远三区走廊自动切第一人称后，身边 NPC 突然消失
- **改动文件**：`src/entities/npcManager.js`、`src/main.js`、新增单测。
- **根因（已用代码和脚本证实）**：
  1. 步行进入任一可进入建筑的轮廓（含走廊、连廊），`main.js:2970-2972` 就调用 `enterBuilding(..., { seamlessInPlace: true })`：原地切室内模式和第一人称。
  2. `enterBuilding` → `npcManager.setIndoorScene()` → `setOutdoorVisible(false)` 一次性隐藏全部室外 NPC（步行、骑车、开车）和远景代理，再生成一套新的室内人群。身边那几个人就在这一帧消失。
  3. 从门口进入时还叠加一次传送：`main.js:1566` 的 `(!isTeaching || siteId === 'WH1')` 让教学楼不用门内落点，而是落到楼层默认点。WX3 三个门分别跳 11.1 m（东正门）、16.9 m（东门）、76.7 m（北门）；WX2 为 19.7–47.3 m，WMB 为 18.1–53.2 m。
- **做法**：
  1. **保留身边的行人**：`setIndoorScene(siteId, floor, site, rooms, { entry } = {})` 增加可选参数 `entry = { x, y }`（`main.js` 进楼时传玩家当时位置；换层不传）。隐藏室外人群时，距 `entry` 18 m 以内、`behavior` 为 `walk` / `itinerary` / `follow`、且没有显示自行车或汽车外壳的 NPC 记入 `this._keptOutdoor`，保持 `root.visible = true`。
  2. **让他们继续走**：室内模式下 `update()` 只遍历 `indoorNpcs`（约 `npcManager.js:2666`），保留者不单独推进会定在原地。把室外近景分支的步进和姿态更新抽成函数，对 `_keptOutdoor` 同样调用。保留者**不加入** `indoorNpcs` 和空间哈希，避免室内多出碰撞体、干扰室内人数比例。
  3. **按距离淡出**：保留者与玩家相距超过 25 m、换层、或进楼超过 12 s 且不在镜头视锥内时再隐藏。`exitIndoor()` 调 `setOutdoorVisible(true)` 时清空列表。
  4. **教学楼用门内落点**：`main.js:1566` 去掉对 `WX1–WX4` 的排除，使用 `door.spawnX / spawnY / inYaw`。落点需要过一次 `indoorWallBvh` 胶囊检查，撞墙或落在教室隔断内则沿用原落点。其他教学楼（WM*、WT*）是否一起放开，逐门检查后决定。
  5. **不改**：`_shouldShowNpcBike` / `_shouldShowNpcCar` 判定不动，车辆外壳照旧隐藏。
  6. **自动切第一人称保留**（待用户确认）：本项只解决 NPC 消失。如果进走廊时不该自动切视角，需要另加步骤改 `main.js:2970-2972` 的原地进楼。
- **单测约束**：`setIndoorScene` 的新参数必须可选，不传时行为与现在完全一致（`round8.test.js`、`npcSchedule.test.js`、`round6`、`round7_8_fix_b2` 依赖现行为）。
- **验收**：
  - [ ] 新单测：带 `entry` 调用后，入口 18 m 内的步行 NPC 仍可见且坐标随 `update()` 变化；`getDynamicObstaclesNear(x, y, r, true)` 不返回它们；距离超 25 m 或换层后全部隐藏；`setOutdoorVisible(true)` 后列表清空。
  - [ ] 浏览器：带着身边几个路人走进修远三区走廊和东正门，切第一人称后这几个人仍在视野里继续走动；出楼后人群无缝恢复。图书馆、21A 门厅同样检查。浏览器画面未在审查中实测。

---

### 待复现项（未验证，先复现再改）
- `sampleDryDeck` 5 点采样（±0.22 m）可能让玩家在亲水台边缘悬在水上（`collision.js:15-20`）。
- `indoorManager.js` 的露天屋顶判定射线可能打中树冠或招牌。
- `pointerLook.js:114-119` 的 150 ms `Esc` 去重可能吞掉一次真实按键。

- **收尾门禁**：单测全绿并按第 0.1 节打包验收后进入 Stage 2。
---

# Stage 2 · 3D 校园场景精细修复、清障、瑞幸门店与 75 周年校庆地标

> **Stage 2 实施记录**　以下记录以实际解码结果和当前发布流程为准，后面的分项保留原设计供追溯。
>
> - T06–T07　社区入口仅剔除 13 棵树，局部补铺装并豁免草地判定。修远三区沿用原楼板，树蕙园复用校园原生着色器，保留两层入口的楼板和碰撞。
> - T08 / T08b　7-Eleven 的灯管独立于货架裁剪，保留店内 48 个三角面，楼梯残留为零。鸿远一区北门移除首级 22 个封板面和近景 4 个踢脚侧面，保留双面玻璃门。
> - T09　按实测门槛 (427.6045, 285.1296) 和铺面角度 0.412 弧度布置瑞幸，保留肯德基和二楼家具。大地图搜“瑞幸”或“luckin”直达店内，F 与两位店员互动。按 Alt 或 Option 显示指针后可点击点单。
> - T10　搜“75周年”或“校庆”可传送到逸夫图书馆、公路学院、南校门和 1951 商业街的雕塑前。采用简化的程序化徽标。后两处坐标分别为 (11.5, -222) 和 (458.1, 256)，避开原有纪念装置、坡道和人行道。
> - T10b　沿用 PR #2 已合入的真实绿植浇水逻辑，纳入本阶段回归。
> - 交付　运行 `npm run build:single` 生成离线 HTML，两端启动器继续按所在目录重建 dist。主仓库已改由 main 工作流发布离线包及 Pages，阶段分支保留源码与测试，合并前不触发发布。

### T23 · 【新增 R30】墙体碰撞预算耗尽，后加载的建筑没有墙（第 1、6 项的共同隐患，本阶段最先做）
- **改动文件**：`src/physics/bvhCollider.js`、新增单测。
- **根因（已在 Node 中用真实资产复现并二次复核）**：`MAX_WALL_TRIANGLES = 1_600_000`（`bvhCollider.js:12`）在第 666 个网格时用满，之后的网格一律没有墙体碰撞。不设上限时共 1,667,504 个墙三角，现在丢失 67,260 个，涉及 86 个模型：
  - 「生活荟 · 双层平台与下沉前场」8,312、「鸿渐园 · 下沉天井、入口廊与地坪」3,982、「鸿渐园 · 入口导览与下沉庭院花池」3,154；
  - 北门、东门等校门石材与门房，明德园门廊，树蕙园树池，高架铁路等。
- **是否旧资产问题**：不是。资产里有这些几何，是运行时预算把它们丢掉了。浏览器按同样顺序加载，预计同样发生（未在浏览器实测，可在控制台执行 `__CHUWorld.getBvhStats().triangles` 确认，现值应约为 1,600,244）。
- **做法**：上限改为 `1_800_000`（余量约 13 万）。Node 中建树耗时基本持平（两次测量：1.72 → 1.74 s，2.05 → 2.15 s），ArrayBuffer 增加约 4 MB，进程总内存增加约 27 MB；浏览器加载时间和帧率未测。
- **恢复墙体后的风险**：沿全部道路每米采样 36,704 点，受阻点从 102 增到 123。新增 21 点需要逐处在浏览器确认：
  - 东门摆闸和伸缩门，约 `(844~848, -45~-36)`
  - 朝晖园西侧展栏，`x≈336.2`，`y 131–139`
  - 1951 灯箱和桌椅，约 `(441, 287)`
  - 明德园两处门廊，约 `(-195, 219~223)` 和 `(-176, 241)`
  - 如需保留从东门自由出校，对伸缩门、开启状态的栏杆和摆闸不收墙体（此做法未验证）。
- **连带影响**：已上线的 `T05b` 是在预算耗尽的状态下测出「步道阻挡为 0」的，改完必须重测 `T05`/`T05b` 的验收点。
- **验收**：
  - [ ] 新单测：用真实资产构建后，墙三角数小于上限（没有发生截断）。
  - [ ] 道路受阻点做快照，新增点逐个人工确认。
  - [ ] 浏览器：生活荟下沉前场、鸿渐园下沉区、北门和东门的实体墙不能穿过。

---

### T06 · 清除鸿渐园 21 号楼「一站式学生社区」入口阻路树木与草丛并还原同色空地
- **对应配图**：![图11-新增06-鸿渐园21号楼一站式社区入口树木草丛圈选](./微调修复与优化/图11-新增06-鸿渐园21号楼一站式社区入口树木草丛圈选.png)
- **改动文件**：`src/world/campusRenderer.js`、`src/world/campusAdditions.js`、`src/physics/collision.js`。
- **实测精确坐标**（以图11 实拍为准：左上小地图为 `配电间 (-1080.5, 139.6)` 向西望向 `[984] 鸿渐园 · 蓝字校训与入口栏板 (-1125.1, 106.0)` 与 5 块蓝白宣传展板之间的入口通道，红圈范围 **`x ∈ [-1118.0, -1096.0], y ∈ [84.0, 138.0]`**）：
- **精确执行步骤**：
  1. **剔除红圈内全部阻路树木（严格限定 `spec.g === 'leaves'`，绝不误伤路灯/长凳/回收箱/单车！）**：
     - 实测树干与树冠均内置于 `[602..606]`（`spec.g === 'leaves'`，`meta.woodland` 在该框为 `0`），同时红圈内还包含 3 盏庭院灯 (`[712]`)、4 盏挑臂灯 (`[722]`)、1 张长凳 (`[713]`)、1 个回收箱 (`[723]`) 与 4 辆单车/电驴；
     - 在 `campusRenderer.js:1598` 实例化过滤中，**严格限定 `spec.g === 'leaves'`** 且落在 **`x ∈ [-1118.0, -1096.0], y ∈ [84.0, 138.0]`** 内的 **13** 棵【修改 R07：原 12 棵】树木实例（`[602] ti=329,330`、`[603] ti=300..303`、`[604] ti=345`、`[605] ti=436,688`、`[606] ti=437..440`）直接 `continue` 跳过渲染、树冠卡与 `tree-*` 碰撞，不会遗留悬空树干或隐形树桩。
  2. **清除红圈内绿化草带/花坛并还原同色硬质空地地面**：
     - **【修改 R07】实测纠偏（替换原「`[600]` 为 0 面、去 `[598]/[599]/[1233]/[584]` 裁剪」的写法）**：框内绿草来自 `[600] 楼前铺装、停车区与草地`（`rgb(109,128,64)`，`z = 0.021`），约占框内面积两成。这些三角面横跨约 2 km，**不能退化裁剪或改色**。
     - 【修改 R07】做法：在 `campusAdditions.js` 按整个框铺一块水平薄盖板，`x ∈ [-1118, -1096]`、`y ∈ [84, 138]`、`z ≈ 0.05`。框内道路面在 `z ≥ 0.086`、场地铺装在 `z ≥ 0.148`，盖板只会露在草地上。开启 `polygonOffset` 防远处闪烁。材质按 `T07` 的场景原生材质做法，取相邻铺装 `[1095]` 的 `rgb(182,178,171)`、材质码 `12`，浏览器里对比后微调。
     - **【严禁整块删草】** GeoJSON 草坪 `1200833722` 横跨 `x ∈ [-1100.5, -941.4]`（159m 宽），**绝不可整块删除**，只能在 `collision.js:265` `isInGrass()` 中对该坐标盒做局部豁免。
     - 保留红圈内/外原有路灯、长凳、单车停放区与后方 5 块蓝白宣传展板及「一站式学生社区」蓝字招牌不受损。
- **验收**：站在图11 相同位置望向鸿渐园 21 号楼一站式学生社区，红圈内成排大树与绿色草带彻底消失，视野豁然开朗，地面铺装色彩与周围广场道路浑然一致，步行/骑车/开车可直通驶入社区入口无任何树干/草丛阻挡。

---

### T07 · 清理修远/树蕙园入口白盖板 & 统一树蕙园楼梯与立面封槽横条色调
- **对应配图**：
  - ![图01-需求04-修远三区共享大厅入口白盖板](./微调修复与优化/图01-需求04-修远三区共享大厅入口白盖板.png)
  - ![图02-需求04-树蕙园西侧楼梯入口白盖板与白色楼梯](./微调修复与优化/图02-需求04-树蕙园西侧楼梯入口白盖板与白色楼梯.png)
  - ![图03-需求04-树蕙园立面补实白条与白色楼梯色差](./微调修复与优化/图03-需求04-树蕙园立面补实白条与白色楼梯色差.png)
- **改动文件**：`src/world/campusAdditions.js`。
- **【新增 R08】已查明根因（替换「改深灰色」方案）**：补丁与周围原生面的顶点色完全相同（楼板 `rgb(209,204,192)` 材质码 18，立面 `rgb(207,201,189)` 材质码 15）。看起来发白是因为补丁用 `MeshStandardMaterial`，原场景用资产着色器（`campusRenderer.js` 的 `paint` 属性 = RGB + 材质码）。写死深灰在白天和夜间都可能造出新的色块。
- **【新增 R08】做法**：这些补丁建成 `InstancedMesh(count = 1)`，几何直接用世界坐标（该着色器用 `instanceMatrix`，忽略 `modelMatrix`），加 `paint`（`Uint8 × 4`）属性，材质用 `renderer._surfaceMaterial(paint, group)`。渲染器没有该方法时退回现有 `MeshStandardMaterial`（`round9_fix_r2.test.js:297` 以 `null` 渲染器调用）。楼梯按立面值 `(207,201,189,15)` 上色。
- **精确执行步骤**：
  1. **修远三区（`WX3`）1F 共享大厅（图01）**：实测原生 `[57]` 在 `z = 0.31` 已有完整地板，直接删除 `buildWX3SharedLobby()`（实际位于 **`campusAdditions.js:1275-1352`**）中多余的 `floor` 白色薄板（`0xebe6dc`, `z=0.33, h=0.05` → 顶 `0.355`），并**同步下调长椅（`L1299`）、导览牌立柱（`L1324`）、绿植花盆（`L1343`）的 Z 坐标 `4cm` 使底部严格贴齐 `z = 0.31`**（防悬空）。
  2. **树蕙园 2F & 3F 西侧入口补洞板（图02，严禁留洞、严禁删 BVH！）**：实测 `[283]`/`[300]` 在 `x ∈ [474.7, 478.5], y ∈ [52.0, 58.7]` 下方是拆除老楼梯后留下的 `3.8m × 6.7m` 镂空洞口。保留 `f1Patch2F`、`f1Patch3F` 及其 `buildCanteen2FBvhTriangles()` `pushFloorRect`（守护 `tests/unit/round7_8_fix_b1.test.js:317-318` 断言），**【修改 R08】** 材质改用场景原生材质，`paint = (209,204,192,18)`（原写法为换成 `0x5c6165` 暗灰），开启 `polygonOffset`，顶面严格齐平 `4.63m` / `8.95m`。
  3. **树蕙园立面封槽横条 + 西侧外部楼梯统一建筑色调（图02 & 图03，严禁改 `.name`！）**：
     - 将 `f1UpperSlot1` / `f1UpperSlot2`（`campusAdditions.js:687-693`）的 `fasciaMat` **【修改 R08】** 改用场景原生材质，`paint = (207,201,189,15)`（原写法为改成 `0x3a3e3d` 深炭灰），**完整保留 `.name = '树蕙园 · 上半部下槽封实墙'` 与 `'树蕙园 · 上半部上槽封实墙'`**（守护 `tests/unit/round9_fix_r2.test.js:298-299` 断言【修改 R08：行号已更新】），彻底消除图03「树蕙园」金字上下两道亮灰白横条；
     - **【修改 R08】** 整座树蕙园西南外部 1F–2F–2.5F–3F 楼梯的 `stoneMat`、`concreteMat`、`treadTrimMat`、`silverRailMat` 不再改成写死的深灰青色系，改用场景原生材质 `(207,201,189,15)`。
- **验收**：对照图01/图02/图03，修远三区无白盖板、树蕙园 2F/3F 入口地板色泽无缝融为一体不踩空、树蕙园立面金字上下白条与白色楼梯色差彻底消失。**【新增 R08】** 浏览器里白天和夜间各对照一次。

---

### T08 · 精准清除 7-11 便利店楼梯处 2 根残留灯管（保留店内 2 根）
- **对应配图**：![图04-需求05-711便利店楼梯处残留灯管标注](./微调修复与优化/图04-需求05-711便利店楼梯处残留灯管标注.png)
- **改动文件**：`src/world/campusRenderer.js`（`~L1210` `[511] 一九五一 5 号楼 · 首层室内` 原地退化裁剪）。
- **已验证 100% 精确数学判别式**：
  - `[511]` 内 4 根平行荧光灯管位于 `lz ∈ [3.92, 4.18]`（发光面 `rgb(255,247,238)` + 灯座 `rgb(240,237,228)`），沿垂直方向投影 `perp = 0.9129 * lx - 0.4082 * ly`（其中 `lx = mx + c0[0], ly = my + c0[1], lz = mz + c0[2]`）：
    - 店内灯管 1：`perp ∈ [-2.37, -2.19]`（24 tris）→ **保留**；
    - 店内灯管 2：`perp ∈ [-0.04, +0.14]`（24 tris）→ **保留**；
    - 楼梯灯管 3：`perp ∈ [+2.29, +2.47]`（24 tris）→ **删除**；
    - 楼梯灯管 4：`perp ∈ [+4.62, +4.80]`（24 tris）→ **删除**。
- **精确执行代码规则**：在 `[511]` 退化剔除循环中增加：
  ```js
  const isTube = (r === 255 && g === 247 && b === 238) || (r === 240 && g === 237 && b === 228);
  const perp = 0.9129 * lx - 0.4082 * ly;
  if (isTube && lz >= 3.90 && lz <= 4.22 && perp >= 1.5) {
    out[i + 1] = out[i];
    out[i + 2] = out[i];
    removed++;
    continue;
  }
  ```
- **验收**：解码单测验证 `[511]` 退化后非退化面中 `perp >= 1.5` 灯管三角面数为 `0`（注：其中灯管 3 的 `24 tris` 与 `L1215` 现有货架裁剪盒重叠，新条件补删灯管 4 的 `24 tris`，退化后的 `ind` 在 `L1671` 自动同步入 `bvhCollider` 无需重复裁剪），`perp < 1.5` 店内 2 根灯管 `48 tris` 完整保留；现场俯视楼梯 0 残留灯管。

---

### T08b · 摘除鸿远教学楼一区（`WH1`）大门内部黑墙，还原与外部一致的通透明亮玻璃大门
- **对应配图**：![图14-新增09-鸿远一区大门内部黑墙遮挡](./微调修复与优化/图14-新增09-鸿远一区大门内部黑墙遮挡.png)
- **改动文件**：`src/world/campusRenderer.js`（**无需改动 `campusAdditions.js:1191` 外门位置**）。
- **已查明根因（解码 `[66] WH1 · 外墙与屋面` 精确命中）**：
  - 实测解码 `[66]` 发现：**原版 `[66]` 在 `y ∈ [-76.86, -74.47]` 本身就建有完整的外凸透明玻璃门厅**（含 `z = 3.83` 雨棚、透明前沿门扇与左右玻璃侧壁），且 `campusAdditions.js:1191` 在 `y = -75.5` 叠建了双面玻璃门；
  - 真正堵死室内视线的仅为 `y ∈ [-77.04, -76.70]` 内门洞处（`x ∈ [-507.39, -500.96], z ∈ [0.32, 3.83]`）的 **22 个 `cuts[0]` 三角面**【修改 R09：原 10 个；实测为黑墙 12、外封板 2、踢脚 8，三者都横贯整个门洞，不含门框和把手】：
    - `rgb(81,79,80) m=9`（`y ∈ [-77.04, -76.91]`，**12 tris**【修改 R09】，室内侧 `ny = -1` 呈现为图14 整面死黑墙）；
    - `rgb(71,83,98) m=7`（`y ∈ [-76.85, -76.83]`，`area = 11.17 m² × 2 tris` 朝外封板）；
    - `rgb(153,155,153) m=9`（`y ∈ [-76.82, -76.70], z ∈ [0.32, 0.70]`，**8 tris**【修改 R09】门洞底踢脚挡板）。
- **精确执行步骤**：
  1. **原地退化摘除 `WH1 [66]` 门洞 **22** 个黑墙三角面【修改 R09】（`campusRenderer.js ~L1250`，位于 `extractWindowIndices` 与 BVH 之前）**：
     - 针对 `spec.name === 'WH1 · 外墙与屋面'`，在退化裁剪阶段剔除位于 **`x ∈ [-507.45, -500.90]`、`y ∈ [-77.08, -76.68]`、`z ∈ [0.30, 3.85]`** 内、命中上述暗黑封门背板（`rgb(81,79,80) m=9`、`rgb(71,83,98) m=7` 及底部挡脚板 `rgb(153,155,153) m=9 && z <= 0.72`）的全部 **22** 个三角面【修改 R09】（实测该盒零误伤左右柱边与窗框；`m=7`/`m=9` 不进 `panes`，退化后自动同步进 `bvhCollider` 且不破坏 `spec.cuts`！）；
     - 经实测 `WH1` 南门（`y ≈ -127`）为高窗外墙、`WH2` 主门无同类黑背板，均无需误裁。
  2. **【P0 严禁移动 `campusAdditions.js:1191` 外门到 `y = -77.0`】**：
     - `campusAdditions.js:1191` 的玻璃门自带 `z = 3.85` 白色雨棚，若往里移至 `y = -77.0` 会与原版门厅 `z = 3.83` 顶板与门楣严重穿插 Z-fighting！
     - 摘除那 **22** 个黑背板面【修改 R09】后，保持原版外凸透明玻璃门厅与 `y = -75.5` 双面玻璃门原位不动，从鸿远一区 1F 共享研讨区室内望出去即可直接透过敞通门洞与双面玻璃门清晰看见室外广场与停放车辆，实现内外完全一致！
- **验收**：进入鸿远教学楼一区 1F 共享研讨区面向北大门（图14 视角），黑色实心墙彻底消失，呈现与外部完全一致的通透明亮玻璃大门，可清晰看见门外广场与车辆，进出穿行零空气墙阻挡。

---

### T09 · 1951 商业街 1 号楼空铺位新建 luckin coffee 瑞幸咖啡门店（协调后方肯德基边界）
- **对应配图**：![图07-需求11-1951商业街瑞幸咖啡待放置空铺位与后方肯德基](./微调修复与优化/图07-需求11-1951商业街瑞幸咖啡待放置空铺位与后方肯德基.png)
- **改动文件**：`src/world/campusAdditions.js`、`src/world/campusRenderer.js`、`src/physics/bvhCollider.js`、`src/world/campusIndex.js`、`src/entities/npcManager.js`、`src/entities/npcDialogues.js`、`src/main.js`【新增 R10】。
- **精确执行步骤**：
  1. **动手前 10 秒几何精测**：在 `[466]` 与 `[478]`（基准 `(444.1, 279.92)`, `rot = 0.44`）精确打印图07 空铺位（门楣 4 盏暖黄灯、左邻红牌、右隔玻璃墙见红圆牌绿伞、后方紧邻肯德基 `u ∈ [-18,-12], v ∈ [20,28]`）的四墙局部 `(u, v, z)` 与大门中心，并核实其完整落于 `B1202005649` 的 `site.polygon` 内。
  2. **边界隔离、BVH 双注册与缩退肯德基冗余部分（【P0 室内防穿墙红线】）**：
     - 在瑞幸铺位与后方肯德基交界处砌一道与瑞幸背墙一体的实心不透明隔断墙，封住图07 中右后方直通肯德基的内窗/门洞；
     - **【关键必做】** `collision.constrainInsideBuilding()`（`collision.js:763-880`）与 `IndoorNavGrid`（`npcManager.js:1651`）**根本不查询 `collision.obstacles`（含 `setObbObstacle`），只查询 `bvhCollider`！** 因此必须把瑞幸隔断背墙、两侧框体与点单吧台的三角面通过 `bvhCollider.addRawTriangles()`（在 `beforeBvhBuild` 阶段）同步写入 3D BVH，**【修改 R10】** 三角面由一个导出的纯函数生成（写法参照 `buildCanteen2FBvhTriangles()`），在 `main.js` 的 `beforeBvhBuild` 回调里调用；**同时**用 `collision?.setObbObstacle?.`（单测会传 `null`）注册室外 `setObbObstacle(angle = 0.44)`，才能保证玩家进店（`indoor-roam`）与 1951 室内 NPC 均 0 穿墙穿吧台！
     - 如肯德基家具/红装潢有越界侵占瑞幸铺位的情况，在 `campusRenderer.js` 对 `[478]` 对应局部盒做退化裁剪，保证两店 0 穿模、0 家具重叠、0 区域归属冲突。
  3. **建造真实风格瑞幸咖啡门店（`buildLuckinCoffee` in `campusAdditions.js`）**：
     - **门头招牌（防 Z-up 镜像倒置）**：标准瑞幸蓝（`#0022ab`）发光灯箱 + 使用**独立正立 `PlaneGeometry`** 紧贴灯箱正面承载白色鹿头标识与 `luckin coffee 瑞幸咖啡` 双语贴图（参考 `buildMakerCafe` `L943`，严禁直接贴在旋转 `BoxGeometry` 某面索引导致文字倒置镜像！），支持 `setNight()` 夜间柔光；
     - 室内陈设：白/浅灰现代极简背墙、点单与取餐吧台、双头银黑商用咖啡机、杯架/蓝白纸袋、饮品灯箱菜单（生椰拿铁/橙C美式/酱香拿铁）及 1–2 组靠窗极简高脚凳，保持门内通行宽敞；静态柜体统一冻结 `matrixAutoUpdate = false`。
  4. **布置 2–3 名进店可见的瑞幸店员 & 守契约搜索索引**【修改 R10】：
     - **【修改 R10】店员仅进店后可见（替换原「室内外双态可见 / `keepVisibleInSite`」）**：沿用创客咖啡做法，在 `npcManager.setIndoorScene()` 中增加 `siteId === 'B1202005649'` 分支，生成 2–3 名穿深蓝围裙、戴棒球帽的像素员工，按 `F` 触发瑞幸专属台词（不破坏 `PERSONA_TYPES.length === 12`）。
     - **【新增 R10】按店铺区分身份与台词**：直接用 `role: 'barista'` 会得到名字「咖啡师 · 林安 / 明远创客咖啡」（`npcDialogues.js` `getNpcProfile`）和点单台词「渭水桂花拿铁」（`main.js` 的 `order_coffee` 分支）。给瑞幸店员加店铺标识，两处按标识返回瑞幸的名字与台词。
     - **【P0 守 `sites.length === 130` 契约】** 严禁往 `index.sites` 数组追加新站点（`tests/unit/campusIndex.test.js:14,121` 强校验 `sites.length === 130`）！**【修改 R11】** 肯德基 `J11C` 是由 `meta.shops` 数据生成的，无法照抄。在 `campusIndex.js` 手写条目，将 `瑞幸咖啡 / luckin coffee` 作为 `type: 'shop'`、`buildingKey: 'B1202005649'` 注入 `campusIndex.js` 的 `searchItems` 与 `indoorAccess` stops，大地图搜索可直达定位与进店。stop 需写明门内落点 `eye` 与朝向目标 `target`【新增 R11】。
- **验收**：图07 空玻璃铺位完整升级为瑞幸咖啡门店，进出门顺畅、**【修改 R10】** 进店后可见店员且名字与台词都是瑞幸、与后方肯德基零冲突、大地图搜「瑞幸/luckin」命中。

---

### T10 · 全校 4 处长安大学 75 周年校庆地标雕塑（图书馆门口必放 1 处）
- **对应配图**：![图10-新增05-长安大学75周年校庆地标实拍参考](./微调修复与优化/图10-新增05-长安大学75周年校庆地标实拍参考.jpg)
- **改动文件**：`src/world/campusAdditions.js`、`src/world/campusIndex.js`（可选加入搜索点位「75周年校庆地标」）。
- **雕塑精细建模规范（忠实还原图10 实拍）**：
  - 封装可复用工厂 `createAnniversary75Mesh(label)`（共享几何与高质量 `CanvasTexture`，支持夜间微自发光 + 地面暖白洗墙补光灯带，绝不每处新建重型点光源）：
    1. **红色长条矩形底座**：宽 `~8.8m`、深 `~1.05m`、高 `0.28m`，朱红色 `#c81e1e` 哑光烤漆；
    2. **左侧高耸米白/香槟金立体数字 `75`**：高 `~3.25m`，厚度 `0.26m`（使用 `ExtrudeGeometry` 或高精造型拼接），`7` 顶部带舒展飘带，`5` 的圆环内嵌长安大学圆形校徽与底部 `1951–2026` 铭牌；
    3. **中右斜切深红渐变展板**：左侧接 `75` 背后、向右下方斜切收窄，正面高清贴图印有白色长安大学校徽 + `长安大学 CHANG'AN UNIVERSITY` + 两行主标语 **`七十五载大道同行`** / **`奋进新程再攀高峰`**（背面同步覆以干净深红饰面+校庆徽标，确保 360° 绕行观赏无黑背无穿帮）；
    4. **右后方立体红色大圆弧拱环**：`TorusGeometry` 半圆拱环（深红 `#b91c1c`，半径 `~1.45m`）从展板后探出，形成图10 最具辨识度的层次剪影；
    5. **最右侧深红斜切铭牌块**：印有两行白色斜体字 **`弦歌不辍`** / **`逐梦前行`**。
  - 每处同步注册精确旋转 OBB 碰撞体（`halfW = 4.45, halfL = 0.62, layer: 'prop'`），防穿模同时不影响周围通行；4 座雕塑复用同一组共享 `CanvasTexture`/材质/`ExtrudeGeometry`/`TorusGeometry`，统一 `dispose()` 时必须用 `Set` 去重释放，纯静态群组冻结 `matrixAutoUpdate = false`；搜索注册仅写入 `searchItems`（**严禁修改 `index.sites.length === 130`**），且每处地标的传送落点均偏移至雕塑**正前方 `4.5m` 外空地并朝向雕塑正面**，确保大地图搜「75周年 / 校庆」一键传送即可直接打卡拍照不穿进底座。
- **全校 4 处已通过全量树表/车行道/单车集群碰撞脚本精确校准的黄金选址（0 撞树、0 占路、0 压单车集群！）**：**【修改 R12】** 第 1、2 处沿用原坐标；第 3、4 处已换点。均为脚本复核，未做画面确认。
  1. **【必选】逸夫图书馆南广场门口**：**`(-1.0, 61.5)`，`angle = 0`**（面向南广场与出生点；实测 `grass=0`, `minTreeD=9.9m`, `minRoadD=15.1m`, `minBikeD=43.8m`，位于图书馆大台阶正面南侧开阔硬地，完美避开东侧 `x >= 16.5` 绿篱与棕榈树）；
  2. **公路学院门前大草坪路边（图10 实景原址！）**：**`(-994.0, -23.0)`，`angle = Math.PI / 2`**（面向东侧道路；实测 `minTreeD=12.4m`, `minRoadD=18.0m`, `minBikeD=74.3m`，复现图10 左侧公路学院大楼 + 背后公寓楼的真实校园草坪风貌）；
  3. **南校门内迎宾广场（硬化区）**：**【修改 R12】`(11.5, -222.0)`，`angle = 0`**（原 `(5.5, -220.5)` 与 2.08 m 高的「迎宾草坪 · 校训石与纪念装置」重叠；新点地面平 0.18，距树 6 m、距路 8.9 m，面向南门入校人流）；
  4. **1951 商业街南侧平地（东北片区）**：**【修改 R12】`(456.0, 255.0)`，`angle = 0.44`**（原 `(395.0, 282.0)` 落在试验场坡道上，地面高差 1.62–6.34 m；新点地面 0.02–0.12 m，无建筑、水面、草地和墙体重叠，距树 9.3 m、距单车 42 m、距路 6.3 m）。
- **验收**：全校精准落地 4 座 75 周年校庆地标（图书馆门口必有 1 座），文字清晰正立不镜像，昼夜观赏质感佳，OBB 碰撞准确，无撞树、无堵路。

---

### T10b · 全面修复图书馆门口及全校花坛/草丛浇水点位偏移（彻底告别对石板空地浇水）
- **对应配图**：![图12-新增07-图书馆门口草丛浇水点偏离实况](./微调修复与优化/图12-新增07-图书馆门口草丛浇水点偏离实况.png)
- **改动文件**：`src/world/campusRenderer.js`、`src/entities/campusLifeManager.js`。
- **【修改 R24，取代 R13】本项已实现并合入 `main`**，Stage 2 只需回归，不用重做。下面是实施记录。
- **实施记录**　已提前处理 [PR #1 反馈第 2 项](https://github.com/CodeVoyager-docx/CHU-World/pull/1#issuecomment-8115098502)。旧版只采集南门花坛，再用 32 个手填坐标补齐。图书馆前的 `(-12, 34)` 和 `(10, 34)` 距离最近的真实绿植分别约 23.4 m 和 19.0 m。
- **采集规则**　`campusRenderer.js` 在实际渲染实例中提取花坛、郁金香、陆生地被、灌木和绿篱，过滤空变换、半径大于 12 m 的合批网格、活动物件、高于 2 m 的实例和水生植物。保留实际位置、植物名称和优先级。
- **选点与交互**　`campusLifeManager.js` 排除建筑与水体内的点，按 45 m 方格轮流选取，优先保留花境和灌木球。最多 120 处，间距至少 10 m。没有真实实例时不产生浇水点。提示和按 F 都校验目标、2.65 m 交互半径与 1.8 m 高差，保留单点 10 秒冷却。
- **浇水表现**　湿润区域从植株中心向玩家偏移最多 0.35 m，贴合地面。按壶嘴与落点的实际距离、高差和飞行时间计算水滴初速，避免短距离浇过头或远距离落在石板上。
- **回归**　`tests/unit/plantWatering.test.js` 校验真实实例、选点间距、过期提示和水滴落点。`tests/e2e/smoke.mjs` 复查图书馆前四处旧坐标，确认不提示浇水，再到 `(31.84, 47.15)` 朝北对金叶女贞按 F，验证进入冷却。
### T24 · 【新增 R31】图书馆阅览桌穿模，落座点卡在桌沿
- **改动文件**：`src/world/dormAndClassroom.js`、`src/entities/npcManager.js`、`src/main.js`。
- **根因（已复现）**：
  - 「阅览 · 木桌与阅读灯」的室内碰撞三角为 0。它的 `cuts=[0,12,144,…]`，`_pickLowLodLimit` 取到的 12 个索引全是水平面，而室内树只收竖直面。改用全量网格也只能过滤出 152 个竖面中的 20 个。
  - 落座点在局部 `x=0, |y|=0.72`，是两把椅子之间的桌沿；四把椅子实际在 `(±0.52, ±0.96)`。
- **是否旧资产问题**：资产不缺几何，是运行时代码没有适配这份资产的 LOD 结构。
- **做法**（11 张桌，只在图书馆 2F）：
  1. `setupStandardSeats` 的 `LIB` 分支：每张桌向 `_dormBlockers` 加一个盒体 `{ cx: dx, cy: dy, z0: fz, z1: fz + 0.98, cosY, sinY, halfW: 1.065, halfT: 1.19, isSolidBox: true }`，循环后调用 `_syncDoorBlockers()`。
  2. `side = 偶数桌 ? +1 : -1`。座位放在局部 `(-0.52, side*0.96)`，并记录起身点 `exitX/exitY`（局部 `(-0.52, side*1.56)`）。`heading`、`deskForward` 不变。
  3. `npcManager.js` 中 LIB 自习 NPC（约 1469 行）移到局部 `(-0.52, -0.96)`。
  4. `standUpFromSeat`：清空 `app.seated` 前，若座位有起身点，把玩家移过去。
- **不要**只靠 BVH 侧墙做盒体：落座点在盒内，起身后会走不出来。
- **验收**：
  - [ ] LIB 2F 有 11 个座位和 11 个阻挡盒；从 16 个方向都走不进桌体；起身点可正常走开；离开室内后盒体清空。
  - [ ] 座位和 NPC 坐标等于椅子的局部坐标。
  - [ ] 浏览器：坐姿贴合椅面，第一人称桌面道具位置正确（未实测）。

---

### T25 · 【新增 R32】大地图传送到图书馆楼梯，人陷在台阶里
- **改动文件**：`src/world/elevation.js`、`src/main.js`。
- **根因（已复现并二次复核）**：`teleportTo` 用 `elevation.sample(x, y, 0)`（`main.js:1794`）。按 `z = 0` 做可达判断时，高于约 0.85 m 的台阶被拒绝，退回台阶下的地面。台阶范围内 1,166 个可接受落点中有 991 个埋进台阶（例：`(-3, 82)` 应为 4.36 m，实得 0.105 m）。朝晖园 7 号楼西阶梯同类。
- **是否旧资产问题**：不是，是高程采样逻辑的问题。
- **做法**：
  1. 新增 `elevation.placementZ(x, y)`：先取 `libraryStairElevation`；朝晖 7 号楼西阶梯范围（`331.4 < x < 345.96` 且 `|y − 135.346| < 4.024`）取 `communityElevation`；其余仍是 `sample(x, y, 0)`。
  2. `teleportTo` 改用它；落在图书馆台阶上时朝向上坡（`facingYaw = 0`）。
  3. 不要改成对所有位置取最高面，否则桥下传送会被抬到桥面。
- **验收**：台阶网格上 `placementZ` 与台阶高度差小于 0.01（脚本中埋入点 991 → 0）；彩虹桥下仍落在地面；浏览器三种视角下相机不穿台阶（未实测）。
- **待确认**：明远折廊 `(-133, -78)` 也有类似偏差（应 0.96，实得 0.12），上面的做法不覆盖，先在浏览器复现再决定。

---

### T26 · 【新增 R33】碰撞分类表与其余无碰撞家具
- **改动文件**：`src/world/dormAndClassroom.js`（或室内碰撞生成处）、`src/physics/bvhCollider.js`。
- **现状**：室内组有 49 个网格的碰撞为 0。
- **哪些能穿、哪些不能穿**（本表只管碰撞；贴图、光泽等画面材质本轮未评估）：

| 类别 | 现在 | 应该 | 处理 |
|---|---|---|---|
| 外墙、隔墙、玻璃 | 有，预算之后的没有 | 不可穿（门洞除外） | `T23` |
| 校门、校界石栏、摆闸、伸缩门 | 丢失 | 石材和石栏不可穿，通行口放开 | `T23`，门类单独确认 |
| 楼板、楼梯、坡道 | 有地面，部分缺侧墙 | 可踩，侧面阻挡 | `T23` |
| 屋面 | 只有地面 | 可踩、可走落 | 沿用 `T05` |
| 阅览桌椅 | 无 | 不可穿 | `T24` |
| 取餐台、后厨灶台（约 4×0.5×1.2 m） | 多数无 | 不可穿 | 本任务第一批 |
| 食堂双联桌（约 1,018 个）、圆角椅、阅览长桌、公共洗衣机组 | 无 | 不可穿，须留落座出入口 | 本任务第二批 |
| 书架、货架、教室课桌、周转居室 | 有 | 不可穿 | 不改 |
| 长凳、灯杆、垃圾桶、石墩、矮灯、树干、静态车辆 | 有 | 不可穿 | 不改 |
| 运动场围网、球台、攀岩墙 | 大多有 | 不可穿 | `T23` 后实测 |
| 花池、树池 | 部分有 | 高于 0.4 m 的不可穿 | `T23` 后实测 |
| 修剪灌丛 | 玩家步行可穿，NPC 和车避让 | 保持 | 不改 |
| 绿篱、花草、麦冬、树冠、看台座椅 | 无 | 可穿 | 不改，避免空气墙和看台卡死 |
| 餐具、终端、桌上小物 | 无 | 可穿 | 不改 |
| 道路、井盖、减速带、路面修补 | 无墙 | 可穿 | 不改 |
| 静态人物、观众、演出人员 | 无 | 可穿 | 不改 |
| 节庆活动布景 | 随活动启停的阻挡框 | 不可穿 | 不改 |
| 水面 | 水域判定 | 步行不可、跳入可游 | 沿用 `T05b` |

- **做法**：
  1. 第一批：取餐台和后厨按全量网格包围盒生成阻挡盒。
  2. 第二批：双联桌和长桌先对照 `canteenSeats.js` 的落座点，拆成桌面盒并给每个座位加起身点。过道净宽保持至少 0.64 m。
- **状态**：本任务尚未做脚本验证，过道宽度未核对；实施时先写测试再改。
- **验收**：第一批家具从四周走不进；第二批落座、起身全部可用，过道可通行，NPC 不新增卡死。

---

### T27 · 【新增 R34】鸿渐园负一层 1951 商业街穿模
- **依赖与顺序**：`T23` → 本任务 → `T28`。
- **改动文件**：`src/physics/bvhCollider.js`、`src/world/elevation.js`、`tests/unit/elevation.test.js`、新增单测。
- **是否旧资产问题**：不是。墙和地面几何都在资产里，问题出在运行时的碰撞预算、LOD 取样、高程规则和手写护栏。唯一例外是负一层楼板外缘，模型本身没有封闭墙。
- **根因（脚本已证实，用真实资产走完整加载流程）**：
  1. 墙体预算在商业街加载前就用完，商业街和全部铺位的墙体碰撞为 0（`T23` 解决大部分）。
  2. 铺位、货架、冷藏柜和书廊取到的 LOD 档太粗，家具没有侧面。
  3. `stairElevation` 有四处错误：
     - 抬高地面 `-4.906` 只在几个手写矩形里返回，别处返回 `-5.188`，脚陷 0.28 m；
     - 楼梯顶过渡带返回 `0~0.272`，实景平台一直是 `0.272`；
     - 梯段不看当前高度，地下层走到梯下会被瞬移到梯面或一层；
     - 西北甲板在一层返回 `-5.188`，会坠落。
  4. `_addSunkenCourtyardGuards` 的一段护栏堵住了西侧折返坡道的一层出口。
  5. 楼板外缘没有墙，可以走出楼板（脚本可达的楼板外点 21,322 个）。
- **截图对应**（用户提供的 `鸿翔园 负一 1951商业街穿模图片位置1–9`，未入库；`u`、`v` 是 `stairElevation` 里的局部坐标）：

| 截图 | 位置 | 现象 |
|---|---|---|
| 1 | 楼梯顶一层平台 `u≈-15` | 脚陷进地面 |
| 2 | 西立面正门 `u≈-30` | 脚陷进门口台阶 |
| 3 | 06 号铺前长廊 `u≈-24` | 脚陷；铺面玻璃也能穿过 |
| 4 | 下沉庭院花池 | 走进花池 |
| 5 | 西长墙 `u=-43.8` | 穿墙 |
| 6 | 西北角墙 `u=-36.45` | 穿墙 |
| 7 | 西北售货机角 `v≈17` | 脚陷 |
| 8 | 西侧木格栅 `u≈-40.8` | 穿进格栅 |
| 9 | 西侧折返坡道下方 `u≈-42, v≈7` | 从庭院穿过坡道墙进到下面 |

- **做法 1：`bvhCollider.js`**
  1. 墙体上限按 `T23` 改为 `1_800_000`。加上本任务后墙三角共 1,677,942，不截断。
  2. `_pickLowLodLimit` 在兜底循环前加一档：
     ```js
     if (/生活荟 · \d+ 号铺|^百货架|^冷藏展柜|鸿渐园 · (公共书廊|共享书廊)/.test(nm)) {
       const idx = Math.min(/鸿渐园/.test(nm) ? 2 : 3, cuts.length - 1);
       if (cuts[idx] > 0) return Math.min(indLength, cuts[idx]);
     }
     ```
  3. 负一层的栏杆和矮件按栏杆高度带处理：
     ```js
     const inRailingHeight = (maxZ >= 0.25 && minZ <= 2.15)
       || (/鸿渐园|生活荟/.test(spec.name || '') && maxZ >= -4.95 && minZ <= -2.8);
     ```
  4. 货架和冷藏柜使用小面积阈值（`effWallArea2` 的最后一个分支）：
     ```js
     : ((is1951OutdoorProp || /^百货架|^冷藏展柜/.test(spec.name || '')) ? (0.04 * 2) * (0.04 * 2) : minWallArea2);
     ```
  5. `_addSunkenCourtyardGuards`：把 `[-43.5, 10.2, -36.0, 10.2]` 拆成两段，留出坡道出口：
     ```js
     [-43.5, 10.2, -43.25, 10.2],
     [-40.98, 10.2, -36.0, 10.2],
     ```
  6. 同一方法里，在 `addRawTriangles` 之前补负一层外缘的隐形墙：
     ```js
     const basementEdge = [[-46.97, -26.31], [-11.95, -26.31], [-11.95, -14.46], [43.63, -14.46],
       [43.63, 16.44], [-11.95, 16.44], [-11.95, 19.27], [-46.97, 19.27], [-46.97, -26.31]];
     for (let i = 0; i + 1 < basementEdge.length; i++) {
       addSeg(...basementEdge[i], ...basementEdge[i + 1], -5.25, -3.0);
     }
     ```
- **做法 2：`elevation.js` 的 `stairElevation`**。第 3 段（西侧折返坡道）不动。
  - 把注释 `// 1.` 到 `// 3.` 之间的内容（原第 1、2 段）换成：
    ```js
    const underground = zRef <= -1.2;
    // 露天井口轮廓（与 1F 栏杆一致）：只有这里地面层下面是 m.lower
    const inOpenPit = (u >= -43.7 && u <= m.front && v >= -9.07 && v <= 10.26)
      || (u >= -36.45 && u <= m.top && v >= 6.3 && v <= 15.78);
    const basementFloor = () => {
      if (u > m.front - 0.566 && u < m.front + 0.048 && v > -9.07 && v < 6.3) {
        return m.lower + (m.indoor - m.lower) * clamp((u - m.front + 0.566) / 0.614, 0, 1);
      }
      if (u > -43.67 && u < m.front && v > -9.378 && v <= -8.757) {
        return m.lower + (m.indoor - m.lower) * clamp((-v - 8.757) / 0.621, 0, 1);
      }
      if (u > -36.45 && u < m.top && v >= 15.738 && v < 16.225) {
        return m.lower + (m.indoor - m.lower) * clamp((v - 15.738) / 0.487, 0, 1);
      }
      return inOpenPit ? m.lower : m.indoor;
    };

    // 三跑主阶梯与东侧入口平台（实景平台恒为 m.datum）。地下层在梯段下方/两侧时不得吸到梯面上
    // 3.25 比平台实际用到的 3.2 多留 0.05，避免边界点因浮点误差落到 0
    if (Math.abs(v - m.centre) < m.half + 0.35 && u >= m.bottom - 1.85 && u <= m.top + 3.25) {
      if (u > m.top) {
        if (!underground) return m.datum;
      } else {
        let t = m.top - u;
        let n = 0;
        for (const steps of m.flights) {
          const len = m.run * steps;
          n += clamp(t, 0, len) / m.run;
          t -= len + m.landing;
        }
        const stairZ = m.datum + ((m.lower - m.datum) * n) / m.steps;
        if (!underground || zRef >= stairZ - 1.0) return stairZ;
      }
    }
    ```
  - 把注释 `// 4.` 到末尾 `return null;` 之前的内容（原第 4、5、6 段）换成：
    ```js
    // 井口内：无论从上方跳入还是在地下起跳，都落在负一层地面
    if (inOpenPit) return underground ? basementFloor() : m.lower;

    // 楼板下的负一层（长廊、商铺、北侧檐廊、西侧过道）
    if (u >= -54.0 && u <= 46.0 && v >= -26.3 && v <= 22.0 && zRef <= -0.35) {
      return basementFloor();
    }
    ```
- **做法 3：改两条现有断言（需作者确认）**。`tests/unit/elevation.test.js` 里 `widePt`（`u=-24, v=-4`）和 `eastB1`（`u=10, v=2`）要求负一层返回 `m.lower`（-5.188）。这两点实景地面是 -4.906，旧断言固定住了脚陷 0.28 m。把它们的期望值改为 `m.indoor`。这两条原本要防的“跳回地面 z=0”仍然成立。
- **修复前后（Node 里按玩家步行逻辑实测）**：坐标都是局部 `(u, v)`，换算同 `stairElevation`。行走用 `stepWalk`、60 fps、不跑，朝目标直行最多 4 s（坡道每段 8 s）。起始 `z = -5.188`（西北角墙和 06 号铺为 `-4.906`）。

| 项目 | 现在 | 改后 |
|---|---|---|
| 楼梯顶平台 `(-14, 12.1)` 的高度（应 0.272） | 0.055 | 0.272 |
| 正门 `(-30.2, -1.5)`、06 号铺 `(-24, -1.8)`、售货机角 `(-39, 17)` 的高度（应 -4.906） | -5.188 | -4.906 |
| 南花池：`(-39, -6)` → `(-32, -6)` | 走到 `u=-32.2` | 停在 `u=-37.0` |
| 北花池：`(-39, 5.5)` → `(-32, 5.5)` | 走到 `u=-32.2` | 停在 `u=-37.7` |
| 西长墙：`(-41.5, 3)` → `(-46, 3)` | 穿到 `u=-45.9` | 停在 `u=-43.3` |
| 西北角墙：`(-39, 15)` → `(-33, 15)` | 穿到 `u=-33.1` | 停在 `u=-36.9` |
| 西侧木格栅和坡道下方：`(-38, 6)` → `(-43, 6)` | 穿到 `u=-42.9` | 停在 `u=-38.6` |
| 06 号铺玻璃：`(-25, 0)` → `(-25, -6)` | 穿到 `v=-5.9` | 停在 `v=-2.3` |
| 梯下：`(-22, 8)` → `(-22, 12)` | 抬到 `z=-1.6` | 停在 `v=9.5`，`z` 保持 -5.188 |
| 西侧折返坡道上行，依次经过 `(-37.6, 11)`、`(-40, 11.6)`、`(-40, 0)`、`(-40, -1.2)`、`(-42, -1.2)`、`(-42, 11.5)`、`(-42, 14)` | 停在 `v=9.8` | 走到 `v=13.9`，`z=0.272` |
| 楼板外可达点 | 21,322 | 0 |

  “楼板外可达点”的算法：从一层 `(-10, 12.1)` 出发，按 0.25 m 网格向八方向扩展（`moveCircle` 半径 0.32，高程用 `elevation.sample`），统计 `z < -1` 且满足任一条件的点：`u < -47.1`、`u > 43.8`、`v > 19.4`、`v < -26.5`，或 `u > -11.8` 且（`v < -14.6` 或 `v > 16.6`）。

  改后 8 间铺位、长廊、书廊、售货机和北侧檐廊仍可走到。原型上改完两条断言后 242 个单测全过。
- **验收**：
  - [ ] 新单测（用真实资产构建）：按上表逐项走一遍；楼板外无可达点；8 间铺位可达。
  - [ ] 浏览器：按 9 张截图逐个复走，第一、第三人称都看一遍。
- **待确认**：修复后从**北面**仍能走到西侧折返坡道下方（`u=-42.3`，从 `v=15` 走到 `v=4`）。模型在那里没有围挡，所以没有加墙。如果不想让人进去，需另加一道挡板。
- **未实测**：浏览器画面、相机穿插、NPC 路线；提高 LOD 档后的加载时间和帧率。

---

### T28 · 【新增 R35】21B 大门两侧穿墙进宿舍、周围建筑和地板穿模
- **依赖**：`T23`（墙体预算）、`T27`（商业街高程重写）。
- **改动文件**：`src/world/indoorManager.js`、`tests/unit`。
- **定位**：`D21B` 南正门。真实门框 `x ∈ [-1168.8, -1167.0]`，门面 `y ≈ 126.45`，地面 `z = 0.27`。
- **根因（脚本已证实）**：
  1. 门的豁免盒和触发范围过宽（`halfW = 3.6`）：`x ∈ [-1172.3, -1163.9]` 内的玻璃、柱、闸机全部没有碰撞，触发宽度 7.2 m。
  2. 进楼判定用的站点轮廓比真实外墙偏南：`x ∈ [-1182.4, -1173.6]` 贴着玻璃（没穿墙）就被 `findEnterableSiteContaining` 判进楼。
  3. 墙体预算耗尽：21B 本体没丢，门前下沉广场和生活荟全丢，下沉层向北走会穿墙进 21B。
  4. 附带地板缺陷（门西约 35 m）：一块可见的实铺地面，高程返回 -5.19，走上去会坠落。**这一条由 `T27` 修复，本任务只做回归。**
- **是否旧资产问题**：不是，墙和地面几何都在资产里，问题在运行时的门豁免、进楼轮廓、预算和高程规则。
- **做法**：
  1. `indoorManager.js` 的 `D21B` 门改为（其余字段保留原值）：
     ```js
     addDoor('main', '21B 南正门', true, -1167.9, 125.0, 0.27, 0, 0.9, {
       inX: -1167.9, inY: 127.9, inZ: 0.27,
       lineX: -1167.9, lineY: 126.45,
       enterHalfW: 0.8, outsideTol: 0.05, insideTol: 0.95,
       exemptHalfW: 0.8, exemptHalfD: 1.0,
       seamlessInPlace: true,
     });
     ```
     `spawnX`、`returnX` 仍是原值 -1168.1，在门框内，不用改。`addDoor` 透传 `exemptHalfW/D`；`registerBvhDoorExemptions` 改用 `d.exemptHalfW ?? d.halfW + 0.6` 和 `d.exemptHalfD ?? 2.0`，其他门行为不变。
  2. `FLOOR_1F_POLYGONS` 增加：
     ```js
     D21B: toPolygon([[-1210.59, 127.83], [-1125.14, 125.35], [-1124.61, 143.65], [-1210.05, 146.12]]),
     ```
     **必须同时**把 `getBuildingFloors` 里的 `d23LobbyPoly`（约 637 行）改为 `/^D23[AB]$/.test(siteId) ? FLOOR_1F_POLYGONS[siteId] : null`，否则 21B 的 1F 会变成 23 号门厅。
- **修复前后（脚本实测）**：

| 项目 | 前 | 后 |
|---|---|---|
| 南立面 540 次走入：进楼 / 其中门框外进楼 | 352 / 322 | 70 / 0 |
| 穿过可见面次数 | 139 | 18 |
| 门前无碰撞竖面，地面层 | 790 m² | 119 m²（其中 115 m² 属于 21A） |
| 门前无碰撞竖面，下沉层 | 8971 m² | 20 m² |

  剩余 18 次穿面：9 次是敞开的门扇，9 次是 `(-1183.3, 125.9)` 处一个细构件。
- **指标定义**：
  - 走入：从 `y = 121.6`、`z = 0.27` 起，朝向取 0、±0.5 rad；到达 `y ≈ 126.4` 处的目标 `x` 从 -1186 到 -1150 每 0.2 m 一个（起点 `x` = 目标 `x` − tan(朝向)×4.8）。每次走 4 s，带自动进楼逻辑，只统计终点 `z ≥ -1` 的次数（约 540）。门框外指进楼点 `x` 不在 `[-1168.85, -1166.95]`。
  - 穿面：某一帧的位移线段（脚上 0.75 m 或 1.15 m 处）与可见三角面相交的行走次数。
  - 无碰撞竖面：局部 `u ∈ [-45, 45]`、`v ∈ [-28, 21]` 内，近似竖直（`|nz| ≤ 0.65`）、面积 ≥0.14 m² 的可见面（不含人、车、植被和室内组），地面层取 `z 0.85–1.9`、下沉层取 `z -4.35–-3.3` 高度带；0.12 m 内没有碰撞三角面（或被豁免）就计入面积。
- **验收**：
  - [ ] `(-1167.9, 122)` 向北走原地进楼、不瞬移，反向能走出。
  - [ ] `x = -1171、-1180、-1165` 向北走不进楼、不穿玻璃。
  - [ ] `findEnterableSiteContaining(-1180, 126.5, 0.27)` 返回空。
  - [ ] 21B 的 1F 名称仍是“21B 女生宿舍”。
  - [ ] 下沉层 `u ∈ [-35, -17]` 向北走停在 `v ≈ 17.9`，8 间铺仍可进。
  - [ ] `u = -37.3` 从 `v = 17` 向南走，`z` 保持 0.27。
  - [ ] 回归 `campusIndex`、`collision`、`elevation`、`round2_physics`、`round7_8_fix_b1`、`round9_fix_r2`（原型上 242 个单测全过；e2e 的 `enterBuilding('D21B')` 未跑）。
- **合并验证**：`T21`、`T27`、`T29` 与本任务叠加在一起时补丁无冲突，242 个单测全过；门框外走入、西北甲板向南走、下沉层向北走三项行走检查通过。
- **未实测**：浏览器画面、第一/三人称相机穿插、运行时程序化物件、NPC 和车辆路线。
- **顺带检查**：21A 北门写法相同，推测有同类问题，实施时一并测。

---

### T29 · 【新增 R36】教室前门叠了两扇异色门，只留一扇木门
- **改动文件**：`src/world/campusRenderer.js`、`src/physics/bvhCollider.js`、新增单测。
- **根因（脚本已证实）**：
  - 12 种「教室模块」资产自带一扇**开着约 77° 的前门扇**（浅木色 `#e0c394` 或 `rgb(231,207,171)`，带观察窗和两个把手）。
  - 现有裁剪（`campusRenderer.js` 的 `/^教室模块/` 分支）只裁**闭合**的门扇，所以后门已经裁干净，前门那扇开着的留了下来。
  - 运行时的动态门（`dormAndClassroom.js` `setupTeachingCorridorDoor`，颜色 `0xc8a373`，默认半数打开，按 `F` 开关）又在同一个门洞挂了一扇，于是看到两扇不同色的门。
- **是否旧资产问题**：开着的门扇是资产里的；重复是后来加动态门时没有裁掉它造成的。
- **范围**：只处理有动态门的教学楼实例，即 `WMA–WME`（明远）、`WX1–WX4`（修远）、`WH1–WH2`（鸿远）、`WT` 共 610 间教室。
- **不能整体裁模块**：这 12 种模块还有 282 个实例在非教学楼（实验楼、致远大厦、交通馆、建筑馆、水力实验室、明德园、公路学院、艺术中心等）。那里没有动态门，一起裁会变成敞开门洞，必须保持原样。
- **做法**：动态门保留不动（含 `F` 开关和颜色）。只把教学楼实例里那扇开着的资产门扇裁掉。门框立柱和门楣不在盒内，不受影响。
  1. **按实例分两组**（`campusRenderer.js` `_addSpec`，放在过滤静态路人之后、`if (!sharedBody)` 裁剪段之前）。同一模块的几何是所有实例共用的，所以非教学楼实例要单独成批：
     ```js
     if (!sharedBody && spec.g === 'inside' && !spec.keepFrontLeaf && /^教室模块/.test(spec.name || '')) {
       this._teachingRooms ??= (this.data.rooms ?? []).filter(r => /^(W[MXH]|WT)/.test(r[0]));
       const hasDynamicDoor = t => this._teachingRooms.some(r => Math.hypot(r[3] - t[0], r[4] - t[1], r[5] - t[2]) < 0.1);
       const others = (spec.t ?? []).filter(t => !hasDynamicDoor(t));
       if (others.length && others.length === spec.t.length) {
         spec = { ...spec, keepFrontLeaf: true };
       } else if (others.length) {
         this._addSpec({ ...spec, t: others, keepFrontLeaf: true }, xyz, colors, ind);
         spec = { ...spec, t: spec.t.filter(hasDynamicDoor) };
       }
     }
     ```
     判定依据：教学楼实例的原点与 `data.rooms` 里的房间行重合（偏差 ≤ 0.001 m），非教学楼的 282 个实例没有房间行。
  2. `campusRenderer.js` 的 `/^教室模块/` 分支：在现有条件外再加一个盒，**三个顶点全在盒内**才退化。坐标必须用 `xyz + spec.c`（这批模块的 `spec.c` 在 z 上约 1.91；现有规则用的是原始 `xyz`，不要照抄）。
     ```js
     const c0 = spec.c ?? [0, 0, 0];
     const inOpenLeaf = k => {
       const x = xyz[k] + c0[0], y = xyz[k + 1] + c0[1], z = xyz[k + 2] + c0[2];
       return x >= 3.19 && x <= 4.225 && y >= -5.04 && y <= -4.70 && z >= -0.01 && z <= 2.245;
     };
     // 循环内：
     const openLeaf = inOpenLeaf(i0) && inOpenLeaf(i1) && inOpenLeaf(i2);
     if ((openLeaf && !spec.keepFrontLeaf) || (/* 现有闭合门扇条件不变 */)) { /* 退化 */ }
     ```
  3. `bvhCollider.js` 的 `isClassroomModule` 跳过段（约第 312 行）：用 `specC` 写同样的盒，`!spec.keepFrontLeaf` 且命中才 `continue`。
- **脚本结果**：12 种模块每种盒内 60 个三角面（门板 12、窗框 12、玻璃 12、把手 24；其中 1 个现行规则已裁）。走真实加载路径：610 个教学楼实例盒内没有剩余三角面，282 个非教学楼实例保持原样（59 个有效面），只多 6 个绘制批次，索引长度不变。单独改和与 `T21`、`T27`、`T28` 合并改，242 个单测都全过。
- **已知后果**：
  - 教学楼剩下的木门没有观察窗。
  - 动态门只在室内模式、当前楼层生成。从其他楼层或室外看进教学楼时，门洞是敞开的（画面未实测）。
- **验收**：
  - [ ] 新单测：用真实资产解码，教学楼实例盒内没有非退化三角面；非教学楼实例盒内三角面与改前一致；两组实例数合计 892（610 + 282）。
  - [ ] 浏览器：修远、鸿远、明远各抽几间，前后门都只有一扇同色木门，`F` 能开关，开门后能走进、关门后挡住；实验楼、致远大厦抽查门没有变化（未实测）。
- **待确认**：门的颜色。默认保留现在的动态门色 `0xc8a373`；如果想用模型原来的浅色，把 `SHARED_DOOR_LEAF_MAT` 改为 `0xe0c394`（这个材质只用于教室门）。

---

- **Stage 2 门禁**：完成第 0.1 节的构建、单测及三个本地入口验收后进入 Stage 3。

---

# Stage 3 · 核心物理坡道 GTA 飞跃 & 汽车第一人称跟车视角

### T11 · 汽车试验场东西双侧物理坡道 + 分人称飞跃镜头 + 空中无敌（落地智能出障退出）+ 卡死 3s 按 R 复位
- **对应配图**：![图05-需求06-汽车试验场高速环道与阶梯草坡待升级物理坡道](./微调修复与优化/图05-需求06-汽车试验场高速环道与阶梯草坡待升级物理坡道.png)
- **改动文件**：`src/world/elevation.js`、`src/physics/bvhCollider.js`、`src/physics/movement.js`、`src/entities/vehicleManager.js`、`src/entities/shuttleManager.js`、`src/entities/vehicleCatalog.js`、`src/camera/cameraController.js`、`src/main.js`、`src/ui/hud.js`。
- **实测几何依据**：`[579] 汽车试验场 · 双向变坡高速环道`（`g: 'sport'`）覆盖 `x ∈ [-721.6, 407.4], y ∈ [181.6, 432.6], z ∈ [0.07, 6.35]`，包含**东侧弯道坡道（`x ∈ [200, 407.4]`，紧邻 1951 商业街）**与**西侧对称弯道坡道（`x ∈ [-721.6, -501]`）**，外沿为 3–4 级阶梯草坡与护栏。
- **精确执行方案**：
  1. **双向平滑物理坡道建模（【P0 纠偏：BVH 整项免进 `wallOut` + 扩展 `inProvingZone`】）**：
     - **【P0 纠偏】** 实测解码 `[579]`：`bvhCollider.js:200` 仅取 `cuts[0]`，其中原以为要滤的深灰护栏 `rgb(123,131,133)` 全在 `cuts[1..5]` 为 0 面，真正挡车的全是 `cuts[0]` 内 **934 个阶梯草坡竖坎与坡顶混凝土挡沿**（`rgb(109,128,64)`、`rgb(216,211,198)`、`rgb(159,157,148)`）！因此在 `bvhCollider.js` 中对 `isProvingTrack`（`[579]`）**仅收录路面/草坡至 `floorOut`，完全不推入 `wallOut`**（`[579]` 为独立环道构件，0 影响任何平地建筑或护栏）；
     - **【P0 纠偏】** 将 `src/world/elevation.js:264`【修改 R14：行号已更新】现有漏掉东西弯道的 `inProvingZone`（原 `[-680, 120]`）扩展覆盖全环道 **`x >= -725 && x <= 412 && y >= 178 && y <= 436`**，并新增 `testTrackRampElevation(x, y, zRef)` 对东西两侧弯道倾角路面及外沿阶梯草坡做连续平滑斜面拟合/滤波采样，同时输出局部坡度 `(slopeX, slopeY, slopePitch)`。
  2. **四类载具（自行车/电动车/小白车/汽车）统一 3D 坡道抛物线物理 + 三正交无敌解耦（【P0 根治小白与无敌车爬不上坡】）**：
     - **【P0 正交状态拆分】** 彻底解耦为 3 个独立标志，落地/出障**只清 `stuntInvincible`**，绝不误关玩家的手动 `X` 键无敌或小白默认无敌：
       1. `manualCarInvincible`（即原 `app.carInvincible`，仅 `KeyX` / 右下角按钮控制）；
       2. `shuttleDefaultInvincible`（小白通勤车默认 `true`）；
       3. `stuntInvincible`（4 类载具通用空中 + 出障保护态）。
     - **【P0 重构 `stepCar`（服务汽车 + 被抢小白）与 `stepBike`（服务单车 + 电动车）】**：
       - 为 `createCarState` 与 `stepCar` 补齐缺失的 `vz`、`onGround`、`airborne`、`pitch`、`rampLaunchSpeed` 字段，并在 `main.js:2656, 2727` 同步写入 `app.player.vz = app.carState.vz; app.player.onGround = app.carState.onGround;`（删除原硬编码 `vz = 0; onGround = true`）；
       - **移除 `movement.js:685-702` 的无敌早退与 `groundBaseZ <= 0.55` 截断**！水平推进是否走 `moveAgainstCollision` 由 `skipHorizontalCollision = manualInvincible || shuttleDefaultInvincible || stuntInvincible` 控制；**垂向高程、坡道起飞、重力抛物线 `vz`、落地检测与平滑 `pitch` 对无敌与非无敌统一执行绝不早退**！
       - **无敌贴地 vs 坡道双护栏**：仅当 `skipHorizontalCollision && !inProvingRamp && inBuildingOrWater`（穿越普通建筑如逸夫图书馆）时才平滑趋近 `targetZ = 0.08` 抑制爬楼顶（守住 `round7_8_fix_b3.test.js:197` 与 `round9_fix_r1.test.js:20,222` 全绿）；在坡道区强制 `state.z >= rampZ`，确保车辆永远正常沿坡道驶入与冲出，绝不穿进草坡内部！
       - **Shift 冲刺 vs 普通模式真实拉开差距**：高速越过坡顶/断崖（`groundZ` 骤降 `> 0.45m` 且 `speed >= launchMinSpeed`）时保留 `(vx, vy)` 并赋予 `vz = clamp(speed * sin(effectivePitch) * gain + baseLift, minVz, maxVz)`，抛物线飞行距离 `shiftDist >= normalDist * 1.35` 且最高点明显更高。
         - **【新增 R14】** 起飞距离与速度和滞空时间成正比。若 `baseLift` 占主导或 `maxVz` 在正常车速就封顶，Shift 与普通的距离比会退回车速比（汽车约 1.27、单车约 1.28），达不到 1.35。约束：`baseLift` 取小值，`maxVz` 在各车型 Shift 极速下不封顶，常量写进一处，单测按 4 类载具分别断言。
  3. **四类载具与第一人称座舱 `pitch` 全链路同步（【P0 防冲坡穿模/抽搐】）**：
     - `stepBike` / `stepCar` 统一输出平滑 `state.pitch`（贴坡取坡面梯度，空中取限幅 `clamp(atan2(vz, max(abs(speed), 6)), -0.45, 0.42)`）；
     - `vehicleManager.syncActive`（`:746-759`）对 `bike`/`ebike` 透传 `state.pitch`，对腾空 `car` 直接使用 `state.pitch`（不再在空中做 4 点地面采样导致车身掰平抽搐）；
     - `shuttleManager.syncHijackedBus`（`:909`）透传 `carState.pitch` 至 `setPose` 第 7 参数，并在 `computeShuttleSeatWorldPose` 纳入 `bus.pitch` 旋转补偿（防小白飞跃时司机与 6 名乘客穿出车顶/地板）；
     - `FirstPersonCockpitRig.update`（`vehicleCatalog.js:652-676`）新增 `pitch`、`lean`、`eyeZ` 参数，以 `rotation.set(pitch, lean, -heading, 'ZXY')` 对齐车身姿态并与相机平滑眼位同步（限幅 `[-0.48, +0.42]`）。
  4. **冲坡视角分流 + 完整生命周期清理**：
     - **第三人称冲出**：触发 `controller.startRampStuntCam({ target, velocity, heading })` 侧前 `35°–50°` 低仰角特写（动态 FOV `53° → 64°` + 局部物理/运镜轻慢放 `stuntTimeScale ≈ 0.65` 约 `0.8–1.2s`，严禁拖慢校园时钟与小白环线），落地平滑回正；
     - **第一人称冲出**：始终**保持第一人称**，依托上述座舱 `pitch/eyeZ` 同步与安全限幅，与 `T12` 完全兼容；
     - **【P1 生命周期闭环】** 在 `exitCurrentVehicle`、`toggleFirstPerson`、`handleNpcReclaimVehicle`、打开任意弹窗、`teleportTo` 全部统一调用 `controller.cancelRampStuntCam()` 并复位 `stuntTimeScale = 1`，杜绝卡死特写机位或永久慢放。
  5. **空中全程无敌 + 落地智能出障退出（多圆脚印判定 + 空中跳车保护）**：
     - **【修改 R14】** 仅当离坡时 `speed >= launchMinSpeed` 才置 `stuntInvincible = true`（HUD 显示 `⚡ 腾空无敌`），低速滑下台阶或路沿不给无敌；
     - **落地瞬间**：调用泛化的多圆脚印检测 **`isVehicleFootprintBlocked(state, footprints)`**（检查 `building`/`water`/3D BVH，绝不只查中心点防车头插墙！）：
       - 落回开阔空地/马路（脚印无障碍）→ **立即置 `stuntInvincible = false`** 恢复真实碰撞手感；
       - 落点仍有部分脚印在墙体/建筑/水域内 → 自动进入**出障保护态**（最长 `1.5s`，离开障碍瞬间立刻退出；超时仍受阻则自动平滑脱困至最近安全路面）；
     - **空中/障碍内按 `F` 跳车保护**：`main.js:1344` 的 `exitingInHazard` 扩展覆盖 `app.stuntInvincible || !vehState.onGround`，空中或障碍内跳车立即安全落回最近地面并回收车辆（绝不留下半空无重力滑行车）。
  6. **车辆防卡死 + 卡住 `≥ 3.0s` 提示按 `R` 复位（防误触 U-20 原地打方向 & 避让顶部浮条）**：
     - 碰撞/落地后自动清理 `NaN/Infinity`、多圆推离死角；
     - **严格卡死看门狗**：仅限**玩家主动驾驶态**（明确排除乘客观光小白 `app.vehicleKind === 'shuttle' && !app.drivingShuttle`）：仅当**持续输入油门 `Math.abs(input.forward) > 0.1` 连续 `>= 3.0s` 且位移 `< 0.35m`、速度 `< 0.4 m/s`**（或非起跳态异常嵌墙/悬空卡滞 `>= 3.0s`）时才置 `vehicleStuck = true`——**单纯停车或按 `A/D` 原地打方向（U-20）绝不误触发！**
     - 提示胶囊 **`车辆似乎卡住了 · 按 R 复位至最近安全地面`** 放置于中下方（`bottom: 102px`，**置于 `#hud` 外**避免隐藏指针屏蔽点击且彻底避开顶部提示条/录屏条），正常行驶位移 `>= 0.8m` 或速度 `>= 1.2 m/s` 自动消除；
     - **`KeyR` 零冲突分流**：`vehicleStuck === false` 维持响铃/按喇叭；`vehicleStuck === true` 按 `R`（或点击胶囊）执行 `rescueStuckVehicle()`，按载具安全半径（单车/电驴 `1.0m`、汽车 `2.0m`、小白 `2.4m`）调用 `collision.findNearestSafeGround(x, y, safeR, { allowOutsideBoundary: true })`（**必须透传 `allowOutsideBoundary: true`**，防止高速冲出试验场北/西围墙落到校外后复位失败或被拉回几十米外校内！），贴地复位并清零速度/倾角/`stuntInvincible`；同时将 **`汽车试验场 · 高速环道坡道`** 注入 `campusIndex.js` 的 `searchItems`（传送落点放在东侧坡道入口前空地，方便玩家搜「试验场 / 坡道」一键直达体验）。
- **验收**：
  - [ ] 4 类载具在东/西两侧坡道均能顺畅上坡、弯道行驶、高速冲出，0 护栏卡阻、0 阶梯卡轮、0 穿进坡道内部。
  - [ ] 物理单测定量验证普通模式 vs Shift 模式的腾空高度与飞跃距离差异显著。
  - [ ] **第三人称**冲出触发 GTA 侧前特写并落地平滑回正；**第一人称**冲出始终保持第一人称，座舱/车壳/俯仰零闪烁零穿模。
  - [ ] 空中全程无敌，落回正常空地瞬间立即退出无敌；若落点在建筑/障碍内自动出障脱困不卡死；模拟卡死持续 3s 自动弹出按 `R` 复位提示，按 `R` 瞬间安全复位至最近地面，未卡死时按 `R` 仍正常响铃/按喇叭。

---

### T12 · 汽车 & 小白代班司机第一人称默认始终朝前跟随车头 + 按住鼠标左键拖动环视 + 玩家提示
- **改动文件**：`src/camera/cameraController.js`、`src/main.js`、`src/ui/hud.js`。
- **覆盖范围（终审定调）**：**汽车（`app.vehicleKind === 'car'`）+ 小白通勤车代班司机（`app.vehicleKind === 'shuttle' && app.drivingShuttle`）**统一采用本规则（同属方向盘座舱 `stepCar` + `FirstPersonCockpitRig`）；自行车/电动车保持自由移动鼠标环视。
- **精确执行方案**：
  1. **状态与归中**：
     - 定义统一判定 `isCabinFirstPerson = (app.vehicleKind === 'car' || (app.vehicleKind === 'shuttle' && Boolean(app.drivingShuttle))) && controller.viewMode === 'first'`；
     - 在 `CameraController` 新增座舱第一人称相对视角偏移 `carFpYawOffset = 0`、`carFpPitchOffset = 0` 与 `carFpDragging = false`；
     - 只要触发「第一人称下上汽车/接管小白」或「驾驶期间按 `V`/滚轮切入第一人称」，立即执行 `controller.resetCarFirstPersonLook(app.carState.heading)`：偏移归零、`pitch = -0.04`（平视前方风挡），相机 `yaw` 严格对齐 `carState.heading`。
  2. **始终跟随车头 + 统一拦截双指针状态机（防 `canvas` vs `document` 互搏抖动，兼容 `T00` Pointer Lock）**：
     - **【P1 统一接管】** 在 `CameraController` 内部统一判断 `isCabinFirstPerson`（同时覆盖 Pointer Lock `movementX/Y` + `lockedLeftBtnDown`、显示指针 `canvas pointermove` → `rotateBy`、隐藏指针未锁 `document pointermove` → `rotateFreeLook` 及键盘 `rotateKeys`）：
       - 未处于 `carFpDragging` 时，忽略全部无按键鼠标移动，避免微碰鼠标拐歪视角或与跟车回正互搏抖动；
       - 在 `canvas` `pointerdown`（`e.button === 0`，无论当前 Pointer Lock、隐藏还是显示指针）进入 `carFpDragging = true`，拖动时仅累加 `carFpYawOffset`（限幅 `±135°`）与 `carFpPitchOffset`（`[-0.45, +0.42]`）；
       - `pointerup` / `pointercancel` 调用 `endCarFpDrag()` 将 `carFpDragging = false`，启动平滑阻尼回正至 `0`；
       - 在 `clearInputState`、`setCursorVisible`、`exitCurrentVehicle`、`toggleFirstPerson` 及**滚轮拉近自动切入 1P（`main.js:2539`）** 处统一调用状态重置/同步与提示，防止卡死在偏移态；
     - 在 `CameraController.update()` 中，处于座舱第一人称时始终以 `this.yaw = ctx.vehicleHeading + this.carFpYawOffset` 刚性对齐车头朝向。
  3. **玩家提示（统一汽车与小白 `vh-sub` 避免每帧覆写 + 守 `round3_controls.test.js:198`）**：
     - 抽取共用辅助函数 `getCarHudSub(isFirstPerson)` 与小白代班司机 1P 副标题（分别统一 `main.js:1005,1281,2669,2741`），汽车 1P 显示 `按住左键环视 · <kbd>F</kbd> 下车 · <kbd>Shift</kbd> 加速 · <kbd>R</kbd> 喇叭 · <kbd>X</kbd> 无敌`，小白代班 1P 同步加入 `按住左键环视`（严格不使用被 `round3_controls.test.js:198` 禁止的旧字样）；
     - 切入或上车进入汽车/小白第一人称时弹一次简洁轻提示（`第一人称驾驶：视角默认朝前跟随，按住鼠标左键可拖动环视四周`）。
- **验收**：第一人称上汽车/接管小白或车上切第一人称后，不按鼠标时无论怎么转向、甩尾，视野始终稳稳朝向车正前方；按住鼠标左键可顺滑 360°/±135° 环视四周，松手平滑回正；单车/电动车仍自由鼠标环视。

---

### T12b · 【修改 R27】开车撞行人：撞开动作、减速上限、NPC 盯人开骂、回到原路线
- **本节按 R27 整节重写**：并入本轮第 2 项需求（减速上限、60% 触发说话与盯人、随身份和场景变化的台词、回到原轨迹、连续冲撞），并修正原节中查实有误的写法。
- **改动文件**：`src/physics/collision.js`、`src/physics/movement.js`、`src/entities/stylizedCharacter.js`、`src/entities/npcManager.js`、`src/entities/npcDialogues.js`、`src/entities/teleportBeam.js`、`src/entities/vehicleManager.js`、`src/ui/settingsModal.js`、`index.html`、`src/main.js`、`tests/unit/round9_fix_r1.test.js`、新增单测。
- **现状（Node 中实跑 `stepCar` + `NpcManager`）**：
  - `movement.js:705` 传 `solidActors: true`，行人等于实心墙。正撞时 `movement.js:719` 直接 `state.speed = 0`；偏撞乘 `max(0.25, …)`。静止行人能把汽车顶住 18 s 以上。
  - 自行车、电动车同样硬停（`movement.js:587-591`），连撞 10 人最低速只剩约 1%。
  - 行人碰撞不看高度：地面车辆会撞到 `z ≈ -5.2 m` 下沉广场里的 NPC。

#### 1. 哪些 NPC 会被撞开
- 白名单 `knockable(a)`：不是 `seated`、`hijacked`、`ridingBus`、`boardingBus`；不处于 `knockReact.phase === 'fly'`，也不在撞后 1.2 s 免疫期内（起身、盯人、走回阶段可以再撞）；`behavior` 不属于 `cycle`、`drive_car`、`riding_shuttle`、`boarding_shuttle`、`yanked`、`reclaiming`、`chase_hijacker`、`exhausted`；没有 `bikeMesh`、`carMesh`；**且 `|a.z − car.z| <= 1.6`**。
- 处于 `fly` 或免疫期的 NPC 对车辆透明：不阻挡、不减速、不进 `hitActors`。不这样做，他会退回成实心墙。
- 小白车额外豁免距 `SHUTTLE_STOPS` 小于 5.5 m 的候车同学。
- 骑行 NPC、汽车 NPC、抢车演出者、坐姿和室内 NPC 保持现有硬碰撞或不参与。
- 触发速度 `|speed| >= 2.2 m/s`（含倒车）；低于它只轻推开，不减速、不说话。

#### 2. 车辆减速与上限（非无敌态）
用"临时速度上限"实现。只记账不钳制没有用：按住油门约 0.07 s 就把扣掉的速度补回来。

| 参数 | 汽车 | 电动车 | 自行车 |
|---|---|---|---|
| 单次减速 | 10% | 14% | 18% |
| 同一帧撞到 n 人 | 单次值 + (n−1)×单次值一半 | 同左 | 同左 |
| 累计上限 | **25%** | 30% | 35% |
| 保持 / 恢复 | 0.35 s 后按 1.0 s 线性清零 | 同左 | 同左 |

- 实现：车辆状态增加 `knockDebt`、`knockHold`、`knockRefSpeed`。命中时 `debt = min(上限, debt + d)` 并记下参考速度（距上次命中不足 4 s 时取新旧较大值，避免层层打折）；每帧步进后钳制 `|speed| <= max(参考速度 × (1 − debt), min(参考速度, 5.7))`。
- 下限 5.7 m/s 是为了不低于 `HIJACK_RECLAIM_MAX_SPEED = 5.5`，否则抢来的车撞几个人就会被原车主追回。
- 汽车参数已在脚本里验证：3 人同帧、10 人间距 2–8 m、30 和 60 fps 下最低速都是 75%，撞完约 0.8–1.2 s 恢复到 95%。**电动车和自行车两列是推荐值，未仿真，实现后按同样方法验证。**
- **无敌态**（手动 `X`、小白车默认）：0 减速、`wallHit = false`、`actorHit = false`、`hitActors = []`、0 位置推回。被撞者放进**新字段 `state.knockedActors`**，由 `main.js` 交给 `onCarKnockNpc()`。这样 `round9_fix_r1.test.js` 和 `round7_8_fix_b3.test.js` 的无敌契约原样成立。
- **空中无敌（`stuntInvincible`）**：不撞开、不减速。
- **可撞开的行人必须退出硬停响应**（只加速度上限，车照样停死）：给 `moveAgainstCollision` 加选项 `actorMode(a)`，返回 `'block'`（现状）、`'knock'`（只记入 `hitActors`，不推回车辆、不置 `hit` / `actorHit`、不计入法线，改在 `collision.js:601-632`）或 `'ignore'`。只有车辆步进传它，步行不变。否则法线里仍含行人，`movement.js:719`（汽车）和单车、电动车的对应分支（约 `:587-591`）照样削速。
- **无敌分支要单独查行人**（本项在 `T11` 之后做）：`T11` 改出的 `skipHorizontalCollision` 路径不走 `moveAgainstCollision`。在那里用 `dynamicActorsProvider` 加车辆各碰撞圆做一次重叠查询：`manualCarInvincible` 或 `shuttleDefaultInvincible` 时把 `knockable` 行人写入 `knockedActors`，`stuntInvincible` 时不查询。`knockedActors` 每帧步进开头清空。
- 建筑、水体、树干、静止车辆的碰撞完全不变。
- `moveMultiCircle` 对 `hitActors` 按 actor 引用去重，单帧上限 8（现在的 `< 4` 判断后仍用展开追加，可能重复和超限）。

#### 3. 被撞 NPC 的状态机（`npc.knockReact`，不改 `npc.behavior`）

| 阶段 | 时长 | 做什么 | 下一步 |
|---|---|---|---|
| `fly` | 0–0.55 s | 按车速向侧前方弹开 2.4–4.2 m（单车/电动车 0.8–1.6 m）；躯干后仰、双臂挥舞、小跳 0.36 m | `getup` |
| `getup` | 至 1.65 s | 站稳、弯腰扶腰、拍灰（`activityPose = 'knocked_aside'`） | 60% `react`，40% `return` |
| `react` | 3.5 ± 0.5 s | 身体和头转向玩家并盯着看，弹出台词气泡 | `return` |
| `return` | 最多 6 s | 走回原轨迹继续原活动；超时直接归位 | 结束 |

- **60% 用洗牌袋**（每 5 次恰好 3 次开口），使用独立随机种子，不要用 `npcManager` 的共享 `rng`（它决定人口分布）。脚本抽 20 万次为 60.00%。
- **连续冲撞同一人**：撞后 1.2 s 免疫；免疫过后再撞重新进入 `fly`，固定说二次台词（如「又来？！你是故意的吧！」），不重新抽签。
- **连续冲撞多人**：每个 NPC 独立状态机；同屏气泡最多 2 个，被撞气泡优先级最高；同时处于 `knockReact` 的上限 12。
- **击退位移**逐帧走 `collision.moveCircle(['building','water'])`，并用 `npcNavigation.js` 的 `isOutdoorPointForbidden` 校验，防止撞进墙、水里或下沉广场。高度抛物线只写 `root.position.z`（室外每帧会用 `elevation.sample` 覆盖 `npc.z`）。
- **原节的"加进 `isSpecialState`"不够**（它在约 `npcManager.js:2766`，原写 `:2706` 有误）：远景分支在它之前就 `continue` 并可能把跟随者瞬移到队长身边。`knockReact` 的推进要放在 LOD 分支之前。`fly` 期间加入 `_shouldSkipDynamicObstacle`。
- **打断处理**：进楼隐藏室外人群、时段切换（`_onSchedulePhaseChange`）、小白征召时，立即落地结算并回到原状态。队长在 `react` 时用保存的朝向固定队形，避免队员绕圈；队员被撞时队长最多等 4 s。
- 结束时清零 `_blockedTime`、`_detourTimer`、`_crowdTurn`、`yieldState`、`waveTimer`、`targetLookYaw`，以及 `T21` 看门狗的 `_goalX = null`、`_noProgress = 0`，恢复路线索引和行程阶段。

#### 4. 台词
- 在 `npcDialogues.js` 新增 `CAR_KNOCK_LINES`（人设 → 尺度 → 情绪），不改 `PERSONA_TYPES`（保持 12 项）和 `BUMP_LINES`。
- 情绪四类：喊疼、骂人、惊吓、抱怨。撞得猛优先喊疼和惊吓。场景叠加按**被撞时的坐标**调用 `classifyDialogueTopic`（食堂、湖边、教学区、宿舍、图书馆、操场、桥上、商业街）。
- 尺度两档：**默认文明用语**；设置页新增「NPC 粗口」开关（默认关，`localStorage` 记忆），打开后用轻度粗口池，上限为「我靠」「有病吧」「眼瞎啊」，不涉及家人、地域、歧视和性。
- 示例（文明 / 轻度）：大一「哎哟我腿！下周还要跑体测呢！」/「我靠！校内限速 30 啊兄弟！」；老师「这位同学，这就是校园为什么要限速。」；留学生「Oh my god！差点撞到我！」
- 去重：每个 NPC 记已说过的句子，全局记最近 24 条。

#### 5. 特效与音效
- `teleportBeam.js` 没有现成的对象池（`spawnJumpBurst` 每次新建），新增 `spawnKnockImpact()` 并自建上限 6 的复用池。
- `vehicleManager.js` 新增 `playNpcKnockSound()`，单独做 280 ms 节流。
- 镜头微震 `controller.addBump(0.24–0.38)`。
- 气泡在撞后 0.15 s 出现，持续 2.5–3 s。现有气泡候选要求距离小于 7.5 m（`npcManager.js:3016` 附近），车速快时看不见，需把被撞 NPC 加入 28 m 内候选。

#### 6. 单测与验收
- `round9_fix_r1.test.js:235-248` 断言行人把汽车顶停（`carNpc.y < 10.5`），改为断言撞行人产生 `hitActors` 和有限减速、建筑仍刚性拦截。
- [ ] 连撞 10、20 人（间距 0.5–8 m，30/60 fps），任意帧速度不低于参考速度的 75%，且抢来的车不低于 5.5 m/s。
- [ ] 同帧 3 人，减速不超过 20%。
- [ ] 无敌车和小白车速度不变，行人仍被撞开。
- [ ] `z = -5.2` 的行人不被地面车撞到。
- [ ] 洗牌袋 1000 次，开口比例 57%–63%。
- [ ] 状态机走完 `fly → getup → react → return`，位置、朝向、路线、行程恢复；反应期内再撞、进楼、时段切换都不冻结、不悬空。
- [ ] 文明模式取不到轻度池里的任何词。
- [ ] 浏览器：动作自然、盯人时能看到气泡、不穿墙入水（审查未实测画面）。

---

### T12c · 修复骑电动车长按 Shift 松开后右下角一直显示「冲刺中」（根治全载具 Shift 粘滞）
- **改动文件**：`src/main.js`、`src/ui/hud.js`、`src/physics/movement.js`。
- **已查明三重叠加根因**：
  1. **`main.js:451-459` `syncShiftFromEvent(e)` 漏清 `keys` 集合**：长按 Shift 期间一旦受 Windows/macOS 输入法切换、系统粘滞键或 `keyup` 丢失影响，`ShiftLeft`/`ShiftRight` 的 `keyup` 缺失；后续移动鼠标/按键传来 `e.shiftKey === false` 时，代码只把 `shiftHeld = false`，**却未调用 `keys.delete('ShiftLeft'); keys.delete('ShiftRight');`**，而 `main.js:2431` 写着 `const run = shiftHeld || keys.has('ShiftLeft') || keys.has('ShiftRight') || doubleTapSprint;`，导致 `keys.has('ShiftLeft')` 永久卡死为 `true`！
  2. **`doubleTapSprint` 未在松开 Shift 时复位且污染载具态**：连按两次 `W` 触发 `doubleTapSprint = true` 后，骑电动车（`EBIKE_ACCEL = 24.0` 极快、`cruiseSpeed = maxSpeed * 0.78` 极易触发 `boosting`）期间即便显式按下再松开 `Shift`，只要 `W` 还按着 `doubleTapSprint` 就永远不清除，右下角死锁显示 `⚡ 冲刺中`；
  3. **`hud.js:480-488` `updateVehicleHUD(null)` 漏清 `boosting` 缓存与样式**：下车时未清空 `this._vhCache.boosting = null`、未移除 `.is-boosting`、未隐藏 `#vh-boost-badge`。
- **精确执行步骤**：
  1. **加固 `syncShiftFromEvent(e)` + 兼容双 Shift 并发 + 补齐默认隐藏指针态校准（`src/main.js:451-459, 2482`）**：
     - 收到 `ShiftLeft`/`ShiftRight` 的 `keyup` 时：先 `keys.delete(e.code)`；若 `e.shiftKey === false`（或另一侧也不在 `keys` 中）则彻底 **`shiftHeld = false; keys.delete('ShiftLeft'); keys.delete('ShiftRight'); doubleTapSprint = false;`**（若玩家同时按住左右 Shift 仅松一侧且 `e.shiftKey === true`、另一侧仍在 `keys` 中，则保持 `shiftHeld = true` 防误关！）；
     - 收到任意其他键鼠事件且 `e.shiftKey === false` 时，**同步清除 `shiftHeld = false; keys.delete('ShiftLeft'); keys.delete('ShiftRight');`**；
     - **【P1 补漏默认模式自愈】** 在默认隐藏指针态走的 **`document.addEventListener('pointermove', ...)`（`main.js:2482`）开头补调用 `syncShiftFromEvent(e)`**，确保即使输入法吞掉 Shift `keyup`，轻微动一下鼠标也能当帧自愈！
  2. **载具态输入解耦与上下车清态（`src/main.js:607, 1340, 2424-2435`）**：
     - 步行/飞行态继续保留双击 `W` 冲刺（`doubleTapSprint`）；
     - **所有载具骑乘/驾驶态（`Boolean(app.vehicleKind)`，涵盖全部 10 款电动车、7MA 单车、汽车、小白车）**：`run` 仅取 **`shiftHeld`**（不受 `doubleTapSprint` 误锁且已核实全仓无单测依赖载具双击冲刺），并在 `prepareForVehicleMount()`（`L607`）与 `exitCurrentVehicle()` 同步清 `doubleTapSprint = false`！
  3. **失焦清态与 HUD 缓存收口**：
     - 核查 `window` `blur` 与 `document` `visibilitychange` 均调用 `clearInputState()`；
     - 在 `src/ui/hud.js:480-488` `updateVehicleHUD(null)` 中补齐：`this._vhCache.boosting = null; this.vehicleHud.classList.remove('is-boosting'); const badge = this.$('vh-boost-badge'); if (badge) badge.hidden = true;`。
- **验收**：骑任意款电动单车（含雅迪/爱玛/小牛/九号/极核等全 10 款），长按 `Shift` + `W` 冲刺 5 秒以上后松开 `Shift`（无论是否继续按着 `W`、无论是否连按过两次 `W`、无论输入法状态如何），右下角 `⚡ 冲刺中` 徽章**立刻同帧消失**且速度平滑回落至正常巡航速度；单车/汽车/小白同步回归正常。

---

### T12d · 优化全校 33 款品牌车 3D 阶梯物理模型（支持真实跳跃登车、沿风挡上车顶与飞行降落车顶）
- **改动文件**：`src/entities/vehicleCatalog.js`、`src/entities/vehicleManager.js`、`src/physics/collision.js`、`src/world/elevation.js`、`src/physics/movement.js`、`src/main.js`。**【修改 R16】** `elevation.js` 不再需要改动（见第 3 步）。
- **已查明双重根因**：
  1. **`collision.js:527-542` 无限高 2D OBB 空气柱**：`vehicleManager.js:101` 为 33 款品牌车注册的 `setObbObstacle` 不含高度（Z）维度，相当于从 `z = -∞` 到 `+∞` 的无限高实心方柱——人物起跳或飞行降落到车上方时会被 `resolveCircleVsObb` 瞬间水平推下车；
  2. **`elevation.js` 无品牌车可行走表面**：替代原版车后 `createMergedStaticCarMesh` 仅挂了渲染网格、未向 `elevation.js` 提供引擎盖/风挡/车顶/后备箱高度，即使不被推开也会直接穿车掉回地面 `z = 0`。
- **精确执行方案（基于 `ARCHETYPE_DIMS` 8 大构型的纯解析 2 层阶梯 + 前后风挡斜坡模型，零 BVH 膨胀、零 DrawCall 增长，自动覆盖静态停放车 & 临时停放活态车）**：
  1. **8 大构型真实 3D 阶梯车身轮廓（`vehicleCatalog.js` & `vehicleManager.js`）**：
     - 复用 `ARCHETYPE_DIMS`（`supercar`、`sport_coupe`、`luxury_sedan`、`mainstream_sedan`、`flagship_suv`、`coupe_suv`、`luxury_mpv`、`compact_ev`）导出 `getCar3dProfile(spec, baseZ = 0, scale = 1)`：
       - **下层车身（引擎盖 + 车尾箱）**：`halfW = w * 0.5 * scale`, `halfL = l * 0.5 * scale`, 顶面高度 **`lowerTopZ = baseZ + (groundClear + lowerH) * scale`**（超跑 `~0.58m`、轿车 `~0.69m`、SUV/MPV `~0.86–0.90m`，人物单跳最大高度 `1.11m` 轻松跃上引擎盖/后备箱！）；
       - **上层座舱车顶**：`cabHalfW = cabW * 0.5 * scale`, `cabMinY = (cabY - cabL * 0.5) * scale`, `cabMaxY = (cabY + cabL * 0.5) * scale`, 顶面高度 **`roofTopZ = baseZ + (groundClear + lowerH + cabH) * scale`**（超跑 `~1.02m`、轿车 `~1.23m`、SUV `~1.62m`、MPV `~1.66m`）；
       - **前后挡风玻璃斜坡过渡**：在座舱前后沿各 `slopeLen = 0.36 * scale` 区间内将表面高度由 `lowerTopZ` 线性过渡至 `roofTopZ`，实现「跳上引擎盖 → 踩着前风挡斜面走上车顶 → 从后备箱走下地面」的真实世界脚感！**【新增 R16】** 斜坡高度只在座舱宽度内（`|lx| <= cabHalfW`）返回。
     - 在 `vehicleManager.js` 初始注册静态停放品牌车（`L101`）及 `_syncParkedObstacle` 临时停放活态车（`parkedLive`）调用 `setObbObstacle` 时同步传入 `profile3d` 元数据（上车/归位禁用 OBB 时同步失效）。
  2. **3D 高度感知阶梯 OBB 碰撞 + 解析表面高度查询（`collision.js`）**：
     - 在 `resolvePoint()`（`L527`）命中带 `obs.profile3d` 的 `obb` 时：
       - **车辆行驶态隔离**：`stepCar`/`stepBike` 传入 `fullHeightVehicleObb: true`，仍按完整全高下层 OBB 碰撞（严防开车/骑车爬到别的车顶上，保持车-车与 NPC 避车 100% 严密）；
       - **玩家步行/跳跃/飞行态（`!options.fullHeightVehicleObb`）**：
         * `footZ >= obs.profile3d.roofTopZ - 0.14` → **跳过水平 OBB**（车顶自由走动、起跳、降落）；
         * `footZ >= obs.profile3d.lowerTopZ - 0.14` 且 `< roofTopZ - 0.14` → **跳过下层车身 OBB；【修改 R16】上层座舱只挡左右两侧（沿车身局部 x 方向推出），前后方向不做水平阻挡，高度交给风挡斜坡采样**。原写法「对扣除风挡段的座舱内缩区做碰撞」实际走不上去：斜坡长 `0.36 m`、人物半径 `0.32 m`，上坡约 4 cm 就被挡住。
         * `footZ < obs.profile3d.lowerTopZ - 0.14` → 完整碰撞下层车身 OBB（地面严密防穿车体）。
     - 新增高性能解析采样方法（**【修改 R16】** 仅供玩家步行与飞行使用） **`collision.sampleVehicleDeckHeight(x, y, zRef)`**（直接查现有 OBB 空间索引，耗时 `< 0.005ms`）：将世界坐标 `(x, y)` 旋入每辆已启用 `profile3d` 车辆的局部 `(lx, ly)`，命中引擎盖返回 `lowerTopZ`、命中风挡斜坡返回线性插值高度、命中车顶返回 `roofTopZ`、未命中返回 `null`。
  3. **高程对接、飞行平稳落车顶 & 车顶自由走下（`elevation.js`、`movement.js`、`main.js`）**：
     - **【修改 R16】车面高度不叠加进 `elevation.sample`**（替换原 `attachVehicleDeckSampler` 方案）：`elevation.sample` 同时供小白车、NPC、车辆四点贴地等使用，叠加后低矮车（超跑引擎盖约 `0.58 m`）会被 NPC 和车辆踩上去。改为把 `collision.sampleVehicleDeckHeight` 只作为可选采样器传给玩家的 `stepWalk`（写法参照现有 `rooftopFloorSampler`，`main.js:2816`、`movement.js:286-287`）与飞行下降分支，当 `deckZ <= footZ + max(0.55, stepUp)` 时取 `Math.max(best, deckZ)`。
     - **飞行降落车顶**：`movement.js:304` 飞行下降分支传入同一采样器后【修改 R16】命中 `deckZ`，平稳落在引擎盖或车顶站定；
     - **车顶自由走下防空气墙回拉（`movement.js:449`）**【修改 R16：行号已更新，且轿车约 `1.27 m` 也超阈值】：所有车型车顶都按此处理，SUV/MPV 车顶高 `1.62–1.66m`（超过原 `state.z > 1.25` 室外防掉回拉阈值），当检测到玩家此前站在车面上（`vehicleDeckSampler(prevX, prevY, prevZ) !== null`）时，**豁免回拉保护**，允许直接顺畅走下车顶落回引擎盖或地面，绝不被困在车顶边缘；
     - **车被开走/归位自然落地**：玩家站在车顶按 `F` 正常上车；若脚下车辆归位禁用 OBB，次帧 `groundZ` 自动回到 `0` 重力平稳落地不悬空。
- **验收**：
  - [ ] 针对全校超跑、轿车、SUV、MPV 等不同构型品牌车：地面靠近绝不穿模；单跳可稳稳踩上引擎盖/后备箱，继续沿前挡风玻璃斜面顺滑走上或跳上车顶，并可自由走下/跳下车顶（0 空气墙卡边）；
  - [ ] 飞行模式飞至任意品牌车上方下降，可精准平稳降落在车顶或引擎盖上站立行走，不被水平推飞也不穿入车内；
  - [ ] 驾驶汽车/骑单车撞停放品牌车仍严密碰撞，绝不会出现“车开到另一辆车顶上”的异常。
- **Stage 3 门禁**：完成第 0.1 节的构建、单测及三个本地入口验收后进入 Stage 4。

---

# Stage 4 · HUD/UI 重构、最简反馈系统与全量交付同步

### T13 · 搜索功能集成进大地图，取消右上角搜索按钮
- **改动文件**：`index.html`、`src/ui/fullMapModal.js`、`src/main.js`、`src/styles/main.css`、`tests/unit/ui_smoke.test.js`、`tests/unit/round3_controls.test.js`（清理无用 `directoryModal.js` 引用，全仓单测无直接导入）。
- **精确执行步骤**：
  1. `index.html`：删除右上角 `#quick-nav` 中 `data-action="search"` 按钮（与 `T16` 新增 `feedback` 按钮配对，保证 `#quick-nav` 维持恰好 4 个按钮满足 `ui_smoke.test.js:11`），删除冗余的 `#directory-modal` DOM；**【新增 R17】** 本任务与 `T16` 必须同一个提交，否则 `ui_smoke.test.js` 的 4 按钮断言会变红；同步更新 `#welcome-modal`（`L426`）快捷键说明为 `M / / 打开大地图与搜索`。
  2. `src/ui/fullMapModal.js`（**【P0 补齐 3 处断链】**）：全面补齐原 `DirectoryModal` 检索体验：
     - 新增 `this.selectedSearchItem` 状态与 `indoor-stop` 动作分支，完整移植 `directoryModal.js:211-269` 的食堂档口/1951 商铺（含 `T09` 瑞幸咖啡）/室内视点卡片与 `stopName/level/eye/target` 透传；
     - 搜索框获焦且为空时，展示精选常用地标与 7MA 站点快捷推荐；
     - 补齐 `ArrowUp` / `ArrowDown` / `Enter` / `Esc` 完整键盘导航；
     - 选中食堂档口/1951 商铺/室内点位后，右侧卡片支持「传送至楼外」与「直接进入该室内点位」（同步受 `canTeleport` 骑乘禁用态保护）。
  3. `src/main.js`（**【P0 必改 2 处回调断链】**）：
     - `main.js:682`：`openMap(options = {})` 改为 `fullMap.open({ focusSearch: Boolean(options.focusSearch), query: options.query })`（修复原写死 `focusSearch: false`）；
     - `main.js:3443`：`FullMapModal` 的 `onEnterIndoor` 回调改为 **3 参**：`(key, floorOrOpts = null, opts = {}) => enterBuilding(key, floorOrOpts, { source: 'ui', ...(opts ?? {}) })`（修复原硬编码第 2 参 `null` 导致无法直达档口/楼层）；
     - 将 `/`（`Slash`）、`Ctrl+K` / `Cmd+K` 及原 `openSearch()` 统一路由至 `openMap({ focusSearch: true })`，并清理 `anyModalOpen()` / `closeOtherModals()` / `handleEscape()` 中的 `directory` 残留引用。
     - **【新增 R17】** `directory` 在 `main.js` 的引用位置：37、74、167、681、704–708、888、2080、2295、3457 行起。第 888 行 `directory?.setCanTeleport?.(allowed)` 漏删时，变量声明删掉后会抛 `ReferenceError`。单测增加：`main.js` 源码不再匹配 `/\bdirectory\b/`。
  4. **单测同步**：若在 `src/styles/main.css` 清理 `.directory-detail`（`L1252`），同步在大地图移动端 `.map-sidebar`/`.map-search-results` 保留响应式 `max-height: 220px` 约束或同步更新 `tests/unit/round3_controls.test.js:196`。
- **验收**：右上角无独立搜索键；按 `M`、`/` 或 `Ctrl+K` 均在大地图内完成全品类搜索、定位、传送与进楼。

---

### T14 · 还原初次通过引导页后的顶部毛玻璃鼠标指针提示条
- **改动文件**：`index.html`、`src/styles/main.css`、`src/ui/hud.js`、`src/main.js`、`tests/unit/round3_controls.test.js`。
- **精确执行步骤（终审避让浏览器原生 Pointer Lock 顶条 + 8 秒自动渐隐）**：
  1. `index.html`：在 `#hud` 内添加顶部居中提示条 `#cursor-hint-banner`（`class="cursor-hint-banner glass-strong"`, `hidden`），内容为：`<kbd data-cursor-key>Alt</kbd> 显隐鼠标指针`（**文案明确不含 `Esc` 控制指针语义**）。**【修改 R26】** 原文案后半句「点击画面恢复自由视角」删除（与第 4 项冲突）。提示条只在首次通过引导页时出现一次，之后按 `Alt/Option` 隐藏指针时不再弹。**【删除 R18】** 原 `×` 关闭按钮：指针隐藏时 `body.is-cursor-hidden .hud *` 禁用点击，指针锁定时也没有光标，点不到。
  2. `src/styles/main.css`：为 `.cursor-hint-banner` 编写顶部居中毛玻璃悬浮胶囊样式，**垂直位置下移至 `top: 68px; left: 50%; transform: translateX(-50%)`**（完美避开 Chrome/Edge/Safari 浏览器在 `top: 0–48px` 自动弹出的原生 Pointer Lock 黑条！），亮/暗主题双适配，不与左右上角 HUD 遮挡。
  3. `src/main.js` & `src/ui/hud.js`（**【P1 防拍照穿透 + 8s 自动渐隐 + 完整 `handleEscape()` 优先级链】**）：
     - 点击引导页「开始漫游」执行 `closeWelcomeModal()` 时，若为桌面端（`!isTouchPrimaryDevice()`），立即展示该提示条并依据 `getCursorToggleKeyLabel()` 自适应写入 `Alt`（Win/Linux）或 `Option`（macOS），启动 **`8.0` 秒定时器自动渐隐关闭**（期间按 `Esc` 亦可提前关闭）【修改 R18】；
     - 严格固定 `handleEscape()` 完整优先级：`welcome-modal` → `feedback 预览层 / feedback-modal` → `录屏停止/取消` → `snakeModal` → `elevator` → `settings` → `fullMap` → `activeDialogNpc` → **`cursorHintBanner`（必须附加 `!app.photoHidden` 条件，严防拍照模式按 `Esc` 误关隐藏提示条而不退出拍照！）** → `resting` → `seated` → `indoor-roam` → `photoHidden`；
     - 进入拍照模式（`H`）或开始 `T16` 录屏时自动隐藏 `#cursor-hint-banner`，避免顶部浮条重叠。
  4. **单测同步**：将 `tests/unit/round3_controls.test.js:193`【修改 R26：行号已更新】的 `expect(html).not.toContain('id="cursor-hint-banner"')` 更新为正向断言 `toContain('id="cursor-hint-banner"')`。
- **验收**：首次通过引导页后画面正上方 `top: 68px` 处（清晰避开浏览器原生黑条）出现毛玻璃提示条，Win 显示 `Alt`、Mac 显示 `Option`；8 秒自动渐隐或按 `Esc` 提前关闭【修改 R18】，且不误触发指针显隐冲突；移动端自动隐藏。

---

### T14b · 飞行时显示「蜘蛛侠」按钮，达到高度后点亮并启用 Z

**交互目标**　进入飞行模式后，左上角「飞行 G」旁立即显示普通毛玻璃按钮。高度达标时，按钮亮起并显示加粗大写 **Z**。此时点击、触屏轻点或按一次 Z 均可进入。单纯站上屋顶、跳到高处或经过传送动画，按钮始终隐藏。

![图16 · 蜘蛛侠按钮可进入时的红蓝渐变与外发光参考](./微调修复与优化/蜘蛛侠图标.png)

图16 用于对照胶囊形状、白色圆点、图标、描边和红蓝光晕。实现时在「蜘蛛侠」文字右侧补上 **Z** 键帽。沿用现有 SVG 和 CSS，图片只作设计参考，无需打包进游戏。

#### 1. 高度口径和状态表

沿用 `src/main.js` 原 `onRoofNow` 的 **`player.z >= 3.8`**，即角色脚底世界坐标，单位为米，等于阈值即可进入。原代码只用这个值显示按钮，本次将它同时用于开启校验。`player.flying === true` 是前提，不能用离地、悬空时长、楼层、镜头高度或上次解锁记录代替。`T05` 屋顶碰撞、`G` 键的 `0.55 m` 退飞限制与此独立。

| 当前状态 | 左上角按钮 | 点击 / 触屏 | 按 Z |
| :--- | :--- | :--- | :--- |
| 未飞行，任意高度 | 隐藏，不占位 | 拒绝开启 | 保留原有趴下 / 起身条件 |
| 飞行中，未开启，`z < 3.8` 或高度无效 | 普通毛玻璃，无光、无 Z | 禁用 | 无操作，不趴下 |
| 飞行中，未开启，`z >= 3.8` | 图16 发光效果 + **Z** | 进入 | 进入一次 |
| 飞行中，已开启 | 显示「蜘蛛侠 · 退出」，撤掉入口光效和 Z | 退出，保留飞行 | 不重复切换 |

**进入与退出约定**　未开启时，下降越过阈值就立即熄灯并关闭入口，再次升高才重新点亮。若从高屋顶起飞且当帧已达标，直接显示可进入态，站在原地时始终隐藏。高度只限制进入，已开启后下降或飞丝弧线短暂穿过阈值可继续飞行，主动退出后按当前高度重新判定。**一旦结束飞行，同帧结束蜘蛛侠模式**，即使落在高屋顶也隐藏按钮。

#### 2. 统一高度判断和输入处理

**`src/world/constants.js`**　在禁飞规则附近导出阈值和纯函数，供主循环、输入事件与单测共用。四种返回值对应上表，只有 `ready` 允许开启。

```js
export const SPIDER_MIN_FLIGHT_Z = 3.8;

export function getSpiderBadgeState(player, active, blocked) {
  if (player?.flying !== true || blocked) return 'hidden';
  if (active) return 'active';
  return Number.isFinite(player.z) && player.z >= SPIDER_MIN_FLIGHT_Z
    ? 'ready' : 'locked';
}
```

**`src/main.js`**　在 `toggleSpiderMode()` 附近集中读取实时状态。沿用 `isFlightBannedIndoor(app)` 判断禁飞范围，允许飞行的室内同样按表执行。弹窗、拍照期间暂时隐藏入口，关闭后立即重算，保留原先合法的飞行状态。

```js
function hasSpiderFlight() {
  return Boolean(app.ready && app.player?.flying === true &&
    !app.vehicleKind && !app.player.swimming && !app.seated && !app.resting &&
    !app.teleportAnim && !hijackSystem?.isActive?.() && !isFlightBannedIndoor(app));
}

function readSpiderBadge() {
  const blocked = !hasSpiderFlight() || anyModalOpen() || app.photoHidden;
  return getSpiderBadgeState(app.player, app.spiderMode, blocked);
}
```

1. **替换旧显示逻辑**。移除 `spiderBadgeVisible`（约 L97）及 `tick()` 内 `onRoofNow / shouldShowSpider`（约 L2959–2965），删除「屋顶自动解锁」与历史可见性判断。新增 `syncSpiderHUD()`，将 `readSpiderBadge()` 结果传给 `hud?.setSpiderHUD?.(state)`。手动起飞 `toggleFlightMode()`、自动起飞 `flightEntered`、切换模式和退飞后立即同步。每帧在移动、禁飞校验与落地处理后重算，HUD 仅在枚举变化时写 DOM。不要只比较按钮是否可见。
2. **保留唯一切换入口**。`handleAction('spider')` 继续调用 `toggleSpiderMode()`。将后者签名改为 `toggleSpiderMode({ enterOnly = false } = {})`，用下段替换旧的「仅检查飞行 + 取反」逻辑。每次触发都重读实际高度，禁止依赖 CSS、缓存状态或 `disabled` 判断权限。

   ```js
   const state = readSpiderBadge();
   if (state !== 'ready' && !(state === 'active' && !enterOnly)) return false;
   const next = state === 'ready';
   ```

   成功时统一调用 `setSpiderMode(next)` 并返回 `true`。该函数接收 `(next, { silent = false } = {})`，将原切换函数的赋值、`avatar.setSpiderMode`、换装音效、`hud.setFlightHUD`、提示与 `syncSpiderHUD()` 收到该函数中。切换为 `false` 时取消牵引并关闭准星，`silent` 仅跳过音效和提示。只在状态真正改变时执行一次。移除旧的 `setSpiderHUD(true, app.spiderMode)`，拒绝时不换装、不播音效、不排队。
3. **修改现有 `onKeyDown()` 的 `case 'KeyZ'`（约 L2324）**。保留上方输入框、弹窗、修饰键、传送和抢车演出的拦截，沿用物理键码，无需按 Shift。不要新增全局监听器。

   ```js
   case 'KeyZ':
     if (e.repeat) break;
     if (app.player.flying) {
       if (toggleSpiderMode({ enterOnly: true })) e.preventDefault();
       break;
     }
     if (!app.vehicleKind && !app.seated) togglePlayerStance('prone');
     break;
   ```

   飞行中按住 Z 从低处升到阈值不会自动进入，松开再按才有效。隐藏指针时键盘仍可操作，显示指针或触屏时可点按钮。保留 `Hud._bind()` 中的 `data-action` 分发与 `_releaseFocus(btn)`，避免一次点击触发两次或按 Space 误触。

#### 3. 按钮结构、毛玻璃和发光效果

- **`index.html`（约 L74–82）**　复用 `.hud-badge-row` 内 `#spider-badge[data-action="spider"]`，保留 `glass-pill`、白点和图标。按钮初始 `hidden disabled aria-pressed="false"`，移除「屋顶彩蛋」标题。原文字改成 `<span class="spider-label">蜘蛛侠</span>`，其后追加 `<kbd class="spider-keycap" aria-hidden="true" hidden>Z</kbd>`。更新加载提示、底部操作栏和引导页（约 L31、184、419、433），分别写明「地面 Z 趴下」和「飞行时按钮亮起，按 Z 进入蜘蛛侠模式」。
- **`src/ui/hud.js`（约 L39、429–435）**　缓存文字和键帽节点，将 `setSpiderHUD(visible, active)` 改为 `setSpiderHUD(state)`。`hidden` 态隐藏整颗按钮，`hidden / locked` 态设置原生 `disabled`。`.is-ready`、键帽可见和 `aria-keyshortcuts="Z"` 仅对应 `ready`，离开时同步撤销。`.is-active`、`aria-pressed="true"` 与「蜘蛛侠 · 退出」仅对应 `active`。同步更新 `title` 和 `aria-label`，分别提示「继续上升即可开启」「点击或按 Z 进入蜘蛛侠模式」「点击退出蜘蛛侠模式」。隐藏时清空旧提示。
- **`src/styles/main.css`（约 L591–623、657–660）**　删掉 `.spider-badge` 默认红蓝渐变、红色投影和无条件 `:hover`。基础态保留原尺寸、圆角与排版，继承 `.glass-pill` 的主题背景、边框、轻阴影和 `blur(6px)`，文字用 `var(--text)`，圆点用中性灰。用局部 `.spider-badge:disabled { opacity: 1 !important; }` 覆盖全局 `button:disabled` 的 `0.55` 透明度，保留禁用行为。悬停提亮限定在 `.is-ready:not(:disabled):hover`，取消基础态光影过渡，降到阈值以下立即熄灭。
- 将原 `.is-active` 的发光规则迁到 `.is-ready`。示例沿用项目的 `spider-glow-pulse`。已开启态用普通毛玻璃和退出文字区分，低空与已开启态的圆点均无光晕。

```css
.spider-badge.is-ready {
  color: #fff;
  background: linear-gradient(135deg, #ef4444, #2563eb);
  border-color: rgba(255, 255, 255, .85);
  box-shadow: 0 0 16px rgba(239, 68, 68, .78), 0 0 28px rgba(37, 99, 235, .58);
  animation: spider-glow-pulse 1.6s ease-in-out infinite;
}
.spider-badge.is-ready .spider-dot {
  background: #fff;
  box-shadow: 0 0 8px #fca5a5, 0 0 12px #60a5fa;
}
.spider-badge .spider-keycap {
  min-width: 20px;
  height: 19px;
  font-size: 11.5px;
  font-weight: 900;
  color: #fff;
  background: rgba(255, 255, 255, .24);
  border-color: rgba(255, 255, 255, .65);
}
@media (prefers-reduced-motion: reduce) {
  .spider-badge.is-ready { animation: none; }
}
```

#### 4. 退飞清理与其他操作入口

1. **统一清理**。在 `exitFlightState()`、`toggleFlightMode()` 成功退飞分支、`flightExited` 和 `exitIndoor()` 直接清除 `flying` 的分支调用同一清理函数。复用 `setSpiderMode(false, { silent: true })` 恢复原穿搭，取消 `spiderWeb`、清空 `webTargetHit`、重置 `nextWebProbeAt`、关闭准星并同步按钮。即使模式标志已清空也要清理残留飞丝。保留各路径原有速度、落点和提示处理，空中按 G 被拒绝时不做清理。传送、上车、进楼、禁飞、游泳与 `setPose` 通过既有退飞流程同步处理。
2. **防止重新起飞**。在 `fireSpiderWeb()` 开头要求 `app.spiderMode && hasSpiderFlight()` 并保留原输入限制。删除命中后把 `app.player.flying` 强设为 `true` 的分支。同步检查 `KeyF`、移动端 `interact`、画布右键、`showCrosshair` 和相机 `spiderFlight`，移除 `|| !currentInteract` 对非飞行状态的放行，保留乘车时 F 优先下车及其他正常交互。
3. **防止下一帧恢复旧状态**。`src/entities/spiderWebSystem.js` 的 `update()` 会写回 `player.flying = true`。在 `src/main.js` 调用 `spiderWeb.update(dt, app.player, ...)` **之前**，若模式已关或飞行已结束，先取消残留牵引。继续允许空闲粒子消散。无需修改飞丝轨迹、射程、角色模型或 `stepWalk()` 的自动起飞规则。

#### 5. 验收与回归

- [ ] **边界单测**　新建 `tests/unit/spiderEntry.test.js`，表驱动覆盖 `flying=false/true` 与 `z=0、3.799、3.8、3.801、30、NaN、Infinity`，另测阻断、已开启、非飞行但旧标志为真。断言只有合法飞行且达标、未开启时才返回 `ready`。
- [ ] **真实输入**　在 `tests/e2e/smoke.mjs` 用 `window.__CHUWorld.getState()` 的 `flying / position[2] / spiderMode / webActive` 配合真实按钮断言。广场按 G 起飞，低空按 Z、点击均无效。按 Space 上升至达标，按钮亮起且粗体 **Z** 可见，尚未换装。分别验证按键、点击和触屏每次只开启一次。进入后按 Z 不反复切换，点击退出仍在飞行。
- [ ] **往返与落地**　未开启时按 C 降至阈值以下但仍在飞行，按钮立即恢复无光毛玻璃，Z 失效。再升高后可重新进入。已开启时下降可继续牵引，落地同帧关闭模式、准星和按钮，F / 右键无法借飞丝起飞。
- [ ] **高处反例**　站在 `T05` 的 23 号楼 `z ≈ 5 m` 门厅屋顶，验证无按钮、按 Z 只走原姿态逻辑。高处下落在 `flightEntered` 前不解锁，真正切入飞行后按当帧高度显示。飞回高屋顶落地后仍隐藏。另测传送、上车、禁飞室内、拍照与弹窗期间不能绕过入口。
- [ ] **外观与兼容**　亮暗主题、窄屏、隐藏指针与触屏各测一次。对照图16 检查渐变、白点、外光和加粗大写 Z，确认低空悬停无光、键帽不挤压「飞行 G」或遮挡小地图。在线版和 `file://` 单文件重复验证。

---

### T15 · 精简凝练版本更新记录（v2.0.0）
- **对应配图**：![图06-需求09-v2.0版本更新记录精简对照](./微调修复与优化/图06-需求09-v2.0版本更新记录精简对照.png)
- **改动文件**：`src/ui/changelogData.js`。
- **精确执行步骤**：
  1. 保持 `CHANGELOG_ENTRIES[0].version = '2.0.0'`、`defaultOpen: true`、`CHANGELOG_ENTRIES[1].version = '1.0.0'`、`defaultOpen: false` 兼容 `round1_foundation.test.js:134-140` 与 `round7.test.js:238-242` 全部单测；**【修改 R19】** 这些单测不校验 `tag` 和 `date`（原文把 `tag: '大版本升级'` 列为兼容要求）。
  2. **【修改 R19】** 将 `CHANGELOG_ENTRIES[0].tag` 由 `'大版本升级'` 改为 **`'2.0版'`**（蓝色标签），`date` 由 `'即将定版'` 改为 **`'正式版'`**；
  3. 将 `新增功能` 重写为**极简凝练短句**（条数不限制，每条 15–35 字左右，一眼看懂，纳入本轮新增的物理坡道飞跃、1951 瑞幸咖啡、75 周年校庆地标、汽车 1P 视角、搜索进大地图与反馈功能）。`T14b` 增加「飞行时蜘蛛侠按钮亮起，按 Z 或点击即可进入」，将原 Z 键趴下说明限定为地面操作，保留 `1.0.0` 历史记录；
  4. `问题修复` 保留彩蛋原句：**`'修复了一堆屎山bug。'`**。
- **验收**：设置页版本记录一眼清爽可读，蓝色标签显示 `2.0版`、右上角日期显示 `正式版`【修改 R19】，彩蛋句保留，单测全绿。

---

### T16 · 右上角新增「反馈」按钮（Canvas 拍照/录屏 + 一键复制 Bug 内容/附件 + 飞书多维表格收集表单，线上与离线单文件统一体验）
- **改动文件**：`index.html`、`src/styles/main.css`、`src/world/constants.js`、`src/ui/feedbackModal.js`（新建，全部图标用内联 SVG，严禁外链资源保离线单文件兼容）、`src/main.js`、`src/ui/hud.js`、`tests/unit/ui_smoke.test.js`。
- **架构定调（已驳回海外邮箱/FormSubmit 方案）**：
  - 彻底弃用任何海外中转服务与 `mailto:` 邮箱主流程，全面采用**国内飞书多维表格收集表单**作为唯一主收纳看板（访客**无需注册/无需登录飞书、匿名填写、支持上传高清大图与大视频**，100% 国内校园网直连秒开），且 **GitHub Pages 在线版与双击直开的离线单文件 `CHU-World.html` 采用完全一致的交互流程**；
  - 在 `src/world/constants.js` 集中定义配置常量：
    ```js
    export const FEEDBACK_CONFIG = Object.freeze({
      platformName: '飞书反馈表单',
      formUrl: '', // 作者创建飞书多维表格收集表（设“任何人可填写 + 匿名填写”）后填入 URL 即可即刻生效
      githubIssuesUrl: '', // 可选：如需附带 GitHub Issue 副入口时填入
    });
    ```
- **精确执行方案**：
  1. **入口按钮与完整弹窗守卫**：
     - 在 `#quick-nav` 增加 `data-action="feedback"` 的 **`反馈`** 按钮（最终右上角整齐四键：`大地图 M` | `拍照 H` | `反馈` | `设置`，同步更新 `tests/unit/ui_smoke.test.js:7-11`）；
     - `openFeedback()` 复用完整弹窗守卫链路：`exitCanvasPointerLock()`、`closeNpcDialog()`、`closeOtherModals(feedbackModal)`、`if (app.photoHidden) exitPhotoMode()`、`clearInputState()`、`syncCursorUi()`；关窗调 `handleModalClosed()`；`anyModalOpen()` 纳入 `feedbackModal.isOpen || feedbackModal.isPreviewOpen`（彻底拦截输入框/预览态的 `Ctrl+K`、WASD、自由鼠标环视）。
  2. **内置高清采集交互（【P0 根治黑屏 + 隐藏指针锁死 + Safari 兼容】）**：
     - **【P0 DOM 层级红线】** 录屏控制条与拍照/录屏预览层**必须置于 `#hud` 外（与 `#toast-stack` / `#photo-exit` 平级）**，彻底避开 `main.css:718-721` `body.is-cursor-hidden .hud * { pointer-events: none !important }` 导致录屏期间点不到「完成录制 / 重录 / 取消」按钮的死锁！
     - 弹窗顶部提供 **`拍照`**、**`录屏`** 两个采集按钮：
       - **拍照（高清 PNG + 防 WebGL 黑屏）**：因 `campusRenderer.js:324` 为 `preserveDrawingBuffer: false` 且主渲染入口为 `renderer.present(camera, ...)`，点拍照后收起反馈弹窗并在 `main.js` `tick()` 中置一次性标志 `pendingFeedbackCapture`，于 `renderer.present(...)` 结束后的**同帧同步**执行 `canvas.toDataURL('image/png')` → 转高清 PNG `Blob`（原生契合剪贴板 `ClipboardItem('image/png')`，彻底告别黑屏！）→ 打开预览层（纳入 `anyModalOpen()` 自动显示指针），点 `重拍` 再截、点 `完成` 自动放入附件区并回到反馈弹窗。
       - **录屏（Safari 兼容 + 高清 30 秒录制）**：点录屏后收起反馈弹窗、自动隐藏 `#cursor-hint-banner` 并退出拍照模式，在 `#hud` 外顶部正中展示毛玻璃录制条（红点 + 计时 `00:00 / 00:30` + `完成录制` / `重录` / `取消`，同时支持 `Esc` 停止并进入预览，**单次上限 `30s`**）；因飞书多维表格支持大附件上传，`MediaRecorder` 设为清晰流畅的 **`videoBitsPerSecond: 1_800_000`**，按 `video/webm;codecs=vp9` → `video/webm;codecs=vp8` → `video/webm` → `video/mp4` → 默认逐级 `isTypeSupported` 动态探测，停止后弹出 `<video controls>` 预览层选 **`完成`** / **`重录`**（不支持 `MediaRecorder` 时优雅提示用 `+` 上传本地视频）。
  3. **反馈表单排布与「一键复制 Bug 内容 / 一键复制附件」闭环**：
     - **上方文字框**：`<textarea>` 提示「请详细描述你遇到的 bug、所在校园位置以及当时的情形…」；下方附一行轻量自动附带环境摘要预览（版本号、坐标 `(x,y,z)`、所在区域/模式、画质、浏览器与分辨率）；
     - **下方附件区**：展示已拍/已录/已选的图片与视频缩略图卡片，每张卡片带文件名、体积、**单张操作键（图片显示「复制」/「保存」，视频显示「保存」）**与删除 `×`，末尾紧跟 **`＋` 追加附件框**（调起 `<input type="file" accept="image/*,video/*" multiple>` 支持继续追加本地图片/视频）；
     - **底部操作栏（线上版与离线 `CHU-World.html` 完全一致！）**：
       1. **`一键复制 Bug 内容`** 按钮：将「玩家描述 + 自动环境快照（版本、坐标、区域、模式、画质、分辨率）+ 附件文件名清单」拼装为清晰结构化文本写入剪贴板（优先 `navigator.clipboard.writeText`，离线 `file://` 或受限环境自动降级 `textarea + execCommand('copy')` 确保 100% 复制成功），提示 `已复制 Bug 完整内容，到飞书表单直接粘贴即可`；
       2. **`一键复制附件`** 按钮（有附件时高亮可用）：
          - 若当前选中/含图片附件：通过 **`navigator.clipboard.write([new ClipboardItem({ 'image/png': pngBlob })])`** 直接将高清 PNG 图片写入系统剪贴板（非 PNG 本地图片按需离屏 Canvas 转 PNG）。**【新增 R20】** 需要异步转换时，把 `Promise<Blob>` 直接传给 `ClipboardItem`，不要先 `await` 再写（Safari 会拒绝），提示 `已复制截图到剪贴板，在飞书表单按 Ctrl+V / Cmd+V 即可直接粘贴！`；
          - 若处于 `file://` 非安全上下文浏览器拒绝写图、或附件含视频（浏览器剪贴板规范不支持直接复制视频文件）/多份附件时：自动无缝切换为**一键打包/逐个触发本地保存附件文件**，并清晰提示 `已为你保存附件到本地，直接拖入飞书表单附件栏即可`（绝不报错、绝不静默失败！）；
       3. **主行动按钮 `复制内容并前往飞书反馈表单`**：
          - **【修改 R20】** 该按钮做成 `<a href={formUrl} target="_blank" rel="noopener">`，由浏览器原生打开表单（线上版与离线版跳同一表单；原写法是复制后调 `window.open`，Safari 在 `await` 之后会拦截）。点击回调里**同步**复制文本：先 `textarea + execCommand('copy')`，再尝试 `writeText`。文本复制复用 `settingsModal.js:72-94` 的 `copyTextSafely`（改为导出）。`formUrl` 为空时不要渲染 `href`（空链接会打开当前页面），只复制并提示「链接待配置」。
          - 若 `FEEDBACK_CONFIG.formUrl` 暂为空（作者尚未填入链接），自动提示 `已复制 Bug 内容（飞书表单链接待配置）` 并仍支持完整拍照/录屏/复制/保存流程。
  4. **【新增 R20】两项需作者确认**：上线前在未登录飞书的浏览器里实测表单能否匿名上传附件；拍照和录屏只包含 3D 画布，不含 HUD 和弹窗，界面类 bug 需提示用户用系统截图后从 `＋` 上传。
- **验收**：拍照高清非黑屏、录屏 30s 可回放、「完成/重拍(重录)」闭环顺畅、`+` 追加本地图/视频正常；「一键复制 Bug 内容」在 `https:` 与 `file://` 均 100% 成功；「一键复制附件」对图片可直接在飞书表单 `Ctrl+V` 粘贴（不支持剪贴板写图或视频附件时自动平滑下载保存）；点击主按钮在新标签页打开飞书多维表格表单且全程零海外请求。

---

### T30 · 【新增 R37】背景轻音乐：默认开启、按时间和场景自动换曲、设置里可选 15 首
- **改动文件**：新增 `public/music/*.mp3`、`src/audio/musicCatalog.js`、`src/audio/audioDirector.js`、`tests/unit/audio_director.test.js`；修改 `scripts/build-single-html.mjs`、`scripts/serve-dist.mjs`、`index.html`、`src/ui/settingsModal.js`、`src/main.js`、`README.md`。

#### 1. 版权结论（决定了能放什么）
- **不能用**：《我的世界》原声（EULA 禁止分发其任何内容）、《迷你世界》音频（用户协议第 10 条归迷你玩所有）、流行情歌（词曲和录音分别受保护，非商用、注明出处或翻唱都不能代替授权）、Pixabay 素材（禁止单独分发文件）。
- **可以用**：CC0 和 CC BY 曲目。风格参考沙盒游戏：稀疏钢琴、曲间留白、低音量，不改编它们的旋律。「耳熟能详的小情歌」用卡农、《爱的致意》、肖邦夜曲、裸体歌舞曲代替。

#### 2. 曲目（15 首，10 首 CC0 + 5 首 CC BY）

| # | 曲名 / 作者 | 许可证 | 时段/场景 | 来源页 |
|---|---|---|---|---|
| 1 | Morning / Kevin MacLeod | CC BY 4.0 | 清晨、白天户外 | [incompetech](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN2300003) |
| 2 | Morning Coffee / HoliznaCC0 | CC0 | 食堂、上午 | [FMA](https://freemusicarchive.org/music/holiznacc0/lo-fi-and-chill/morning-coffee/) |
| 3 | Crickets / SpringySpringo | CC0（与 CC BY 3.0 双许可，选 CC0） | 白天校园 | [OpenGameArt](https://opengameart.org/content/crickets-general-calm-ambient-music) |
| 4 | Another August / cynicmusic | CC0 | 白天、湖畔 | [OpenGameArt](https://opengameart.org/content/another-august) |
| 5 | Champ de tournesol / Komiku | CC0 | 飞行、晴天 | [OpenGameArt](https://opengameart.org/content/champ-de-tournesol) |
| 6 | Calm Currents / HoliznaCC0 | CC0 | 图书馆、教学楼、自习 | [FMA](https://freemusicarchive.org/music/holiznacc0/public-domain-lofi/calm-currents-lofi-relax-calm/) |
| 7 | Clear Waters / Kevin MacLeod | CC BY 4.0 | 雨天、游泳 | [incompetech](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100290) |
| 8 | Walking Away / HoliznaCC0 | CC0 | 驾驶、骑行、体育场 | [FMA](https://freemusicarchive.org/music/holiznacc0/public-domain-lofi/walking-away-lofi-peaceful-motivating/) |
| 9 | Puppy Love / HoliznaCC0 | CC0 | 商街、情歌氛围 | [FMA](https://freemusicarchive.org/music/holiznacc0/lo-fi-and-chill/puppy-love/) |
| 10 | Tokyo Sunset / HoliznaCC0 | CC0 | 日落 | [FMA](https://freemusicarchive.org/music/holiznacc0/public-domain-lofi/tokyo-sunset-lofi-peaceful-soft/) |
| 11 | 爱的致意（埃尔加）/ Emanuel Salvador、Pau Casan | CC BY 3.0 | 日落、暮色 | [Commons](https://commons.wikimedia.org/wiki/File:Edward_Elgar_-_Salut_d%27amour,_Op._12_-_Emanuel_Salvador_and_Pau_Casan_%282011%29.ogg) |
| 12 | D 大调卡农（双竖琴）/ Kevin MacLeod | CC BY 4.0 | 暮色、毕业季 | [incompetech](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN2000015) |
| 13 | Ease into Night / HoliznaCC0 | CC0 | 夜晚户外 | [FMA](https://freemusicarchive.org/music/holiznacc0/public-domain-lofi/ease-into-night-lofi-relax-chill/) |
| 14 | Gymnopedie No. 1（萨蒂）/ Kevin MacLeod | CC BY 4.0 | 雪天、图书馆 | [incompetech](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100787) |
| 15 | 肖邦夜曲 Op.9 No.2 / Membeth | CC0 | 宿舍、深夜 | [Commons](https://commons.wikimedia.org/wiki/File:Chopin.Nocturne.Es-Dur.opus.9.2.ogg) |

- 曲目尚未经人工试听，音色和场景匹配请作者试听后定稿。备选：Evening（Kevin MacLeod）、Into The Mist（HoliznaCC0）、友谊地久天长（John Bartmann，CC BY 4.0）。
- **必须署名**（设置页和 README 都放）：
  ```
  Morning / Clear Waters / Canon in D for Two Harps / Gymnopedie No. 1
  Kevin MacLeod (incompetech.com)
  Licensed under Creative Commons: By Attribution 4.0 License
  http://creativecommons.org/licenses/by/4.0/

  Salut d'amour, Op. 12 (Edward Elgar) — Emanuel Salvador, Pau Casan, 2011
  CC BY 3.0 https://creativecommons.org/licenses/by/3.0/ （Wikimedia Commons / IMSLP）

  以上曲目已截短、转为单声道、调整响度并添加淡入淡出。
  ```

#### 3. 体积
- 转码：每首最长 120 s，MP3 单声道 24 kHz 40 kbps。15 首实测共 8,996,835 B（约 9.0 MB）。
  `ffmpeg -t 120 -i in -vn -map_metadata -1 -af "loudnorm=I=-20:TP=-2:LRA=11,afade=t=in:d=0.3,afade=t=out:st=116:d=4" -ac 1 -ar 24000 -c:a libmp3lame -b:a 40k out.mp3`
  第 5 首不足 120 s，淡出起点改为时长减 4 s；第 11 首开头约 3 s 静音，先加 `-ss 3`。定稿用两遍 loudnorm（单遍实测相差 3.6 LU）。
- 在线版按需下载（每首约 0.6 MB），首屏加载完成前不请求音乐。
- **单文件版（待作者确认）**：建议 15 首全部内嵌，`CHU-World.html` 从 45.1 MB 增到约 57.1 MB（+27%），离线和在线一致。若嫌大：只内嵌 6 首（约 49.9 MB），其余联网获取，断网回退到内嵌曲目，这会违反 §0 的离线一致要求。
- 曲目进入 git 历史后永久占约 9 MB，定稿后一次提交。

#### 4. 实现
1. `musicCatalog.js`：id、曲名、作者、来源、许可、署名、文件名、增益、场景标签。音频**不要**写进 `manifest.assets`（`assets.test.js` 断言 68 项）。
2. `audioDirector.js`：纯函数 `resolveScene`、`pickTrack` 加播放类。`fetch`（或单文件内嵌标签）→ `decodeAudioData` → 曲目增益 → 压低增益 → 总音量。最多缓存当前和下一首（解码后约 46 MB）。
   - 单文件版直接读内嵌标签文本解码，不要走构建脚本注入的 `loadEmbeddedAsset`（它缓存 buffer，解码后该缓存失效）。
3. `build-single-html.mjs`（约 119–124 行）追加 `embedded-music/<文件>` 标签；`serve-dist.mjs` 的 MIME 表加 `.mp3: audio/mpeg`。
4. 自动播放：浏览器不允许无操作出声，实际是**首次操作后立即响**。点「开始漫游」时解锁；老用户跳过欢迎页，监听首次 `click`、`pointerup`、`touchend`、`keydown`（`Esc` 不算）。
5. 切换规则：

| 项 | 值 |
|---|---|
| 默认 | 开，音量 35%（增益按平方，约 0.12），自动模式 |
| 按时间 | 一首放完留白 6–12 s 换下一首；时段边界 6:00、17:00、19:00、20:30。时段取 `app.timeOfDay`（跟游戏时钟走，手动切时段时音乐也跟着切），不读系统时间 |
| 按场景 | 新场景稳定 8 s 且当前曲已播 60 s，再 3 s 交叉淡化 |
| 场景优先级 | 落座 > 飞行 > 驾驶 > 游泳 > 室内 > 雨雪 > 活动 > 商街/体育场 > 时段 |
| 去重 | 最近 3 首不重复 |
| 手动选曲 | 单曲循环，直到切回自动 |
| 切到后台 | 淡出后暂停；只是失去焦点不停 |
| 加载失败 | 静默换曲；连续 3 次后本次会话停用 |
| 记忆 | `localStorage['CHU-World-bgm']` = `{enabled, volume, mode, trackId}`，读写包 `try/catch` |

6. 设置界面（放在主题之后、贡献者之前）：开关、音量、自动/手动、15 首列表、正在播放、上一首/下一首。不要加到右上角快捷栏（`ui_smoke.test.js` 断言 4 个按钮）；新控件元素要判空（现有单测的 DOM 替身没有它们）。
7. 与现有音效：撞击、喇叭、铃声、蛛丝时音乐压到 50%（0.4 s 后 0.8 s 恢复）；自习 60%，网课 25%。听歌模式改播真实曲目，加载失败才回退现有 `LofiMusicPlayer`（保留该类和默认创建路径），两者不能同时响。「背景音乐」开关只管音乐，界面写明。
8. 与其他任务：`T15` 更新记录加一句音乐说明（`round7.test.js` 要求的原句不动）；`T16` 录屏只录画面，界面写明「录像不含声音」，预览时暂停音乐。

#### 5. 验收
- [ ] 清单恰好 15 项且与文件一一对应，总量 ≤ 9.5 MB；每项有作者、来源、许可证；CC BY 署名全部显示。
- [ ] `resolveScene` 覆盖各优先级和时段边界；场景短暂抖动不切歌；手动模式不受场景影响。
- [ ] 解锁前不创建音频环境；连点下一首 10 次只有 1 首在播；连续失败 3 次不抛错。
- [ ] 单文件含 15 个音频标签、体积 ≤ 60 MB；断网双击可切换全部曲目，0 pageerror、0 console.error。
- [ ] 新老用户首次操作后 3 s 内开始播放；关闭音乐后刷新仍是关闭。
- [ ] 人工：作者试听 15 首；iPhone Safari、Android Chrome、桌面 Edge 各测一次（解码兼容性未实测）。

---

### T17 & T18 · 全量专项单元测试、离线单文件重打与项目文档同步
- **精确执行步骤**：
  1. **同步更新下列既有单测契约（防止必红回归）**：**【修改 R21】** 测试随所属阶段一起改和验收，不要攒到 Stage 4：`round4`/`round6` 属 Stage 1，`round9_fix_r1` 属 `T12b`（Stage 3），`round3`/`ui_smoke` 属 Stage 4；下面的专项单测同理。
     - `tests/unit/round4_experience.test.js:201-202`（`BUS_COUNT === 5`、`mgr.buses.length === 5`）；
     - `tests/unit/round6_life_and_hijack.test.js:304, 324`（`SHUTTLE_SCHEDULE.BUS_COUNT` 模拟小白与绘制断言）；
     - `tests/unit/round9_fix_r1.test.js:235-248`（更新为校验汽车撞步行 NPC 产生 `hitActors` 与轻度减速、建筑仍刚性拦截）；
     - `tests/unit/round3_controls.test.js:193, 198`（Pointer Lock 正向断言已在 `main` 的 `:173-180`，不用再改；`:198` 的「左键拖拽环视」禁词保持；现 `L193`【修改 R26：行号已更新】`#cursor-hint-banner` 改正向断言 `toContain`，若删 `.directory-detail` 同步保响应式高度约束）；
     - `tests/unit/ui_smoke.test.js:7-11`（校验 `#quick-nav` 4 键含 `feedback` 且无独立 `search`/`#directory-modal`）。
     - **【新增 R34】** `tests/unit/elevation.test.js` 两条负一层高度断言由 `m.lower` 改为 `m.indoor`（`T27`，Stage 2，需作者确认）。
     - 核对首屏回归的骑行人数与猫咪数量，Stage 1 基准为 120 名骑行师生、56 只校园猫咪。
  2. **补充 `main.js` `getPublicState()` 埋点与新增专项单测**（如 `tests/unit/round10_polish.test.js`）：
     - 在 `getPublicState()` 补充暴露 `airborne`、`stuntInvincible`、`vehicleStuck`、`feedbackOpen` 便于自动化断言；
     - 专项单测完整覆盖：
       - `T00` 原生 Pointer Lock 无限自由视角（含 `unadjustedMovement` 降级、首 2 帧毛刺滤波、弹窗/Alt 释放与未锁定边缘软兜底）；
       - `T01` 小白车 `BUS_COUNT === 5`；
       - `T02` & `T02b` 跨 24 个 spec 的马路孤立单车过滤（不误删车棚混停单车）、15s/15m 归位（含召唤 7MA 与抢车弃车回归），以及全校相邻静态/增补单车与电动车 并排断言与 `T02b` 一致：增补车 `|dot(rowDir, bikeFwd)| < 0.20`、原版车 `< 0.65`【修改 R21：原为统一 `< 0.35`】（0 首尾相接）；
       - `T03` / `T03b` / `T03c` 200+ NPC 样本年级/学院/人设零错配 + 无「电子与控制工程学院」与 `B1` 台词残留；步行 NPC 人行道权重与路肩偏移验证（稳守 `max 60m cell <= 18`、`occupied >= 80`、`inWater === 0 && inBuilding === 0`）；双体育场跑道椭圆精确落于鸿翔/朝晖体育场且 0 跑步 NPC 落入公路学院/朝晖 12 号公寓；
       - `T04`/`T05`/`T05b` 23 号楼 `D23A`/`D23B` 均有 `1F`（不被 `extraStops` 覆盖）、东门进 1F、门厅跨座无闪退、门厅屋顶 `z=5m` 不进楼且允许越边走落、开放建筑 OSM ID 匹配不误瞬移、`LIB` 2F/`WX2`/`GYM` 挑空不被误判为露天屋顶、`buildings.length >= 115`；**全校空气墙巡检单测**（修远湖景观桥 `[586]` 全段 25 点双向 0 阻挡、修远湖亲水台阶 `[595]` 0 阻挡、明远湖折廊 0 阻挡、三大湖开阔湖心 `dryDeckZ === null` 防“水上漂”、桥头不误触发游泳）；
       - `T06`/`T07`/`T08`/`T08b` 鸿渐园入口 **13** 棵【修改 R21】阻路树清理（保留灯柱/长凳/单车）、修远/树蕙园地板与色差修复（保留 `.name` 与 BVH 楼板）、`[511]` 7-11 楼梯 2 根灯管清零且店内 2 根 `48 tris` 完整保留、`[66] WH1` 北门洞黑背板（`rgb(81,79,80)`/`rgb(71,83,98)`）非退化面数为 `0`；
       - `T09`/`T10`/`T10b` 1951 瑞幸咖啡 BVH 墙体隔离 + `sites.length === 130` 守恒、4 处 75 周年校庆地标坐标 0 撞树 0 占路且含图书馆门口、全校全部浇水锚点 100% 落于真实绿植/花坛附近（`dist <= 1.0m` 且无空石板假点）；
       - `T11`/`T12`/`T12b`/`T12c`/`T12d` 汽车试验场物理坡道平滑高程、`[579]` `wallOut` 为 0、4 类载具（含小白与 `X` 键无敌车）爬坡抛物线与普通 vs Shift 距离/高度断言、3 正交无敌标志互不串扰、多圆出障保护、第三人称特写 vs 第一人称座舱 `pitch` 同步、卡死 3s（排除静止打方向与乘客观光）触发提示与 `R` 键智能复位（含 `allowOutsideBoundary: true`）、汽车/小白 1P 双指针/Pointer Lock 统一接管与拖拽回正、开车/无敌车/小白撞步行 NPC 动作与小白豁免候车同学、电动车松开 Shift 同帧取消 `boosting`、以及全校 8 大构型品牌车 3D 阶梯物理模型（支持跳跃踩引擎盖/风挡斜坡/车顶、飞行平稳落车顶、车顶自由走下、车辆互撞仍全高拦截）；
       - `T13`–`T16` 大地图整合搜索（含 `focusSearch` 与 3 参 `onEnterIndoor` 进档口）、顶部毛玻璃提示条与 `!photoHidden` Esc 优先级、`v2.0.0` 日志精简结构（`tag: '2.0版'`、`date: '正式版'`）【修改 R21】、反馈模块飞书多维表格表单配置、一键复制 Bug 文本、剪贴板复制图片/降级保存附件与录屏条 `#hud` 外层级。
       - `T14b` 按第 5 节执行 `tests/unit/spiderEntry.test.js` 与 `npm run test:e2e`，覆盖高处未飞行、阈值上下穿越、按键与点击一致性、地面 Z 趴下及退飞清理。记录 `#spider-badge` 的实际可见性、禁用状态、键帽与 `aria-pressed`，对照 `getPublicState()` 现有字段。
       - **【新增 R21】** `T02c` 过滤计数；`P01` 隐藏节点跳过矩阵更新、显示后矩阵正确；`P02` 跟随距离仍 `<= 3m`（`round8.test.js` P2-30）。
     - **【新增 R38】** 本轮新增任务的测试随所属阶段验收，具体断言见各任务正文：
       - Stage 1：`T19` 空目标提示文案；`T20` 修改 `pointerLook.test.js`；`T21` 挪车后无单车挡步行线；`T22` 保留行人的可见性、移动和清理。
       - Stage 2：`T23` 墙三角数不触顶与道路受阻点快照；`T24` 阅览桌 11 个座位和阻挡盒；`T25` 台阶落点高度；`T26` 家具阻挡与落座起身。
       - Stage 2：`T27` 9 处截图位置行走检查、楼板外不可达、8 间铺位可达；`T28` 21B 门口进出、贴玻璃不进楼、1F 名称、西侧地面高程；`T29` 教学楼实例门盒内无非退化三角面、非教学楼实例不变。
       - Stage 3：`T12b` 减速下限、洗牌袋比例、状态机和台词尺度。
       - Stage 4：`T30` 曲目清单与署名、场景选曲、解锁与失败处理、单文件音频标签和体积。
  3. **最终构建与验收** 按第 0.1 节重新打包、运行全量单测和 `npm run test:e2e`，验证三个本地入口。
  4. **四阶段全部完成后统一整理文档**
     - **`README.md`** 面向玩家，简述项目、[在线入口](https://codevoyager-docx.github.io/CHU-World/)、离线 HTML、Windows 和 macOS 启动步骤、常用按键及必要环境。用短段落和一张按键表说明最终玩法，避免逐项罗列开发过程。重写时必须保留 `T30` §2 的完整音乐署名段落（CC BY 许可要求）。
     - **`项目开发介绍与规范.md`** 面向二次开发者，说明目录与模块职责、启动和渲染流程、输入与弹窗状态、坐标和物理约定、只读资产、碰撞与楼层、NPC 和资源释放、测试命令及打包发布流程。标注核心源码与测试路径，更新实际测试数量。
     - 常见 Bug 按「现象 → 复现步骤 → 原因 → 修复要点 → 回归用例」记录。至少覆盖指针锁丢失、23 号楼跨座与屋顶瞬移、桥面误判入水、网格裁剪与 BVH 不一致、坡道穿模和视角、反馈附件兼容、启动器打开旧构建等实际问题。保留场景修复中的关键参数和验证方法。
     - 开发规范另需补充原生 Pointer Lock 与并发竞态防护、23 号楼粗糙多边形拆解与屋顶防瞬移经验、汽车试验场坡道与无敌不穿坡道规范、7-11 灯管与鸿远一区黑墙裁剪公式、树蕙园暗灰补洞防留洞经验、1951 瑞幸/肯德基隔离规范、鸿渐园入口清障、全校真实绿植浇水网格抽样与飞书反馈模块架构，并更新最新单测文件/用例数。
     - `T14b` 同步 `README.md` 的简介、彩蛋说明及 Z / F / 右键表格，替换 `项目开发介绍与规范.md` 第 4 条中允许地面射丝的旧规则。写清飞行且 `z >= 3.8 m` 时按 Z 或点击进入、点击退出、退飞自动关闭，删除现行说明中的「登屋顶自动解锁」。
  5. **最终发布 GitHub Pages**
     - **【修改 R23，取代 R22】** `package.json` 已有 `deploy` 脚本，`main` 也已接入自动发布。四阶段成果合并到 `main` 后，由 `release-and-pages.yml` 自动更新 `gh-pages` 和 `latest` Release，不需要再手动执行 `npm run deploy`。只有自动流程失败、且经作者确认时才手动发布。
     - 等待 Pages 构建完成，访问 <https://codevoyager-docx.github.io/CHU-World/>，核对首页引用的 JS/CSS 与最终构建、资源加载及四阶段代表功能。记录发布提交与验证结果。仅在本地生成离线 HTML 不会更新网站。同时下载 `latest` Release 里的 `CHU-World.html`，断网双击确认能进入漫游【新增 R23】。

---

## 三、每阶段执行完毕汇报格式（AI 遵循）

每个 Stage 完成后简明汇报：
1. 本阶段完成任务列表（`Txx`）与改动文件；
2. 汇报构建、单测及回归结果，列出本阶段生成的 `CHU-World.html`、Windows 和 macOS 启动验证结果，注明未实测项。
3. Stage 4 另报两份文档和 Pages 发布结果。若飞书匿名表单地址仍缺失，注明待配置项。填写 `FEEDBACK_CONFIG.formUrl` 后重新执行本地交付与线上发布流程。
