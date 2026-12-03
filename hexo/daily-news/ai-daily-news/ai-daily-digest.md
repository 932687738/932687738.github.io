# AI Daily News Digest

按 Asia/Shanghai 时区增量汇总 AI/人工智能相关每日资讯。


## 2026-12-02

### 今日总览

**一句话结论**：12 月 2 日的主线是实时语音与可委派的持续 Agent 同时走向更大范围可用，同时安全与治理把「逻辑漏洞审查」「使用方式与福祉」和「生成式滥用禁令」写成可核对的原文——Google 发布 Gemini 4 Live / Live Translate，OpenAI 把 dots 扩到 Plus 并加深 Salesforce 工作流，Anthropic 给出逻辑漏洞评测与用户福祉研究，欧盟 AI Act 的 nudification 禁令同日生效；开源侧则落下 Claude Code 2.1.334（上海时区）、Codex 0.173.0、OpenClaw 2026.12.1 与 Langfuse 的 MCP Apps / SCIM 更新。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 官方厂商、模型/产品、开发者工具、Agent 框架、RAG/MCP、Spring AI/Java AI、Spring Alibaba AI、Langfuse、LangChain/LangGraph、Code Graph、Loop Engineering、Claude Code/Codex/OpenClaw/Hermes、Agent Skills、论文、GitHub release、技术媒体、政策监管、中文补充来源 |
| 核心趋势 | 实时语音把首包延迟和翻译时延压到可对话的量级，并加上主动视频与品牌音色；个人/团队 Agent（dots）从「能聊天」转向「持续跟进任务」，并接到 CRM 与付费计划扩容；防御与治理不再只谈内存安全，而是用 Agent 做无通用 oracle 的逻辑漏洞审查，并把生成式性剥削内容写成即日起适用的禁令 |
| 可直接关注 | Gemini 4 Live 的 0.39s 首音频与 thinking level、Live Translate 的 70+ 语言与回声抑制；dots 在 Plus/EEA 的默认可用性、Enterprise 免费试用截止日与 Salesforce 插件写权限；Claude Code 在逻辑漏洞基准上相对 fuzz/符号执行的对比；Codex 默认共享 MCP 与可阻断的 PreToolUse；OpenClaw 的 Code Mode / Tool Search / Templates；Langfuse 在聊天里渲染图表与 SCIM 组同步；欧盟 12-02 起对 nudification 应用的提供者与使用者义务 |
| 专项检索结论 | Claude Code：无 12-02 当日新 tag，但 v2.1.334 的 GitHub Published 为 2026-12-01T22:12:28Z（2026-12-02 06:12 Asia/Shanghai），记入本日；Anthropic 同日研究以 Claude Code 做无提示逻辑漏洞审查，21 个历史缺陷中复现 11 个。Codex：稳定版 rust-v0.173.0 于 10:16 Asia/Shanghai 发布，默认共享 MCP，PreToolUse 失败可 `onFailure=block`。OpenClaw：v2026.12.1 于 13:55 Asia/Shanghai 发布（3,466 commits / 3,184 PRs），亮点为更快的多步 Code Mode、按需 Tool Search 与可分享 Templates（含 skills/插件/日程）。Hermes：v0.23.6 的 GitHub Published 为 13:35 Asia/Shanghai，release notes 标注 December 1，按 Published 记入本日；即时通讯渠道改为插件，并移除 ByteRover/RetainDB，完整说明推迟到 v0.24.0。Spring AI、Spring Alibaba AI 无当日新 release（官方最近稳定版仍为 11 月）。Langfuse：changelog 两则均标注 2026-12-02（MCP Apps 图表、SCIM Groups）。LangChain/LangGraph：无 12-02 新 changelog 或稳定 release（1.2.25 已记入 12-01）。Code Graph：colbymchenry/codegraph 与 codegraph-ai/codegraph 未见当日新 release。Loop Engineering：无独立范式新文；OpenClaw Code Mode 与 Hermes 窗口内提及的 `/loop --forever`/`--later` 只作相邻工程信号，后者官方写明完整说明要等 v0.24.0，不作为已文档化的 loop 发布。skills：除 OpenClaw Templates 打包 skills 外，未见 Codex/Claude/Cursor Skills 当日官方更新。 |

### 重要事件与发布

