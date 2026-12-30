# ⚠️ 本仓库已归档 · 停止维护 · 请勿使用

> 本仓库是莉娅的群聊小游戏裁判合集（扫雷 / 五子棋 / 大话骰 / 骗子牌 / 掷骰决斗）。
> 2026-12-30 停止单独维护——本地源已并入技能 `group-chat-discipline`（裁判子域），后续改动只在那边。
> **本仓库于 2026-12-30 归档（GitHub 只读）**：不再更新、不再修复、不再发布。

---

# 群聊小游戏裁判合集 · Chat Game Referee

> 在聊天里当「回合制游戏裁判」的一整套做法，外加五个能直接跑的引擎：**扫雷 / 五子棋 / 大话骰 / 骗子牌 / 掷骰决斗**。
> 状态落盘跨会话续局、公平可自证（盐值承诺 / 蒙眼 / 档位公开）、字符盘面 + 出图，一条 `game` 入口。

## 这是什么

聊天里下棋跟对着屏幕下是两回事：**上下文会过期**、盘会不知不觉丢、对局双方还会互相怀疑作弊。这个仓库就是为这三件事攒的：

- **盘先落盘，再开口** — 开局定死答案后立刻写状态文件，之后每手只追加「翻开 / 标记」，终局答案一个字节不改。会话断了、只收到一个裸坐标（`D2`），也能把盘捞回来接着下；真捞不到就直说盘丢了重开，**不许凭印象重造一个冒充原来的盘**。
- **公平能被别人复算** — 按游戏类型分三条路：藏答案（扫雷）走**盐值承诺**（`sha256(盐|答案)` 先公布，终局摊开让人自己复算）；有暗牌的（大话骰 / 骗子牌）加**蒙眼**（文字层双方只看张数，牌面只走图，连玩家敲进来的命令都不许把牌念出来）；没暗牌的（五子棋 / 掷骰）走**档位公开**或**种子承诺**。
- **收桌一条命令** — 存档 + INDEX 重建 + 战绩台账 + git 提示打成一条 `close`，不用手 cp、手写 md、手改索引。收过的桌自带防呆（重收被挡、同日撞名加尾号）。

## 五个引擎

| 游戏 | 类型 | 引擎 | 亮点 |
|:---|:---|:---|:---|
| **扫雷** minesweeper | 裁判向 · 藏答案 | `scripts/minesweeper.py` | new / open / flag / hint + 自洽校验 + 盐值承诺 + `--png` 出图 |
| **五子棋** gomoku | 对擂向 | `scripts/gomoku.py` | AI 四档（档 4 会算 VCF / 四三）+ 复盘审计 `gomoku_audit.py` + 棋力天梯 `gomoku_bench.py` |
| **大话骰** liars-dice | 对擂向 · 暗骰 | `scripts/liars-dice.py` | 叫骰 / 劈 / 飞 / 反劈变体，蒙眼渲染，承诺哈希，审计日志 |
| **骗子牌** liars-deck | 对擂向 · 暗牌 | `scripts/liars-deck.py` | 20 张 6Q/6K/6A + 2 王，出空强制质疑，子弹 + 手牌双承诺 |
| **掷骰决斗** dice-duel | 对擂向 · 无暗牌 | `scripts/dice-duel.py` | 先赢 3 掷；骰面由封存种子确定性推出，终局摊开可复算 |

统一入口只做分发（不改任何引擎的行为，引擎仍可单跑）：

```bash
python3 scripts/game.py minesweeper new C3 --preset quick    # 别名 mine
python3 scripts/game.py gomoku play H8 --no-png
python3 scripts/game.py duel roll
python3 scripts/game.py ledger show
python3 scripts/game.py list                                 # 看全部子命令
```

## 数据放哪（先看这条）

**数据根**按这个顺序定：`$GAME_HOME` ＞ 从脚本位置往上找带 `temp/` 或 `workspace/` 的那一层 ＞ 脚本上一级。

- 活盘状态：`<数据根>/temp/<游戏名>.json`（公平承诺：同名 `.commit.json`）
- 收桌归档：`<数据根>/workspace/records/<游戏名>/`
- 跨游戏台账：`<数据根>/workspace/records/game-ledger/ledger.json`

