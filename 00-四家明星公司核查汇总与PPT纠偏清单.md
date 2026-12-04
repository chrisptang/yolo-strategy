# 四家明星公司业务现状核查汇总与 PPT 纠偏清单

> **核查基准日期**：2026 年 12 月 4 日  
> **核查对象**：`yolo-strategy-deck-2026.html` / `YOLO 企业级智能体：国际业态、中国现实与明星案例深研（15 页完整版）.pdf`（P3、P10–P15）  
> **核查方式**：4 路独立研究员分别交叉核验各公司一手官网、官方博客、定价页、新闻稿（Business Wire / PR Newswire）及权威媒体与数据库（TechCrunch、Dealroom、PitchBook、Tracxn、Multiples.vc、Sacra 等）。

---

## 一、总体结论：战略方向基本成立，但 4 家公司均存在实质性事实偏差

整份 PPT 对 4 家明星公司的**商业模式归类与对 YOLO 的核心战略映射方向大体成立**（例如：Glean 靠权限图谱切 CIO 预算、Dust 靠多人共享飞轮做团队留存、Augment Code 因模型原厂挤压最终将核心资产卖给 Harness、HappyRobot 靠实体脏活切口跑出独角兽）。

但在**具体数据、时间线、产品现状与口径限定**上，4 家公司均存在需要立刻修正的偏差，其中包含 **2 处明显硬伤（HappyRobot 月吞吐量夸大 50%、产品演进时间线倒置）** 与 **多处非官方/过时数据混用及产品能力低估**：

| 公司 | 总体准确度 | 最关键的硬伤 / 偏差（已同步修正至 HTML） | 2026 下半年最新产品与商业动态（重点标出） | 详细档案 |
| :--- | :--- | :--- | :--- | :--- |
| **Glean** | 中高（5 处偏差/过时） | ① **$380M ARR 非官宣**（系招聘帖抓取；官方口径为 2026.5 $300M / 2026.8–9 $350M+）；② **非“前 Rubrik 班底”**（仅 CEO 联创过 Rubrik，另 3 位来自 Google/Meta/Uber）；③ F 轮领投方为 **Wellington Management**；④ 使用率已升至 **45% wDAU/wMAU、6 次/日**；⑤ 已打破“纯直销”。 | **2026.8** 发布桌面端工作区 **Glean Tau**、**AI Gateway** 与 Glean:GO（Agent Identity/Scanning/Evals）；**2026.8–10** 推出全球伙伴网络并入驻 OpenAI / Claude Marketplace；**2026.10** GA **Glean for Data Analysis**（切入结构化数据）与 Headless 代码构建 Agent。 | [01-Glean-业务现状与事实核查.md](./01-Glean-业务现状与事实核查.md) |
| **Dust** | 中（3 处关键偏差/滞后） | ① **严重低估 Frames**：PPT 称“仅是轻量交互卡片”已过时；② **定价口径遗漏**：€24/€120 为**年付不含税价**（月付 €30/€150），Business 计划限 ≤100 人、3 连接器/5 Spaces、无 BYOK；③ B 轮遗漏共同领投方 **Abstract**，团队扩至 118–186 人，2026 年初 ARR 已破 **$20M**。 | **2026.11.10** 上线 **Build apps with Frames**（支持**后端函数与持久化数据库**，可做轻量业务微应用）；2026 年密集推出 **Skills**（跨舰队复用）、**Sidekick**（对话式构建 Agent）、**Pods**（多人多 Agent 协作空间）及 Firefox 插件。 | [02-Dust-业务现状与事实核查.md](./02-Dust-业务现状与事实核查.md) |
| **Augment Code** | 中高（5 处细节偏差） | ① **DXC“5 万开发者”口径夸大**：5 万人为 DXC 集团总研发人数，Augment 仅嵌入“部分关键项目”；② **Harness 收购为特定资产收购**（Cosmos/Auggie CLI/Context Engine）；③ **第 4 次改价始于 2026.6**（9 月补回 $20 档）；④ **Intent 已被 Cosmos 取代**；⑤ 2026.3.31 **仅非企业版**停用行内补全；⑥ $20M ARR 系低置信度第三方估算。 | **2026.8** 基于开源 Pi 重构 **Auggie CLI v2**（宣称成本比 Claude Code 低 53%）；**2026.10.8** 核心资产并入 **Harness**（Cosmos 更名 Harness Cosmos）；**2026.11.17** 上线 **Anthropic Claude Linked Billing**（关联计费）；**2026.12.1** 集成 **AWS Bedrock** 与运维工作流。 | [03-Augment-Code-业务现状与事实核查.md](./03-Augment-Code-业务现状与事实核查.md) |
| **HappyRobot** | 中（2 处硬伤 + 多处泛化） | ① **月吞吐量夸大 50%**：官网实为 **1,000 万+/月（10M+）**，非 1,500 万+/月；② **时间线倒置**：ESI/Prisma/Surface 均诞生于 2026 下半年，非 2025 B 轮产物；③ **总部在旧金山**（非马德里/纽约），员工已达 **258 人**；④ 8 大行业漏**金融、零售**；⑤ “5×”指营收增速（NDR >150%），“70%+ 自主 / 9.4 CSAT”限客服，“降本 75%”限排期/线索场景。 | **2026.8.4** 官宣 C 轮 $150M（$1.2B）并提出 **ESI**；**2026.9–10** 推出节点级低成本模型路由；**2026.10.20** 发布 **Prisma**（自然语言“平台总管”）；**2026.11.18** 发布 **Surface**（录屏+追问式流程发现工具）；**2026.11** 48h 连签 3 单 $6.2M；**2026.12.1** 引入首位 CRO Paul Ohls 冲刺 $100M ARR。 | [04-HappyRobot-业务现状与事实核查.md](./04-HappyRobot-业务现状与事实核查.md) |

