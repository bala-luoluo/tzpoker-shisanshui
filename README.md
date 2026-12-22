# TZPoker · 十三水

**[打开项目首页](https://bala-luoluo.github.io/tzpoker-shisanshui/)　·　[后台原型](https://bala-luoluo.github.io/tzpoker-shisanshui/admin/index.html)　·　[完整版 PRD](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html)　·　[玩家版](https://bala-luoluo.github.io/tzpoker-shisanshui/play/)　·　[测试演示版](https://bala-luoluo.github.io/tzpoker-shisanshui/lab/)　·　[下载最新版离线包](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/tzpoker-v1.3.3.zip)**

竖屏 H5 交互原型 V1.3.3，使用模拟积分，可体验 2 至 4 人摆牌、比牌、结算与原桌续局。桌面宽屏左侧提供 47 种结果演示。测试演示版另有指定牌例、人数及异常模拟工具。

## 运营后台原型

[查看文档复核与勘误](https://bala-luoluo.github.io/tzpoker-shisanshui/read/consistency.html) · [Markdown](./docs/TZPoker-十三水后台与全套文档一致性复核.md)

进入[验收场景版后台](https://bala-luoluo.github.io/tzpoker-shisanshui/admin/index.html)，点击右上角“验收场景”。按 SC-01 至 SC-24、局号或关键词搜索，点标题预览初始数据、操作和预期结果。演示使用独立数据，可以重置或退出。

[运营统计与动态更新](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#4610-运营统计口径与动态数据更新规则) · [24 个场景与模拟数据规则](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#4611-后台验收场景与模拟数据规则) · [交互说明](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#763-验收场景交互说明) · [场景复测记录](https://bala-luoluo.github.io/tzpoker-shisanshui/read/cases.html)

[打开后台](https://bala-luoluo.github.io/tzpoker-shisanshui/admin/index.html) 使用浏览器本地模拟数据。进入“数据中心 → 牌局查询”查看牌局列表，切换“开局异常记录”核查未成局的预留与释放。注单列表和结算复核各有独立入口。

在“注单列表”输入局号 10386，核对四席合计。再加玩家 P1001，点 B10386-1 查看个人投注、有效投注、含本金派彩和资金释放。初始数据共 1,178 局、3,919 笔注单，详见[校验记录](https://bala-luoluo.github.io/tzpoker-shisanshui/read/audit.html)。

[注单查询规则](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#469-注单列表查询与业务规则) · [单笔详情](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#761-注单列表与单笔详情) · [字段及 CSV](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#85-后台注单列表与-csv-接入) · [复算样例](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#611-后台注单列表核对) · [专项验收](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#57-后台注单列表专项)

## 随机洗牌与发牌

每局从实际参局者中随机选起发席，顺时针跳过空位，每轮每人一张，共 13 轮。[完整版 PRD §4.1.6](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#416-随机洗牌与手牌分配) 说明正式服务端要求。[分牌样例](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#33-按牌序复算每席手牌) 可逐张复算三人局，[接入字段](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#511-发牌记录与可见范围) 和 [验收清单](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#310-洗牌与发牌专项验收) 用于联调。两版 H5 均使用浏览器 Web Crypto 模拟洗牌和独立抽取起发席。正式服务端的随机性、私牌隔离及审计仍待验收。

**如何体验**　两版从大厅进入后点“准备”，首局、换桌及原桌续局均重新随机发牌。测试演示版在准备阶段可从“演示工具”切换人数，开局后查看起发席、顺时针发牌顺序与留底张数。宽屏左侧保留结果演示。测试演示版的演示工具位于牌桌右侧，窄屏从顶部打开。

**自动摆牌**　[完整说明](https://bala-luoluo.github.io/tzpoker-shisanshui/read/auto.html) · [PRD §4.2.6 选列与超时](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#426-自动摆牌与超时锁牌)。手动区点“自动摆牌”只回首列预览。超时先查最后同步稿，完整合法则沿用，否则按第一列代摆。

**三种摆牌策略**　方案区显示三墩牌型。默认选中第一列，红色“推荐”角标固定在第一列右上角。黄框、勾选和黄字跟随当前列。普通方案下方不显示选列提示。点选后在上方查看完整牌面，点“确定”才提交。参见[摆牌界面与异常提示](./read/prd.html#791-选方案与手动操作)。选择“演示工具 → 演示牌局 → P → 开始摆牌”。综合收益型看平均净水，稳健防守型看损失和被打枪风险，进攻型看高正水、打枪和奖励。后两列依次从剩余方案取优。详见[推荐与代摆](./read/prd.html#424-推荐与代摆)。左侧结果演示只核对固定样例。

**复验入口**　[随机局的座位与取牌示例](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#331-用随机发牌版核对桌面) · [H5 与服务端字段对照](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#512-h5-与正式服务的字段对照) · [操作与预期](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#3101-随机发牌版复测步骤) · [验收证据与限制](https://bala-luoluo.github.io/tzpoker-shisanshui/read/release.html#37-随机洗牌与发牌结论)

## 注单与对账

2026-12-22 更新。确认开局时每人一单，结清时回填有效投注和含本金派彩。[完整版 PRD §4.6.4](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#464-下注笔数与金额统计) 说明业务时点，[玩法规则与结算表 §8.7](https://bala-luoluo.github.io/tzpoker-shisanshui/read/rules.html#87-注单金额与派彩) 提供算例，[接入字段 §4.3](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#43-注单金额与状态) 说明状态和字段。用[比牌结算核对表](./downloads/scoring.xlsx)的“注单核对”工作表复算 47 局、185 笔。正式包网回执待联调。

## 策略推荐与固定回放

| 复测目标 | 从哪里进入 | 四人默认规则，底注 1，费率 5% |
| --- | --- | --- |
| [当前 P 三列](./read/prd.html#791-选方案与手动操作) | 测试演示版入桌后选“演示工具 → 演示牌局 → P → 开始摆牌” | 甲实记 +34.20、+34.20、+12.35。前两列分别为 8 高顺和 7 高顺 |
| 固定 P1–P3 | 宽屏左侧“结果演示 → 普通” | 甲实记 +34.20、+12.35、+2.85。工作簿的“摆牌方案一至三”指这组固定牌面 |
| D 代摆 | 选 D，在预览页分测“基准回放”和“开始摆牌 → 倒水 → 模拟超时” | 甲实记分别为 +12.35、+23.75 |
| [H 与 U](./read/release.html#38-自动摆牌与回放复核) | 选 H 或 U，分别确认报到和收起后按普通三墩锁牌 | H 甲报到和普通首列金额相同，需查全垒打。U 甲报到 +9 水，无有效草稿超时 +8 水 |

每列基于同一批 100 局模拟结果选出。评分不计入注单。正式环境仍需联调。

## 本次校验

H5 V1.3.3 随机发牌与策略推荐版（玩家版 `aac82bf4cf19`、测试演示版 `9cd79c35d656`，均为 SHA-256 前 12 位）。按底注 1、T6 底注 2、开局费率 5.00% 复核 47 局、274 组、185 笔。投注 14,656.00 分，有效投注 3,636.00 分，含本金派彩 14,564.95 分，投注减派彩等于费用 91.05 分。17 局是其中的子集。侧栏 T6 底注 1 仅作演示，不计入此批。

从“更多 → 投注记录”点开单局，查看本人投注金额、有效投注金额、派彩金额。体验厅样例分别为 78.00、48.00、123.60 分，费后输赢为 +45.60 分。可直接查看[详情显示规则](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#453-投注记录详情与本人注单)和[47 局逐席预期](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#73-逐席注单预期)。

## 阅读资料

网页版适配手机和电脑。Markdown 源文档和配图在 [docs](./docs) 下。

| 文档 | 网页 | 源文件 |
| --- | --- | --- |
| 完整版 PRD | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html) | [Markdown](./docs/TZPoker-十三水玩法产品需求文档-完整版.md) |
| 后台 24 个验收场景校验记录 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/cases.html) | [Markdown](./docs/TZPoker-十三水后台24个验收场景-校验记录.md) |
| 运营统计校验记录 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/statscheck.html) | [Markdown](./docs/TZPoker-十三水运营统计动态版-校验记录.md) |
| 后台注单列表校验记录 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/audit.html) | [Markdown](./docs/TZPoker-十三水后台注单列表-校验记录.md) |
| 自动摆牌逻辑 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/auto.html) | [Markdown](./docs/TZPoker-十三水自动摆牌逻辑-H5-V1.3.3.md) |
| 验收清单 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html) | [Markdown](./docs/TZPoker-十三水验收清单.md) |
| 提测范围核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/scope.html) | [Markdown](./docs/TZPoker-十三水提测范围核对表.md) |
| 验收结论与上线建议 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/release.html) | [Markdown](./docs/TZPoker-十三水验收结论与上线建议.md) |
| 全部比牌结果与结算逻辑 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/scoring.html) | [Markdown](./docs/TZPoker-十三水全部比牌结果与结算逻辑.md) |
| 玩法规则与结算表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/rules.html) | [Markdown](./docs/TZPoker-十三水玩法规则与结算表.md) |
| 结算验收样例与界面核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html) | [Markdown](./docs/TZPoker-十三水结算验收样例与界面核对表.md) |
| 接入字段核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html) | [Markdown](./docs/TZPoker-十三水接入字段核对表.md) |

## 历史评审资料

以下四份文档及早期确认表保留评审时的设定。开发与验收请使用上方现行资料。旧版牌例的取数版本仅用于追溯。

| 文档 | 网页 | 源文件 |
| --- | --- | --- |
| 玩法规则与产品需求文档 · 修订稿 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/revision.html) | [Markdown](./docs/TZPoker-十三水玩法规则与产品需求文档-修订稿.md) |
| 规则与 PRD 审查清单 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/review.html) | [Markdown](./docs/TZPoker-十三水规则与PRD审查清单.md) |
| 原型校验与补充记录 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/verification.html) | [Markdown](./docs/TZPoker-十三水原型校验与补充记录.md) |
| 早期玩法需求文档 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/initial.html) | [Markdown](./docs/TZPoker-十三水玩法需求文档.md) |

