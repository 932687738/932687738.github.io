# Knowledge Base Digest

按 Asia/Shanghai 时区增量汇总固定中文技术知识库来源。

## 2026-12-01

### 今日总览

**一句话结论**：12 月 1 日固定来源里可核验的增量，集中在「给企业 Agent 补上可治理的记忆、知识库和业务连接」——阿里云在掘金同步了 AgentCore 的一站式上下文方案，腾讯云+社区则记下了 WorkBuddy 把记忆开关写进 API 字段，以及一篇关于化工垂直模型权限边界的评述。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 阿里、腾讯、字节、百度、美团、京东、滴滴、网易、360、有赞等固定来源维度，并在固定来源内专项检索 Langfuse、LangChain/LangGraph、Code Graph、Spring Alibaba AI、Loop Engineering |
| 核心趋势 | 大厂官方博客当日几乎无新长文，社区与云开发者渠道把「上下文工程」写得更具体：记忆要有开关、归属和可纠正性，知识库要可追溯，连接器按需只读查询业务库，而不是先把数据再复制一份 |
| 可直接关注 | AgentCore 的记忆提取规则、混合检索与 Zero ETL 连接器；WorkBuddy 的 MemoryEnabled / MemoryEvolutionEnabled / CreatorUin；垂直行业 Agent 上线时先问权限和数据出境，而不是先看参数量 |
| 专项检索结论 | Langfuse、LangChain/LangGraph、Code Graph、Spring Alibaba AI、Loop Engineering 在固定来源内均已检索，未发现可确认属于 2026-12-01 的专题新文或官方 release 同步；AgentCore 文属于阿里云企业 Agent 平台的上下文能力，不要与 spring-ai-alibaba Graph 或代码知识图谱混淆 |
| 未发现更新 | 美团技术团队、字节跳动技术博客、阿里技术（102.alibaba.com）、语雀·阿里技术干货、腾讯技术工程（Tencent_TEG）、腾讯 AlloyTeam、百度 FEX/EFE/开发者中心、京东科技开发者、凹凸实验室、滴滴技术博客、网易传媒知乎专栏、360 核心安全技术博客、有赞技术团队当日均未发现可核验更新 |

### 重要文章与更新

