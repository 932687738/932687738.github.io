# AI Daily News Digest

按 Asia/Shanghai 时区增量汇总 AI/人工智能相关每日资讯。

## 2027-01-01

### 今日总览

**一句话结论**：01-01（周五，元旦）的主线是 Grok 5 测试版进入北京时间当天的正式讨论窗口，Arcee 放出第二代开放权重基座，OpenClaw 在一天内连续发布补丁、extended-stable 和 2027.1.1 beta；同时纽约 RAISE Act、科罗拉多自动化决策规则和 Gemini Flash API 调价在元旦生效。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 官方厂商、模型/产品、开发者工具、Agent 框架、RAG/MCP/向量数据库、Spring AI/Java AI、Spring Alibaba AI、Langfuse、LangChain/LangGraph、Code Graph、Loop Engineering、Claude Code/Codex/OpenClaw/Hermes、skills、论文、GitHub release、技术媒体、政策监管、企业落地、中文来源 |
| 核心趋势 | 1) 模型：Grok 5 Beta 的官方帖日期写为 2026-12-31，但北京时间落在 01-01 清晨，12-31 日报已注明不计入当日；Arcee 于 1 月 1 日发布 Neo-Flash-Base 与 Neo-Lite-Base；2) Agent 运行时：OpenClaw 发布 v2026.11.36、v2026.12.26、v2026.12.27 和 v2027.1.1-beta.1；Vercel eve@1.33.0 增加工具调用调度；3) 研究：OpenAI 数学稿件合入时间换算为北京时间 01-01 06:34，Hugging Face 当日论文覆盖世界模型、Agent 环境和编码 Agent 评测；4) 治理与价格：纽约 RAISE Act 生效，科罗拉多自动化决策规则被报道于 1 月 1 日生效，Gemini Flash API 价格自 1 月 1 日起上调 |
| 可直接关注 | Grok 5 Beta 的工程基准与访问限制；Arcee 的循环稀疏 MoE 与长上下文预训练；OpenClaw 配对设备默认托管会话、免费 OpenRouter 起步和离线聊天；eve 的 `scheduleToolCalls`；纽约 RAISE Act 的 72 小时重大事件报告 |

| 专项 | 专项检索结论 |
| --- | --- |
| Claude Code | 未发现可核验重大更新；最新 release 仍为 v2.1.358（2026-12-24） |
| Codex | 未发现当日新 release；最新仍为 rust-v0.181.0-alpha.34（2026-12-28 UTC）。桌面端在关闭分析后仍上传本地代码改动的讨论在 01-01 继续传播，属于 12-31 已记录问题的后续报道，不作为新的 CLI 版本发布 |
| OpenClaw | 北京时间 01-01 06:33 发布 extended-stable v2026.11.36；13:54 发布 v2026.12.26；20:19 发布 v2027.1.1-beta.1；23:43 发布 v2026.12.27 |
| Hermes | 北京时间 15:21 发布 canary.20270101T064715Z-v1.1.2。稳定版 v1.1.3 的 published 时间为北京时间 2027-01-02 03:26，不计入本日 |
| Spring AI | 未发现可核验重大更新；最新 release 仍为 v2.1.1 与 v2.0.4（2026-12-17 UTC） |
| Spring Alibaba AI | 未发现新 release；最新仍为 v2.1.0.1（2026-11-29） |
| Langfuse | 未发现 01-01 新 release；最新仍为 v4.108.0（北京时间 2026-12-31 22:43）。changelog 最近可见条目为约 3 天前的 User API keys，不能确认属于本日 |
| LangChain/LangGraph | 未发现可核验重大更新；langchain-core 最新仍为 1.9.8，LangGraph 相关最新可见 checkpointpostgres 3.3.1（2026-12-29），deepagents 最新仍为 0.7.58 |
| Code Graph | colbymchenry/codegraph 最新仍为 v1.6.7（2026-11-30），codegraph-ai/codegraph 最新仍为 v0.21.0（2026-10-06），未发现当日新 release |
| Loop Engineering | cobusgreyling/loop-engineering 最新 release 仍为 v1.6.0（2026-07-20），未发现当日新 release。eve@1.33.0 的 `scheduleToolCalls` 属于 harness 工具调度，不单独构成 Loop Engineering 范式更新 |
| skills | eve@1.33.0 把 eve coding agent skill 放进 npm 包，便于 pnpm 在批准后链接。未发现 Codex Skills、Claude Skills、Cursor Skills 当日独立的官方重大更新 |