| 主题 | 标题 | 日期 | 类型 | 研发/学习价值 |
| --- | --- | --- | --- | --- |
| 实时语音模型 | [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) | 2026-12-02 | 官方发布 | 官方称 Gemini 4 Live 相对 3.8 Live 将首音频延迟降到 0.39 秒（约 3 倍以上），并可调 thinking level；Tau Voice v2 从 65.1% 升至 79.6%。Live Translate 覆盖 70+ 语言，初始翻译等待从超过 3 秒降到 2 秒以内，并加强回声抑制。开发者可在 AI Studio / Gemini Live API 使用 2000+ 预设音色，Tier 3 项目可做定制音色复制。同步可见 [VentureBeat 报道](https://venturebeat.com/ai/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x) |
| 产品发布 | [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) | 2026-12-02 | 官方发布 | dots 向全球 Plus / Pro / Business Standard / Business Premium 开放，并扩展到 EEA、英国和瑞士；Enterprise 默认开启，可免费试用至 2027-01-13，2027-01-14 起计费。由 dots 拉起的 ChatGPT Work / Codex 线程仍计入原有用量。TechCrunch 同日报道补充了活动视图、密码管理器登录，以及美国 Plus 可用 Wallet 代付等能力，以官方文为准 |
| 企业集成 | [OpenAI and Salesforce expand partnership](https://openai.com/index/expanding-our-salesforce-partnership/) | 2026-12-02 | 官方发布 | 增强版 Salesforce 插件进入 ChatGPT beta，新增 Marketing Cloud、Revenue Cloud 工作流和 Sales Cloud skills；dots 可在 ChatGPT 或 Slack 中承接持续跟进。Salesforce 将向全体开发者与知识工作者提供 ChatGPT Enterprise 与 Codex；Slack Voice 将使用 GPT-Live。插件写操作由工作区管理员控制，并沿用 Salesforce 既有权限与审批 |
| 经济研究 | [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence) | 2026-12-02 | 官方研究 | OpenAI Economic Research 观察 4 月 20 日–11 月 22 日企业用户：每周前沿推理模型请求人均增 3.5 倍，全部请求只增 1.4 倍；工程/IT 使用比例更高；部门在 GDPval 上的能力提升与前沿模型使用份额增长相关性为 0.34，说明基准只能部分解释需求 |
| 安全研究 | [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs) | 2026-12-02 | 官方研究 | Frontier Red Team 用 21 个已修复的历史逻辑缺陷做基准：在无提示设定下，用 Claude Code 做 agentic code review 复现 11 个，fuzz 与符号执行为 0。作者还报告了在 Caliptra、macOS、eBPF 和 Rust 编译器上发现的既有未知逻辑问题，并建议安全团队先用简单的 agent 审代码，再投入专用工具 |
| 社会影响研究 | [Wellbeing and AI use: a study of 2,000 Claude users](https://www.anthropic.com/research/wellbeing-ai-use) | 2026-12-02 | 官方研究 | 约 2000 名 Claude 用户的观察研究（约 600 人六个月随访）。80% 对 AI 影响净正面；有意使用与更高福祉相关，使用时长本身关系弱。随访样本的能力感均分从 4.21 降到 4.12（5 分制），18–24 岁下降 0.27，但作者未发现 Claude 使用变化能解释该下降 |
| 政策监管 | [AI Act ban on nudification apps starts applying](https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en) | 2026-12-02 | 政策标准 | 欧盟委员会宣布：自 2026-12-02 起，生成或操纵可识别他人亲密部位或未经同意性内容、以及儿童性虐待材料的 AI 实践开始适用禁令。提供者若无充分技术防护不得继续在欧盟投放，运行或使用此类应用从事上述目的同样被禁止 |
| 企业落地 | [LSC and Microsoft announce one-year AI legal aid pilot](https://blogs.microsoft.com/on-the-issues/2026/12/02/legal-services-corporation-and-microsoft-announce-one-year-ai-legal-aid-pilot/) | 2026-12-02 | 官方发布 | 美国 Legal Services Corporation 与 Microsoft 启动为期一年的试点：7 家民事法律援助机构试用 Microsoft 365 Copilot，微软提供 20 万美元资助和 8 万美元 Azure 赞助，并收集准确率、保密与治理方面的实施经验 |
| 教育治理 | [AI for schools: What families and schools can expect from Microsoft](https://blogs.microsoft.com/on-the-issues/2026/12/02/ai-for-schools-what-families-and-schools-can-expect-from-microsoft/) | 2026-12-02 | 官方文档 | 发布《Understanding AI for Schools》指南，说明教育 AI 产品默认项、学校控制权和数据保护；并重申与美国教师联合会签署的可执行安全与隐私标准，学区可将其写入既有许可协议而无需重新采购 |
| 编码 Agent | [Claude Code changelog v2.1.334](https://code.claude.com/docs/en/changelog) | 2026-12-02（相邻日期/中国时间窗口传播；GitHub Published 2026-12-01T22:12:28Z） | 开源发布 | `/model` 在超过 25 个模型时增加搜索；Windows Arm 增加 `/desktop` 与 `claude --desktop`；`/config` 可查看 Auto-compact 窗口；`/code-review` 支持目录级 REVIEW.md。VS Code 侧补充会话变更 diff、Mermaid 与排队消息编辑等。按 Asia/Shanghai 记入本日 |
| 编码 Agent | [Codex CLI 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) | 2026-12-02 | 开源发布 | Published 2026-12-02T02:16:28Z（10:16 Asia/Shanghai）。默认共享 MCP 连接，并兼容要求首包必须是 `initialize` 的旧本地服务器；同步命令/MCP hook 可将 `onFailure` 设为 `block`，使失败的 PreToolUse 阻止工具执行；管理员可用 `features.daemon_updates = false` 禁止守护进程更新 |
| 编码 Agent | [OpenClaw v2026.12.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1) | 2026-12-02 | 开源发布 | Published 2026-12-02T05:55:13Z（13:55 Asia/Shanghai）。官方 [release notes](https://docs.openclaw.ai/releases/2026.12.1) 强调：Code Mode 把多步动作合并执行且保留审批；Tool Search 按需加载插件说明以降低上下文；Templates 把指令、skills、插件和日程打成可分享起点，不复制聊天、记忆或凭证 |
| 编码 Agent | [Hermes Agent v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6) | 2026-12-02（GitHub Published；release notes 标注 December 1, 2026） | 开源发布 | Published 2026-12-02T05:35:59Z（13:35 Asia/Shanghai）。飞书/Lark、QQ、钉钉、微信改为插件（已有用户会自动安装）；移除 ByteRover 与 RetainDB 记忆后端。窗口内还提到 `/loop --forever`/`--later` 等，但官方写明完整说明随 v0.24.0 发布，本日只记已写明的破坏性变更 |
| 开发者工具 | [Gemini CLI v0.72.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) | 2026-12-02 | 开源发布 | Published 2026-12-02T05:40:47Z（13:40 Asia/Shanghai）。修复嵌套 `.gitignore` 取反、Windows 波浪号/反斜杠主目录路径、恢复会话时优先最近活跃而非最近创建，以及 A2A server 的 bearer token 校验与输入验证 |
| 可观测性 | [Render Langfuse charts in chat via MCP Apps](https://langfuse.com/changelog/2026-12-02-mcp-apps-widgets) | 2026-12-02 | 官方 changelog | Langfuse MCP Server 新增 `renderWidget`，可在支持 MCP Apps 的客户端里内嵌用量、成本、评分类图表，也可按 `widgetId` 复用已保存仪表盘；不支持 MCP Apps 的客户端仍返回结构化文本摘要 |
| 可观测性 | [Sync identity provider groups with SCIM](https://langfuse.com/changelog/2026-12-02-scim-groups) | 2026-12-02 | 官方 changelog | 支持用 SCIM `/Groups` 把 IdP（如 Okta）的组与成员同步到 Langfuse，组角色在组织/项目设置中配置，只做加法叠加到用户直接角色，变更写入审计日志 |

### 技术文档与教程

| 方向 | 推荐资料 | 核心技术点 | 适合谁看 |
| --- | --- | --- | --- |
| 实时语音 Agent | [Gemini 4 Live / Live Translate 官方博文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) | 简单轮次用低 thinking、复杂工具调用再提高；主动视频可在画面变化时开口；音频带 SynthID 水印；定制音色需口头同意与安全护栏 | 要做电话/眼镜/会议翻译，或把 Live API 接到 Antigravity 的团队 |
| 持续 Agent 与 CRM | [dots 扩容说明](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) 与 [Salesforce 合作公告](https://openai.com/index/expanding-our-salesforce-partnership/) | 先由管理员打开插件和写操作，再按 Salesforce 既有权限审批记录更新；dots 拉起的 Codex/Work 线程仍走原套餐额度 | 已在用 ChatGPT Business/Enterprise 并接 Salesforce 的 GTM 与平台组 |
| 逻辑漏洞审查 | [Anthropic logic bugs 研究](https://www.anthropic.com/research/finding-logic-bugs) | 无通用 crash oracle 时，先让 Agent 在标准 harness 里做代码审查和非正式正确性论证，再考虑把它接到 fuzz 种子生成 | 安全工程与需要补逻辑缺陷检测的研发团队 |
| MCP 可观测性 | [Langfuse MCP Apps changelog](https://langfuse.com/changelog/2026-12-02-mcp-apps-widgets) | 用项目 API key 连接 `/api/public/mcp`，在新对话里直接要图表；无 MCP Apps 时仍可拿文本摘要 | 已在用 Langfuse、希望把用量和评分问询收进 Agent 对话的人 |
| OpenClaw 模板与多步执行 | [OpenClaw v2026.12.1 说明](https://docs.openclaw.ai/releases/2026.12.1) | Templates 只打包指令/skills/插件/日程；Code Mode 合并多步但仍保留审批；Tool Search 避免把全部插件说明塞进每轮上下文 | 自建 OpenClaw Gateway、需要分享可重复 Agent 起点的人 |

### LangChain / Agent / LLM 工程相关进展

**总体判断**：当日工程增量集中在「更低延迟的实时语音层」「可委派的持续 Agent 与企业插件边界」以及「把可观测性送进 MCP 对话」；LangChain/LangGraph、Spring AI 与 Code Graph 没有新的稳定发版，Loop 范式也没有独立新文。

| 主题 | 进展 | 工程启发 |
| --- | --- | --- |
| 实时语音与多模态 | Gemini 4 Live 把首包延迟和可调推理深度放到同一条 API，并加主动视频 | 语音 Agent 不要只追平均时延，应允许简单轮次低思考、工具密集轮次提高思考，同时避免自己的扬声器音频被再次翻译 |
| 持续委派 Agent | dots 扩大到 Plus 与欧洲计划，并与 Salesforce 工作流、权限审批对齐 | 持续 Agent 的关键控制是「哪些写操作要人批」和「由 Agent 拉起的编码/工作线程如何计费」，而不是再加一个聊天入口 |
| 逻辑漏洞与 Claude Code | 简单的 agentic review 在无提示设定下明显好于把 LLM 只当 fuzz/符号执行的 oracle | 先把审查 Agent 接到现有仓库和工作流，再决定是否值得做专用运行时插桩 |
| Codex 工具门禁 | 0.173.0 让失败的 PreToolUse 可以硬阻断，并默认共享 MCP 连接 | 把策略检查做成同步 hook，失败即不可调用，比事后在日志里补拦截更安全 |
| OpenClaw / Hermes | OpenClaw 用 Templates 分发 skills，Hermes 把即时通讯通道从核心拆到插件 | 渠道集成和记忆后端适合做成可装卸插件；分享 Agent 配置时必须把记忆和凭证排除在模板之外 |
| Langfuse MCP / SCIM | 图表可在对话里渲染，组权限可从 IdP 同步 | 可观测性查询应成为 Agent 的只读工具；权限变更要走 IdP 与审计日志，而不是在产品里手工维护平行名单 |
| 框架专项 | LangChain/LangGraph、Spring AI、Spring Alibaba AI、Code Graph、独立 Loop Engineering 文当日无新稳定信号 | 不要把 OpenClaw Code Mode 或 Hermes 未完整披露的 `/loop` 选项写成新的 Loop Engineering 规范 |

### 值得深入阅读的资料

| 推荐级别 | 资料 | 为什么值得读 |
| --- | --- | --- |
| 必读 | [Gemini 4 Live / Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) | 当日最完整的实时语音与翻译技术说明，含延迟、基准和滚动范围 |
| 必读 | [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs) | 直接比较了 Claude Code 审查与传统自动检测，对安全与编码 Agent 选型都有方法价值 |
| 推荐 | [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) 与 [Salesforce 合作公告](https://openai.com/index/expanding-our-salesforce-partnership/) | 可对照计划可用性、试用截止日、插件写权限和 CRM 工作流边界 |
| 推荐 | [OpenClaw v2026.12.1](https://docs.openclaw.ai/releases/2026.12.1) 与 [Codex 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) | 分别覆盖多步执行/模板化 skills 与 MCP 共享、工具前阻断 |
| 延伸 | [Wellbeing and AI use](https://www.anthropic.com/research/wellbeing-ai-use) 与 [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence) | 分别从使用意图与企业前沿模型需求解释「用量增加」不等于同一件事 |
| 延伸 | [EU AI Act nudification ban](https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en) | 面向欧盟市场的生成式应用，需要核对技术防护是否覆盖禁令范围 |

### 来源清单

- 检索范围：2026-12-02 00:00:00 到 2026-12-02 23:59:59（Asia/Shanghai）
- 引用域名：blog.google, openai.com, anthropic.com, commission.europa.eu, blogs.microsoft.com, github.com, code.claude.com, docs.openclaw.ai, langfuse.com, techcrunch.com, venturebeat.com
- 来源清单表格：

| 类型 | 标题 | 日期 | 链接 |
| --- | --- | --- | --- |
| 官方发布 | Introducing Gemini 4 Live and Gemini 4 Live Translate | 2026-12-02 | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ |
| 官方发布 | Bringing dots to more people in ChatGPT | 2026-12-02 | https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/ |
| 官方发布 | OpenAI and Salesforce expand partnership | 2026-12-02 | https://openai.com/index/expanding-our-salesforce-partnership/ |
| 官方研究 | The demand for frontier intelligence | 2026-12-02 | https://openai.com/index/the-demand-for-frontier-intelligence |
| 官方研究 | Finding logic bugs without general-purpose bug oracles | 2026-12-02 | https://www.anthropic.com/research/finding-logic-bugs |
| 官方研究 | Wellbeing and AI use: a study of 2,000 Claude users | 2026-12-02 | https://www.anthropic.com/research/wellbeing-ai-use |
| 政策标准 | AI Act ban on nudification apps starts applying | 2026-12-02 | https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en |
| 官方发布 | LSC and Microsoft announce one-year AI legal aid pilot | 2026-12-02 | https://blogs.microsoft.com/on-the-issues/2026/12/02/legal-services-corporation-and-microsoft-announce-one-year-ai-legal-aid-pilot/ |
| 官方文档 | AI for schools: What families and schools can expect from Microsoft | 2026-12-02 | https://blogs.microsoft.com/on-the-issues/2026/12/02/ai-for-schools-what-families-and-schools-can-expect-from-microsoft/ |
| 开源发布 | Claude Code changelog v2.1.334 | 2026-12-02（相邻日期/中国时间窗口传播） | https://code.claude.com/docs/en/changelog |
| 开源发布 | Codex CLI rust-v0.173.0 | 2026-12-02 | https://github.com/openai/codex/releases/tag/rust-v0.173.0 |
| 开源发布 | OpenClaw v2026.12.1 | 2026-12-02 | https://github.com/openclaw/openclaw/releases/tag/v2026.12.1 |
| 开源发布 | OpenClaw v2026.12.1 release notes | 2026-12-02 | https://docs.openclaw.ai/releases/2026.12.1 |
| 开源发布 | Hermes Agent v0.23.6 | 2026-12-02（GitHub Published；notes 标注 December 1） | https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6 |
| 开源发布 | Gemini CLI v0.72.0 | 2026-12-02 | https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0 |
| 官方 changelog | Render Langfuse charts in chat via MCP Apps | 2026-12-02 | https://langfuse.com/changelog/2026-12-02-mcp-apps-widgets |
| 官方 changelog | Sync identity provider groups with SCIM | 2026-12-02 | https://langfuse.com/changelog/2026-12-02-scim-groups |
| 技术媒体 | OpenAI rolls out Dots agent to ChatGPT Plus | 2026-12-02 | https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/ |
| 技术媒体 | Google unveils Gemini 4 Live and Live Translate | 2026-12-02 | https://venturebeat.com/ai/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x |

## 2026-12-01

### 今日总览

**一句话结论**：12 月 1 日的主线是把前沿模型送进企业已有的云治理边界，同时科研与开源侧把能力收成可本地运行或可自建训练环境的工件——OpenAI Daybreak 网防模型与 Anthropic Claude Managed Agents 登陆 Amazon Bedrock；Google 发布 CellGemma 并给 Antigravity 加上可追溯的文献工作流；Langfuse 网关接到阿里云与 Azure Entra ID，LangGraph 修好了工具事件流；阶跃发布 Step 5，Allen AI 开源 DR Tulu 2。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 官方厂商、模型/产品、开发者工具、Agent 框架、RAG/MCP、Spring AI/Java AI、Spring Alibaba AI、Langfuse、LangChain/LangGraph、Code Graph、Loop Engineering、Claude Code/Codex/OpenClaw/Hermes、Agent Skills、论文、GitHub release、技术媒体、政策监管、中文补充来源 |
| 核心趋势 | 云厂商把 Claude 托管 Agent 与 OpenAI 网防模型放进 IAM、CloudTrail 和零操作员推理边界，而不是再发一个裸模型；Google 把细胞响应预测和文献核验做成可本地或可追溯的科研工具；可观测性与编排层补的是网关身份、国产模型路由和工具流式，中文开源则强调更少 token 做出日常工作 |
| 可直接关注 | Bedrock 上 Daybreak Red/Blue 的资格准入、Private Safety Processing 与 Continuum 漏洞优先级；Claude Managed Agents 预览的 IAM/计费模型；CellGemma 在单卡工作站上的虚拟筛选；Langfuse AI Gateway 的阿里云与 Entra ID 接入；LangGraph 1.2.25 仅用 `stream_mode="tools"` 即可直播工具事件；Step 5 与 DR Tulu 2 的效率与开源训练环境 |
| 专项检索结论 | Claude Code 无上海时区内稳定版（v2.1.334 的 GitHub Published 为 2026-12-01T22:12:28Z，已落入 12-02 06:12 Asia/Shanghai，不记入本日）；Codex 仅见 `0.174.0-alpha` 预发布、未见稳定版；OpenClaw 于当日 09:34 Asia/Shanghai 发布标签为 v2026.11.13 的稳定维护版；Hermes 稳定版 v0.23.5 发布于 11-28，当日仅有 canary，不作为重大稳定发布；Spring AI、Spring Alibaba AI 无当日新 release（周报回顾了 2.1，alibaba 2.1.0.1 为 11-29）；Langfuse changelog 标注 2026-12-01（统一 Trace/Session 视图、阿里云 Model Studio、Azure Entra ID），GitHub tag v4.91.0 发布于 12-02 01:23 Asia/Shanghai，属相邻日期；LangGraph 发布 1.2.25（23:43 Asia/Shanghai）；Code Graph 无当日 release；Loop Engineering 无独立范式新文，Claude Managed Agents 与 OpenClaw 发版构成相邻工程信号；Cursor/Codex/Claude Skills 未见当日官方更新；Claude Team 的 Chat+Cowork 统一体验按事先公布的计划于 12-01 默认开启，不是新功能首发 |

### 重要事件与发布

| 主题 | 标题 | 日期 | 类型 | 研发/学习价值 |
| --- | --- | --- | --- | --- |
| 企业安全 | [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026/) | 2026-12-01 | 官方发布 | 合格客户可在 Bedrock 使用 Daybreak Red（GPT-6 Cyber）与 Daybreak Blue（GPT-6 Sol/Luna）做授权防御安全；与 AWS Continuum 联通后可按环境证据排漏洞优先级，并把发现带进 Codex；另提供面向关键行业客户的积分与联合 FDE |
| 企业安全 | [Daybreak Red/Blue models on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/) | 2026-12-01 | 官方发布 | AWS 同步说明：GPT-6 Cyber 在 ExploitGym 上为 48.5%，相对 GPT-5.6 Cyber 的 32.1% 提升约 51%；推理在芯片级零操作员访问（ZOA）下运行，Private Safety Processing 预览把安全审查留存放到客户自己的 S3/KMS |
| Agent 平台 | [Claude Managed Agents for Amazon Bedrock is now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) | 2026-12-01 | 官方发布 | AWS 运营、按 IAM 控权、用 CloudTrail/CloudWatch 审计的托管 Claude Agent 预览上线 14 个区域；工具与代码跑在客户账号内，不另收托管费，只付模型和资源费用。Claude 平台 release notes 同日记载 |
| 产品发布 | [You can now use Claude by talking to your Apple Watch](https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/) | 2026-12-01 | 技术媒体 | TechCrunch 报道当日上线全计划（含 Free）的 Apple Watch 语音应用；需 watchOS 26 与已登录的最新 iOS Claude。官方说明见 [Claude Help Center](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch)（企业默认关闭，HIPAA/CMEK/FERPA 等不可用） |
| 科学研究 | [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) | 2026-12-01 | 官方发布 | DeepMind 开源基于 Gemma 4 E4B 的轻量细胞响应模型，可在单张工作站 GPU 上对药物、细胞因子、CRISPR 和真实治疗做虚拟筛选；合作实验室已用预测找到使耐药肿瘤细胞重新对 CAR T 敏感的候选药，并在实验中验证 |
| 科研工具 | [Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | 2026-12-01 | 官方发布 | Antigravity 新增 Dataset Curator 与 Citation Checker：从论文、图表和补充材料抽取带出处的数据，并核对参考文献是否支撑正文论断；同时改进 Paper Finder 以级联获取开放获取全文 |
| 产品发布 | [Ask Family Link: Manage parental controls just by asking](https://blog.google/innovation-and-ai/technology/families/ask-family-link-parental-controls/) | 2026-12-01 | 官方产品 | Family Link 内置 Gemini 助手，可用自然语言改锁屏、downtime 等设置并解释孩子的使用习惯；先在美国英语推出，儿童屏幕数据不用于训练生成式模型。同日 [December Android Drop](https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/) 也收录该项，并加入 Android Auto 上的 Gemini 邮件/日历 |
| 基础设施 | [NVIDIA Advances Wireless Networks as Platforms for Physical AI](https://blogs.nvidia.com/blog/wireless-networks-physical-ai/) | 2026-12-01 | 官方发布 | 开源 Aerial Sense：从 5G/未来 6G 信号中做感知、跟踪与定位，官方称 Neural MTI 检测精度较非加速通感方案高约 1.4 倍，并配数据集与样例 |
| 科研工具 | [NVIDIA GeoNeMo Helps Developers Build Agents to Speed Geospatial Intelligence](https://blogs.nvidia.com/blog/geonemo-open-toolkit/) | 2026-12-01 | 官方发布 | 开源地理空间 Agent 工具包，含 skills、cuGeo/cuRF 加速库和调参工具，面向卫星数据上的火灾与灾害响应；AWS、Esri、Cesium 等在探索落地 |
| 基础设施 | [NVIDIA Strengthens US Quantum Leadership With Groq 3 LPX Breakthrough in Quantum Error Correction](https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/) | 2026-12-01 | 官方研究 | 用面向推理的 Groq 3 LPX 做量子纠错译码，官方称准确率最高约 5 倍、速度近 14 倍，并可减少 20% 以上物理量子比特需求 |
| 可观测性 | [Call Alibaba Cloud models through the AI Gateway](https://langfuse.com/changelog/2026-12-01-ai-gateway-alibaba-cloud) | 2026-12-01 | 官方 changelog | Langfuse AI Gateway 可接入阿里云 Model Studio，路由 Qwen 等托管模型。同日还有 [Azure Entra ID](https://langfuse.com/changelog/2026-12-01-ai-gateway-azure-entra-id) 与 [统一 Trace/Session 视图](https://langfuse.com/changelog/2026-12-01-unified-trace-session-view)。GitHub tag v4.91.0 发布于次日 01:23 Asia/Shanghai，属相邻日期 |
| Agent 框架 | [langgraph==1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) | 2026-12-01 | 开源发布 | 在写入前为 `add_messages` 与 StateGraph 输入补全 message id；仅 `stream_mode="tools"` 即可直播工具事件，并把 `"tools"` 加入公开 `StreamMode` 类型。Published 2026-12-01T15:43:20Z（23:43 Asia/Shanghai） |
| 编码 Agent | [OpenClaw v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13) | 2026-12-01 | 开源发布 | 版本号为 2026.11.13，但 GitHub Published 为 2026-12-01T01:34:06Z（09:34 Asia/Shanghai）的稳定维护发布，含 706 commits / 511 PRs，并同步 npm `openclaw@2026.11.13` |
| 模型发布 | [Introducing Step 5](https://www.stepfun.com/step-5/) | 2026-12-01 | 官方发布/中文补充 | 阶跃旗舰 Step 5 面向 agentic work：Artificial Analysis 智能指数 40（Preview 为 29），输出 token 减少 53%，加权 API 成本降 36%；Terminal-Bench 4.1 成功率 44.4%，并在 12 个编码 harness 上平均通过率从 59.8% 升至 69.2%。页面写 “Today, we're releasing”，日期由当日中文报道交叉验证 |
| 开源研究 | [Introducing DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2) | 2026-12-01 | 开源发布 | Allen AI 发布 4B 开源 deep research agent 与 DR-Anything 框架，可离线生成可自持的检索训练环境，避免把训练搜索外包给商业 API；官方称在 10 项基准中的 9 项对开源 DR agent 领先 |
| 政策监管 | [White House seeking to codify AI accords](https://www.politico.com/news/2026/12/01/white-house-seeks-to-codify-ai-accords-task-force-vice-chair-says-01186668) | 2026-12-01 | 技术媒体 | POLITICO 报道白宫希望把科技公司此前自愿承诺写得更正式，任务组报告预计 2 月；当日未见成文规则或官方文件，只作政策动向，不作为已落地监管 |

### 技术文档与教程

| 方向 | 推荐资料 | 核心技术点 | 适合谁看 |
| --- | --- | --- | --- |
| 企业网防 Agent | [OpenAI–AWS 合作说明](https://openai.com/index/openai-aws-reinvent-2026/) 与 [Bedrock Daybreak 公告](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/) | Daybreak 需 OpenAI 资格审批后再在 AWS 开通；PSP 预览把自动安全审查留存在客户桶中；Continuum 用网络路径与权限证据判断漏洞是否真正可利用 | 已在 AWS 上做应用安全与补丁流转的团队 |
| 托管编码 Agent | [Claude Managed Agents 预览公告](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) | 数据不出 AWS、IAM 控每次会话；无额外托管费；适合遗留系统现代化、安全事件与取证等长任务 | 希望 Agent 跑在现有 AWS 账号与审计体系里的平台组 |
| 科研 Agent | [Antigravity 文献工作流](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | 先与人共同定义 JSON schema，再并行子 Agent 抽取并保留原文坐标；Citation Checker 同时核书目与论断支撑 | 做综述、meta-analysis 或需要防幻觉引用的科研工程 |
| LLM 网关 | [Langfuse 阿里云与 Entra ID changelog](https://langfuse.com/changelog/2026-12-01-ai-gateway-alibaba-cloud) | 同一网关可接 Model Studio 与 Azure 企业身份；统一视图里可在 Trace 与 Session 之间切换 Messages/树/时间线 | 已把流量接到 Langfuse Gateway、需要国产模型或 Azure 身份的团队 |
| 开源 DR 训练 | [DR Tulu 2 与 DR-Anything](https://huggingface.co/blog/allenai/dr-tulu2) | 从文档集和种子问题生成本地检索语料与评分标准，把搜索从训练环里的第三方 API 拿出来 | 要自建 deep research 训练环境的研究与平台团队 |

### LangChain / Agent / LLM 工程相关进展

**总体判断**：当日工程增量集中在「把 Agent 放进可审计的云边界」和「让编排/网关接口更可检查」，LangGraph 只发了一版偏流式与 message id 的补丁，Loop 范式本身没有新文。

| 主题 | 进展 | 工程启发 |
| --- | --- | --- |
| 云上托管 Agent | Claude Managed Agents 预览由 AWS 运营，IAM 控权，工具跑在客户账号 | 长任务 Agent 的第一问题往往是数据与鉴权边界，而不是再包一层框架 |
| 网防闭环 | Daybreak 与 Continuum、Codex 打通：先判断漏洞是否可利用，再生成并验证补丁 | 安全 Agent 应把「环境证据」和「补丁是否保持原有行为」放进同一条可人工合并的链路 |
| LangGraph 流式 | 1.2.25 允许只开 tools 模式就直播工具事件，并在持久化前补齐 message id | 前端与评测若依赖工具事件，不必再叠一层自定义 stream mode |
| 可观测性网关 | Langfuse 增加阿里云路由、Azure Entra ID，并统一 Trace/Session 布局 | 多云模型路由和身份应收口在网关，而不是每个应用自己拼连接器 |
| 开源 Agent 发布 | OpenClaw 维护版在 12-01 才挂上 2026.11.13 标签；Claude Code 2.1.334 已落到 12-02 上海时间 | 记日时以 GitHub Published 转 Asia/Shanghai 为准，不要只看 tag 名字或日历日 UTC |
| Step / DR 效率 | Step 5 把 token 效率写进编码与办公指标；DR Tulu 2 用模拟检索环境降低训练成本 | 评模型不要只看成功率，把单任务 token/费用和训练环境是否可自持算进去 |

### 值得深入阅读的资料

| 推荐级别 | 资料 | 为什么值得读 |
| --- | --- | --- |
| 必读 | [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026/) | 把网防模型、漏洞优先级和补丁验证放进同一条企业工作流，是当日最完整的官方说明 |
| 必读 | [CellGemma 官方介绍](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) | 轻量开源模型 + 实验室验证案例，适合看「预测如何进入实验优先级」 |
| 推荐 | [Claude Managed Agents 预览](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) | 讲清托管 Agent 的责任边界、区域与计费，避免把它理解成新的 Claude 模型 |
| 推荐 | [DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2) | 说明为什么 deep research 的训练瓶颈常在搜索 API，而不在算力 |
| 推荐 | [Step 5](https://www.stepfun.com/step-5/) | 同时给出智能指数、token 与多 harness 通过率，便于和 Preview 对照 |
| 延伸 | [Antigravity 文献工作流](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | 适合把「带出处的抽取」和「引用是否支撑论断」做成科研 Agent 的标准动作 |
| 延伸 | [LangGraph 1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) | 短小发布说明，直接对应流式工具事件的工程坑 |

### 来源清单

- 检索范围：2026-12-01 00:00:00 到 2026-12-01 23:59:59（Asia/Shanghai）
- 引用域名：openai.com, aws.amazon.com, platform.claude.com, support.claude.com, techcrunch.com, blog.google, deepmind.google, blogs.nvidia.com, langfuse.com, github.com, spring.io, stepfun.com, huggingface.co, politico.com
- 来源清单表格：

| 类型 | 标题 | 日期 | 链接 |
| --- | --- | --- | --- |
| 官方发布 | OpenAI and AWS expand partnership at re:Invent | 2026-12-01 | https://openai.com/index/openai-aws-reinvent-2026/ |
| 官方发布 | Daybreak Red/Blue on Amazon Bedrock | 2026-12-01 | https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ |
| 官方发布 | Claude Managed Agents for Amazon Bedrock preview | 2026-12-01 | https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ |
| 官方发布 | Claude Platform release notes（12-01 条） | 2026-12-01 | https://platform.claude.com/docs/en/release-notes/overview |
| 技术媒体 | Claude for Apple Watch | 2026-12-01 | https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/ |
| 官方文档 | Use Claude for Apple Watch | 2026-12-01（帮助中心，与媒体报道交叉） | https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch |
| 官方发布 | CellGemma | 2026-12-01 | https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/ |
| 官方发布 | Antigravity scientific literature workflows | 2026-12-01 | https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/ |
| 官方产品 | Ask Family Link | 2026-12-01 | https://blog.google/innovation-and-ai/technology/families/ask-family-link-parental-controls/ |
| 官方产品 | December Android Drop 2026 | 2026-12-01 | https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/ |
| 官方发布 | NVIDIA Aerial Sense | 2026-12-01 | https://blogs.nvidia.com/blog/wireless-networks-physical-ai/ |
| 官方发布 | NVIDIA GeoNeMo | 2026-12-01 | https://blogs.nvidia.com/blog/geonemo-open-toolkit/ |
| 官方研究 | Groq 3 LPX quantum error correction | 2026-12-01 | https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/ |
| 官方 changelog | Langfuse AI Gateway 阿里云 | 2026-12-01（tag v4.91.0 为相邻日期/12-02 01:23 Asia/Shanghai） | https://langfuse.com/changelog/2026-12-01-ai-gateway-alibaba-cloud |
| 官方 changelog | Langfuse AI Gateway Azure Entra ID | 2026-12-01 | https://langfuse.com/changelog/2026-12-01-ai-gateway-azure-entra-id |
| 官方 changelog | Langfuse unified trace and session view | 2026-12-01 | https://langfuse.com/changelog/2026-12-01-unified-trace-session-view |
| 开源发布 | LangGraph 1.2.25 | 2026-12-01 | https://github.com/langchain-ai/langgraph/releases/tag/1.2.25 |
| 开源发布 | OpenClaw v2026.11.13（发布于 12-01） | 2026-12-01 | https://github.com/openclaw/openclaw/releases/tag/v2026.11.13 |
| 官方周报 | This Week in Spring - December 1st, 2026 | 2026-12-01 | https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026/ |
| 官方发布 | Step 5 | 2026-12-01 | https://www.stepfun.com/step-5/ |
| 开源发布 | DR Tulu 2 | 2026-12-01 | https://huggingface.co/blog/allenai/dr-tulu2 |
| 技术媒体 | White House seeking to codify AI accords | 2026-12-01 | https://www.politico.com/news/2026/12/01/white-house-seeks-to-codify-ai-accords-task-force-vice-chair-says-01186668 |

