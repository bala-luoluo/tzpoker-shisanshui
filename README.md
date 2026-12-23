# TZPoker · 十三水

**[打开项目首页](https://bala-luoluo.github.io/tzpoker-shisanshui/)　·　[后台原型](https://bala-luoluo.github.io/tzpoker-shisanshui/admin/index.html)　·　[完整版 PRD](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html)　·　[玩家版](https://bala-luoluo.github.io/tzpoker-shisanshui/play/)　·　[测试演示版](https://bala-luoluo.github.io/tzpoker-shisanshui/lab/)　·　[下载最新版离线包](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/tzpoker-v1.3.3.zip)**

[平台入口](https://bala-luoluo.github.io/tzpoker-shisanshui/entry/index.html) · [好友桌](https://bala-luoluo.github.io/tzpoker-shisanshui/friends/index.html) · [创建十三水牌局](https://bala-luoluo.github.io/tzpoker-shisanshui/create/index.html) · [原型和截图](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/prototypes.zip)

生涯 · 十三水　[个人](https://bala-luoluo.github.io/tzpoker-shisanshui/entry/index.html?view=personal) · [位置](https://bala-luoluo.github.io/tzpoker-shisanshui/entry/index.html?view=pos) · [运势](https://bala-luoluo.github.io/tzpoker-shisanshui/entry/index.html?view=luck)

仅统计本标签页内本人已结清的模拟牌局。位置按开局人数和座位分组，运势按 UTC+8 最近 30 天汇总。演示牌例与作废局不计入。

好友桌可筛选积分、USDT 和空位。点“创建牌局”后选择十三水，确认后自动入座。复制邀请链接后，用同一浏览器的另一个标签页模拟加入。房间数据仅保存在本机。俱乐部与德州仅为界面示例。

自建房与系统房使用同一实时排名。按累计净水排序，参局显示本人在本桌参与的已结清局数，胜率按其中净水为正的局数占比显示。全部流水为全桌有效投注额之和，平均流水为全部流水除以已结算局数。系统房按模拟入桌余额统计带入，自建房按初始带入及后续补码累计。系统房不限时，自建房从首次发牌开始计时。抽水在后台统一设置。

本次同步更新交互原型。下方 Q1 至 Q6 和验收资料保留原有版本记录。

竖屏 H5 交互原型 V1.3.3，积分与 USDT 均为模拟余额，可体验 2 至 4 人摆牌、比牌、结算与原桌续局。桌面宽屏左侧提供 47 种结果演示。测试演示版另有指定牌例、人数及异常模拟工具。

**Q6 已确认**　本人战绩在结算或作废后可回看 180 天，每页 20 条。投注记录简表按 UTC+8 开局时间取近两个日历月内最新 20 条本人终态局。服务端复查明细保存 366 天。 [查看个人记录与可见范围](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#454-保存期限与可见范围) · [查看验收用例](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#q6-个人记录专项) · [查看联调清单](https://bala-luoluo.github.io/tzpoker-shisanshui/read/pending.html)

后台可通过“牌局查询 → 详情 → 可见范围预览”核对不同身份与时点，使用模拟数据。正式权限、跨设备同步及数据清理待联调。

**Q5 已确认**　各场次的开放状态、底注 p 和准入门槛 M 均读取后台已发布的生效配置。草稿、预览和验收场景不改变大厅。Q2 表内数值是首版基准，p 与 M 独立配置，改底注不自动改门槛。 [查看房间与匹配规则](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#412-大厅场次与快速开始) · [查看专项验收](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#q5-房间与匹配专项)。

**原型联动**　后台普通工作区在“玩法配置”修改后预览并发布，从“房间管理 → 系统房列表 → 直达牌桌”打开玩家版或测试演示版。同浏览器、同站点且允许本地存储时共享已发布快照，未发布过时使用内置首版快照。离线包从后台入口打开时携带当时快照，再次发布后重新打开。后台验收场景、演示版临时设置与真实平台隔离。

**积分与限额**　Q2 已确认。体验厅、娱乐厅、旗舰厅、富豪厅、至尊厅的底注依次为 1、5、20、50、100 分，准入依次为 26、130、520、1,300、2,600 分。[查看积分与限额表](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#461-房间配置与积分预留) · [查看联调清单](https://bala-luoluo.github.io/tzpoker-shisanshui/read/pending.html)。

**玩法与奖励**　Q1 已确认。首版各场次的 2、3、4 人局统一开启 6 项赢墩奖励和 13 项特殊报到。[查看优先级与回退](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#431-识别和优先级) · [查看赢墩奖励](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#441-普通牌的额外加水)。

**开局与续局**　首次准备 3 秒、续局 5 秒、摆牌 60 秒。原桌优先，计时前按序补位。有效操作清零，连续 3 局未操作提醒，第 5 局结清后请离。

## 按任务查资料

| 任务 | 从哪里开始 |
| --- | --- |
| 走一局 | 从平台大厅点十三水牌局，或从好友桌创建密码局。至少两人入座后点“开局”。测试演示版可指定人数与牌例。宽屏左侧是固定结果，右侧是演示工具 |
| 查自动摆牌 | [推荐算法](https://bala-luoluo.github.io/tzpoker-shisanshui/read/auto.html) · [P 局三列实算](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#791-选方案与手动操作) · [P1–P3 固定回放](https://bala-luoluo.github.io/tzpoker-shisanshui/read/rules.html#112-p-三套方案) |
| 查规则和结算 | [比牌结果表](https://bala-luoluo.github.io/tzpoker-shisanshui/read/scoring.html) · [注单生成与金额](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#464-下注笔数与金额统计) · [47 局逐席账本](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#73-逐席注单预期) |
| 复测后台 | 在后台右上角打开“验收场景”。[24 项业务预期](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#4611-后台验收场景与模拟数据规则) · [复算样例](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html#613-后台-24-个场景与模拟数据核对) · [逐项签收](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html#59-后台验收场景专项) |
| 核对报表 | [运营统计与刷新](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#4610-运营统计口径与动态数据更新规则) · [查询与导出字段](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#86-运营统计查询与报表接入) |

**验收状态**　离线演示使用模拟余额。正式验收记录、平台联调和业务签收仍以候选版本为准。

## 阅读资料

网页版适配手机和电脑。Markdown 源文档和配图在 [docs](./docs) 下。

| 文档 | 网页 | 源文件 |
| --- | --- | --- |
| 待确认与联调清单 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/pending.html) | [Markdown](./docs/TZPoker-十三水待确认与联调清单.md) |
| 完整版 PRD | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html) | [Markdown](./docs/TZPoker-十三水玩法产品需求文档-完整版.md) |
| 全套文档复核与勘误 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/consistency.html) | [Markdown](./docs/TZPoker-十三水后台与全套文档一致性复核.md) |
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

## 下载与归档

- [V1.3.3 完整离线包](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/tzpoker-v1.3.3.zip) 包含验收场景版后台、三份后台校验记录、全套复核报告、九份现行文档、两版 H5、平台入口、好友桌、建桌页、配图、结算逻辑与配套表格。解压后从「00-阅读说明」开始。
- [全部原始交付文件与版本归档](https://github.com/bala-luoluo/tzpoker-shisanshui/releases/tag/v1.3.3) 包括 38 份原始交付文件和历史压缩包。[原始 SHA-256 清单](./downloads/SHA256SUMS.txt) 仅适用于首次归档。本次修订请使用上面的最新版离线包。
- 在线版将 Markdown 内嵌图保存至 [配图目录](./docs/images)，保留原文与可复算牌例。网页阅读版可单独打开插图和流程图。
