# Augment（goaugment.com / Augie）业务现状与事实核查报告

> **核查基准日期**：2026 年 12 月 7 日  
> **主体消歧说明**：本文核查对象为总部位于旧金山的供应链与物流 AI 公司 **Augment Technologies, Inc.**（官网 [goaugment.com](https://www.goaugment.com/)，旗舰产品 **Augie**），与已被 Harness 收购核心资产的 AI 编程工具 **Augment Code**（`augmentcode.com`，详见 [03-Augment-Code-业务现状与事实核查.md](./03-Augment-Code-业务现状与事实核查.md)）为两家完全无关的公司。  
> **核查结论摘要**：Augment 于 **2026 年 12 月 1 日**官宣完成 **$100M B 轮融资**（Generation Investment Management 领投，累计融资 **$210M**），2026 年初以来营收暴涨 **20×**，物流客户合计管理 **$100B** 货运额、批发分销客户合计营收 **$160B**。核查同时发现 **6 处必须标清的口径细节**：① 官网首页显示的 `$32B / $51B` 属动态数字组件未同步/抓取异常，最新官方一致口径为 `$100B / $160B`（且均指客户企业体量加总，非平台全量 GMV）；② **官方全程未披露估值与 ARR 绝对值**（Forge Global 非官方估算 $599M）；③ **定价按模块拆分**（Augie 按工作流/运单结果计费、不限席位，但 **Knowledge Hub 按席位计费**）；④ 安全认证为 **SOC 1 Type I + SOC 2 Type II**（非 SOC 1 Type II）；⑤ “10 天不上线赔 $10,000”起算点为 **becoming launch-ready**（非签约日）；⑥ 各客户 ROI 指标均有限定环节与样本边界。

---

## 一、2026 核心里程碑与最新动态（产品、并购与融资）

- **2025.03.18 · $25M Seed 轮走出隐身**：由 8VC 领投，由前 Deliverr 联创/CEO **Harish Abbott**、前 Deliverr/Shopify 工程 VP **Artur Rivilis** 与前 YRC Worldwide CCO **Justin Hall** 联合创立，初始团队约 50 人。
- **2025.09.04 · $85M A 轮融资**：由 **Redpoint Ventures** 领投，8VC、Shopify Ventures、Autotech Ventures 跟投，走出隐身仅 5 个月累计融资达 $110M，当时服务客户货运管理规模（FUM）达 $35B。
- **2026.02.09 · 发布 Knowledge Hub**：推出基于**货运本体论（Freight Ontology）**的供应链共享知识大脑，打通 TMS 结构化数据、邮件/文档非结构化上下文与资深员工隐性经验（tribal knowledge），实施 RBAC 权限控制。
- **2026.04.29 · 收购隐身 AI 创业公司 Merlin**：正式从货运物流纵向切入规模超 **$8T** 的美国批发分销市场，引入 Applico 创始人 **Alex Moazed**（任批发分销总裁）、**Nick Johnson** 与前 Grainger AI 负责人 **John Schumacher**；将分销端 Order-to-Cash / Procure-to-Pay 能力整合进 Augie。
- **2026.08–09 · 深化 TMS/ERP 生态集成**：获 **McLeod Software** 官方认证集成（PowerBroker® 双向实时读写，CRST 首批上线），并与 **RedwoodConnect** 达成合作加速多源 TMS/ERP 隔离集成；推出 **Browser Tasks** 自动化操作无 API 外部预约门户。
- **2026.12.01 · $100M B 轮融资 + “10 天上线对赌”**：**Generation Investment Management** 领投，现有投资方 Redpoint、8VC、Shopify Ventures、Autotech Ventures 与 Cox 旗下 **Socium Ventures** 全员加注，累计融资 **$210M**；披露 2026 年初以来营收增 **20×**，并推出“10 个工作日上线承诺”及年底限时对赌活动（截止 2026.12.30，不上线赔 $10,000 + 首 30 天免费）。

---

## 二、核心维度逐条事实核查表

| 核查维度 | 核查结论 / 精准口径 | 需特别注意的口径偏差与限定条件 | 核心一手/权威来源 |
| :--- | :--- | :--- | :--- |
| **1. 公司主体、总部与团队** | **Augment Technologies, Inc.**，2024 年成立，核心总部 **旧金山**（SF / Chicago / Toronto 线下办公，筹建 NYC）；官网披露 **160+ 名员工**，其中 **110+ 名北美本土全职工程师**（B 轮稿写 100+）。 | 第三方数据库 Forge Global 误标总部为 Austin；Tracxn（2026.10.31）抓录为 190 人。建议以官方 **SF 总部、160+ 人（110+ 北美工程师）**为准。 | [About 页](https://www.goaugment.com/about)、[Answers 页](https://www.goaugment.com/answers)、[Business Wire B 轮](https://www.businesswire.com/news/home/20261201834247/en/Augment-Raises-%24100M-Series-B-to-Scale-Supply-Chains-Leading-Agentic-AI-Platform) |
| **2. 融资、估值与 ARR** | 累计 **$210M**（Seed $25M + A 轮 $85M + B 轮 $100M）；2026 年初以来营收增长 **20×**。 | **官方全程未披露估值与 ARR 绝对值**。二级市场 [Forge Global](https://forgeglobal.com/augment-1_ipo/)（2026.11.03）列出非官方估算投后估值 **$599M**（早于 12 月 B 轮官宣），引用须标明非官方。 | [Business Wire B 轮](https://www.businesswire.com/news/home/20261201834247/en/Augment-Raises-%24100M-Series-B-to-Scale-Supply-Chains-Leading-Agentic-AI-Platform)、[TechCrunch](https://techcrunch.com/2025/09/04/ai-logistics-startup-augment-from-deliverrs-founder-raises-massive-85m-series-a/)、[Dealroom](https://dealroom.co/news/177585-augment-raises-100m-series-b-to-scale-supply-chain-ai-as-revenue-jumps-2/) |
| **3. 业务体量与客户名单** | 物流客户管理货运额（FUM）**$100B**（DHL / Schneider / Penske / Werner / Echo / Arrive / Covenant / J.B. Hunt / NFI / NTG / Armstrong 等）；分销客户营收 **$160B**（AWG / Watsco / ABC Supply / Ewing / Reece 等）；全年预计返还 **150 万+ 小时**。 | ① 官网首页静态抓取值显示 `$32B / $51B` 属动态数字组件未同步异常，应以 2026.12.01 官方一致口径 `$100B / $160B` 为准；② 上述数字系**客户企业整体体量加总**，非平台全量经手 GMV。 | [Augment B 轮博客](https://www.goaugment.com/blog/augment-100m-series-b)、[Transport Topics](https://www.ttnews.com/articles/augment-raises-100m-logistics) |
| **4. 量化 ROI 案例** | **Ewing**：报价耗时 **-80%**；**Armstrong**：人均运单量 **2–3×**（产品页标 2.5×）；**NTG**：人工追踪操作 **-55%**、**87%** Track & Trace 运单由 AI 支持；**Zengistics**：驱动 $1M 业务价值；**Penske**：首期预期核验 60 万票、提效 30–40%。 | ① Ewing 指标仅限报价环节；② Penske 为首期规划预期而非已审计实绩；③ A 轮新闻稿中“开票快 8 天/毛利恢复 5%+”属客户样本汇总，不可单独归因于 Armstrong；④ Dealroom 提示目前多为公司与具名客户自述。 | [NTG 案例](https://www.goaugment.com/blog/ntg-augment-casestudy)、[Zengistics 案例](https://www.goaugment.com/blog/how-zengistics-drove-1m-with-augment-ai)、[Pricing 页](https://www.goaugment.com/pricing) |
| **5. 核心产品 Augie 架构** | ① **全渠道协同**：跨电话/邮件/短信/门户/Slack/Teams/TMS/ERP 保持共享上下文（McLeod / Mastery / Turvo / Revenova / MercuryGate 等）；② **Workflow Builder**：Word SOP / 自然语言转工作流（规则+推理混合、沙盒模拟、Browser Tasks 操作无 API 门户）；③ **Knowledge Hub**：货运本体论 + RBAC；④ **安全**：**SOC 1 Type I + SOC 2 Type II**、AWS 私有 VPC、严禁跨客户训练。 | 注意安全合规为 **SOC 1 Type I**（非 Type II）与 **SOC 2 Type II**（2026.03.18 由 Prescient Assurance LLC 出具无保留意见）。 | [Workflow Builder](https://www.goaugment.com/workflow-builder)、[Browser Tasks](https://www.goaugment.com/product-updates/augie-can-now-run-browser-tasks-to-automate-web-interactions)、[Security 页](https://www.goaugment.com/security) |
| **6. 定价与 10 天上线对赌** | **Augie**：按已完成工作流/运单单元结果计费（Pay for Outcomes）、**不限席位、无最低消费**；**Knowledge Hub**：**按席位计费**。2026.12 推出“10 个工作日上线承诺”，年底活动（截止 12.30）逾期赔 **$10,000 + 首 30 天免费**。 | ① 切勿误写为“全平台都不按席位收费”，Knowledge Hub 明确按席位计费；② 10 天对赌起算点是 **becoming launch-ready（完成前置数据与系统准备后）**，而非签约日。 | [Pricing 页](https://www.goaugment.com/pricing)、[2027-offer 活动页](https://www.goaugment.com/2027-offer)、[FreightWaves B 轮](https://www.freightwaves.com/news/augment-raises-100-million-to-expand-ai-agents-across-freight-and-distribution) |

---

## 三、同赛道双雄对照：Augment（供应链纵深派） vs. HappyRobot（跨行业破圈派）

| 对比维度 | Augment（Augie） | HappyRobot | 对 YOLO 的差异化启示 |
| :--- | :--- | :--- | :--- |
| **融资与体量（2026.12）** | 累计 **$210M**（B 轮 $100M）；估值未公开（Forge 估 $599M）；2026 营收 **20×** | 累计 **~$211.5M**（C 轮 $150M）；估值 **$1.2B**；150+ 大企，B 轮后营收 5×，NDR >150% | 两家同额融资跑出两种路径，均验证了“实体脏活 + 结果付费”的高天花板。 |
| **创始基因与切入点** | 供应链运营老兵（Deliverr / YRC），从**全渠道后台与 Order-to-Cash 流程闭环**切入 | AI 工程团队（YC S23），从**自研低延迟语音栈**切入高频货运电话与运价谈判 | YOLO 基因更接近“懂企业数据与权限的工程派”，切口是跨系统经营脏数与轻量二开。 |
| **扩张策略** | **单行业纵深打穿**：死磕供应链，收购 Merlin 纵向打通货运 → $8T 批发分销，明确反对做通用平台 | **切口横向破圈**：从货运电话切口横向复制到 **8 大实体行业**（物流/公用/航空/金融/保险/制造/零售/电信） | **2–3 人团队早期必学 Augment 的纵深克制**，打穿经营分析与 Sites 样板后再谈扩面。 |
| **核心壁垒** | **Knowledge Hub 行业本体论** + 自然语言 SOP 转工作流 + 无 API 门户操作 | **1,000 万+/月多模态交互吞吐** + ESI 组织上下文 + Prisma（总管）/ Surface（流程发现） | Augment 的 Freight Ontology 直接映射 YOLO 的 **MDL 语义层**。 |
| **交付周期与定价** | 承诺 **10 个工作日上线**（年底对赌赔 $10K）；Augie 按工作流结果计费不限席位 + Knowledge Hub 按席位 | FDE 驻场 **4–12 周上线**（推 Surface 压缩调研）；企业年框 + 用量/Credit 混合计费 | Augment 把“极速上线”做成核心销售武器，直接印证 YOLO 靠 **MDL 自主建模压到 2–3 天上线**的必胜价值。 |

---

## 四、引用的一手与权威来源链接

1. Augment $100M B 轮官方新闻稿（Business Wire, 2026.12.01）：https://www.businesswire.com/news/home/20261201834247/en/Augment-Raises-%24100M-Series-B-to-Scale-Supply-Chains-Leading-Agentic-AI-Platform
2. Augment CEO Harish Abbott B 轮官方博客（2026.12.01）：https://www.goaugment.com/blog/augment-100m-series-b
3. Augment 官网首页、关于页与官方问答页：https://www.goaugment.com/ | https://www.goaugment.com/about | https://www.goaugment.com/answers
4. Augment 官方定价页与年底 10 天上线对赌活动页：https://www.goaugment.com/pricing | https://www.goaugment.com/2027-offer
5. Augment 安全与合规页（SOC 1 Type I / SOC 2 Type II）：https://www.goaugment.com/security
6. Augment Workflow Builder 与 Browser Tasks 产品页：https://www.goaugment.com/workflow-builder | https://www.goaugment.com/product-updates/augie-can-now-run-browser-tasks-to-automate-web-interactions
7. Augment Knowledge Hub 发布新闻稿（Business Wire, 2026.02.09）：https://www.businesswire.com/news/home/20260209483984/en/Augment-Launches-AI-Powered-Knowledge-Hub-for-Real-Time-Logistics-Decisions
8. Augment 收购 Merlin 官方新闻稿（Business Wire, 2026.04.29）：https://www.businesswire.com/news/home/20260429564819/en/Augment-Acquires-Stealth-Startup-Bringing-AI-to-the-%248-Trillion-Wholesale-Distribution-Industry
9. Augment $85M A 轮官方新闻稿（Business Wire, 2025.09.04）：https://www.businesswire.com/news/home/20250904472410/en/Augment-Raises-%2485M-Series-A-to-Supercharge-Augie-The-AI-Teammate-for-Logistics
10. Business Insider Seed 轮报道（2025.03.18）：https://www.businessinsider.com/augment-ai-logistics-startup-launches-25-million-seed-funding-2025-3
11. TechCrunch A 轮报道（2025.09.04）：https://techcrunch.com/2025/09/04/ai-logistics-startup-augment-from-deliverrs-founder-raises-massive-85m-series-a/
12. FreightWaves 收购 Merlin（2026.04.29）与 B 轮报道（2026.12.01）：https://www.freightwaves.com/news/augment-acquires-merlin | https://www.freightwaves.com/news/augment-raises-100-million-to-expand-ai-agents-across-freight-and-distribution
13. Dealroom B 轮报道（2026.12.02）：https://dealroom.co/news/177585-augment-raises-100m-series-b-to-scale-supply-chain-ai-as-revenue-jumps-2/
14. Transport Topics B 轮与 TT100 客户报道（2026.12.02）：https://www.ttnews.com/articles/augment-raises-100m-logistics
15. 客户案例专篇（NTG / Zengistics / McLeod 认证）：https://www.goaugment.com/blog/ntg-augment-casestudy | https://www.goaugment.com/blog/how-zengistics-drove-1m-with-augment-ai | https://www.goaugment.com/blog/mcleod-software-and-augment-partner-announcement
16. Forge Global 二级市场档案（非官方估值参考）：https://forgeglobal.com/augment-1_ipo/
