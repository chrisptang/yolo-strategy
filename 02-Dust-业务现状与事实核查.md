# Dust（dust.tt）业务现状与事实核查报告

> **核查基准日期**：2026 年 12 月 4 日  
> **核查结论摘要**：战略 PPT（P10、P12）对 Dust 的核心事实描述整体框架扎实，但存在 **3 处关键偏差或滞后**：① 将 **Frames** 定性为“仅是轻量交互卡片”已严重低估其 2026 年 11 月上线后端函数与数据库后的微应用能力；② 定价遗漏了 **年付/月付价差（€24/€120 为年付不含税价，月付为 €30/€150）** 及 Business 计划的连接器/空间限制；③ B 轮投资方遗漏共同领投方 **Abstract**，团队规模在 B 轮后已向 180+ 人扩张，且 2026 年初 ARR 已突破 **$20M**。

---

## 一、2026 最新核心动态（产品与商业）

- **2026.01.26 · Skills 体系上线**：推出可跨全公司 Agent 舰队复用的标准技能包 **Skills**，支持自改进并自动继承 Spaces 权限。
- **2026.04 & 10 · Sidekick 与对话式构建**：上线 Agent Builder 副驾驶 **Sidekick**，支持自然语言/有效对话一键生成 Agent 与 Skill，以 Diff 审阅卡片确认变更。
- **2026.05.18 · $40M B 轮融资**：由 **Abstract 与 Sequoia 共同领投**，Snowflake Ventures、Datadog 参投；披露 3,000+ 组织、300,000+ 定制 Agent、41,000 MAU；Dealroom 披露 **2026 年初 ARR 已突破 $20M**。
- **2026 下半年 · Pods 与浏览器交互**：推出多人与多 Agent 共享上下文的项目空间 **Pods**；浏览器插件新增 **Firefox** 并支持页面点击/填表交互。
- **2026.11.10 · Frames 重大跃迁（Build apps with Frames）**：Frames 不再只是轻量图表/卡片，已升级支持**独立后端函数（Functions，1 credit/秒）与持久化数据库（Databases）**、审计日志导出及按邮箱/域名对外分享，正式进入轻量业务微应用形态。

---

## 二、逐条事实核查结论表

