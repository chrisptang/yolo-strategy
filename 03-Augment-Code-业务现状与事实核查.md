# Augment Code（augmentcode.com）业务现状与事实核查报告

> **核查基准日期**：2026 年 12 月 4 日  
> **核查结论摘要**：战略 PPT（P10、P13）对 Augment Code 的核心事件与战略主线（包括 **2026 年 10 月 8 日核心产品被 Harness 收购**、2 年 4 次定价大改、40 万文件上下文引擎）总体真实且洞察准确，但在 **5 处关键细节上存在口径夸大、时间点偏差或产品状态滞后**：① DXC“5 万开发者”实为客户公司总研发人数而非部署席位数；② 第 4 次改价始于 **2026 年 6 月**而非 10 月；③ **Intent 已被 Cosmos 吸收取代**；④ **$20M ARR** 系 GetLatka 低置信度第三方估算；⑤ 2026.3.31 行内补全仅对**非企业版**下线，企业版保留。

---

## 一、2026 下半年最新核心动态（产品与并购整合）

- **2026.06 & 09 · 定价终局落地**：6 月取消积分包推出 Business **$100/月**（0 席位费、最多 50 席共享额度 + 模型原价 + 40% 服务费 + $0.19/h 算力），9 月补回入门级 Standard **$20/月**，取消免费版。
- **2026.08.14 · Auggie CLI v2 重构**：基于开源极简编码框架 Pi 重构 Auggie CLI，宣称在 SWE-bench Pro 同等通过率下单任务成本降至 $1.27，比 Claude Code（$2.70）低 53%；跨平台编排平台 **Cosmos** 全面取代早期的 macOS 桌面工具 **Intent**。
- **2026.10.08 · 核心资产被 Harness 收购**：Autonomous SDLC 平台厂商 **Harness** 宣布收购 Augment Code 特定核心资产（**Cosmos、Auggie CLI、Code Context Engine** 及含 CTO Igor Ostrovsky 在内的核心团队）；`augmentcode.com` 继续运营但版权归属 Harness, Inc.，Cosmos 更名为 **Harness Cosmos Software Factory Agent**。
- **2026.11.17 · Anthropic Linked Billing 上线**：**Cosmos by Harness** 支持 Anthropic Claude Platform 关联计费，企业直接走 Anthropic 组织账单结算模型费。
- **2026.12.01 · 深化 AWS 合作**：Harness Cosmos 正式集成 **Amazon Bedrock** 与 AWS 基础设施/故障响应工作流。

---

## 二、逐条事实核查结论表

