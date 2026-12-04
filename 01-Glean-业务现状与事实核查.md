# Glean（glean.com）业务现状与事实核查报告

> **核查基准日期**：2026 年 12 月 4 日  
> **核查结论摘要**：战略 PPT（P10–P11）对 Glean 的整体画像方向正确、框架扎实，但存在 **5 处关键偏差、过时或信源层级问题**：① 创始团队并非“前 Rubrik 班底”，仅 CEO 曾联创 Rubrik；② F 轮领投方为 **Wellington Management** 而非 Sequoia/Lightspeed；③ **2026.11 $380M ARR** 非官方公告，而是第三方从招聘帖抓取的非正式数据（官方最新可证实节点为 2026.05 **$300M** 及 2026.08–09 **$350M+**）；④ 使用指标（wDAU/wMAU ~40%、日均 5 次查询）已过时，2026 年官方口径已升至 **45%** 与 **6 次/活跃日**；⑤ 定价 `$30–$48/席/月` 仅是单一竞品估算的低端区间，且 Glean 已于 2026 下半年通过伙伴网络与 OpenAI/Claude Marketplace 打破“纯直销”模式。

---

## 一、2026 下半年最新核心动态（产品与商业）

- **2026.08.25 · 渠道破局**：正式推出 **Glean Partner Network**（全球伙伴认证超 2,000 个），打破“纯直销”局限。
- **2026.08.26 · Glean:GO 重大发布**：推出桌面端 AI 工作区 **Glean Tau**（基于开源 Harness，打通企业上下文与员工本地文件/Excel/代码，直接对标 Claude Cowork）、**Glean AI Gateway**（全企业 AI 统一治理与成本观测平面）、独立自主 Agent，以及 **Agent Identity（Public Beta）**、发布前安全扫描 **Agent Scanning（Beta）**、内置 **Agent Evals（Private Beta）** 与双向 MCP + A2A 协议。
- **2026.09.29 & 10.26 · 入驻模型原厂市场**：先后登陆 **OpenAI B2B Marketplace** 与 **Anthropic Claude Marketplace**，直接消耗客户在大模型原厂的 Committed Spend 预算。
- **2026.10.20 · 切入结构化数据分析**：**Glean for Data Analysis** 正式 GA，打通 Snowflake、Databricks、BigQuery、Salesforce、Power BI、Tableau 与非结构化企业图谱。
- **2026.10.21 · 无头代码构建 Agent**：支持直接在 Claude Code、Cursor、Codex 中编写 Glean Agent 并通过 Git 同步。

---

## 二、逐条事实核查结论表

