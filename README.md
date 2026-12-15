# 黑流树海 · 路线规划

> 《明日方舟》集成战略「黑流树海」的**逐步路线决策**技能。
> 它不排一条走两步就作废的死路线：每走一步、每探明一格、每次道具或 AP 变化后，都按最新状态重新计算下一步。

| 项 | 内容 |
|---|---|
| 技能名 | `arknights-blacksea-route` |
| 形态 | DSH Skill：`SKILL.md` + `references/` + `tools/`，工具链本身是纯 Python 命令行 |
| 覆盖 | 一~六层；四结局「盲目者所见」5×4、三结局「源流交汇处」6×5 |
| 运行环境 | Python 3.10+；自动截图需 MuMu + adb，也支持手动截图 |
| 版本 | **V1.2**（2026-12-16；明细以 [`CHANGELOG.md`](CHANGELOG.md) 为准） |
| 许可 | 除鹰角网络素材外为 MIT（见 [`LICENSE`](LICENSE)）；与鹰角网络无关，见文末[免责声明](#免责声明) |

**触发词**：「黑流树海」「树海路线」「理想源」「险路尽头」「这一跳值不值」「该进右区吗」。
反例见 [`evals/triggers.json`](evals/triggers.json)——泛化的「帮我规划路线」「明日方舟干员倍率」**不应**加载本技能。

> 本文是导览。**定价/道具真源**是 [`tools/rules.py`](tools/rules.py)，**规则真源**是 [`references/`](references/)，**流程真源**是 [`SKILL.md`](SKILL.md)。冲突时以它们为准。
> DSH 加载技能时只读 `SKILL.md`；本文件主要给人看。

---

## 目录

- [它解决什么问题](#它解决什么问题)
- [快速上手](#快速上手)
- [两个模式开关与三道必答闸](#两个模式开关与三道必答闸)
- [输出约定：四态判词](#输出约定四态判词)
- [工具地图](#工具地图)
- [规则库导航](#规则库导航)
- [状态文件与文件纪律](#状态文件与文件纪律)
- [依赖与环境](#依赖与环境)
- [维护、回归与改动纪律](#维护回归与改动纪律)
- [常见问题](#常见问题)
- [V1.2 更新摘要](#v12-更新摘要)
- [能力边界](#能力边界)
- [版本历史](#版本历史)
- [许可与免责声明](#免责声明)

---

## 它解决什么问题

黑流树海的路线规划不是「从 A 到 B 找最短路」：

- **连通关系固定，但每局地图随机**——同一层通常有 3~10 种构型，六层按结局分两张完全不同的图；边只能查构型表，不能看截图猜。
- **信息逐步揭示**——未知节点只能按距离带和数量配额算期望；探明一格、打掉一个节点就要重估。
- **资源是预算，不是必须清零的指标**——AP 要尽量换成整体收益；跳跃件是「1 AP 覆盖 d 格」，用错就少打一整格。图走到头就停，不为耗 AP 踩禁格或绕圈。
- **规则带分支**——分队模式决定理想源/普通分队的定价；终点模式决定每层最后一步落在哪里；二/三/四结局再各自加一层约束。

因此本技能的产物不是静态路线，而是一个**可转述、可复核的决策**：

| 玩家提供 | 技能给出 |
|---|---|
| 层数、起点、AP、现金、库存（截图或口述） | 这一步走哪、用什么道具、预期收益 |
| 理想源（树根）坐标、各层问询答案 | 备选是什么、为什么不如它 |
| 「探明了什么 / 掉了什么 / AP 剩多少」 | 什么条件下必须重算 |

### 三个设计选择

1. **表 > 图**：连通只认 `references/` 的构型边表；截图有遮挡、暗线、缩放失真，不能用来加边或删边。
2. **判词 > 作文**：执行方只转述求解器结论（`✅/⚠️/⏳/❌` + `--explain` 文案），不自行补充规则。
3. **人报 > 识别**：当前位置、树根坐标、库存以玩家口述为准，截图只是佐证。

### 为什么是「滚动」而不是「一次算完」

| 阶段 | 做什么 | 频率 |
|---|---|---|
| 开局 | 定构型、建状态、给粗方向（不是死路线） | 每层 1 次 |
| 滚动 | 每次移动/探明/掉落/AP 变化后，重算下一步 | 随时 |
| 收尾 | AP 见底时，重新评估剩余落点 | 每层末 |

**什么时候必须重算**：AP 变化、用掉或买到加工品、探明新节点、掉落影响估值、进入新层、树根被打掉。
**什么时候不必重算**：边表、已访问格、右区形状（这些是固定事实）。

---

## 快速上手

本技能通常放在工作区 `.dsh/skills/` 下由 DSH 自动发现；工具链也可以脱离 DSH 直接运行。
下面的命令默认你已经进入技能目录：

```bash
cd .dsh/skills/arknights-blacksea-route
```

### 0. 环境自检

```bash
python tools/pyenv.py
```

它会打印**当前解释器**和缺失依赖；缺依赖时会列出本机依赖齐全的解释器及可复制命令。

> ⛔ `pip` 所属的 Python 不一定是跑脚本的 Python——报「缺依赖」之前先看这里打印的解释器路径。

想先确认链路而不开游戏，可用自带示例跑一次：

```bash
python tools/route.py tools/examples/scene-L3-real.png --layer 3 --config L4 --ap 6 \
    --root 4,3 --items "标准引擎:2;鸣笛:1"
```

示例图是三层 L4，树根 `(4,3)`；应输出 `⚠️ 有条件可用（2 项风险…）`、103.8 分、9 步。
这里不是绿灯，是因为该示例走了**分阶段求解**，且右区边表按四邻接假设。

### 1. 先问两个模式开关

新对话第一次为玩家规划时，必须问清（相互独立，都要问）：

- **分队模式**：`N16文明开化` 还是 `普通分队`？
- **终点模式**：`全程追猎` 还是 `险路尽头`？

两轴正交，任意组合合法；N16文明开化推荐搭配全程追猎（理想源是「追猎进入时大概率出现」）。
工具**有默认值**（N16 / 全程追猎），但不传不会报错、只会静默按默认口径算——**不能靠默认**。

### 2. 进新层：一条命令

```bash
python tools/observe.py --mode N16文明开化 --end-mode 全程追猎 \
    --items "标准引擎:3;试作外骨骼:2" --explain
```

`observe.py` 会一次做完：**截图 → 标题 OCR 认层 → 小人定起点 → 起点 + 地标定构型 →
读 AP/节点/徽章 → 建场景 → 求解 → 全量校验 → 四态判词**。

玩家只需补图上没有的信息：

- **理想源坐标**（N16文明开化二~六层：玩家报了才传；普通分队不报 = 本层无理想源）。
- **道具库存**：`--items` 默认口径是**件数**（`标准引擎:2` = 2 件 = 6 次）；只剩 N 次数时写 `标准引擎:剩1次`，或 `标准引擎:2*1`（2 件各剩 1 次）。道具名必须用全名，见 [`references/01-加工品.md`](references/01-加工品.md)。
- **各层必答问询**（见下一节）。

自动截图可用 `tools/grab.py --scene`，或已安装的 `dsh-plugin-arknights-grab` 工具；都不行就请玩家现场截图后传 `--image`。
旧图闸、认图失败和识别错误现在统一走**输入错误**（exit 3），不会再变成 Python traceback。

### 3. 层内每一步：滚动重算

```bash
python tools/route.py 截图.png --layer 3 --config L4 \
    --mode N16文明开化 --end-mode 全程追猎 \
    --start 6,3 --ap 8 --visited "0,2;6,3" --root 6,3 \
    --items "报废轮子:2;结构性原理:1" --explain
```

两个模式开关在**每条命令**上都要透传（`--mode` / `--end-mode`）。

- `--start` 是**玩家当前所在格**，不是进层起点；`--visited` **必带**（已走过的格）。
- `--root` 仍要传：树根坐标只能人报，`--visited` 只抽掉它的 +2，不改节点类型。
- `--visited` 会从 `must` 中摘掉已走格，并抑制其重复计分/重复发 AP；格式错误直接判 `❌`。

进层用 `observe.py`，之后每一步用 `route.py --start/--visited`——两个命令别混用。

### 4. 常用可选参数

| 参数 | 作用 |
|---|---|
| `--right-zone 自动/有/无` | 三/四/五层右区有无。`有/无` 是**交叉核对**，不是覆盖开关；与截图格点宽度冲突会判 `❌` |
| `--right-dots "c,r;c,r"` | 四层右区空地圆点坐标，用来锁定形状；左区/带标签格的点会被拦下 |
| `--auto-dots` | 自动检测右区空地圆点；检测不到就退回多解 `⚠️` |
| `--joint` | 三/四/五层改为左右区整体求解（默认分阶段） |
| `--no-must` | 关闭普通必走点约束；三结局「先行一步」、二层四结局尽头、五层二结局入口等硬约束不关 |
| `--badge-none` | 玩家确报本局无白圈徽章时，把徽章读失败从 `❌` 降为 `⚠️` |
| `--labels-confirmed` | 玩家逐格核对过节点标签：仅把「节点标签」从待确认升为事实 |
| `--max-time <秒>` | 搜索/分段求解的总墙钟预算（默认：observe 240s，route 60s） |
| `--explain` | 附【结论】【下一步】【备选】【再看】【风险】转述文案 |

说明：

- `--labels-confirmed` **只管节点标签**；徽章像素、右区拓扑、猜出来的起点仍各自记「待确认」。
- `observe.py` 也支持透传 `--right-dots`、`--auto-dots`、`--joint`、`--no-must`、`--badge-none`、`--labels-confirmed`。
- `--auto-dots` 已在实拍上标定；模板/阈值见 `tools/label_ocr.py` 的 `DOT_*`。

---

## 两个模式开关与三道必答闸

| 时机 | 必须问清 | 参数 | 不答的后果 |
|---|---|---|---|
| 新对话首次规划 | 分队模式 | `--mode <N16文明开化｜普通分队>` | 静默按 N16 算（禁止） |
| 同上 | 终点模式 | `--end-mode <全程追猎｜险路尽头>` | 静默按全程追猎算（禁止） |
| 二层 | 四结局；险路尽头模式下答「要」再问是否已获取前置藏品 | `--four-ending <要｜不要>` `[--four-ending-pre <已获取｜未获取>]` | exit 2，拒绝求解 |
| 三层且本层无右区 | 三结局；答「要」再问前置收藏品 | `--three-ending <要｜不要>` `[--three-ending-pre <已获取｜未获取>]` | exit 2 |
| 五层且左区 3 个命运所指 | 二结局；答「要」可手报带徽章坐标 | `--second-ending <要｜不要>` `[--second-ending-node c,r]` | exit 2 |

- 问询只看层数与图上事实，不看玩家是否主动提；同一局滚动重算沿用答案，**不必重复问**。
- **三层有右区时不要问三结局**（有右区 = 走四结局线），也别传参数，否则工具按「用错」报错。
- **右区（熄日余径）有无自动判**：三/四/五层按格点宽度（完整 11/12/14 vs 左区 7/8/10；L8 为 9）。
  规则上是「**已获取四结局前置藏品且未获取三结局前置藏品**」才有右区；三结局前置已获取同样无右区。
  截图/识别拿不准时问玩家并传 `--right-zone 有/无` 做**交叉核对**——它与格点宽度冲突时会判 `❌`，应先重截/核对前置藏品，**不是覆盖识别结果的开关**。
- 五层左区 3 个命运所指时，本层终点由二结局问询决定，**优先于终点模式**（详见 [`references/28-五层二结局.md`](references/28-五层二结局.md)）。

---

## 输出约定：四态判词

最后一行永远是判词，共**四态**：

```text
✅ 可用（在本场景模型内已证最优；N 项输入待确认）        # exit 0
⚠️ 有条件可用（N 项风险…）                             # exit 0：有解，但未证明最优/依赖假设
⏳ 未定（搜索没跑完，不能判定无解）                      # exit 4：没搜完 ≠ 无解
❌ 不可用：<原因>                                       # exit 3：识别失败/数据矛盾/已证无解
```

判词上方还有两行，转述时都要带：

- `求解口径：` **计算**走到哪一步：`OPTIMAL`（证明最优）/ `FEASIBLE`（有解未证）/ `INFEASIBLE`（已证无解）/ `UNKNOWN`（没搜完）。
- `输　　入：` **结论建立在哪里**：事实 / 推断 / 待确认 / 期望。

**只要还有「待确认」项，`✅` 也不等于「真实地图上已证最优」**——那只是「在这张图（模型）里已证最优」。

`--explain` 会另附转述文案：**【结论】【下一步】【备选】【再看】【风险】**。
风险不是装饰：若末行是 `⚠️`，必须逐条转达风险；若末行是 `⏳`，只能说「没搜完、判不了」，不许说成无解，也不许自己补路线。

> ⛔ **输出门禁**：回复里出现上述任一栏目，本轮必须同时给出 `observe.py`/`route.py` 的判词原文（含末行与「求解口径/输入状态」两行）。给不出判词就只能报告识别结果或向玩家提问，不许自由作文。

退出码约定：

| 退出码 | 含义 |
|---|---|
| `0` | ✅ 或 ⚠️（可交付，⚠️ 必须附风险） |
| `2` | 必答问询未完成/参数用错（先问玩家，不是工具坏了） |
| `3` | ❌ 输入不可用/数据矛盾/已证无解 |
| `4` | ⏳ 搜索没跑完（不能判定无解） |

---

## 工具地图

### 入口

| 脚本 | 作用 | 何时用 |
|---|---|---|
| [`tools/observe.py`](tools/observe.py) | 截屏→认层→起点→构型→读 AP→求解→判词；含旧图闸/地图闸 | **进新层**；`--probe` 只测截图链路 |
| [`tools/route.py`](tools/route.py) | 读图→建场景→求解→全部校验，只出四态判词 | 已知层/构型；滚动重算 `--start/--visited` |

### 截图与识别

| 脚本 | 作用 |
|---|---|
| [`tools/grab.py`](tools/grab.py) | 从运行中的 MuMu 截图：连拍判稳定、判地图、`--scene` 出节点表 |
| [`tools/adb_find.py`](tools/adb_find.py) | adb/设备发现：显式 → 环境变量 → 缓存 → 常见路径 → PATH；原子化截图 |
| [`tools/board_read.py`](tools/board_read.py) | 截图 → 认层 + 建格 + 节点表（认不出层就报错，不瞎猜） |
| [`tools/label_ocr.py`](tools/label_ocr.py) | 节点标签 OCR、小人起点、`--badges` 白圈徽章 |
| [`tools/pixel_probe.py`](tools/pixel_probe.py) | OCR 读不到的白圈徽章字形（泪之聚落/线人/迷藏等） |
| [`tools/read_scene.py`](tools/read_scene.py) | **库不是命令行**：响应图与格点拟合，供其他脚本 import |

### 建模、求解与推断

| 脚本 | 作用 |
|---|---|
| [`tools/build_scenario.py`](tools/build_scenario.py) | 截图 → `scenario.json`（自动拼右区、支持六层两张图） |
| [`tools/apply_config.py`](tools/apply_config.py) | 用构型表覆盖定点节点/险路尽头，按模式与结局问询定价；支持 1~6 层 |
| [`tools/route_solver.py`](tools/route_solver.py) | 路线穷举/校验：`--check`/`--alts`/`--ban`；两段目标（先毛分、同分比道具价） |
| [`tools/solve_scan.py`](tools/solve_scan.py) | 按稀有道具预算扫描；只有**分数达可采纳上界**才算证明，同分只算启发式 |
| [`tools/infer.py`](tools/infer.py) | 数量约束跨格联立（「恰有 N 个」「必出类型只可能在 X」） |
| [`tools/expect_by_distance.py`](tools/expect_by_distance.py) | 距离带排除法：候选集 + 期望上下限 |
| [`tools/pool_candidates.py`](tools/pool_candidates.py) | 三/四/五层列出未知诡秘里的高价值候选 |
| [`tools/resident_infer.py`](tools/resident_infer.py) | 由流窜居民位置反推居民据点 |
| [`tools/rules.py`](tools/rules.py) | 道具/定价/授予/模式/结局规则的唯一真源 |

### 校验、回归与环境

| 脚本 | 作用 | 何时跑 |
|---|---|---|
| [`tools/check_configs.py`](tools/check_configs.py) | 构型表：边数/连通/端点/起点/尽头 | 改构型表后 |
| [`tools/check_scenario.py`](tools/check_scenario.py) | scenario 左区边与构型表逐条一致 | 手写/修改场景后 |
| [`tools/selftest_solver.py`](tools/selftest_solver.py) | 求解器/入口行为断言（当前 93 项） | 改求解器/入口后 |
| [`tools/selftest_lattice.py`](tools/selftest_lattice.py) | 格点/OCR/徽章/圆点/小人断言 | 改格点/OCR 后 |
| [`tools/selftest_observe.py`](tools/selftest_observe.py) | 旧图闸/地图闸/adb/grab 断言（当前 19 项） | 改 observe/grab/adb 后 |
| [`tools/regress.py`](tools/regress.py) | 分数/步数/未截断/定价指纹回归；`--quick` 快速冒烟 | 改求解器/定价后 |
| [`evals/run_evals.py`](evals/run_evals.py) | 文档事实与工具输出断言 | 改文档/规则后 |
| [`tools/sweep_runs.py`](tools/sweep_runs.py) | 清理 `runs/` 中不合命名规范的场景 | 每层结束前 |
| [`tools/pyenv.py`](tools/pyenv.py) | 解释器/依赖自检 | 每条链路开始前 |

### 离线维护

`tools/offline/` 只用于**重建或核验构型表**，不参与对局：
`grid_fit.py`（格点标定/残差）、`edge_check.py`（连线判定）、`edge_builder.py`（从构型图重建节点+边）、`exceptions.json`（人工裁定白/黑名单）。

---

## 规则库导航

| 主题 | 文件 |
|---|---|
| 基础规则 | [`01-加工品`](references/01-加工品.md)、[`02-地图与险路`](references/02-地图与险路.md)、[`03-节点收益`](references/03-节点收益.md)、[`04-推演规则`](references/04-推演规则.md)、[`08-零件表`](references/08-零件表.md)、[`20-一层特殊规则`](references/20-一层特殊规则.md) |
| 地图与构型 | [`06-距离表`](references/06-距离表.md)、[`17-一层`](references/17-一层构型.md)、[`09-二层`](references/09-二层构型.md)、[`10-三层左区`](references/10-三层左区构型.md)、[`12-三层全图`](references/12-三层全图.md)、[`11-四层左区`](references/11-四层左区构型.md)、[`16-四层全图`](references/16-四层全图.md)、[`13-五层左区`](references/13-五层左区构型.md)、[`14-五层全图`](references/14-五层全图.md)、[`15-六层`](references/15-六层构型.md)、[`起点表.json`](references/起点表.json) |
| 流程与校验 | [`23-操作流程`](references/23-操作流程.md)（逐步手册）、[`22-截图与定价流程`](references/22-截图与定价流程.md)、[`18-边表构建与校验`](references/18-边表构建与校验.md)、[`19-已知坑`](references/19-已知坑.md)、[`21-协作协议`](references/21-协作协议.md) |
| 结局分支 | [`24-二层四结局`](references/24-二层四结局.md)、[`25-右区有无`](references/25-右区有无.md)、[`26-三层三结局`](references/26-三层三结局.md)、[`27-三结局徽章`](references/27-三结局徽章.md)、[`28-五层二结局`](references/28-五层二结局.md) |
| 事件 | [`07-事件表`](references/07-事件表.md) |

`03-节点收益`、`01-加工品`、`02-地图与险路` 是长文：**先按小节标题搜索，再只读对应片段**，不要整份通读。
规则/定价真源在代码里：

- 道具数值：[`tools/rules.py`](tools/rules.py) `ITEM_DEFS`
- 分层定价：[`tools/rules.py`](tools/rules.py) `LAYER_PRICES`
- 必答问询校验：[`tools/rules.py`](tools/rules.py) `layer{2,3,5}_answer_errors`

---

## 状态文件与文件纪律

每局维护一个 scenario JSON，**它是唯一事实**；每次只增量更新，不重建：

| 字段 | 含义 | 何时改 |
|---|---|---|
| `start` / `edges` | 玩家当前所在格 / 构型边表 | 进层定一次；滚动时 `start` 更新 |
| `nodes` | 每格当前已知类型 | 每次探明 |
| `values` | 本层定价 | 由 `rules.py`/建场景生成，一般不手改 |
| `ap` / `grants` | 当前行动力 / 尚未领取的 +AP | 每步 |
| `items` | 库存（件数与剩余次数） | 用掉/买到 |
| `visited` | 已访问/已触发过的格（滚动重算用） | 每步追加 |
| `mode` / `end_mode` | 两个模式开关 | 全局不变 |
| `four_ending` / `four_ending_pre` | 二层四结局答案 | 全局不变 |
| `three_ending` / `three_ending_pre` | 三层三结局答案（仅无右区） | 全局不变 |
| `second_ending` / `second_ending_node` | 五层二结局答案 | 全局不变 |
| `has_right` / `final_type` / `final` | 右区有无 / 终点约束 | 进层或问询后定 |
| `clamp_items_at` | 进入后所有加工品次数强制→1（五层二结局的右区命运所指） | 问询后定 |

文件纪律：

- **runs 只有一个**：工作区根的 `runs/`；场景命名 `L{层}-c{构型}-{HHMM}.json`，例如 `runs/L1-c3-1535.json`。六层构型名可以是 `唯一` / `源流`。
- **每层只留一份**：重算直接改它或同名覆盖；时间戳只用于区分不同对局，不是每次新建。
- **坐标不落盘**：坐标每次现算；不要建 `tmp_*.json`、`_A.json` 这类临时文件。
- 每层结束前：`python tools/sweep_runs.py --dry-run` 预览，再 `python tools/sweep_runs.py` 真删。
- 不要手抄 OCR 表格进 scenario。

---

## 依赖与环境

| 依赖 | 用途 | 缺失时 |
|---|---|---|
| Python 3.10+ | 全部工具 | 无法运行 |
| `numpy`、`Pillow` | 图像、格点、像素探针 | 识别与建场景不可用 |
| `rapidocr_onnxruntime` + `onnxruntime` | 节点标签、层名、徽章 OCR | 让玩家口报，**不要退回色度猜类型** |
| `scipy` | 滚动时「玩家站在带标签节点上」判定、连通域 | 打 `⚠️` 降级，不是静默 |
| `adb` + 运行中的 MuMu | 自动截图 | 手动截图 + `--image` |
| `dsh-plugin-arknights-grab`（可选） | 模型内直接调 `arknights_grab` | 用 `grab.py --scene` 或手动截图 |

安装示例（装到**跑脚本的那个解释器**）：

```bash
python -m pip install numpy pillow rapidocr-onnxruntime onnxruntime scipy
```

当前版本开始，`grab.py` 会优先读取环境变量 `ARKNIGHTS_PYTHON` 指定的解释器来执行需要 OCR 的兜底识别；adb 路径可用 `ARKNIGHTS_ADB` / `--adb` / `--device` 指定。

---

## 维护、回归与改动纪律

### 改哪里

1. **改定价/道具/授予**：先改 [`tools/rules.py`](tools/rules.py)（唯一真源），再同步 `references/01-加工品.md` 等对照表。
2. **改规则**：改 `references/`。
3. **改流程**：改 [`SKILL.md`](SKILL.md)，并把逐步命令同步到 [`references/23-操作流程.md`](references/23-操作流程.md)。
4. **改完追加 CHANGELOG**：格式 `日期 ｜ 来源 ｜ 改了什么`；覆盖别人的改动前先读 `CHANGELOG.md`。

### 必跑回归

| 改了什么 | 必跑 |
|---|---|
| 求解器 / 定价 / 入口 | `python tools/selftest_solver.py`，再 `python tools/regress.py --quick` |
| 格点 / OCR / 徽章 | `python tools/selftest_lattice.py` |
| observe / grab / adb | `python tools/selftest_observe.py` |
| 构型表 | `python tools/check_configs.py` |
| scenario / 边表 | `python tools/check_scenario.py <场景> --layer N --config X` |
| 文档 / 规则 | `python evals/run_evals.py` |
| 定稿 | `python tools/regress.py`（全量，收尾跑一次） |

回归节奏：**调整 → selftest + `regress --quick` → 定稿 → 全量一次**。
定价合法变化时用 `regress.py --accept-pricing` 更新指纹——先复核期望值再更新。

### 两条禁令

- ⛔ **不要凭截图改边表**：截图不能用来否定或补充构型表；要改先跑 `check_configs.py`。
- ⛔ **不要手推邻接**：「这两格应该连着吧」的直觉不许写进路线；边只从构型表读。

---

## 常见问题

**Q：抓图失败怎么办？**
先 `python tools/observe.py --probe` 看链路；再 `--adb <路径>` / `--device 127.0.0.1:16384`。
仍失败就让玩家现场截图后传 `--image`（必须 5 分钟内；只有复盘才 `--allow-stale`）。
⛔ 不要翻 `runs/shots/` 里的旧图——那是别的对局/别的层。

**Q：认不出层？**
标题 OCR 是唯一权威；认不出时用 `--layer N` 兜底（`observe.py`/`route.py`）；
`label_ocr.py` 现在给了 `--layer` 后可省略 `--cols/--rows`；`grab.py` 仍可用 `--cols/--rows` 指定网格。
⛔ 不要默认 11×5 硬读。

**Q：工具报「起点不符」/ 和玩家说的位置冲突？**
以玩家口报为准：滚动时用 `route.py --start c,r` 覆盖，进层识别时用 `label_ocr.py --start c,r`；截图只作佐证。构型冲突先停下核对，别硬算。

**Q：右区到底有没有？**
工具按格点宽度自动判；拿不准就问玩家后传 `--right-zone 有/无` 做交叉核对。
无右区时不预留 AP、右区必走点全部失效，也不许再报「右区没进去」。

**Q：二层/三层/五层直接 exit 2？**
必答问询没完成（见「两个模式开关与三道必答闸」）。补齐参数再跑，同一局滚动沿用答案。

**Q：缺 OCR / 缺 scipy？**
先跑 `pyenv.py` 看解释器路径。缺 OCR → 让玩家口报，**不要**退回色度猜类型；缺 scipy → 滚动起点判定会打 `⚠️` 降级，不是静默失败。

**Q：`runs/` 目录很乱？**
`python tools/sweep_runs.py --dry-run` 预览会删什么，确认后再真删。规范是每层一份。

**Q：六层为什么步数这么少？**
六层基础 AP 追猎 4 / 险路尽头 5；N16 打树根/理想源 +2 → 6 ／ 7 步，普通分队 4 ／ 5 步。
四结局「盲目者所见」所有加工品在该层每件只剩 1 次；三结局「源流交汇处」不夹次数、按默认耐久。

**Q：结果违反直觉，能直接改吗？**
先怀疑模型缺规则（查 `references/19-已知坑.md`）。人可以否决程序的最值，但**必须给理由**，写进 `tools/offline/exceptions.json` 或 CHANGELOG——每次否决 = 一条新规则。

---

## V1.2 更新摘要

V1.2 是一次**全量审计 + 性能专项**版本，明细见 [`CHANGELOG.md`](CHANGELOG.md) 的 `V1.2` 条目。

### 正确性修复（重点）

- **求解器**：截断时不再回落 `must` 把「没搜完」当「已搜完」；`final` 坐标错误直接报错；CLI 改用 argparse，`--check` 失败返回非 0；补齐 `DEFAULT_VALUES` 缺失键；校验道具 `cost`；修复密道双必走点、已访问格 grant 重复计数、阶段 B 截断状态、`solve_scan` 截断无解误标等问题。
- **入口/建场**：六层树根不再被定点覆盖误杀；徽章检测失败真正触发 `❌`/`INVALID` 闸门；右区空地圆点过滤收口；滚动重算时右区起点不再被误判构型外；`--visited` 格式错误判 `❌`；`apply_config` 支持五层二结局并保留六层树根；`infer`/`expect_by_distance` 修复 `--revealed` 坐标解析与右区污染；`sweep_runs` 支持中文构型名。
- **OCR/抓图**：OCR 断字标签先合并再校正；空地圆点外圈背景终于被采样；小人阈值从 40 降到 12；`label_ocr` 自检失败返回非 0；三/四/五层列数不再依赖 `--badges`；`grab` 修复兜底路径、默认目录、标题输出、退出码；`adb capture` 改原子写入；`observe` 统一输入错误 exit 3 并补参数透传。
- **文档**：同步修正二层小径硬/软终点、五层二结局终点、右区存在条件、曲折密道橡果例外、求解目标、AP=0 免 AP 件口径、六层旧分数/死引用、小模型执行卡等。

### 性能优化（实测）

| 项目 | 优化前 | 优化后 |
|---|---:|---:|
| 示例图 `read_scene.response_map` | 约 4.5s | **0.097s** |
| `board_read` 示例图完整识别 | 约 13.7s | **约 3.6s** |
| `route.py` 示例 | 7.2s | **约 3.8–4.8s** |
| `observe.py` 示例端到端 | 曾重复 OCR/子进程 | **约 3.6–5.0s** |
| `regress.py` 全量 | 54.4s | **约 42–43s** |
| L3-regression 5M 节点探针 | 12–13s | **9.1s** |

关键改动：`iconness` 积分图向量化；整图 OCR 按 `路径+size+mtime_ns` 缓存并供 observe→route 进程内复用；`observe.py` 直接进程内调用 `route.main`；求解器走法枚举共享 `items` 元组、预存 grant、热路径内联 budget。

### 验证

- `selftest_solver.py` **93/93**
- `rules.py --check` **36/36**
- `selftest_lattice.py` 全部通过（含新增 4 组）
- `selftest_observe.py` **19/19**
- `check_configs.py` 0 处问题
- `regress.py` 全量通过，定价指纹不变

> 仍待玩家裁定的规则问题（未擅自改价/改规则）：五层左区凶戾 `9m/k` 的 `m` 取法仍未实现，工具当前按 `1.5` 兜底；六层普通作战 `作战=3` 与「三层起不走普通作战」的总口径未统一；部分历史文档中的五层紧急作战总数举例仍待统一。

---

## 能力边界

| 能做 | 不做 |
|---|---|
| 按构型边表求最优/次优路线 | 不替你操作游戏（截图只读，不点按钮） |
| 识别层、起点、节点类型、白圈徽章 | 不替你决定位置（以口报为准）、不猜树根/库存/现金 |
| 按库存分配跳跃件、算 AP 收支 | 不预测未探明格的真实类型（只给期望） |
| 用数量约束跨格联立推断 | 不保证游戏版本更新后规则仍正确 |
| 复核路线：回头步、必走点、终点类型 | 不提供战斗打法、干员练度建议 |

---

## 版本历史

| 版本 | 日期 | 说明 |
|---|---|---|
| **V1.2** | 2026-12-16 | 全量审计与性能优化：修复求解器/入口/OCR/抓图多项 bug；`observe`→`route` 单次 OCR 与进程内调用；`response_map`/回归明显提速。明细见 [`CHANGELOG.md`](CHANGELOG.md) 的 `V1.2`。 |
| V1.1 | 2026-11-02 | 四态判词、输入可信度、限时/节点上限、`dropped` 账目等；`route_solver` 常量项优化（-32%）。 |
| V1.0 | 2026-10-31 | 首个开源版本（一~六层、四结局、三结局、二结局）。 |

---

## 相关文档

- [`SKILL.md`](SKILL.md) — 可执行流程（先读这个）
- [`references/23-操作流程.md`](references/23-操作流程.md) — 每层强制步骤的逐步手册
- [`references/19-已知坑.md`](references/19-已知坑.md) — 规划中犯过的错与对应判据
- [`tools/rules.py`](tools/rules.py) — 道具/定价唯一真源
- [`CHANGELOG.md`](CHANGELOG.md) — 全部改动、事故与验证记录
- [`smallmodel/README.md`](smallmodel/README.md) — 本地小模型执行卡与接线
- [`LICENSE`](LICENSE) — MIT 许可全文
- [`references/LICENSE.md`](references/LICENSE.md) — references/ 内哪部分随 MIT、哪部分不随

---

## 免责声明

**本项目是玩家自发的第三方工具，与鹰角网络（Hypergryph）及《明日方舟》官方没有任何关联，未经其授权、认可或背书。**

1. **商标与素材**：「明日方舟」「集成战略」「黑流树海」以及游戏内的节点名、术语、机制文案，其版权与商标均归鹰角网络所有。仓库内的样例截图（`tools/examples/*.png`）取自游戏画面，仅用于说明识别流程与徽章字形，属指称性使用；如权利人认为不妥，提出即可移除，不必先走许可流程。**这部分内容不随本项目的 MIT 许可授权。**
2. **不做的事**：不提供、不分发游戏本体或任何游戏资源文件；不修改、不注入游戏客户端，不绕过反作弊与登录校验；不提供任何形式的自动化操作。截图功能只读取**本机**模拟器或设备的画面（`adb exec-out screencap`），图片不外传、不入库。
3. **数据准确性**：游戏机制与数值随版本更新变化，本项目按「尽力而为」维护，**不保证**与最新版本一致，也不对基于本工具得出的路线收益作任何承诺。规则存疑时以游戏内实际表现为准。
4. **第三方依赖**：运行依赖 Pillow、numpy、scipy、rapidocr_onnxruntime、onnxruntime 等，均按其各自许可证（MIT / BSD / Apache-2.0 等）分发，本项目不重新分发其源码；可选截图插件 `dsh-plugin-arknights-grab` 同理。
5. **风险自担**：本软件按「现状」提供，不附带任何明示或暗示担保。因使用本工具产生的游戏账号风险、数据损失或其他后果，由使用者自行承担。

## 许可

**本项目除鹰角网络拥有版权的内容外，其余部分以 MIT 许可发布**（全文与范围说明见 [`LICENSE`](LICENSE)）。

| 范围 | 许可 |
|---|---|
| `tools/` 代码、`SKILL.md`、`README.md`、`smallmodel/`、`evals/`、`CHANGELOG.md`、作者自写的样例数据 | **MIT** |
| `references/` 的**文字表述、章节编排、表格与推导方法** | **MIT** |
| `references/` 里出现的游戏名称与术语、节点名/道具名、机制数值本身 | **不随本许可授权**（逐项见 [`references/LICENSE.md`](references/LICENSE.md)） |
| 游戏画面截图（`tools/examples/*.png`） | **不随本许可授权**，版权归鹰角网络 |
| 第三方依赖（Pillow、numpy、scipy、rapidocr_onnxruntime、onnxruntime 等） | 各自的许可证 |

引用、复制或再分发本项目时，请保留 `LICENSE` 中的范围说明，且不得声明鹰角网络对本项目有任何授权或背书。