| 核查维度 | PPT 原表述 | 核查结论 | 真实情况与核心依据 |
| :--- | :--- | :--- | :--- |
| **1. 公司背景与团队** | 2022 年成立、硅谷、Sutter Hill 孵化（Snowflake 模式）、团队规模 ~188 人 | **基本准确** | 成立时间（2022）、总部（Palo Alto）及 Sutter Hill 深度孵化属实。补充：2026 年初前 MongoDB 销售高管 Matt McClernan 接替 Scott Dietzen 出任 CEO；被收购前团队约 156–188 人。 |
| **2. 被 Harness 收购** | 2026.10.8 核心产品（Cosmos / Auggie CLI / Context Engine）被 Harness 收购 | **准确（需明确为特定资产收购）** | 2026.10.8 同步官宣，系**特定资产收购（select assets）**而非整体股权并购，交易金额未披露。Cosmos、Auggie CLI、Code Context Engine 及核心团队并入 Harness（[Harness 公告](https://www.harness.io/press-and-news/harness-acquires-augment-code)）。 |
| **3. 融资、估值与 ARR** | 累计融资 ~$252M；巅峰估值 $977M；2025.10 ARR ~$20M | **部分偏差** | 累计融资 $252M（A 轮 $25M + 2024.4 B 轮 $227M）及 $977M 估值准确，2025–2026 无新融资。但 **$20M ARR 非官方披露**，系 GetLatka 低置信度自动估算（[New Market Pitch](https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue)）。 |
| **4. 定位与核心产品** | Enterprise Software Factory；Context Engine 40 万+文件 + MCP；Cosmos（$0.19/h）；Intent 多 Agent；Auggie CLI；2026.3 砍掉行内补全 | **部分偏差** | Software Factory、40 万+文件（官方自报）、Context Engine MCP、Cosmos $0.19/h 与 Auggie CLI 均准确。偏差：① **Intent 已被 Cosmos 取代**；② 2026.3.31 **仅非 Enterprise 方案下线行内补全与 Next Edit，企业版保留**（[Enjoy Agentic](https://enjoy.dev/blog/augment-code-alternatives/)）。 |
| **5. 企业客户体量** | 拿下 DXC（~5 万开发者）、Pure Storage（~2K）、Tekion（~1.3K） | **部分偏差（存在夸大）** | Pure Storage（2,000+ 工程师）和 Tekion（1,300+ 工程师）属实；但 **DXC“50,000+ 开发者”是集团总研发规模，Augment 仅嵌入“部分关键项目”**（[DXC 案例](https://www.augmentcode.com/customers/DXC-technology-redefining-software-delivery)）。 |
| **6. 定价 2 年 4 次大改** | ① 2024 不限量 → ② 2025 春按消息 → ③ 2025.10 积分包 → ④ 2026.10 纯美元用量+0 席位 | **部分偏差（时间点有误）** | 4 阶段演进与现行细则（$20/$100 含 50 席 + 原价+40% + $0.19/h）完全准确。偏差在于第 ④ 次改价**始于 2026 年 6 月**（9 月补回 $20 档），并非 10 月（[Bodega One](https://www.bodegaone.ai/blog/augment-code-sunset-completions-what-next)）。 |

---

## 三、引用的一手与权威来源链接

1. Harness 收购 Augment Code 官方新闻稿（2026.10.08）：https://www.harness.io/press-and-news/harness-acquires-augment-code
2. Harness 收购深度解读博客（2026.10.08）：https://www.harness.io/blog/harness-acquires-augment-code-cosmos
3. Augment Code 官方告别与并入公告（2026.10.08）：https://www.augmentcode.com/blog/augment-code-next-chapter
4. Harness Cosmos 支持 Claude Platform 关联计费公告（2026.11.18）：https://www.harness.io/press-and-news/cosmos-by-harness-supports-linked-billing-with-claude-platform
5. Harness 扩大与 AWS 合作公告（2026.12.01）：https://www.harness.io/press-and-news/harness-extends-collaboration-with-aws-to-advance-the-autonomous-sdlc
6. Augment Code 官方定价页：https://www.augmentcode.com/pricing
7. Augment Code 官方 Token-Based Pricing 技术文档：https://docs.augmentcode.com/models/token-based-pricing
8. Augment Code $227M B 轮融资官方公告（2024.04.24）：https://www.augmentcode.com/blog/augment-inc-raises-227-million
9. Augment Code Auggie CLI v2 重构博客（2026.08.14）：https://www.augmentcode.com/blog/auggie-cli-harness-rebuild-53-percent-cheaper
10. DXC Technology 客户案例页：https://www.augmentcode.com/customers/DXC-technology-redefining-software-delivery
11. Pure Storage 客户案例页：https://www.augmentcode.com/customers/pure-storage
12. Tekion 客户案例页：https://www.augmentcode.com/customers/Tekion-enabled-AI-agents
13. Dealroom 收购报道（2026.10.08）：https://dealroom.co/news/160997-harness-acquires-augment-code-to-automate-software-from-idea-to-producti/
14. Stock Analysis 私募公司档案：https://stockanalysis.com/private/augment/
15. New Market Pitch 行业营收信源评级：https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue
16. Bodega One 补全下线与 2026 改价追踪：https://www.bodegaone.ai/blog/augment-code-sunset-completions-what-next
17. Enjoy Agentic 替代品与补全下线核查：https://enjoy.dev/blog/augment-code-alternatives/