### 重要事件与发布

| 主题 | 标题 | 日期 | 类型 | 研发/学习价值 |
| --- | --- | --- | --- | --- |
| 模型与产品 | [Introducing Grok 5](https://spacexsi.com/news/grok-5) | 相邻日期/中国时间窗口传播（官方页面日期 2026-12-31；北京时间 2027-01-01 清晨） | 官方发布 | Grok 5 以 beta 形式开放，面向编码、工程和知识工作。官方表格给出 AA Intelligence Index 60，并列出 TeslaBench 85.3% 等工程基准；beta 期间 API 仅对部分企业团队开放 |
| 开源模型 | [Introducing Neo-Flash-Base & Neo-Lite-Base](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base) | 2027-01-01 | 官方发布 | Neo-Lite-Base 为 206B 总参数、每 token 激活 4.07B；Neo-Flash-Base 为 426B 总参数的循环 Transformer。两者都是高稀疏 MoE，并面向原生长上下文 |
| Agent 运行时 | [OpenClaw v2026.12.27](https://github.com/openclaw/openclaw/releases/tag/v2026.12.27) | 2027-01-01（北京时间 23:43） | 开源发布 | 补丁版本加入无需绑卡的 OpenRouter 免费起步，并修复漏回复、语音通话和自动化延迟 |
| Agent 运行时 | [OpenClaw v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) | 2027-01-01（北京时间 13:54） | 开源发布 | 补丁聚焦回复落到正确会话、更新流程、按所选模型运行，以及自动化按时执行 |
| Agent 运行时 | [OpenClaw v2027.1.1-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) | 2027-01-01（北京时间 20:19） | 开源发布 | 已配对的 Mac 和 Linux 默认托管聊天；补充断网后续跑、iPhone 离线聊天、聊天自动化和跨会话消息状态。直接调用 `sessions_create` 的客户端升级前需检查 `gateway.tools.allow` |
| Agent 运行时 | [OpenClaw v2026.11.36](https://github.com/openclaw/openclaw/releases/tag/v2026.11.36) | 2027-01-01（北京时间 06:33） | 开源发布 | gateway-only 的 extended-stable，相当于当前 LTS；12-31 日报已注明该 published 时间落在北京时间 01-01，本日收录 |
| Agent 工程 | [eve@1.33.0](https://github.com/vercel/eve/releases/tag/eve%401.33.0) | 2027-01-01（北京时间 09:26） | 开源发布 | `defineHarness()` 可用 `scheduleToolCalls` 串行化共享资源的工具调用，或推迟到模型流结束；npm 包内包含 eve coding agent skill |
| 研究 | [OpenAI mathematics manuscripts](https://github.com/openai/math/pull/12) | 2027-01-01（北京时间 06:34；UTC 为 2026-12-31 22:34） | 开源发布 | 合入 12 月 31 日数学稿件及 Lean 形式化。公开报道称这批为 55 篇由未发布内部模型撰写的数学稿 |
| 隐私与安全 | [Chat titles and location data erroneously shared with our fraud prevention provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) | 2027-01-01（帮助中心更新，媒体于当日报道） | 官方发布 | Anthropic 说明曾把聊天、项目和 artifact 标题发给欺诈检测供应商 Sift，少数情况下还包括移动位置；完整对话、API 请求响应未包含在这次说明的共享范围内 |
| 政策标准 | [Governor Hochul Holds AI Developers Accountable as New York’s Nation-Leading RAISE Act Now in Effect](https://www.governor.ny.gov/news/governor-hochul-holds-ai-developers-accountable-new-yorks-nation-leading-raise-act-now-effect) | 2027-01-01 | 政策标准 | 在纽约运营的前沿 AI 开发者须向州登记，并遵守安全、透明和报告要求，包括通过 RAISE Portal 在 72 小时内报告重大安全事件 |
| 政策标准 | [Colorado law makes companies say when software helps turn you down](https://www.theaidrift.com/day/2027-01-01/) | 2027-01-01 | 政策标准 | 报道称科罗拉多 AI 相关法律于 1 月 1 日生效，涉及自动化决策的说明与质疑权利。具体条文以州立法文本为准 |
| 模型价格 | [Google Doubles Gemini Flash API Prices Starting January 1, 2027](https://aiweekly.co/alerts/google-doubles-gemini-flash-api-prices-starting-january-1-2027) | 2027-01-01 | 技术媒体 | 报道称 Gemini Flash API 价格自 1 月 1 日起上调，Batch/Flex 与 Priority 档均有翻倍描述。价格以官方定价页为准 |
| 模型基础设施 | [llama.cpp b13879](https://github.com/ggml-org/llama.cpp/releases/tag/b13879) | 2027-01-01（北京时间 11:09） | 开源发布 | 按拓扑划分 graph arena，并让 scheduler 共享计算缓冲。同日还有 Vulkan MoE cache 内部算子、CUDA K-quant 缩放改用 FP32 等构建，未见新的稳定版本号 |

### 技术文档与教程

| 方向 | 推荐资料 | 核心技术点 | 适合谁看 |
| --- | --- | --- | --- |
| 开放权重模型 | [Introducing Neo-Flash-Base & Neo-Lite-Base](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base) | 循环层、128×/144× 专家稀疏、64K 预训练与 512K 中期训练 | 关注开源基座架构和长上下文训练的工程师 |
| Agent harness | [eve@1.33.0](https://github.com/vercel/eve/releases/tag/eve%401.33.0) | 工具调用串行化、skill 随包分发、Slack thread facade | 做 Agent 工具调度和渠道集成的开发者 |
| Agent 运行时 | [OpenClaw v2027.1.1-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) | 配对设备默认行为、工具允许列表、离线队列 | 部署 OpenClaw 节点和 Gateway 客户端的工程师 |
| 论文 | [webProgramBench](https://huggingface.co/papers/2612.44359) | 编码 Agent 能否仅通过黑盒交互从零重建在线应用 | 做 Coding Agent 评测的研究者和工程师 |

### LangChain / Agent / LLM 工程相关进展

**总体判断**：当日 Agent 工程信号主要来自 OpenClaw 的运行时与安装路径、eve 的工具调度，以及 Hermes 的 canary；LangChain、LangGraph、Langfuse、Code Graph 和 Spring 生态未见当日版本发布。

| 主题 | 进展 | 工程启发 |
| --- | --- | --- |
| OpenClaw | 一天内发布 extended-stable、两个补丁和 2027.1.1 beta | 升级前要区分稳定补丁、LTS 线和 beta；beta 改变了配对设备是否默认托管聊天 |
| eve | `scheduleToolCalls` 可串行化共享资源的工具调用，或不改变审批策略地把调用推迟到模型流结束 | 并行工具调用需要显式的资源冲突和时序约束 |
| Hermes | 01-01 只有基于 v1.1.2 的 canary | 不要把次日凌晨的稳定版 v1.1.3 提前记入本日 |
| 论文 | [DreamOne](https://huggingface.co/papers/2612.51192)、[MetaEnv](https://huggingface.co/papers/2612.39189)、[webProgramBench](https://huggingface.co/papers/2612.44359) | 世界模型、Agent 原生环境和编码 Agent 黑盒重建，是当日论文列表里更接近 Agent 工程的方向 |
| LangChain / Langfuse / Code Graph | 未发现当日可核验版本更新 | 继续以官方 changelog 和 GitHub release 为准 |

### 值得深入阅读的资料

| 推荐级别 | 资料 | 为什么值得读 |
| --- | --- | --- |
| 必读 | [Introducing Grok 5](https://spacexsi.com/news/grok-5) | 官方基准表同时给出综合指数和工程、编码、知识工作分项，便于区分厂商主张和独立排名 |
| 必读 | [Introducing Neo-Flash-Base & Neo-Lite-Base](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base) | 说明循环深度、专家稀疏和长上下文训练如何一起用于开放权重基座 |
| 推荐 | [OpenClaw v2027.1.1-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) | 包含配对设备默认值变化和 Gateway 工具允许列表的升级注意点 |
| 推荐 | [纽约 RAISE Act 生效说明](https://www.governor.ny.gov/news/governor-hochul-holds-ai-developers-accountable-new-yorks-nation-leading-raise-act-now-effect) | 给出登记和 72 小时重大事件报告的生效口径 |
| 延伸 | [Anthropic 与 Sift 的数据共享说明](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) | 列出受影响产品面和时间范围，便于判断 CLI、API 是否在说明范围内 |

### 来源清单

- 检索范围：2027-01-01 00:00:00 到 2027-01-01 23:59:59（Asia/Shanghai）
- 引用域名：spacexsi.com, arcee.ai, github.com, support.claude.com, governor.ny.gov, huggingface.co, aiweekly.co, theaidrift.com
- 来源清单表格：

| 类型 | 标题 | 日期 | 链接 |
| --- | --- | --- | --- |
| 官方发布 | Introducing Grok 5 | 相邻日期/中国时间窗口传播（官方页面日期 2026-12-31；北京时间 2027-01-01 清晨） | https://spacexsi.com/news/grok-5 |
| 官方发布 | Introducing Neo-Flash-Base & Neo-Lite-Base | 2027-01-01 | https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base |
| 开源发布 | OpenClaw v2026.11.36 | 2027-01-01（北京时间 06:33） | https://github.com/openclaw/openclaw/releases/tag/v2026.11.36 |
| 开源发布 | OpenClaw v2026.12.26 | 2027-01-01（北京时间 13:54） | https://github.com/openclaw/openclaw/releases/tag/v2026.12.26 |
| 开源发布 | OpenClaw v2027.1.1-beta.1 | 2027-01-01（北京时间 20:19） | https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1 |
| 开源发布 | OpenClaw v2026.12.27 | 2027-01-01（北京时间 23:43） | https://github.com/openclaw/openclaw/releases/tag/v2026.12.27 |
| 开源发布 | eve@1.33.0 | 2027-01-01（北京时间 09:26） | https://github.com/vercel/eve/releases/tag/eve%401.33.0 |
| 开源发布 | Hermes canary.20270101T064715Z-v1.1.2 | 2027-01-01（北京时间 15:21） | https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T064715Z-v1.1.2 |
| 开源发布 | llama.cpp b13879 | 2027-01-01（北京时间 11:09） | https://github.com/ggml-org/llama.cpp/releases/tag/b13879 |
| 开源发布 | Add December 31 mathematics manuscripts and Lean formalizations | 2027-01-01（北京时间 06:34；UTC 为 2026-12-31 22:34） | https://github.com/openai/math/pull/12 |
| 官方发布 | Chat titles and location data erroneously shared with our fraud prevention provider | 2027-01-01 | https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider |
| 政策标准 | New York RAISE Act now in effect | 2027-01-01 | https://www.governor.ny.gov/news/governor-hochul-holds-ai-developers-accountable-new-yorks-nation-leading-raise-act-now-effect |
| 技术媒体 | Colorado law makes companies say when software helps turn you down | 2027-01-01 | https://www.theaidrift.com/day/2027-01-01/ |
| 技术媒体 | Google Doubles Gemini Flash API Prices Starting January 1, 2027 | 2027-01-01 | https://aiweekly.co/alerts/google-doubles-gemini-flash-api-prices-starting-january-1-2027 |
| 论文原文 | DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models | 2027-01-01（Hugging Face Daily Papers） | https://huggingface.co/papers/2612.51192 |
| 论文原文 | MetaEnv: Learning to Build an Agent-Native World | 2027-01-01（Hugging Face Daily Papers） | https://huggingface.co/papers/2612.39189 |
| 论文原文 | webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction? | 2027-01-01（Hugging Face Daily Papers） | https://huggingface.co/papers/2612.44359 |