| 核查维度 | PPT 原表述 | 核查结论 | 真实情况与核查依据 |
| :--- | :--- | :--- | :--- |
| **1. 公司背景与团队** | 2019 年成立、旧金山、前 Rubrik 班底、员工规模 ~1,754 人 | **部分偏差** | **成立时间准确**（2019 年）。**总部不精确**：创立于帕洛阿尔托（Palo Alto），2026 年 4 月转租山景城（Mountain View）约 6.2 万平方英尺办公区（[LeadWave](https://getleadwave.io/dossier/glean)），官网地址位于旧金山（634 2nd St），现为湾区多据点布局。**“前 Rubrik 班底”夸大**：4 位联创中仅 CEO Arvind Jain 曾联创 Rubrik（且有 10 年+ Google 经历），CTO T.R. Vishwanath 来自 Facebook/微软，Tony Gentilcore 来自 Google Chrome，Piyush Prahladka（已于 2023 年离职）来自 Google/Uber（[Forge Global](https://forgeglobal.com/insights/how-to-invest-in-glean-stock-pre-ipo/)、[Cosign](https://cosign.co/piyush-prahladka)）。**员工数偏高**：`1,754` 源自 [TrySpecter](https://www.tryspecter.com/revenue-valuation/glean) 的 LinkedIn 自动抓取；CEO 2026 年 9 月官方口径为**约 1,500 人**（[LeadWave](https://getleadwave.io/dossier/glean)）。 |
| **2. 融资与估值** | 累计融资 $768M；2025.6 F 轮 $150M、估值 $7.2B（Sequoia/Lightspeed） | **部分偏差** | **累计融资 $768M、F 轮 $150M 及 $7.2B 估值均准确**（[Glean 官方新闻稿](https://www.glean.com/press/glean-raises-150m-series-f-at-7-2b-valuation-to-accelerate-enterprise-ai-agent-innovation-globally)、[Multiples.vc](https://multiples.vc/private-comps/glean)）。**投资方标注易误导**：F 轮由 **Wellington Management 领投**，Khosla 等为新进投资方，Sequoia 与 Lightspeed 仅在 14 家+老股东跟投名单中。**2025.6–2026.12 更新**：无官方 G 轮融资，最新披露估值仍为 $7.2B；[TrySpecter](https://www.tryspecter.com/revenue-valuation/glean) 记录 2025 年 10 月有一笔未披露金额的二级老股交易（Secondary），模型隐含估值区间为 $8.68B–$9.06B。 |
| **3. ARR 与营收增长** | 2023 初 $10M → 2024.01 $39M → 2024.12 $100M → 2025.12 $200M → 2026.05 $300M → 2026.11 $380M | **部分偏差** | 前 5 个节点基本属实：$10M/$39M 源自 CNBC 报道（[Okara](https://okara.ai/blog/glean-revenue-growth)）；$100M 为 FY25 Q4 达成并于 2025.2.5 官宣（[Glean 官网](https://www.glean.com/press/glean-achieves-100m-arr-in-three-years-delivering-true-ai-roi-to-the-enterprise)）；$200M 于 2025.12.8 官宣（[Glean 官网](https://www.glean.com/press/glean-surpasses-200m-in-arr-for-enterprise-ai-doubling-revenue-in-nine-months)）；$300M 于 2026.5.28 官宣（[Glean 官网](https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption)）。**关键偏差**：2026.8–9 月官方口径已更新为 **$350M+ ARR**（[LeadWave](https://getleadwave.io/dossier/glean)），而 PPT 中的 **2026.11 $380M** 并非官方发布，而是 [TrySpecter](https://www.tryspecter.com/revenue-valuation/glean) 从 2026.11.4 一则销售招聘帖抓取的非正式数据，不宜标注为“公开 ARR”。此外，因含按量计费收入，部分 ARR 实为年化运行率（[Enterprise DNA](https://enterprisedna.co/resources/news/glean-300m-arr-enterprise-ai-search-2026/)）。 |
| **4. 客户与使用指标** | 85% 客户覆盖 ≥5 部门；工作日 DAU/MAU ~40%；日均 ~5 次查询；Vendr 中位 $98,890/年（$29.9K–$208.9K）；$1M+ 客户翻近 3 倍 | **部分过时** | **85%+ 覆盖 ≥5 部门准确**（[2026.5.28 新闻稿](https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption)）；**Vendr 中位 $98,890/年**（区间 $29,880–$208,897，174 笔交易样本）**准确**（[Sentra](https://www.sentra.app/articles/glean-pricing)、[GetMacha](https://www.getmacha.com/blog/glean-ai-pricing-explained)）；**$1M+ 客户翻近 3 倍准确**（出自 [2025.12.8 官方博客](https://www.glean.com/blog/glean-200m-arr-milestone)）。**已过时项**：~40% wDAU/wMAU 与日均 ~5 次查询为 2025 年旧口径，2026 年官方最新数据已升至 **45% wDAU/wMAU**（2026.5）与 **6 次/活跃日**（[2026.2.17 新闻稿](https://www.glean.com/press/gleans-latest-ai-assistant-moves-every-employee-from-insight-to-execution)）。 |
| **5. 市场定位与主推产品** | 自定位 Work AI Platform；275+ SaaS 连接器 + Enterprise Graph；Glean Agents（Identity/安全扫描/Evals/双向 MCP & A2A/GO 2026） | **准确** | 定位、连接器数与产品特性均得到一手官网证实：[Enterprise Context 页面](https://www.glean.com/platform/enterprise-context)明确标注 **275+ 连接器**与 Enterprise Graph；[Glean Agents GO 2026 博客](https://www.glean.com/blog/glean-agents-go-2026)证实已发布独立 Agent、Agent Identity（Public Beta）、发布前安全扫描 Agent Scanning（Beta）、内置 Evals（Private Beta）及双向 MCP + A2A 协议。2026 年定位进一步强化为“**企业 AI 上下文与智能层**”。 |
| **6. 销售策略与定价模式** | 纯 Top-Down CIO 直销、无公开价、不走免费自助；早期免费设计伙伴；$30–$48/席/月 + 池化 FlexCredits 或 Model Hub 按量费 | **部分偏差** | 无公开价、不走免费自助、早期约 20 家免费设计伙伴及“Enterprise Flex（池化 FlexCredits） / Core Suite（Model Hub 按量）”双轨机制均**准确**（[Glean 官方文档](https://docs.glean.com/glean-enterprise-flex-pricing)、[Okara](https://okara.ai/blog/glean-revenue-growth)）。**两处偏差**：① 2026.8–10 Glean 推出全球伙伴网络（2,000+ 认证）并入驻 OpenAI / Claude Marketplace，已不再是“纯直销”；② `$30–$48/席/月` 仅出自竞品 Slite/GetMacha 的偏低估算（[GetMacha](https://www.getmacha.com/blog/glean-ai-pricing-explained)），而 Metronome 2026.3 指数估算为 **$60–$65/席/月**（含 Work AI，另加 12% 支持费，[Sentra](https://www.sentra.app/articles/glean-pricing)），GoSearch 估算约 $75/席/月，市场分歧较大。 |

---

## 三、Glean 核心档案（截至 2026 年 12 月）

### 1. 融资历史表
Glean 共完成 6 轮公开股权融资，累计融资 **$768M**，2025 年 6 月之后未进行新的一级市场定价融资。

| 时间 | 轮次 | 融资金额 | 投后估值 | 领投方 / 主要参与方 |
| :--- | :--- | :--- | :--- | :--- |
| 2019.03 | Series A | $15M | 未披露 | Lightspeed Venture Partners、Kleiner Perkins 领投 |
| 2021.03 | Series B | $40M | 未披露 | General Catalyst 领投 |
| 2022.05 | Series C | $100M | $1.0B | Sequoia Capital 领投 |
| 2024.02 | Series D | $203M（报道称 $200M+） | $2.2B–$2.4B | Kleiner Perkins、Lightspeed 领投 |
| 2024.09 | Series E | $260M | $4.6B | Altimeter、DST Global 领投 |
| 2025.06 | Series F | $150M | **$7.2B** | **Wellington Management 领投**；新进 Khosla、Bicycle 等；Sequoia、Lightspeed、General Catalyst、ICONIQ、Coatue、DST 等 14+ 老股东跟投 |
| 2025.10 | Secondary | 未披露 | 未披露 | 二级市场老股交易（[TrySpecter](https://www.tryspecter.com/revenue-valuation/glean)） |

### 2. 营收、客户与产品全貌
- **客户与粘性**：截至 2026 年 9 月服务 **1,000+ 家大型企业**（Booking.com、Zillow、TIME、Ericsson、Databricks、DBS、Reddit、Instacart、Pinterest、Duolingo、Canva、Sony Electronics），85%+ 客户覆盖 ≥5 部门，工作日 DAU/MAU **45%**，活跃用户日均 **6 次**查询。
- **定价体系**：Enterprise Flex（按席位月费 + 池化 FlexCredits）与 Core Suite（基础席位 + Model Hub 按量费），无公开标价；Vendr 174 笔交易中位年框 **$98,890**（$29,880–$208,897）。
- **竞争格局**：正面遭遇 Microsoft 365 Copilot、Google Workspace Gemini、OpenAI、Anthropic（含 Claude Cowork）、Salesforce 与 Atlassian 的围剿，主打跨生态中立性与 Token 经济学（宣称比 Claude Cowork 节省 81% Token 成本）。

---

## 四、引用的一手与权威来源链接

- Glean $100M ARR 新闻稿（2025.02.05）：https://www.glean.com/press/glean-achieves-100m-arr-in-three-years-delivering-true-ai-roi-to-the-enterprise
- Glean F 轮 $150M / $7.2B 估值新闻稿（2025.06.10）：https://www.glean.com/press/glean-raises-150m-series-f-at-7-2b-valuation-to-accelerate-enterprise-ai-agent-innovation-globally
- Glean $200M ARR 新闻稿（2025.12.08）：https://www.glean.com/press/glean-surpasses-200m-in-arr-for-enterprise-ai-doubling-revenue-in-nine-months
- Glean 新一代 Assistant 新闻稿（2026.02.17）：https://www.glean.com/press/gleans-latest-ai-assistant-moves-every-employee-from-insight-to-execution
- Glean $300M ARR 新闻稿（2026.05.28）：https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption
- Glean Partner Network 新闻稿（2026.08.25）：https://www.glean.com/press/glean-launches-global-partner-network-to-scale-its-growing-enterprise-ai-ecosystem
- Glean:GO 2026 Glean Tau 与成本基准新闻稿（2026.08.26）：https://www.glean.com/press/glean-takes-on-enterprise-ais-biggest-bottlenecks-context-gaps-rising-costs-and-ai-sprawl
- Glean Agents GO 2026 官方博客（2026.08.26）：https://www.glean.com/blog/glean-agents-go-2026
- Glean 入驻 OpenAI B2B Marketplace（2026.09.29）：https://www.glean.com/blog/glean-openai-b2b-marketplace
- Glean for Data Analysis 发布博客（2026.10.20）：https://www.glean.com/blog/glean-for-data-analysis
- Glean 入驻 Anthropic Claude Marketplace（2026.10.26）：https://www.glean.com/blog/glean-claude-marketplace
- Glean Enterprise Context 官方产品页：https://www.glean.com/platform/enterprise-context
- Glean Enterprise Flex 官方定价文档：https://docs.glean.com/glean-enterprise-flex-pricing
- Glean Protect / Protect+ 安全文档：https://docs.glean.com/administration/protect/overview
- TechCrunch（2026.05.28）：https://techcrunch.com/2026/05/28/gleans-top-line-crosses-300m-as-ai-budget-cutting-becomes-its-major-selling-point/
- TrySpecter：https://www.tryspecter.com/revenue-valuation/glean
- LeadWave：https://getleadwave.io/dossier/glean
- Multiples.vc：https://multiples.vc/private-comps/glean
- Forge Global：https://forgeglobal.com/insights/how-to-invest-in-glean-stock-pre-ipo/
- Okara：https://okara.ai/blog/glean-revenue-growth
- GetMacha：https://www.getmacha.com/blog/glean-ai-pricing-explained
- Sentra：https://www.sentra.app/articles/glean-pricing
- GoSearch：https://www.gosearch.ai/blog/glean-agents/
