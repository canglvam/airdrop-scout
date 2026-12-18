# Airdrop Scout — AI 空投机会筛选

> Merry Shipmas 2026 entry (Open build main challenge, solo). Airdrop Scout answers one question for everyday crypto users: **which airdrop / incentivized-testnet opportunities are worth doing right now, what's the evidence, and when does each window close?** Every entry is verified against official sources only and scored on seven dimensions (official verification, cost, window, team/funding, allocation clarity, accessibility, effort-vs-reward). Aggregator/influencer leads stay in an unscored verification queue; expected returns read "Unknown" until an official conversion rate exists — never fabricated. Bilingual EN/ZH, zero dependencies, no keys, no paid APIs. See `CHANGELOG.md` for the version trail.
>
> Merry Shipmas 2026 参赛项目（Open build 主挑战，单人）。帮普通加密用户回答一个问题：**现在有哪些空投/激励测试网机会值得做，依据是什么，什么时候截止？**

## 问题

空投信息极度嘈杂：聚合站过期条目、达人帖注水、「先充值领空投」的诈骗、已关闭的窗口还在被转发。普通人没有时间逐个去官方源核验，最后要么错过真机会，要么把时间（甚至钱）花在假机会上。

## 解决方案

一个公开清单工具，把每个机会按统一标准核验、打分、排序：

- **只认官方源**：官网、官方文档、官方 X/公告。聚合站与达人帖线索一律进入「核验队列」，不打分、不推荐。
- **七维打分（满分 100）**：官方核验 20 · 参与成本 15 · 窗口新鲜度 15 · 团队与融资 15 · 分配清晰度 15 · 普通人可操作性 10 · 投入产出 10。每一分都有公开的评分依据（见页面内打分规则）。
- **每条写清**：是什么、为什么值得看（机会依据）、参与成本、窗口/截止、资格、参与步骤、官方链接、最近核验日期。
- **诚实标注**：官方未公布换算率时，预期收益写「未知」，不编造数字；被滤掉的条目公开滤掉原因。
- **一键行动清单**：把已核验机会导出为 Markdown 待办清单，直接照着做。

## 当前状态（v0.5.7，2026-12-18）

- 单页 Web 应用（`index.html`，零依赖、零密钥、不调用付费 API），数据在 `data/opportunities.json`，页面优先读取 JSON、离线时回退到内嵌快照。EN/ZH 双语界面可切换（按浏览器语言自动选择），面向国际参赛者/评委与中文用户社群。版本轨迹见 `CHANGELOG.md`。
- 已收录 8 条（2026-12-18 实测复核）：7 条已核验打分——FLOP 82、GenLayer S2 80、Elyon S1 71、Project Sphere 65、SimpleChain 65、Asentum S1 63、Teneo 55，其中 5 条现在可加入（FLOP / GenLayer / Elyon / Asentum / SimpleChain）；1 条已结束示例（SHLD.fun，演示滤掉逻辑）。多条已用真实执行验证：FLOP 经 via-offer 入口实测结算并核实凭证改制（按 Gn 计、escrow 不再计凭证，失败日与零花费实验均如实记录）、Elyon 9/9 任务完成，TGE 日收官 2,070 分、12-18 轮次完成 2,290 分 / #10,531（快照/领取仍未公布）、Asentum Day 5 XP 2,926.07 / #29,974 且 Social ×1.1 已激活、GenLayer PageFactCheck 真实钱包全流程实测通过且双合约评审 APPROVED（各 50 分，BP 150）、SimpleChain 连签 5 天约 500 分。
- 界面含「Start here」优先清单、每卡截止徽章（含剩余天数）与分数→行动判定徽章、可折叠评分规则、按截止日排序与按所需钱包筛选（均来自参赛者反馈迭代，见 CHANGELOG v0.3.0 / v0.5.0 / v0.5.4）。
- 核验流程见 `docs/verification-checklist.md`；赛期推进计划见 `docs/submission-plan.md`。

## 赛期计划（2026-12-13 → 12-20）

1. **12-13（今天）**：框架 + 数据结构 + 打分引擎上线（本版本）。
2. **12-14 → 12-16**：逐条完成核验队列的官方核验，补齐打分与官方链接；扩充到 10+ 条已核验机会；发布公开链接 v0.2。
3. **12-16 → 12-18**：完成 Feedback 2/2/1 门槛（给 2 条同伴反馈、收到 2 条、按反馈上线 1 次改进）；邀请赛外真实用户（空投参与者社群）试用并收集使用证据。
4. **12-19**：按反馈迭代 v1.0，内部目标当晚完成提交（官方截止 12-20 16:59 东京时间，留足缓冲）。

## 如何运行

任意静态服务器打开 `index.html` 即可（或直接双击文件，离线回退内嵌数据）。更新数据只需编辑 `data/opportunities.json` 并同步内嵌快照（生成脚本思路见提交说明）。

## 先行工作与 AI 工具披露（提交必填项，先行记录）

- 本项目为赛期内新建：框架、数据结构、打分规则与页面均于 2026-12-13 开赛后创建。
- 种子数据中的事实来自参赛者赛前自有研究笔记（FLOP、Project Sphere、Teneo、SHLD.fun 的核验记录，日期已逐条标注），赛期内将按官方源逐条复核并更新核验日期。
- 使用的 AI 工具：Muse（Meta AI 助手）协助核验、打分设计、代码与文案；最终内容由参赛者负责。

## 免责声明

只整理公开信息与核验状态，不构成投资建议。私钥/助记词绝不输入任何网站；要求先付费才能「领空投」的一律视为诈骗。
