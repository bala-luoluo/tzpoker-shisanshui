# TZPoker · 十三水

**[打开项目首页](https://bala-luoluo.github.io/tzpoker-shisanshui/)　·　[玩家版](https://bala-luoluo.github.io/tzpoker-shisanshui/play/)　·　[测试演示版](https://bala-luoluo.github.io/tzpoker-shisanshui/lab/)　·　[下载最新版离线包](./downloads/tzpoker-v1.3.3.zip)**

竖屏 H5 交互原型 V1.3.3，使用模拟积分，可体验 2 至 4 人摆牌、比牌、结算与原桌续局。桌面宽屏左侧提供 47 种结果演示。测试演示版另有指定牌例、人数及异常模拟工具。

## 注单与对账

2026-12-22 更新。确认开局时每人一单，结清时回填有效投注和含本金派彩。[完整版 PRD §4.6.4](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html#464-下注笔数与金额统计) 说明业务时点，[玩法规则与结算表 §8.7](https://bala-luoluo.github.io/tzpoker-shisanshui/read/rules.html#87-注单金额与派彩) 提供算例，[接入字段 §4.3](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html#43-注单金额与状态) 说明状态和字段。用[比牌结算核对表](./downloads/scoring.xlsx)的“注单核对”工作表复算 47 局、185 笔。正式包网回执待联调。

## 阅读资料

网页版适配手机和电脑。Markdown 源文档和配图在 [docs](./docs) 下。

| 文档 | 网页 | 源文件 |
| --- | --- | --- |
| 完整版 PRD | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/prd.html) | [Markdown](./docs/TZPoker-十三水玩法产品需求文档-完整版.md) |
| 验收清单 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/acceptance.html) | [Markdown](./docs/TZPoker-十三水验收清单.md) |
| 提测范围核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/scope.html) | [Markdown](./docs/TZPoker-十三水提测范围核对表.md) |
| 验收结论与上线建议 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/release.html) | [Markdown](./docs/TZPoker-十三水验收结论与上线建议.md) |
| 全部比牌结果与结算逻辑 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/scoring.html) | [Markdown](./docs/TZPoker-十三水全部比牌结果与结算逻辑.md) |
| 玩法规则与结算表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/rules.html) | [Markdown](./docs/TZPoker-十三水玩法规则与结算表.md) |
| 结算验收样例与界面核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/examples.html) | [Markdown](./docs/TZPoker-十三水结算验收样例与界面核对表.md) |
| 接入字段核对表 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/fields.html) | [Markdown](./docs/TZPoker-十三水接入字段核对表.md) |
| 玩法规则与产品需求文档 · 修订稿 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/revision.html) | [Markdown](./docs/TZPoker-十三水玩法规则与产品需求文档-修订稿.md) |
| 规则与 PRD 审查清单 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/review.html) | [Markdown](./docs/TZPoker-十三水规则与PRD审查清单.md) |
| 原型校验与补充记录 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/verification.html) | [Markdown](./docs/TZPoker-十三水原型校验与补充记录.md) |
| 早期玩法需求文档 | [在线阅读](https://bala-luoluo.github.io/tzpoker-shisanshui/read/initial.html) | [Markdown](./docs/TZPoker-十三水玩法需求文档.md) |

## 表格与原稿

[比牌结算核对表](./downloads/scoring.xlsx) · [玩法规则与计分确认表](./downloads/rules.xlsx) · [需求提交计划](./downloads/plan.xlsx) · [历史 Word 需求文档](./docs/TZPoker-十三水玩法需求文档.docx)

本次以 V1.3.3 和最新注单规则为准。离线复验与正式验收分开登记，研发候选版本仍待验收。参考资料中的早期截图、版本及操作仅供追溯。

## 下载与归档

- [V1.3.3 完整离线包](https://bala-luoluo.github.io/tzpoker-shisanshui/downloads/tzpoker-v1.3.3.zip) 包含最新四份 Markdown、两版 H5、配图、结算逻辑与配套表格。解压后从「00-阅读说明」开始。
- [全部原始交付文件与版本归档](https://github.com/bala-luoluo/tzpoker-shisanshui/releases/tag/v1.3.3) 包括 38 份原始交付文件和历史压缩包。[原始 SHA-256 清单](./downloads/SHA256SUMS.txt) 仅适用于首次归档。本次修订请使用上面的最新版离线包。
- 在线版将 Markdown 内嵌图保存至 [配图目录](./docs/images)，保留原文与可复算牌例。网页阅读版可单独打开插图和流程图。
