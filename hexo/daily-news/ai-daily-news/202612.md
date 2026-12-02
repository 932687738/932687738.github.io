# AI Daily News Digest

按 Asia/Shanghai 时区增量汇总 AI/人工智能相关每日资讯。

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