---

## 二、对 YOLO 战略判断的实质影响评估

1. **核心战略大方向无需推翻**：
   - **Glean**：即便 2026.10 推出 `Glean for Data Analysis` 切入结构化数据，其底层仍围绕欧美云数仓（Snowflake/Databricks/Salesforce），对中国国产 ERP 脏表治理与独立全栈应用交付没有直接替代性。
   - **Augment Code**：被 Harness 收购核心资产、以及并入后立刻推出 Anthropic Linked Billing（关联计费）与 AWS Bedrock 集成，**进一步印证**了 PPT“脱离交付闭环的纯通用工具必遭原厂挤压、必须通过 BYOK/关联计费解耦 Token 风险”的核心判断。
   - **HappyRobot**：虽然吞吐量与部分 ROI 口径被 PPT 夸大/泛化，但其从货运 check-calls 切入、拿下 150+ 大企、NDR >150%、48 小时连签 $6.2M 大单、向 $100M ARR 冲刺的事实完全成立，依然是 YOLO 最具参考价值的“实体脏活切口”标杆。同时，HappyRobot 推出 **Surface（流程发现）**与**低成本模型路由**以缓解 FDE 实施与毛利压力，也反向印证了 YOLO 强调“行业 MDL 模板压缩交付周期”的生死线判断。

2. **唯一需要重新校准的竞品对比话术（Dust Frames vs. YOLO Sites）**：
   - PPT 第 12 页原称“Dust 的 Frames 仅是轻量交互卡片；YOLO Sites 完胜”，这一对比在 **2026 年 11 月 10 日之后已不再准确**。Dust Frames 现已支持**后端函数与持久化数据库**，能够构建轻量全栈微应用。
   - **修正后的差异化定位**：YOLO Sites 相对于 Dust Frames 的真正护城河不再是“有没有后端和数据库”，而是**“直连国产 ERP 核心库（MDL 语义层）+ 实时继承企业组织与行列级数据权限（Mandatory/Grant）+ 独立 PG/OSS 宿主与私有化/BYOK 部署”**。