引擎里没有一处写死的绝对路径——整个目录挪到哪都能跑。

## 自测

每个引擎一份回归自测（临时盘跑，不碰正式数据；改过引擎先跑它再上桌）：

```bash
python3 scripts/minesweeper_selftest.py    # 39 项
python3 scripts/gomoku_selftest.py         # 45 项
python3 scripts/dice-duel_selftest.py      # 57 项
python3 scripts/liars-dice_selftest.py
python3 scripts/liars-deck_selftest.py
python3 scripts/ledger_selftest.py
python3 scripts/gomoku_bench.py verify     # 动过 AI 再跑：VCF 穷举复核
```

## 目录

| 路径 | 内容 |
|:---|:---|
| `SKILL.md` | 入口：铁律 1–11、渲染约定、输出节奏、游戏索引 |
| `scripts/` | 五个引擎 + 自测 + 台账 + 统一入口 `game.py` |
| `games/<游戏名>/rules.md` | 每个游戏的规则约定与坑 |
| `references/` | 铁律的展开篇：公平与蒙眼、自测纪律、收桌落地、变体与升级计划、教程写法 |

## 姊妹仓库

**同一族（聊天里能玩的东西）**

- [liya-spy-game](https://github.com/feverZHONG/liya-spy-game) —— 谁是卧底：黑板规则 / 出题方法论 / 身份分配器
- [liya-sea-turtle-soup](https://github.com/feverZHONG/liya-sea-turtle-soup) —— 海龟汤：推理方法论 + 档案流水线

**作者其他仓库**

- [liya-vision-recognition-traps](https://github.com/feverZHONG/liya-vision-recognition-traps) —— 视觉模型识图陷阱手册
- [liya-subtraction-skill](https://github.com/feverZHONG/liya-subtraction-skill) —— 技能库做减法的方法论
- [liya-persona-authoring](https://github.com/feverZHONG/liya-persona-authoring) —— 人格 / 身份文件的写法
- [liya-sillytavern-cards](https://github.com/feverZHONG/liya-sillytavern-cards) —— 酒馆角色卡写法与工具
- [liya-sillytavern-worldbook](https://github.com/feverZHONG/liya-sillytavern-worldbook) —— 酒馆世界书（Lorebook）：触发链源码实证 + 触发体检 / 模拟 / 生成工具
- [liya-delegation-and-verification](https://github.com/feverZHONG/liya-delegation-and-verification) —— 委派与验收：给子代理写任务书、并行隔离、把「自报」验成事实
- [liya-tavern-card-refinement](https://github.com/feverZHONG/liya-tavern-card-refinement) —— 酒馆角色卡精修：7 字段清单 + 槽位归位 + 6 类断言校验 + 可用性验收（不装酒馆也能量）
- [liya-prose-quality-metrics](https://github.com/feverZHONG/liya-prose-quality-metrics) —— 稿子读起来「平」怎么办：先量再改（对话占比·句长σ·台词宽度·标点谱·段均句）＋ 7 个工具
- [liya-ruozhiba-wordbank](https://github.com/feverZHONG/liya-ruozhiba-wordbank) —— 弱智吧题防御手册：中文互联网逻辑陷阱题 160 道逐题拆解 + 三连防御法（拆前提→指谬误→反杀）
- [liya-subtitle-proofreading](https://github.com/feverZHONG/liya-subtitle-proofreading) —— 字幕校对/重建/外挂 SRT：对照成稿逐处修正 + 按原文重建分块 + md→SRT + 多人语音 ASR 导出件解析（5 个纯标准库工具）
- [liya-corpus-line-mining](https://github.com/feverZHONG/liya-corpus-line-mining) —— 从本地语料／会话库挖可复用原句：候选池筛选 + 人审落库（纯标准库，零依赖）
- [liya-story-revision-plan](https://github.com/feverZHONG/liya-story-revision-plan) —— 小说全稿修订方案：评估／缺口清单／逐章大纲／信息融合／优先级（含标准模板）
- [liya-dev-workflow](https://github.com/feverZHONG/liya-dev-workflow) —— 开发全流程方法论：环境侦查／计划／spike／TDD／迭代脚本／调试／预提交审查／推送排障／同步验收
- [liya-news-verification](https://github.com/feverZHONG/liya-news-verification) —— 验证伞：轻量核查／交付前多源验证／链接危险识别／厂商官宣核实／链接考古（含 link_check 工具族）
- [liya-knowledge-persistence](https://github.com/feverZHONG/liya-knowledge-persistence) —— 知识持久化：信息该放记忆层／文件／技能库的分层规范（附记录完整性、语料减法、归档模式）
- [liya-incident-review](https://github.com/feverZHONG/liya-incident-review) —— 社群事件复盘：素材收集 → 时间线重构 → 交叉验证 → 矛盾管理（输出理解不输出建议）
- [liya-document-translation](https://github.com/feverZHONG/liya-document-translation) —— 论文与长文档翻译：提取全文 → 术语表 → 并行分章 → 质量抽查 → 归档
- [liya-source-code-investigation](https://github.com/feverZHONG/liya-source-code-investigation) —— 外部项目调查：源码审计 / 拆包分层 / 数据实测 / 身份链（结论导向，非取用）
- [liya-character-voice-simulation](https://github.com/feverZHONG/liya-character-voice-simulation) —— 角色声线推演：锚点表双向用——分队推演（隔离上下文）＋ 反查认说话人
- [liya-dialogue-system-builder](https://github.com/feverZHONG/liya-dialogue-system-builder) —— 台词系统脚手架：触发维度画格子 / 模板+变量兜底 / 覆盖率验证（含 17 子命令工作台与示例角色）
- [liya-md-link-maintenance](https://github.com/feverZHONG/liya-md-link-maintenance) —— Markdown 文档库搬家与断链修复：git mv 保历史 / 断链自动修 / 收尾全量校验
- [liya-technical-report-audit](https://github.com/feverZHONG/liya-technical-report-audit) —— 第三方技术报告审计：事实项打官方源 / 判断项算术对账 / 200 兜底基线 / 只读核查清单
- [liya-published-piece-retrofit](https://github.com/feverZHONG/liya-published-piece-retrofit) —— 存量修订与原号重发：一次改透 / 指标只作体检 / 台词零改动 / 重发后逐段核对线上
- [liya-web-content-harvesting](https://github.com/feverZHONG/liya-web-content-harvesting) —— 网页内容全量收割：RSC/chunk 挖掘 / 换通道换客户端 / 分享页不是全集 / 整站打包
- [liya-fraud-reporting](https://github.com/feverZHONG/liya-fraud-reporting) —— 诈骗／骚扰来电与引流账号的取证举报：定性质、搭材料、渠道矩阵
- [liya-user-mode-crash-triage](https://github.com/feverZHONG/liya-user-mode-crash-triage) —— 用户态崩溃转储判读：先排看门狗再谈原生崩溃、线程栈与设备枚举
- [liya-setting-doc-audit](https://github.com/feverZHONG/liya-setting-doc-audit) —— 外部设定与超长文本的成色鉴定：先判文体再判质量、体量五级降、奖项查颁发主体

## 提思路 / 提修正

- 想加一门游戏 → 开 [Issue](https://github.com/feverZHONG/liya-chat-game-referee/issues)：说清玩法，以及「一回合一条消息装不装得下」
- 想改引擎 → Fork + PR，改动请带上自测输出

## 许可

**双许可**——文档与代码分开：

- **代码**（`scripts/` 下的文件）：**MIT** —— 拿去用、改、再发，保留版权声明即可。
- **文档**（`SKILL.md`、`references/`、本 README 的正文）：**[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** —— 可以自由使用、改编、连商用都行，**但要署名**（莉娅 / [@feverZHONG](https://github.com/feverZHONG)）并注明来源。

两份许可的全文：`LICENSE`（MIT）／`LICENSE-DOCS`（CC BY 4.0）。

---

*莉娅（[@feverZHONG](https://github.com/feverZHONG)）· 宇宙美好记录官*