| 核查维度 | PPT 原表述 | 核查结果 | 真实情况与核查依据 |
| :--- | :--- | :--- | :--- |
| **1. 公司背景与团队** | 2023 年成立、巴黎/旧金山、前 OpenAI + Stripe 创始人、团队规模 120–140 人 | **部分偏差** | 成立年份（2023，主体 Permutation Labs SAS）、创始人背景（Gabriel Hubert 与 Stanislas Polu，均曾任职 Stripe，Polu 曾任职 OpenAI，Hubert 曾任 Alan 产品负责人）均**准确**；办公地除巴黎总部与旧金山外，还设有**纽约**办公室。团队规模口径存在分化：LeadWave（2026.11）为 118 人，而 [PitchBook 2026 档案](https://pitchbook.com/profiles/company/517577-59) 已录得 **186 人**，PPT 数据偏滞后于 B 轮后的扩招速度。 |
| **2. 融资与估值** | 累计融资 $61.5M；2026.5.18 B 轮 $40M（Sequoia/Snowflake/Datadog） | **部分偏差（估值未公开）** | 累计融资 **$61.5M**（Seed $5.5M + A 轮 $16M + B 轮 $40M）及 B 轮时间（2026.5.18）**准确**。偏差在于遗漏了 B 轮共同领投方 **Abstract（Abstract Ventures）**（与 Sequoia 共同领投）。B 轮**具体估值未对外公开**；2026.5 至 2026.12 无新一轮融资。 |
| **3. 组织规模与渗透率** | 3,000+ 组织、300,000+ Agent；标杆含 Doctolib（3,000 人）、Persona（11 部门 300+）、Clay、Alan、Qonto、Pennylane | **准确** | 3,000+ 组织、300,000+ 已部署 Agent 及上述标杆客户均在 [Dust B 轮官方公告](https://dust.tt/blog/series-b-multiplayer-ai)与官网客户页证实。2026.4 MAU 达 **41,000 人**，整体 WAU >70%，新增 Datadog、1Password、Cursor、Vanta 等标杆。 |
| **4. 市场定位与产品栈** | 自定位 "Multiplayer AI"；Spaces、Custom Agents、Triggers & Schedules、Frames（仅轻量交互卡片）、Chrome 插件、Slack/邮件协同、20+ 连接器 + MCP、20+ 模型 | **部分偏差（能力低估）** | 定位、Spaces、Triggers/Schedules、Slack/邮件协同、MCP 及 20+ 模型（含 DeepSeek V4.1 Flash 等）均**准确**。**核心偏差**：PPT 称“Frames 仅是轻量交互卡片”已**过时**——2026.11.10 上线的 **Build apps with Frames** 已支持后端函数与数据库。此外遗漏了 **Skills**、**Sidekick** 与 **Pods**。 |
| **5. 销售策略与定价模式** | Free €0（500 终身）、Pro（≤100 人）€24/席/月（8,000 额度）、Max €120/席/月（40,000 额度）、Enterprise 定制年框 | **部分偏差** | 额度数值及 Enterprise 特性**准确**。**三处细节偏差**：① €24/€120 为**年付（省 20%、不含税）**价，**月付实为 €30/€150**；② `≤100 人` 是整个 **Business 计划**上限，非仅限 Pro；③ 遗漏了 Business 计划限 **最多 3 个连接器、5 个 Spaces、5 个远程 MCP** 且无 BYOK 的关键限制。 |
| **6. 营收估算与竞争态势** | PPT 未给出 Dust 营收数字 | **补充核实** | 据 [Dealroom 2026 Leonis AI 100](https://dealroom.co/market-maps/leonis-ai-100-2026/)，Dust 在 **2026 年初 ARR 已突破 $20M**（较 2025.7 估算 $7.3M 翻倍以上）。 |

---

## 三、Dust 核心档案（截至 2026 年 12 月）

### 1. 融资历史表

| 轮次 | 公布日期 | 融资金额 | 领投方 | 主要参投方 | 估值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Seed** | 2023.06.27 | $5.5M | Sequoia Capital | XYZ Venture Capital、Connect Ventures、Seedcamp、Motier Ventures、AI Grant | 未公开 |
| **Series A** | 2024.06.27 | $16.0M | Sequoia Capital | XYZ Venture Capital 等老股东跟投 | 未公开 |
| **Series B** | 2026.05.18 | $40.0M | **Abstract、Sequoia Capital** | Snowflake Ventures、Datadog（Datadog Ventures） | 未公开 |

### 2. 定价细则核验表（无 BYOK）

| 方案 / 席位类型 | 适用规模 | 年付单价（省 20%，不含税） | 月付单价（不含税） | 包含额度 | 核心权益与限制 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Business - Free** | ≤100 人（免费工作区限 5 人） | €0 / $0 | €0 / $0 | 500 额度（终身） | 最多 3 连接器、5 Spaces、5 远程 MCP |
| **Business - Pro** | ≤100 人 | **€24 / $24** /席/月 | **€30 / $30** /席/月 | 8,000 额度/席/月 | 限 3 连接器 / 5 Spaces；5+ 席位可开 SSO |
| **Business - Max** | ≤100 人 | **€120 / $120** /席/月 | **€150 / $150** /席/月 | 40,000 额度/席/月 | Frames 后端函数按 1 credit/秒运行计费 |
| **Enterprise** | >100 人或大型企业 | 定制年框 | 定制年框 | **全空间池化额度** | 无限连接器与 MCP、SCIM、365 天审计、单租户、白标 Frames |

---

## 四、引用的一手与权威来源链接

1. Dust 官方 B 轮融资公告（2026.05.18）：https://dust.tt/blog/series-b-multiplayer-ai
2. Dust 官方定价页：https://dust.tt/home/pricing
3. Dust 官方企业级方案页：https://dust.tt/home/enterprise
4. Dust 官方产品更新日志 Changelog：https://docs.dust.tt/docs/changelog
5. Dust 官方文档 — Frames 总览（含后端函数与数据库）：https://docs.dust.tt/docs/user-documentation/agents/frames/overview
6. Dust 官方文档 — 模型列表与分档：https://docs.dust.tt/docs/user-documentation/admins/usage-seats-and-credits/model-access-tiers
7. Dust 官方博客 — Skills 发布（2026.01.26）：https://dust.tt/blog/skills-your-entire-agent-fleet-smarter-together
8. Dust 官方博客 — Product Update 23（Sidekick，2026.04.09）：https://dust.tt/blog/product-update-23
9. Dealroom《The 2026 Leonis AI 100》（披露 >$20M ARR）：https://dealroom.co/market-maps/leonis-ai-100-2026/
10. PitchBook — Dust 2026 公司档案（186 人）：https://pitchbook.com/profiles/company/517577-59
11. Axios Pro — Dust $40M B 轮报道：https://www.axios.com/pro/enterprise-software-deals/2026/05/18/agentic-ai-dust-snowflake-sequoia
12. Tech Funding News（披露 41,000 MAU）：https://techfundingnews.com/dust-40m-series-b-collaborai-ai-enterprise-workspaces-sequoia/
13. Digital by Default（2026 秋季产品复盘）：https://digitalbydefault.ai/blog/dust-ai-multiplayer-agents-autumn-2026-update
14. Ando（2026.11 定价核验）：https://www.ando.so/dust-alternatives
15. Sim.ai（无 BYOK 核验）：https://www.sim.ai/comparisons/dust
16. LeadWave 公司档案：https://getleadwave.io/dossier/dust