| 主题 | 标题 | 日期 | 来源 | 研发/学习价值 |
| --- | --- | --- | --- | --- |
| 企业 Agent 上下文 | [阿里云 AgentCore 上新：一站式上下文工程方案，让 Agent 更懂企业业务](https://juejin.cn/post/7714193142932799526) | 2026-12-01 | 掘金（阿里云云原生） | 把记忆、知识库、连接器收成一套可配置资源：记忆按用户范围跨会话复用，知识库支持全文+向量混合检索并可接百炼/OTS，连接器以 Zero ETL 只读查询 MySQL/PostgreSQL/SLS |
| Agent 记忆治理 | [腾讯云把“记忆”写进 API 字段](https://cloud.tencent.com/developer/article/2798614) | 2026-12-01 | 腾讯云+社区 | 社区评述记录 WorkBuddy 在 12-01 03:29 的第 12 次发布：DescribeAgent 增加 CreatorUin、MemoryEnabled、MemoryEvolutionEnabled，记忆是否开启、能否自行演化、由谁创建被写成可治理字段。文中酒店案例是作者引申，API 变更本身可对照官方更新历史 |
| 行业 Agent 落地 | [化工大模型今天上线，但真正难的不是模型](https://cloud.tencent.com/developer/article/2798794) | 2026-12-01 | 腾讯云+社区 | 评述中国中化化工新材料大模型 V1.0 上线四类科研智能体；作者强调应先问数据权限、能否写回业务系统、结论能否追溯，而不是看参数。非中化官方原文，四类智能体的具体名单文中也标明为推断 |

### 技术文档与实践

| 方向 | 推荐资料 | 核心技术点 | 适合谁看 |
| --- | --- | --- | --- |
| 上下文工程 | [AgentCore 一站式上下文方案](https://juejin.cn/post/7714193142932799526) | 先开记忆提取规则，再接入文档知识库并做命中测试，最后按权限绑定只读数据连接器 | 要在已有业务系统上搭企业 Agent 的阿里云用户 |
| 记忆 API | [WorkBuddy 记忆字段评述](https://cloud.tencent.com/developer/article/2798614) | 把「记不记、能不能自己改口径、谁创建」分成三个字段，避免记忆变成不可审计的黑盒 | 评估腾讯云 Agent 记忆能力，或设计类似治理接口的人 |
| 垂直模型选型 | [化工大模型权限边界评述](https://cloud.tencent.com/developer/article/2798794) | 试用前用测试账号验证能否写回业务系统；没有引用来源的结论在高风险行业应视为无效输出 | 正在评估行业大模型或智能体的安全与架构同事 |

### 工程实践归纳

**总体判断**：当日固定来源的信号不在新框架发版，而在把 Agent 的记忆和业务上下文做成可开关、可追溯、默认可读的平台能力；Langfuse、LangChain、Code Graph、Spring Alibaba AI、Loop Engineering 未发现可核验更新。

| 主题 | 进展 | 工程启发 |
| --- | --- | --- |
| 企业上下文平台 | AgentCore 用记忆、知识库、连接器三件套覆盖「偏好/制度/实时事实」 | 这三类不要塞进同一种存储：偏好跟用户走，制度跟文档走，订单库存仍以业务库为权威来源 |
| 记忆治理 | WorkBuddy 把记忆开关、演化开关和创建者账号写进 API | 上线记忆能力时，先决定哪些岗位允许沉淀、口径变更是否必须人工确认 |
| 垂直 Agent 风险 | 化工模型评述把权限和写回路径放在准确率前面 | 智能体若能写业务系统，就必须走变更管理；只读助手和可写助手不应同一套授权 |
| 专项主题 | 五个强制专项在固定来源内无当日新文 | 不要把 AgentCore 或腾讯云记忆字段误记成 Langfuse/LangChain/spring-ai-alibaba 的发版 |

### 值得深入阅读的资料

| 推荐级别 | 资料 | 为什么值得读 |
| --- | --- | --- |
| 必读 | [阿里云 AgentCore 上新](https://juejin.cn/post/7714193142932799526) | 当日最完整的固定来源说明，可直接对照记忆、知识库、连接器的配置步骤 |
| 推荐 | [WorkBuddy 记忆字段评述](https://cloud.tencent.com/developer/article/2798614) | 把三次发布的 API 字段变化写清楚，便于和官方更新历史交叉 |
| 延伸 | [化工大模型评述](https://cloud.tencent.com/developer/article/2798794) | 适合用来列选型问题清单；具体产品能力需等官方披露，不宜当作事实清单 |

### 来源清单

- 检索范围：2026-12-01 00:00:00 到 2026-12-01 23:59:59（Asia/Shanghai）
- 固定来源覆盖：阿里（掘金同步的阿里云云原生）、腾讯（腾讯云+社区）；已检索但未发现可核验更新的还包括美团、字节、百度、京东、滴滴、网易、360、有赞，以及阿里技术/语雀、腾讯技术工程与 AlloyTeam 等
- 来源清单表格：

| 公司/组织 | 来源 | 类型 | 标题 | 日期 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 阿里巴巴 | 掘金（阿里云云原生） | 技术文章 | 阿里云 AgentCore 上新：一站式上下文工程方案，让 Agent 更懂企业业务 | 2026-12-01 | https://juejin.cn/post/7714193142932799526 |
| 腾讯 | 腾讯云+社区 | 技术文章 | 腾讯云把“记忆”写进 API 字段 | 2026-12-01 | https://cloud.tencent.com/developer/article/2798614 |
| 腾讯 | 腾讯云+社区 | 技术文章 | 化工大模型今天上线，但真正难的不是模型 | 2026-12-01 | https://cloud.tencent.com/developer/article/2798794 |