## 表格与原稿

[比牌结算核对表](./downloads/scoring.xlsx) · [早期玩法规则与计分确认表](./downloads/rules.xlsx) · [需求提交计划](./downloads/plan.xlsx) · [历史 Word 需求文档](./docs/TZPoker-十三水玩法需求文档.docx)

本次以 H5 V1.3.3 策略推荐版和现行发牌、注单规则为准。离线复验与正式验收分开登记，研发候选版本仍待验收。参考资料中的早期截图、版本及操作仅供追溯。

## 下载与归档

- [V1.3.3 完整离线包](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/tzpoker-v1.3.3.zip) 包含验收场景版后台、三份后台校验记录、九份现行 Markdown、两版 H5、配图、结算逻辑与配套表格。解压后从「00-阅读说明」开始。
- [全部原始交付文件与版本归档](https://github.com/bala-luoluo/tzpoker-shisanshui/releases/tag/v1.3.3) 包括 38 份原始交付文件和历史压缩包。[原始 SHA-256 清单](./downloads/SHA256SUMS.txt) 仅适用于首次归档。本次修订请使用上面的最新版离线包。
- 在线版将 Markdown 内嵌图保存至 [配图目录](./docs/images)，保留原文与可复算牌例。网页阅读版可单独打开插图和流程图。
