# Juejin Hot Digest

按 Asia/Shanghai 时区汇总掘金文章热榜与收藏热榜（后端 / 前端 / 人工智能 / 开发工具），按文章链接去重并归纳正文。

## 2026-12-11

### 今日总览

**一句话结论**：今天四标签×双榜的 13 篇新文章，集中在「后端回到网关、JDK 版本与虚拟线程这些基础选型，前端用 AI 生成 Mock 与框架细节实测，人工智能侧尝试多 Agent 集群调度并反思重度依赖 AI，开发工具侧则围绕测试验证与本地优先 AI 办公」——后端文章热榜有 Kong 网关、微服务合并复盘、JDK 版本选型和 JDK 25 + Spring Boot 4 虚拟线程；前端文章热榜是 AI 生成接口 Mock、Rust + WASM 修图 PhotoCraft 与 Vue3 watch 的 deep 默认值；人工智能文章热榜是 20 个 Codex 并行重写 SQLite/Redis、纯 AI 做跨端 APP，以及重度依赖 AI 后的能力反思；开发工具文章热榜是 googletest、20 台手机并行的 AI 测试 Agent 与本地优先 AI 办公工作台 AI Mate。收藏热榜四个标签本轮都没有新 URL。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 数 13；跳过已见 107；详情成功 13；详情失败 0 |
| 核心趋势 | 后端热文偏基础设施与版本选型的经验复盘；AI 相关热文从单个 Agent 走向多 Agent 并行调度，同时开始讨论“验证”而不是“生成”；工具类热文强调本地运行与数据不出本机 |
| 可直接关注 | 虚拟线程开启后的连接池与缓存问题；微服务拆分后的“分布式单体”信号；agent swarm + git worktree 的并行调度；mobile-agent-testers 的多设备并行测试；AI Mate 的本地优先设计 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 4 | [为什么越来越多人用Kong？](https://juejin.cn/post/7717485594670432266) | 苏三说技术 | 赞 9 / 藏 4 / 阅 396 | 从“Nginx 解决流量怎么进来，网关解决进来之后怎么管”讲起，说明认证、限流、日志、灰度等横切能力应收口到网关。介绍 Kong 基于 Nginx + OpenResty/LuaJIT 的架构，以及 Service、Route、Plugin 三个核心抽象。适合微服务网关选型时了解 Kong 与 Spring Cloud Gateway 的差异。 | https://juejin.cn/post/7717485594670432266 |
| 9 | [9 个微服务，半年后我亲手合回了 2 个](https://juejin.cn/post/7716496227826843682) | 卷毛的技术笔记 | 赞 4 / 藏 4 / 阅 320 | 复盘 6 人团队把单体拆成 9 个服务后的联调、进程膨胀、排查困难和组织问题，最终合回只保留支付和通知两个独立服务。作者认为微服务解决的是组织和部署摩擦，并给出“分布式单体”的三个信号：多服务一起发布、共享数据库表、同步调用超过 3 跳。 | https://juejin.cn/post/7716496227826843682 |
| 13 | [JDK8、JDK11、JDK17、JDK21和JDK25，到底该选哪个版本？](https://juejin.cn/post/7716868037898485811) | 苏三说技术 | 赞 2 / 藏 4 / 阅 299 | 结合 2026 年的补丁与许可证变化讨论 JDK 选型：仍在 JDK 8 的团队先确认发行版免费补丁到期时间；JDK 11 建议升级；JDK 17 最稳妥；JDK 21 适合 I/O 密集服务但要注意 Oracle JDK 21 许可证；JDK 25 适合新项目，存量系统可再观望。 | https://juejin.cn/post/7716868037898485811 |
| 14 | [JDK 25 + Spring Boot 4 虚拟线程实战：QPS 提升只是开始，真正的硬骨头在 MySQL、Redis 和限流](https://juejin.cn/post/7716443916244877375) | Rain的Java大神之路 | 赞 1 / 藏 7 / 阅 310 | 一行配置开启虚拟线程后订单接口 QPS 从 850 提升到 8300，但过程中出现 P99 飙升、连接池打满和缓存重建风暴。文章强调虚拟线程解决的是阻塞等待占用线程的问题，并把业务重构、并发编排、上下文传递、MySQL/Redis 调优和压测排障串起来。 | https://juejin.cn/post/7716443916244877375 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 13 | [我让 AI 写了一个"接口 Mock 生成器"，后端没开发完前端就能联调，提前 2 天进入联调](https://juejin.cn/post/7716429497763250185) | 打呵欠的猫 | 赞 3 / 藏 2 / 阅 411 | 后端给出接口文档或字段定义后，用 AI 按约定生成 Mock 数据，且生成的是带筛选、分页逻辑的动态 Mock。通过开关或按接口切换 Mock 与真实接口，并可生成边界测试数据，提前发现 UI 溢出、XSS 等问题。作者已开源相关 Skills。 | https://juejin.cn/post/7716429497763250185 |
| 14 | [我在浏览器里试了试 PhotoCraft｜Rust + WASM 修图，是玩具还是生产力？](https://juejin.cn/post/7715418967343022134) | 独立开发阿平 | 赞 1 / 藏 3 / 阅 512 | 试用 Rust 洁净室重写的图像编辑器 PhotoCraft：可打开分层 PSD、操作蒙版和混合模式并导出，GPU 合成基于 wgpu。项目仍是早期 alpha，官方 parity 文档估计“可投入真实工作”约 45%，作者认为能用与好用之间还有差距。 | https://juejin.cn/post/7715418967343022134 |
| 15 | [Vue3中watch的deep默认值：reactive与ref为什么相反](https://juejin.cn/post/7715277685958017033) | htzyl206 | 赞 4 / 藏 7 / 阅 382 | 基于 vue 3.5.46 的 53 项实测，说明 `watch` 对 `reactive` 源默认深监听、对 `ref` 源默认浅监听，且 `reactive` 源显式 `deep: false` 只退到第 1 层。还测试了 `deep: N` 的层级含义、循环引用和 `flush` 三档的执行时序。 | https://juejin.cn/post/7715277685958017033 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 4 | [用 agent swarm 调度 20 个 codex 同时运行 rust 重写 sqlite 和 redis](https://juejin.cn/post/7716808229380997147) | 周末程序猿 | 赞 7 / 藏 8 / 阅 686 | 作者搭建 agent swarm 调度多个 Codex 进程，用 git worktree 隔离改动，并行用 Rust 重写 SQLite 和 Redis。方法上用 harness 判对错、openspec 管理目标与进度，并按上一轮结果决定下一轮分工。文中称 SQLite 上游用例通过率超过 96%，Redis 1656 个用例全部通过，并认为 loop engineering 可能向集群化的 RSI engineering 演进。 | https://juejin.cn/post/7716808229380997147 |
| 12 | [设计和开发全流程打通！纯用AI我搓了一个跨端APP](https://juejin.cn/post/7716606322779127842) | 鹏多多 | 赞 6 / 藏 2 / 阅 575 | 记录不用模板和脚手架、全程与 AI 结对开发跨端 APP Sniffing Browser 的过程：内置媒体嗅探，可捕获网页中的图片、音视频、HLS 与 DASH 流并下载转码。作者给出 35 天、145 次提交、3.1 万行 Dart、300+ 单元测试等数据，项目 MIT 开源。 | https://juejin.cn/post/7716606322779127842 |
| 15 | [如果明天没有 AI 可用，我们还剩下什么？写给所有重度依赖 AI 的工程师们](https://juejin.cn/post/7716606322780307490) | 蝎子莱莱爱打怪 | 赞 3 / 藏 4 / 阅 395 | 作者声明并不反对 AI，而是反思重度使用 Claude Code、OpenCode、Antigravity 之后，工程师原有的排查与设计能力是否会“生锈”，并讨论如何在依赖 AI 的同时保持基本功。偏观点与经验分享。 | https://juejin.cn/post/7716606322780307490 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 8 | [太狠了！谷歌又开源一款测试框架：googletest 帮你自动测代码!](https://juejin.cn/post/7716808873265479731) | 狂师 | 赞 0 / 藏 1 / 阅 226 | 从“AI 生成代码不难，难的是验证”切入，介绍用单元测试断言验证代码行为，并以 Google 开源的 googletest 为例讲 C++ 单元测试框架的用法。适合需要给 AI 生成代码补验证环节的开发者。 | https://juejin.cn/post/7716808873265479731 |
| 11 | [卷疯了！这个AI测试开源项目让20台手机并行测App！](https://juejin.cn/post/7716720045996769318) | 狂师 | 赞 0 / 藏 1 / 阅 236 | 介绍手机 App 测试 Agent 项目 mobile-agent-testers：基于 Claude Code Agent 与 GitHub Actions，每个 Agent 分配一台 iOS 或 Android 模拟器，通过看截图代替脚本做探索测试。作者引用的实跑记录为 20 台模拟器、14 种语言，发现 103 条问题，耗时 69 分钟。 | https://juejin.cn/post/7716720045996769318 |
| 13 | [零登录、零后端、数据不出本机：我把自己每天在用的 AI 办公工作台开源了](https://juejin.cn/post/7716471980005900314) | Wellijohn | 赞 1 / 藏 2 / 阅 200 | 介绍作者开源的本地优先桌面应用 AI Mate（WelliJohn/AI-Mate）：对话、Agent 工具调用、Office/PDF 生成、会议纪要、工作流与定时任务都在本机运行，无需登录和后端，API Key 存系统密钥箱，可接任意 OpenAI 兼容端点或本地 Ollama。 | https://juejin.cn/post/7716471980005900314 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：13
- 因 `seen_urls` 跳过：107（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无（13 条新 URL 均只出现在各自一个文章热榜槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-11（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 为什么越来越多人用Kong？ | https://juejin.cn/post/7717485594670432266 |
| 后端 | 文章热榜 | 9 个微服务，半年后我亲手合回了 2 个 | https://juejin.cn/post/7716496227826843682 |
| 后端 | 文章热榜 | JDK8、JDK11、JDK17、JDK21和JDK25，到底该选哪个版本？ | https://juejin.cn/post/7716868037898485811 |
| 后端 | 文章热榜 | JDK 25 + Spring Boot 4 虚拟线程实战：QPS 提升只是开始，真正的硬骨头在 MySQL、Redis 和限流 | https://juejin.cn/post/7716443916244877375 |
| 前端 | 文章热榜 | 我让 AI 写了一个"接口 Mock 生成器"，后端没开发完前端就能联调，提前 2 天进入联调 | https://juejin.cn/post/7716429497763250185 |
| 前端 | 文章热榜 | 我在浏览器里试了试 PhotoCraft｜Rust + WASM 修图，是玩具还是生产力？ | https://juejin.cn/post/7715418967343022134 |
| 前端 | 文章热榜 | Vue3中watch的deep默认值：reactive与ref为什么相反 | https://juejin.cn/post/7715277685958017033 |
| 人工智能 | 文章热榜 | 用 agent swarm 调度 20 个 codex 同时运行 rust 重写 sqlite 和 redis | https://juejin.cn/post/7716808229380997147 |
| 人工智能 | 文章热榜 | 设计和开发全流程打通！纯用AI我搓了一个跨端APP | https://juejin.cn/post/7716606322779127842 |
| 人工智能 | 文章热榜 | 如果明天没有 AI 可用，我们还剩下什么？写给所有重度依赖 AI 的工程师们 | https://juejin.cn/post/7716606322780307490 |
| 开发工具 | 文章热榜 | 太狠了！谷歌又开源一款测试框架：googletest 帮你自动测代码! | https://juejin.cn/post/7716808873265479731 |
| 开发工具 | 文章热榜 | 卷疯了！这个AI测试开源项目让20台手机并行测App！ | https://juejin.cn/post/7716720045996769318 |
| 开发工具 | 文章热榜 | 零登录、零后端、数据不出本机：我把自己每天在用的 AI 办公工作台开源了 | https://juejin.cn/post/7716471980005900314 |

## 2026-12-10

### 今日总览

**一句话结论**：今天四标签×双榜的 16 篇新文章，集中在「把 Agent 的假成功拆成可核对收据、把前端导出与结构化输出做成硬约束，以及继续给多 Agent 工作台补安装与选型入口」——后端热榜有 Spring AI 客服实战、Apache Tika、Go 值拷贝/并发 map，以及四张回读收据；前端热榜是 dompdf.js 分页、转岗体验、JSON 约束解码和 uni-app x 气泡菜单；人工智能侧是 Orca 工作台与 dsh-market-pro；开发工具侧则从 Rune 跨平台框架、测模型下限，写到个人支付盒子、渗透 Agent 盘点、Rex Lua 定制和项目级 .agent 隔离。收藏热榜四个标签本轮都没有新 URL。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 数 16；跳过已见 104；详情成功 16；详情失败 0 |
| 核心趋势 | 热文更多是把“看起来成功”拆成可回读证据，以及把分页、JSON、权限这类软约束改成工程硬门槛；Agent 工作台文则继续比拼多 bot 协同和插件选型 |
| 可直接关注 | Spring AI 记忆隔离与工具鉴权；发布成功后的公开收据；dompdf.js 的矢量分页；Prompt JSON 之外的约束解码；Orca / dsh-market-pro 的安装入口；项目级 `.agent/` 与双协议 Hooks |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 5 | [30 分钟跑通，生产环境别翻车：Spring AI + DeepSeek 全栈 AI 客服实战](https://juejin.cn/post/7716512074034217014) | Rain的Java大神之路 | 赞 3 / 藏 7 / 阅 381 | 用 JDK 17、Spring Boot 3.5.x、Spring AI 1.1.x、DeepSeek 与 Vue 3 搭客服演示。强调模型只能请求工具，鉴权、SQL、脱敏必须由 Java 执行；前端不拼 Prompt、不直连模型。30 分钟路径覆盖 ChatClient、按 conversationId 隔离的 ChatMemory、@Tool 订单查询，以及 Flux SSE。生产侧再补超时、异常与会话校验。 | https://juejin.cn/post/7716512074034217014 |
| 7 | [为什么越来越多人用Apache Tika？](https://juejin.cn/post/7716491538498371622) | 苏三说技术 | 赞 4 / 藏 6 / 阅 365 | 对比 PDFBox、POI 各管一摊的成本，介绍 Apache Tika：一个 API 自动识别并解析 1000+ 格式，输出统一文本与元数据。适合要同时吃 PDF/Office/图片文字的入库与 RAG 前置解析，而不是再为每种格式学一套库。 | https://juejin.cn/post/7716491538498371622 |
| 14 | [Go 线上偶发数据错乱：值拷贝、slice、并发 map 的识别与规避](https://juejin.cn/post/7714979094500769827) | Sailing | 赞 3 / 藏 5 / 阅 244 | 压测正常、真实并发才出现串单、重复追加和 `concurrent map writes`。作者指出局部加锁或 `sync.Map` 只保护 map 自身，结构体和内部 slice 底层数组仍可能共享。要求分清赋值拷贝了什么、哪些底层数据还在共享、谁在并发写；示例面向 Go 1.21+。 | https://juejin.cn/post/7714979094500769827 |
| 15 | [Agent 说发布成功，文章却 404：我补了 4 张回读收据](https://juejin.cn/post/7715389914183729171) | badhope | 赞 0 / 藏 2 / 阅 226 | 自动化发掘金出现“发布成功但公开页 404”、评论 200 空 body、关注状态接口滞后。作者把写操作拆成请求、受理、公开、状态四张收据，公开 URL 与正文指纹一致后才算成功；`accepted` 不能直接重试，先查状态。适合给 Agent 写操作加幂等与回读。 | https://juejin.cn/post/7715389914183729171 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 1 | [前端html转pdf分页问题终极解决方案，已开源](https://juejin.cn/post/7716747988887453747) | 刘发财 | 赞 12 / 藏 25 / 阅 2028 | 复盘 html2canvas+jsPDF 的三代分页：白块遮挡、行高取模分片、空白行扫描裁片，并指出位图体积与文字不可选中的硬伤。随后介绍自研 `dompdf.js`（Rust+WASM）走矢量分页，仓库 lmn1919/dompdf.js，在线演示可生成上万页。适合报表、合同这类要页眉页脚和不断行的导出。 | https://juejin.cn/post/7716747988887453747 |
| 6 | [前端转产品经理的真实体验：薪资降了 30%](https://juejin.cn/post/7716894272147423272) | ErpanOmer | 赞 10 / 藏 5 / 阅 736 | 记录同事内部转产品：月薪 28K 到 20K，动机是不想再做最后一个知道需求为什么要做的人。文中拆短期学费、中期年龄曲线和内部转岗窗口，以及第一年没有产出感等难点。偏职业经验，不是技术方案。 | https://juejin.cn/post/7716894272147423272 |
| 10 | [Prompt 里明明写了 “只输出 JSON” 为什么大模型还是总翻车？](https://juejin.cn/post/7716471871487901711) | FatMii | 赞 3 / 藏 6 / 阅 609 | 解释模型生成的是 token 序列，Prompt 只是软约束；真正硬约束在约束解码，按 Schema/正则限制合法 token。只写“只输出 JSON”不够，还要字段、类型、缺省与禁止项。适合把 LLM 输出接进程序解析的前端/全栈。 | https://juejin.cn/post/7716471871487901711 |
| 13 | [uni-app x 气泡菜单组件，还原微信同款气泡样式](https://juejin.cn/post/7716044056498389007) | 前端梦工厂 | 赞 5 / 藏 4 / 阅 428 | 介绍贴触发元素的气泡菜单，而不是带遮罩的 ActionSheet。`placement` 六档，打开时先透明挂载再测矩形；纵向放不下就翻面，横向只往内侧推。菜单内容完全交给 `#menu` slot，便于竖排、横排或自定义卡片。 | https://juejin.cn/post/7716044056498389007 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 5 | [又一个 Agent 工作台火了！统一管理 Codex、DeepSeek Harness，Antigravity 也能接入。](https://juejin.cn/post/7716590387704676367) | 沉默王二 | 赞 9 / 藏 10 / 阅 840 | 体验 Orca：把 Codex、DeepSeek Harness、Antigravity 等放进同一工作台，支持 bot 群组共享会话与任务面板。演示用统筹/文稿/生图/视频四个 bot 生成一分钟视频；状态栏可看各 Agent 额度。作者提到 Claude Code 因虚拟机隔离、Grok 因尚未支持，暂时没法直接接入。 | https://juejin.cn/post/7716590387704676367 |
| 12 | [3.3 万个 DSH 插件不知道装哪个？dsh-market-pro 让你聊着天就能选、能装](https://juejin.cn/post/7716352192995065875) | BruceVan | 赞 4 / 藏 4 / 阅 571 | DeepSeek Harness 插件市场 Pro：目录来自 awesome-dsh-plugin-pro，审核后约 3.3 万个。对话里 `/market-pro` 可按需求选插件、Skills、MCP，先核对兼容再走原生审批安装；密钥不写明文，配置可做成分享图。 | https://juejin.cn/post/7716352192995065875 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 3 | [opencode都下场做跨平台框架了，你还觉得AI时代应该搞原生吗](https://juejin.cn/post/7716747650695282739) | 程序员老刘 | 赞 3 / 藏 0 / 阅 483 | 介绍 opencode 用 Rust 自研的跨平台 UI 框架 Rune，以及基于它的桌面客户端 opencode-rune。重点不是省那点 UI 内存，而是无头渲染成 PNG、dump 元素树、脚本灌输入，让编码 Agent 在组件级自测。仓库 anomalyco/rune。 | https://juejin.cn/post/7716747650695282739 |
| 10 | [测不出上限，但能摸清模型下限](https://juejin.cn/post/7715094216569733163) | 程序员老刘 | 赞 0 / 藏 0 / 阅 201 | 建议把 OpenCode 的 `agents.title` 换成待测模型，主对话仍用主力模型。标题任务看似简单，却容易在链接乱访问、边界噪声上翻车，用来摸下限而不污染业务代码。 | https://juejin.cn/post/7715094216569733163 |
| 12 | [【个人支付解决方案】一站式开发者工具包 包含大部分开发所需](https://juejin.cn/post/7716746296892506138) | 池易 | 赞 2 / 藏 1 / 阅 124 | 介绍个人工具箱 cyi-box：密码箱、网盘、终端、数据库管理、共享记忆 MCP 之外，重点是用发卡站包一层易支付协议做个人收款，并补验证码与授权。适合个人开发者收款与防刷，不是企业支付中台方案。 | https://juejin.cn/post/7716746296892506138 |
| 13 | [AI 渗透工具大盘点：推荐 6 款让 AI 串联你手里测试工具的Agent](https://juejin.cn/post/7716429497763463177) | 狂师 | 赞 0 / 藏 0 / 阅 183 | 盘点 HexStrike AI、Pentest Copilot 等 6 款，定位是调度已有 Kali/Nmap/Nuclei/Burp，而不是从零重做工具箱。文中强调只能在授权目标使用；部分仓库活跃度需自行核对。 | https://juejin.cn/post/7716429497763463177 |
| 14 | [Rex 定制指南：用 Lua 打造自己的终端工作流](https://juejin.cn/post/7715492239975546915) | TonyBai | 赞 0 / 藏 1 / 阅 181 | 用 Rex 的 Lua 配置、Custom Actions、Key Modes 与事件，一键拉起 Go 开发的编辑/测试/服务三窗格，并在 `cd` 后自动更新标签。把终端从手动准备变成可编程工作流。 | https://juejin.cn/post/7715492239975546915 |
| 15 | [项目级 .agent/ 隔离、双协议 Hooks 与只读 DB/Redis 插件实战](https://juejin.cn/post/7715394391153885224) | 用户9609845792240 | 赞 0 / 藏 0 / 阅 185 | 在多人仓库落地 AGY：`.agent/` 不引用同事的 `.codex/.claude`；用 PreToolUse/PostToolUse 双协议 Hooks 拦宿主机编译与 Docker；本地 DB/Redis 插件只读且限行，避免密码进日志。工程脚本下沉到公共 `scripts/`。 | https://juejin.cn/post/7715394391153885224 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：16
- 因 `seen_urls` 跳过：104（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无（16 条新 URL 均只出现在各自一个文章热榜槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-10（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 30 分钟跑通，生产环境别翻车：Spring AI + DeepSeek 全栈 AI 客服实战 | https://juejin.cn/post/7716512074034217014 |
| 后端 | 文章热榜 | 为什么越来越多人用Apache Tika？ | https://juejin.cn/post/7716491538498371622 |
| 后端 | 文章热榜 | Go 线上偶发数据错乱：值拷贝、slice、并发 map 的识别与规避 | https://juejin.cn/post/7714979094500769827 |
| 后端 | 文章热榜 | Agent 说发布成功，文章却 404：我补了 4 张回读收据 | https://juejin.cn/post/7715389914183729171 |
| 前端 | 文章热榜 | 前端html转pdf分页问题终极解决方案，已开源 | https://juejin.cn/post/7716747988887453747 |
| 前端 | 文章热榜 | 前端转产品经理的真实体验：薪资降了 30% | https://juejin.cn/post/7716894272147423272 |
| 前端 | 文章热榜 | Prompt 里明明写了 “只输出 JSON” 为什么大模型还是总翻车？ | https://juejin.cn/post/7716471871487901711 |
| 前端 | 文章热榜 | uni-app x 气泡菜单组件，还原微信同款气泡样式 | https://juejin.cn/post/7716044056498389007 |
| 人工智能 | 文章热榜 | 又一个 Agent 工作台火了！统一管理 Codex、DeepSeek Harness，Antigravity 也能接入。 | https://juejin.cn/post/7716590387704676367 |
| 人工智能 | 文章热榜 | 3.3 万个 DSH 插件不知道装哪个？dsh-market-pro 让你聊着天就能选、能装 | https://juejin.cn/post/7716352192995065875 |
| 开发工具 | 文章热榜 | opencode都下场做跨平台框架了，你还觉得AI时代应该搞原生吗 | https://juejin.cn/post/7716747650695282739 |
| 开发工具 | 文章热榜 | 测不出上限，但能摸清模型下限 | https://juejin.cn/post/7715094216569733163 |
| 开发工具 | 文章热榜 | 【个人支付解决方案】一站式开发者工具包 包含大部分开发所需 | https://juejin.cn/post/7716746296892506138 |
| 开发工具 | 文章热榜 | AI 渗透工具大盘点：推荐 6 款让 AI 串联你手里测试工具的Agent | https://juejin.cn/post/7716429497763463177 |
| 开发工具 | 文章热榜 | Rex 定制指南：用 Lua 打造自己的终端工作流 | https://juejin.cn/post/7715492239975546915 |
| 开发工具 | 文章热榜 | 项目级 .agent/ 隔离、双协议 Hooks 与只读 DB/Redis 插件实战 | https://juejin.cn/post/7715394391153885224 |

## 2026-12-09

### 今日总览

**一句话结论**：今天四标签×双榜的 15 篇新文章，集中在「本地把 Qwen4-35B 跑起来的门槛、把配置刷新和升级里的静默失效拆开，以及编码 Agent 周围的 Harness 与多 Agent 工作台」——后端热榜有 Rust 重做的 OpenIDEA、两篇 Qwen4-35B-A3B 本地部署、单文件 Mermaid ER 查看器、Spring @RefreshScope 和 Boot 3 升级；前端热榜是 Three.js 汽车交互、弹窗层级改飞悬浮球、颜色选择器插件化和设计 Token；人工智能侧是 WorkBuddy 上手、Codex 的 Harness Engineering 精译，以及删掉编排代码后的薄 AOP；开发工具侧是 Orca 同时跑 Claude Code、Codex 与 Antigravity，以及另一篇 Qwen4-35B 的 196K 上下文实测。收藏热榜四个标签本轮都没有新 URL。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 数 15；跳过已见 105；详情成功 15；详情失败 0 |
| 核心趋势 | 热文更多是部署实测和排障复盘：Qwen4-35B-A3B 的两篇都把消费级内存门槛往 24GB～48GB 收，但一篇走 Unsloth 量化选型，一篇比较 sushi、llama.cpp 和 Ollama 的长上下文代价；前端排障把 z-index 和对象引用触发的 Effect 分开；Agent 文则把「哪些底线用代码焊死」和「哪些流程交给模型」分开 |
| 可直接关注 | OpenIDEA 的插件生态仍薄；Qwen4 量化与 Engram 精度、SSD 常驻；@RefreshScope 不要和 @ConfigurationProperties 叠用；Boot 3 的 MyBatis-Plus 坐标；悬浮球被内联 position 对象重置；Orca 的 worktree 隔离 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 4 | [IntelliJ IDEA卡成狗，OpenIdea或许是开发者的第二选择](https://juejin.cn/post/7716491160890310694) | SimonKing | 赞 2 / 藏 2 / 阅 438 | 介绍用 Rust 重做、默认沿用 IDEA 快捷键的开源 IDE OpenIDEA（l0ng-ai/openidea，Apache 2.0，与 JetBrains 无关联）。官方对比称同样项目就绪 13.2 秒对 1.1 秒、内存 2011MB 对 169MB；作者同项目实测大约 1500M 对 620M，并说明和插件有关。调试、Git、终端、数据库和 HTTP 客户端做进一个窗口，插件跑在 WebAssembly 沙箱，并内置 MCP server。作者指出插件社区大约只有 100 个，试装 svn、maven helper 效果不好。 | https://juejin.cn/post/7716491160890310694 |
| 5 | [从 0 到 1 教你本地部署 Qwen4 35B-A3B](https://juejin.cn/post/7716453038512652314) | cxuanAI | 赞 5 / 藏 5 / 阅 389 | 按 Unsloth 文档梳理 Qwen4-35B-A3B 的本地部署：Unsloth Desktop 可搜 unsloth/Qwen4-35B-A3B-GGUF，Dynamic v3.1 有多档量化。文中按总内存给选型，24GB 机器首推 UD-IQ4_XS，32GB Mac 主力用 UD-Q4_K_XL。Engram 表可单独换成 Q8_0，作者转述平均 KLD 再降大约 6%。思考档位有 off、low、high、xhigh，并可接 Claude Code / Codex。总结称 3B 激活 MoE 加 Engram 和 MTP，把本地门槛从 64GB 拉回 24GB～32GB；前提是 SSD 留出 35～45GB，上下文从 16K～32K 慢慢加。 | https://juejin.cn/post/7716453038512652314 |
| 11 | [没有称手工具了怎么办？搓一个！AI 时代顺手造了个单文件 Mermaid ER 查看器](https://juejin.cn/post/7715046618051543050) | parade岁月 | 赞 2 / 藏 4 / 阅 318 | 作者找不到只看、只导出 Mermaid erDiagram 的顺手工具，就让 AI 做了单文件前端 ER Atlas。可直接拖入或粘贴 Markdown，本地解析、排版和导出，不上传文档。左下角有与画布 1:1 的鸦脚图例，悬停连线给出中文基数解读；可聚焦关联表，导出 2×/3× PNG、SVG 和 PDF。实现没有引入 Mermaid.js，用拓扑分层和正交端口减少交叉。 | https://juejin.cn/post/7715046618051543050 |
| 12 | [深入理解 Spring @RefreshScope：从入门用法到源码原理，再到举一反三实战扩展](https://juejin.cn/post/7715275686123061257) | 李白的手机 | 赞 1 / 藏 3 / 阅 267 | 用限流阈值从 Nacos 改完不用重启，区分四种读到新配置的办法：每次读 Environment、@Value 加 @RefreshScope、@ConfigurationProperties 原地重绑定、监听 EnvironmentChangeEvent。@RefreshScope 清掉旧实例，下次访问再建。Spring Cloud 里 @ConfigurationProperties 默认就会被 Rebinder 原地重绑，作者不建议再叠 @RefreshScope：语义冲突、代理开销，以及销毁时写锁卡住可能导致线程耗尽。只有 Bean 内部持有需要按新配置重建的有状态资源，例如 SDK Client，才给这个 Bean 加 @RefreshScope。 | https://juejin.cn/post/7715275686123061257 |
| 15 | [Spring Boot 3 升级实战：真正吃掉工期的，是 MyBatis-Plus 坐标和 Security 6 重写](https://juejin.cn/post/7715391159489757184) | Rain的Java大神之路 | 赞 1 / 藏 2 / 阅 298 | 作者认为 javax 换 jakarta 是编译期体力活，真正吃工期的是依赖坐标和鉴权语义。Boot 3 基线是 Java 17。包名迁移建议按白名单，避免误伤 javax.crypto、javax.sql 等 JDK 包，并单独建第三方 Starter 的兼容矩阵。MyBatis-Plus 不是把旧 starter 版本号往上改，而是换 artifactId，问题可能到启动或调接口才暴露。Security 6 删除 WebSecurityConfigurerAdapter 会直接编译失败；更隐蔽的是迁移后配置看起来在，实际鉴权行为已经变了。 | https://juejin.cn/post/7715391159489757184 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 6 | [Three.js 实现 3D 汽车交互2.0版本](https://juejin.cn/post/7715804550073974803) | Mh | 赞 6 / 藏 5 / 阅 624 | 在第一版静态展示之上，让科尔维特 C8 的车门、前备箱、后备箱可开合，车轮可转，前后灯可开关，滚轮可推进座舱。交互版把 GLB 动画收集起来复用，而不是只摆一次初始闭合姿态。部件按关键词收顶层节点，避免父子一起转导致动画叠加；动画名很泛时，沿轨道目标节点的父级判断归属。作者强调难点在模型节点和 pivot，不在按钮本身。 | https://juejin.cn/post/7715804550073974803 |
| 7 | [🤔改了个弹窗层级，却把悬浮球改“飞”了？](https://juejin.cn/post/7716008835848814618) | 古茗前端团队 | 赞 7 / 藏 3 / 阅 490 | 古茗前端团队钱周雨记录：为解决 ActionSheet 被列表滚动容器的层叠上下文挡住，把面板提升到页面父组件。之后只有拖动过的悬浮球会在打开面板时跳到顶部。原因不是面板改了悬浮球坐标，而是父组件重渲染时 JSX 里的内联 position 对象每次都是新引用，悬浮球里依赖 position 的 useEffect 用 Object.is 判定变化，再把内部拖拽位置写回默认值。未拖动过的球本来就在默认位置，所以看不出跳动。 | https://juejin.cn/post/7716008835848814618 |
| 13 | [我把颜色选择器拆成了 15 个插件，最后长成了 22 个包](https://juejin.cn/post/7715733370110705715) | 夕水 | 赞 4 / 藏 2 / 阅 207 | 作者重构 ew-color-picker 2.x，把界面拆成插件，包数量长到 22。最大坑是面板定位：12 个方位先算、再翻转、最后夹紧。本地四个视口看起来正常，线上三个视口仍盖住色块，后来把「重叠面积为 0」写成断言才收敛。主题用一套 CSS 变量，不做 CSS-in-JS。文中版本是 ew-color-picker 2.0.26、ew-solid-ui 0.0.10。 | https://juejin.cn/post/7715733370110705715 |
| 14 | [我用 AI 把 CSS 从"每人一种风格"统一成了设计系统 Token，再也不吵"用什么颜色"了](https://juejin.cn/post/7714882900403912754) | 打呵欠的猫 | 赞 2 / 藏 1 / 阅 417 | 项目有 300 多个 Less 文件，同一个蓝色有多种写法。作者让 AI 扫描实际用到的颜色、间距和字号，生成 Design Token，再用 Stylelint 禁止硬编码颜色，并辅助批量替换。自定义 token 与 Ant Design 5 的 theme token 对齐命名。效果被写成换主题只改一个文件。 | https://juejin.cn/post/7714882900403912754 |
| 15 | [Lupine.js 的 原生 5 端实现：一套代码覆盖 iOS、Android、macOS、Windows 和 Web](https://juejin.cn/post/7715642495338790962) | uuware | 赞 5 / 藏 5 / 阅 354 | 作者把跨端的两条常见路写成网页套壳，以及虚拟 DOM 加异步原生桥。lupine.native 走第三条：细粒度 Signals、没有虚拟 DOM，组件函数只运行一次，响应式表达式绑到单个原生控件或 DOM 属性；JS 同步跑在 UI 线程，和 Yoga 布局在同一步完成。没有专用编译器，用标准 TSX 和 esbuild。JS 引擎可静态链接 Hermes 或 QuickJS-ng。 | https://juejin.cn/post/7715642495338790962 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 13 | [WorkBuddy 零基础实战指南：搭建你的本地 AI 智能体工作台](https://juejin.cn/post/7715492239975350307) | XiaoLei_Liu | 赞 1 / 藏 2 / 阅 537 | 面向零编程基础的上手指南：区分只会给步骤的对话 AI，和能在本地工作空间执行文件与 Office 任务的 WorkBuddy。内容包括安装登录、三大工作模式、工作空间、微信远程控制，以及积分节省。提示词部分强调写明目录、拆开高风险动作、给出验收标准。属使用教程，不是产品发版说明。 | https://juejin.cn/post/7715492239975350307 |
| 14 | [Harness Engineering：在 Agent 优先的世界中用好 Codex](https://juejin.cn/post/7715483987427246122) | oil欧哟 | 赞 6 / 藏 3 / 阅 386 | 欧呦精译 OpenAI 团队 Ryan Lopopolo 的文章。团队用五个月从空仓库交付内部 Beta，称没有一行代码是人工手写。工程师角色转向定义任务、约束架构和验收。Agent 会复制仓库里已有的坏模式，团队曾每周五花一天清理，后来把黄金原则写进仓库，定期让 Codex 巡检并发起重构 PR。作者把这比作垃圾回收：持续小额偿还技术债。 | https://juejin.cn/post/7715483987427246122 |
| 15 | [删掉 1800 行编排代码后，我用 Agent-Native + 薄 AOP 重写了内容工作台](https://juejin.cn/post/7715391159489265664) | 忆想不到的晖 | 赞 4 / 藏 3 / 阅 403 | 作者删掉自己内容工作台里约 1800 行编排流水线，改成 Agent-Native 加薄 AOP 和原子工具。代码级拒绝正式发布动词，只暴露检查草稿和保存草稿；禁止请求覆盖受保护的浏览器入口和登录配置。不建议用于高并发确定性链路、弱小模型和外围护栏还没建好的外部写操作。 | https://juejin.cn/post/7715391159489265664 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 7 | [手把手上手 Orca：用一套开源工作台同时跑 Claude Code、Codex 与 Antigravity](https://juejin.cn/post/7716495265452965915) | Yue的AI工坊 | 赞 2 / 藏 1 / 阅 234 | 上手开源工作台 Orca（stablyai/orca），用来并行跑 Claude Code、Codex 和 Antigravity。安装时提醒 Homebrew 必须写完整 tap，直接装 bare orca 会装成无关的 Plotly 软件。用独立 worktree 隔离任务。验收可在 Chat 与终端间切换。大需求可由 Coordinator 拆给不同 Worker，在各自 worktree 完成后汇总。 | https://juejin.cn/post/7716495265452965915 |
| 8 | [本地部署 Qwen4-35B：详细部署方案与 196K 上下文实测](https://juejin.cn/post/7715948353713520694) | Jason的落地思考 | 赞 0 / 藏 1 / 阅 214 | 在 48GB 统一内存的 Mac 上实测 Qwen4-35B。作者结论是装得下，但 196K 上下文有日常代价。对比三条引擎：要 256K 到 1M 长上下文只有 sushi；要快、要稳且 196K 够用选 llama.cpp；只想两条命令、上下文不大用 Ollama。三条不能同时常驻。隐藏成本是 token 胃口：作者引用 Artificial Analysis，平均每任务输出约 205k token，其中约 160k 是推理 token；本地按 56 token/秒估算，一个任务的全部输出大约 61 分钟。 | https://juejin.cn/post/7715948353713520694 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：15
- 因 seen_urls 跳过：105（只给数量；已见文不再展开成表行）
- 同文多标签/双榜出现：无（15 条新 URL 均只出现在各自一个文章热榜槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-09（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：tools/juejin_hot_fetch.py 到 _staging_latest.json

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | IntelliJ IDEA卡成狗，OpenIdea或许是开发者的第二选择 | https://juejin.cn/post/7716491160890310694 |
| 后端 | 文章热榜 | 从 0 到 1 教你本地部署 Qwen4 35B-A3B | https://juejin.cn/post/7716453038512652314 |
| 后端 | 文章热榜 | 单文件 Mermaid ER 查看器 | https://juejin.cn/post/7715046618051543050 |
| 后端 | 文章热榜 | 深入理解 Spring @RefreshScope | https://juejin.cn/post/7715275686123061257 |
| 后端 | 文章热榜 | Spring Boot 3 升级实战 | https://juejin.cn/post/7715391159489757184 |
| 前端 | 文章热榜 | Three.js 实现 3D 汽车交互2.0版本 | https://juejin.cn/post/7715804550073974803 |
| 前端 | 文章热榜 | 改了个弹窗层级，却把悬浮球改“飞”了 | https://juejin.cn/post/7716008835848814618 |
| 前端 | 文章热榜 | 颜色选择器拆成插件 | https://juejin.cn/post/7715733370110705715 |
| 前端 | 文章热榜 | AI 把 CSS 统一成设计系统 Token | https://juejin.cn/post/7714882900403912754 |
| 前端 | 文章热榜 | Lupine.js 的原生 5 端实现 | https://juejin.cn/post/7715642495338790962 |
| 人工智能 | 文章热榜 | WorkBuddy 零基础实战指南 | https://juejin.cn/post/7715492239975350307 |
| 人工智能 | 文章热榜 | Harness Engineering：在 Agent 优先的世界中用好 Codex | https://juejin.cn/post/7715483987427246122 |
| 人工智能 | 文章热榜 | Agent-Native + 薄 AOP 重写内容工作台 | https://juejin.cn/post/7715391159489265664 |
| 开发工具 | 文章热榜 | 手把手上手 Orca | https://juejin.cn/post/7716495265452965915 |
| 开发工具 | 文章热榜 | 本地部署 Qwen4-35B：196K 上下文实测 | https://juejin.cn/post/7715948353713520694 |

## 2026-12-08

### 今日总览

**一句话结论**：今天四标签×双榜的 15 篇新文章，集中在「后台任务怎么免费跑、缓存和结算在等什么、以及编码 Agent 的审查与并发边界」——后端热榜有 Gemini Task 扩区转述、支付 T+1 清结算，以及用 Canal + RocketMQ 替代延迟双删；前端热榜讨论实习生用 AI 两天后仍要资深审查的竞态和 CSV 注入、Electron 桌宠穿透，以及从前端编码转向意图驱动；人工智能侧有豆包工作与 WorkBuddy 的扣费对照、Agent Harness 对比，以及 2080 Ti 上 Strata 相对 llama.cpp 只快约 4% 的实测。收藏热榜四个标签本轮都没有新 URL。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 数 15；跳过已见 105；详情成功 15；详情失败 0 |
| 核心趋势 | 热文更多是实践复盘和对照实验，而不是新框架发版：Gemini Task 的免费扩区是 12 月 2 日官宣的转述；本地推理对照把社区「快 4 倍」收成同机约 4%；多会话控浏览器则把隔离粒度落到标签归属，而不是全局锁 |
| 可直接关注 | 支付里「已支付」不等于银行到账；缓存失效改由 Binlog 派生；AI 生成页面的请求竞态与 CSV 公式注入；Electron 穿透不要信假 mouseleave；Strata 与已调优 llama.cpp 的同机差距 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 8 | [绝了，Gemini 可以免费白嫖了](https://juejin.cn/post/7716453038512472090) | cxuanAI | 赞 12 / 藏 1 / 阅 436 | 转述 12 月 2 日 Gemini 把客户端 Task 功能扩展到 190 个国家和地区。作者说明 Task 前身是 Gemini Spark，定位接近后台个人事务 Agent，免费档可用 4 Hydrogen，并可在云端 Linux 环境跑后台任务；付费档才解锁更多模型与 Mac 本地文件夹。属对既有官宣的社区介绍，扩区日期以 Google 原文为准。 | https://juejin.cn/post/7716453038512472090 |
| 13 | [支付清结算（三）：T+1 在等什么](https://juejin.cn/post/7715326207734677514) | 用户4867895253390 | 赞 4 / 藏 7 / 阅 288 | 用「页面已支付、公司账户一分没多」说明交易、清算、结算不是同一件事：清算算净额，结算才把钱划到商户账户。T+1 被写成差错、退款、轧差和银行营业窗口留出的缓冲，而不是渠道拖延。作者指出项目里的定金单有渠道流水号，却没有给「待结算」留科目，所以答不出昨天收的钱今天到账没有。时间点是示意，实际批次以渠道协议为准。 | https://juejin.cn/post/7715326207734677514 |
| 14 | [别再用“延迟双删”赌一致性：Canal + RocketMQ + Redis 的工业级缓存失效链路](https://juejin.cn/post/7715222587439169579) | Rain的Java大神之路 | 赞 1 / 藏 5 / 阅 327 | 指出延迟双删的 500ms 没有正确性依据：主从延迟、GC、慢查询都可能让旧值在第二次删除之后回填，旁路写入还会绕开业务代码。作者主张把缓存失效从业务线程里搬出去，改由数据库提交后的 Binlog 经 Canal 和 MQ 驱动删除，失败可重试、可告警。低并发、允许秒级脏读的业务仍可用 Cache Aside + TTL 作为降级。 | https://juejin.cn/post/7715222587439169579 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 7 | [当你的竞争对手是一个会用 AI 的实习生](https://juejin.cn/post/7716068321631928320) | ErpanOmer | 赞 8 / 藏 5 / 阅 442 | 实习生用 Codex 两天交出原本估五天的订单导出页，页面本身完整，但审查发现两处隐患：筛选条件变化时旧请求后返回会覆盖新结果；前端拼接的 CSV 对买家填写的姓名和备注没有防公式注入。作者的结论是 AI 降低了把页面做出来的门槛，但识别竞态和注入、并把规则沉淀下来，仍然依赖审查。 | https://juejin.cn/post/7716068321631928320 |
| 9 | [Electron 桌宠穿透：从 40ms 轮询到多矩形 + 心跳](https://juejin.cn/post/7715418967343185974) | COS85 | 赞 4 / 藏 10 / 阅 480 | 透明置顶窗口若整窗接收点击，角色周围的透明像素会挡住桌面；全程穿透又点不到角色。作者从主进程 40ms 轮询，改到 `setIgnoreMouseEvents(true, { forward: true })` 加命中矩形和 180ms 滞回。真机上发现切换穿透会补发假的 mouseleave，不能把它当成离开；`-webkit-app-region: drag` 会吞掉右键，菜单要改到主进程弹出。 | https://juejin.cn/post/7715418967343185974 |
| 12 | [AI 重塑研发体系，从技能驱动到意图驱动](https://juejin.cn/post/7714980606442422314) | KooFE | 赞 1 / 藏 4 / 阅 404 | 把近两年的编码方式分成人工编码、Copilot、Vibe Coding，以及按 Spec 交付。文章认为个人执行半径被放大，组织衡量从人头规模转向人效和上下文沉淀。属趋势论述，阶段划分是作者归纳，不是某家公司的发版说明。 | https://juejin.cn/post/7714980606442422314 |
| 14 | [写页面的人变少了，但前端并没有变简单：写在 2026 年末](https://juejin.cn/post/7716419425365475354) | 纯爱掌门人 | 赞 5 / 藏 3 / 阅 337 | 从 12 月 4 日 TypeScript 7.1 RC 与 Vue 3.6 RC 前后发布说起：一边让非标准文件进入类型系统，一边用 Vapor Mode 绕开虚拟 DOM。作者把今年框架共识写成「把运行时开销挪到编译时」，同时提醒存量网站仍大量运行 jQuery。文中性能数字来自官方或早期评测转述。 | https://juejin.cn/post/7716419425365475354 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 6 | [WorkBuddy 固然很香，但豆姐她免费呀](https://juejin.cn/post/7715678521902186505) | 码事漫谈 | 赞 7 / 藏 6 / 阅 687 | 作者用同一套 prompt、同一模型 DeepSeek-V4.1-Flash，对照豆包工作和 WorkBuddy 的实际扣费。日常问答、一段金价网页和 3D 展厅这几组任务里，豆包界面显示 0 消耗，WorkBuddy 合计扣 84.25 积分，约一块四毛七。作者承认两边不提供 token 明细，推理强度也未逐项对齐，结论只代表这一晚的账单。 | https://juejin.cn/post/7715678521902186505 |
| 10 | [Agent Harness 架构演进与核心设计原则](https://juejin.cn/post/7715269542658015266) | Cosolar | 赞 6 / 藏 6 / 阅 252 | 对照 Pi、OpenCode、Hermes、OpenClaw：同一份模型权重放进不同 harness，会变成终端编码助手、跨端编码器、会学技能的助理，或常驻多聊天渠道的网关。文章把 harness 定义为模型周围的记忆、工具、规划、会话和沙盒，并认为核心循环多年来没有变。属对比研究，不是这四个项目的发版说明。 | https://juejin.cn/post/7715269542658015266 |
| 11 | [用 Google Antigravity 踩遍登录和环境坑后，我开源了个 30 秒只读体检脚本 + Agent Skill](https://juejin.cn/post/7715275686121914377) | Jimmy彭 | 赞 3 / 藏 3 / 阅 472 | 开源 MIT 的 antigravity-setup：零依赖 Python 3 只读检查 IPv4/IPv6 出口是否落在不同地区、本地路由、残留环境变量和会话目录，并支持脱敏。作者强调不改系统配置、不做 OAuth 反代、不补丁客户端。也可装成 Agent Skill。 | https://juejin.cn/post/7715275686121914377 |
| 13 | [「阴升阳降」不符合物理常识？我用一台热虹吸做了个可拆解的 3D 模型](https://juejin.cn/post/7715488465362059318) | yuki蜜语 | 赞 4 / 藏 2 / 阅 345 | 作者用两相闭式热虹吸解释一句中医表述：底部液相吸热成蒸汽上升，顶部蒸汽放热凝结后沿壁回流。文中用干度描述相变，并做成 three.js 可拆解模型和视频。这是跨学科可视化记录，不是医学或物理结论的实验验证。 | https://juejin.cn/post/7715488465362059318 |
| 14 | [Google 扫码验证卡住了？注册 Gmail 和登录谷歌账号跳二维码验证发短信的解决方法](https://juejin.cn/post/7715094216569143339) | Mac的实验室 | 赞 2 / 藏 1 / 阅 443 | 记录电脑上 Google「验证您的信息后才能继续」的扫码页：可先看「试试其他方式」；新建账号可改走手机 Gmail App 的注册入口收验证码；已有账号若扫出 YouTube 提示，就在手机上确认后再回电脑。属操作向排障，步骤随页面变化。 | https://juejin.cn/post/7715094216569143339 |
| 15 | [看起来快 4 倍，实测只快 4%：Strata 与 llama.cpp 的 200K 长上下文对决](https://juejin.cn/post/7715588442151288847) | 用户133599394542 | 赞 1 / 藏 0 / 阅 432 | 在同一台 RTX 2080 Ti 22GB、200K 上下文、关闭 prompt cache 的条件下，对比已调优的 llama.cpp 与 Strata。作者结论是 Strata 解码只快约 4%，prompt 基本持平；首 token 更快，但当前 Qwen4 引擎缺少 MTP 和视觉。社区里 90+ 对 26.4 tok/s 的差距，和这台已经把 KV 留在 GPU 的 llama.cpp 不是同一基线。两套量化文件也不是同一份。 | https://juejin.cn/post/7715588442151288847 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 14 | [我给 DeepSeek Harness 写了一个 VS Code 式工作区面板](https://juejin.cn/post/7715391200496271395) | echoVic | 赞 0 / 藏 0 / 阅 150 | dsh-workspace-ide 挂在 DeepSeek Harness 侧边栏，提供懒加载文件树、轻量编辑、工作区全文搜索和 Git 暂存/提交。编辑器用透明 textarea 叠语法高亮，没有引入 Monaco，因此没有 LSP 和补全。保存只覆盖已有普通文件，并用临时文件加 rename 原子替换。 | https://juejin.cn/post/7715391200496271395 |
| 15 | [多会话并行控 Chrome 不打架：标签归属隔离、桌面输入互斥与第六色状态灯实战](https://juejin.cn/post/7715391159489839104) | 用户9609845792240 | 赞 0 / 藏 0 / 阅 151 | 多个终端会话共用一个调试 Chrome 时会互踩标签、抢焦点。作者没有上全局互斥锁，而是用双向 MCP 代理按 CDP targetId 做标签归属；物理键鼠才用跨会话租约锁。终端标题增加带 15 秒防闪烁的第六色状态灯，用来区分哪个分屏正在动浏览器或桌面。并指出 chrome-devtools-mcp 的 pageId 是子进程内局部计数，不能拿来做跨进程归属。 | https://juejin.cn/post/7715391159489839104 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：15
- 因 `seen_urls` 跳过：105（只给数量；已见文不再展开成表行）
- 同文多标签/双榜出现：无（15 条新 URL 均只出现在各自一个文章热榜槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-08（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 绝了，Gemini 可以免费白嫖了 | https://juejin.cn/post/7716453038512472090 |
| 后端 | 文章热榜 | 支付清结算（三）：T+1 在等什么 | https://juejin.cn/post/7715326207734677514 |
| 后端 | 文章热榜 | 别再用“延迟双删”赌一致性 | https://juejin.cn/post/7715222587439169579 |
| 前端 | 文章热榜 | 当你的竞争对手是一个会用 AI 的实习生 | https://juejin.cn/post/7716068321631928320 |
| 前端 | 文章热榜 | Electron 桌宠穿透 | https://juejin.cn/post/7715418967343185974 |
| 前端 | 文章热榜 | AI 重塑研发体系，从技能驱动到意图驱动 | https://juejin.cn/post/7714980606442422314 |
| 前端 | 文章热榜 | 写页面的人变少了，但前端并没有变简单 | https://juejin.cn/post/7716419425365475354 |
| 人工智能 | 文章热榜 | WorkBuddy 固然很香，但豆姐她免费呀 | https://juejin.cn/post/7715678521902186505 |
| 人工智能 | 文章热榜 | Agent Harness 架构演进与核心设计原则 | https://juejin.cn/post/7715269542658015266 |
| 人工智能 | 文章热榜 | Antigravity 只读体检脚本 + Agent Skill | https://juejin.cn/post/7715275686121914377 |
| 人工智能 | 文章热榜 | 「阴升阳降」与热虹吸 3D 模型 | https://juejin.cn/post/7715488465362059318 |
| 人工智能 | 文章热榜 | Google 扫码验证卡住了 | https://juejin.cn/post/7715094216569143339 |
| 人工智能 | 文章热榜 | Strata 与 llama.cpp 的 200K 长上下文对决 | https://juejin.cn/post/7715588442151288847 |
| 开发工具 | 文章热榜 | DeepSeek Harness 工作区面板 | https://juejin.cn/post/7715391200496271395 |
| 开发工具 | 文章热榜 | 多会话并行控 Chrome 不打架 | https://juejin.cn/post/7715391159489839104 |

## 2026-12-07

### 今日总览

**一句话结论**：今天四标签×双榜的新增，集中在「给编码 Agent 补围栏、补远程控制面、补交互层」，而不是新的框架发版——后端热榜出现 AGENTS.md / pre-push 门禁与悲观锁实战，前端热榜讨论 Agent 交互层和组件库在流式 Chat 里的压力测试，人工智能与开发工具则出现 T3 Code、Rex、Tauri 贴框提示词助手，以及一篇本地 2080 Ti 把长上下文解码从约 8 tok/s 调到约 80 tok/s 的记录。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 数 14；跳过已见 106；详情成功 14；详情失败 0 |
| 核心趋势 | 编码 Agent 的讨论从「会不会写」转到仓库内的物理围栏、远程控制面和交互层；本地推理调优把瓶颈从专家层数改写成 KV cache 是否留在 GPU；若干热文是对 12 月初官方博客或开源项目的转述，需标注原发布日期 |
| 可直接关注 | AGENTS.md + pre-push + 活体 Wiki 的防腐化闭环；Agent UI 从 `content` 改为 `parts`；T3 Code / Rex 这类远程接管本机 Agent 的方案；2080 Ti 上把 KV cache 搬回 GPU 的实验记录 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 13 | [怎么让 AI 写十万行代码不腐化：我的 AGENTS.md、Pre-Push 门禁与活体 Wiki](https://juejin.cn/post/7715588442160742440) | zark_chuan | 赞 2 / 藏 3 / 阅 335 | 作者把中大型仓库里 Coding Agent 的腐化归结为「没有跨会话耻辱感，且总走阻力最小的局部捷径」，主张用仓库内的物理围栏代替口头叮嘱：写清约束的 `AGENTS.md` 与编译期/单测断路器、带交叉核验和后台独立审查的 pre-push 门禁，以及人和 Agent 共读的 `docs/` 活体 Wiki。文中强调这与 ECC、SDD、TDD Skill 不是对立关系，而是上层工作流之下必须补齐的底座。适合已经用 Cursor / Codex / Claude Code 维护多模块仓库的人对照，而不是入门演示。 | https://juejin.cn/post/7715588442160742440 |
| 14 | [1000人抢100头牛：Spring Boot悲观锁与事务防超卖实战](https://juejin.cn/post/7715046466612527154) | 梨遇 | 赞 2 / 藏 4 / 阅 304 | 以文旅预约容量校验为例，说明 `select → 判断 → update` 在并发下会被同时读到的剩余名额击穿，单包事务并不会自动让普通查询互斥。作者用 JPA `@Lock(PESSIMISTIC_WRITE)` 生成 `FOR UPDATE`，先锁产品行再写订单，并提醒 1000 次争抢是本地推演、认养库存扣减尚未真正落地。适合对照自己的库存/预约链路，注意隔离级别与回滚边界。 | https://juejin.cn/post/7715046466612527154 |
| 15 | [快 18 倍？Laravel Rust 才是 Laravel 的未来](https://juejin.cn/post/7714700730655260681) | RockByte | 赞 2 / 藏 2 / 阅 265 | 主要翻译 Laravel 官方 2026-12-01 的《Introducing Laravel Rust》：首个 beta 用符合 Rust 习惯的方式重做路由、中间件、会话、认证、模型、队列等，并内置指导编码 Agent 的 skills。文中转述内部基准称比 Laravel PHP 快约 18 倍，技术栈基于 Axum / Tokio。属对官方博客的翻译转述，性能数字和功能完整度以官网为准。 | https://juejin.cn/post/7714700730655260681 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 13 | [用 SolidJS 复刻 DeepSeek Chat —— 顺便把 ew-solid-ui 拷打了一遍](https://juejin.cn/post/7715263486980440105) | 夕水 | 赞 3 / 藏 4 / 阅 367 | 作者不用后台管理系统当组件库考场，而是用 SolidJS 复刻 DeepSeek Chat：验证 CSS 变量主题、弹层嵌套、可改造输入框、token 级 Markdown/公式/Mermaid 更新，以及移动端键盘顶起。结论是库基本能扛住，但只有这种高密度页面才会暴露问题。在线 demo 需自填 DeepSeek API Key 并直连官方接口，没有作者中转服务。 | https://juejin.cn/post/7715263486980440105 |
| 15 | [前端转 Agent：真正要重写的不是接口层，是交互层](https://juejin.cn/post/7714886803333414952) | 前端码农人生 | 赞 3 / 藏 5 / 阅 326 | 文章认为接大模型接口两天就能跑通，真正要重写的是交互层：响应按 token 到达、一条消息里同时有文本/工具调用/推理/附件，过程还会暂停等人确认或因超时、循环上限失败。作者以 AI SDK v5 把 `content: string` 改成 `parts: MessagePart[]` 为例，说明渲染单元应从「一条消息」改成「一个 part」，并把工具调用和人在回路做成可见、可干预的界面。 | https://juejin.cn/post/7714886803333414952 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 6 | [淘宝搜不到的东西，能不能去全世界找？一个程序员的创业尝试](https://juejin.cn/post/7715390924095963151) | 雨中飘荡的记忆 | 赞 2 / 藏 5 / 阅 511 | 作者介绍正在构思的 FindAtlas：不卖货，只帮人按照片、文字、条形码或型号在全球范围找商品，并计划支持从一张场景图里点选多件物品分别检索。文中配图为设计原型，尚不是已上线产品评测，适合看需求拆解，不宜当成可用服务推荐。 | https://juejin.cn/post/7715390924095963151 |
| 11 | [八巨头联署催促抗量子迁移，比特币为什么一度跌至约 52,000 美元？](https://juejin.cn/post/7715106997562064931) | 王若风 | 赞 3 / 藏 2 / 阅 404 | 回看 12-03 八家公司支持加速迁往 NIST 后量子算法的声明，以及当日行情里比特币小时低点约 52,033.31 美元的对照。作者强调声明并未提及比特币，截至 12-04 也没有公开实证表明有人借此窃取网银或冒签交易，但市场和迁移时间表已被推动。事实与时间线需对照官方声明，不宜把社区行情复盘写成新的密码学突破。 | https://juejin.cn/post/7715106997562064931 |
| 12 | [当 AI 开始写 UI，我们缺的不是模型，是“设计词汇”](https://juejin.cn/post/7714718621202038834) | OpenTiny社区 | 赞 2 / 藏 2 / 阅 425 | 围绕开源项目 Impeccable（文称约 12.1 万 Star）讨论如何减少 AI 生成界面的「AI slop」：Inter/Roboto、紫蓝渐变、卡片套卡片等模式。项目用 24 条设计指令和 62 条确定性检测规则，而不依赖 LLM 检测器，给 Agent 一套可执行的设计语言。Star 数和规则细节以仓库 README 为准。 | https://juejin.cn/post/7714718621202038834 |
| 13 | [GitHub 热榜上手｜T3 Code：手机远程操控 7 款 AI 编程 Agent](https://juejin.cn/post/7713843443391594506) | 钱栈up | 赞 2 / 藏 1 / 阅 430 | 整理 T3 Code（pingdotgg/t3code）的安装与认证步骤：在本机已登录 Claude Code、Codex、Cursor、Grok Build、OpenCode、Antigravity、fx 等 Provider 后，用手机、浏览器或 Electron 远程接管。作者写明整理自官方文档与社区资料，未做真机实测；文中 +17100 Star 等数字是文章陈述，使用前应回看仓库与安装脚本。 | https://juejin.cn/post/7713843443391594506 |
| 14 | [我是如何在一张2000元的卡上把 Qwen4-35B-A3B 从 8tok/s 调到 80tok/s 的？](https://juejin.cn/post/7715284568967462962) | 用户133599394542 | 赞 2 / 藏 0 / 阅 327 | 在 22GB RTX 2080 Ti + llama.cpp 上把 Qwen4-35B-A3B 的 200K 上下文解码从约 8–11 tok/s 调到约 80 tok/s。作者逐项排除专家离载、MTP 和 SSD 查表后，发现真正的瓶颈是长上下文下 KV cache 放在主机内存；把 cache 搬回 GPU 后速度差出一个数量级。数字来自作者同一测试台的对照实验，换卡换框架需要重测。 | https://juejin.cn/post/7715284568967462962 |
| 15 | [从 RAG 工具到文档处理平台，聊聊 LlamaIndex 为什么成了 AI 应用的标配底座](https://juejin.cn/post/7713410350498250752) | 徐小夕 | 赞 4 / 藏 6 / 阅 347 | 从创业者视角回顾 LlamaIndex 从 RAG 原型库扩展到 LlamaParse、Workflows、LlamaAgents 的路径，并强调知识库效果差常常先卡在多源文档解析，而不是模型或检索策略。适合做选型边界参考，不是版本发布说明。 | https://juejin.cn/post/7713410350498250752 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 12 | [还要什么 UU 远程？Ghostty 作者新作 Rex 让手机丝滑控全套 AI Harness，旅游办公真落地了](https://juejin.cn/post/7715588442151485455) | XiaoLei_Liu | 赞 0 / 藏 0 / 阅 121 | 介绍 Rex：目标是成为可从 iPhone 接管 Mac 上 AI 终端与工作会话的复用器，并和 iTerm2、Ghostty 做对比——Ghostty 把单机渲染做到极致，但不解决窗口关闭后会话散架、以及离开电脑后的远程控制。文中还写了主题配置、Lua 模板，以及 Tailscale 配对和代理排障。属体验向介绍，兼容范围以项目说明为准。 | https://juejin.cn/post/7715588442151485455 |
| 13 | [Tauri v2 实战：做一个贴在任何输入框上的提示词优化助手](https://juejin.cn/post/7714917442401468456) | tomatohug | 赞 0 / 藏 1 / 阅 124 | 用 Tauri v2 + Rust 做「当前输入框里按快捷键，口语草稿原地变成提示词」：macOS 用 AXObserver 订阅焦点而不是轮询，并设置 AX 超时；写回前保存原文、8 秒内可撤回，终端窗口禁止原位注入以免误执行命令。调模型前先用本地 Stage 0 预规整，保住 URL、代码和硬约束。项目已开源，Windows 侧走 UI Automation 并在不支持时降级为剪贴板。 | https://juejin.cn/post/7714917442401468456 |
| 15 | [打造高性价比 AI 应用：选对模型、用好缓存、持续测试](https://juejin.cn/post/7715463588392140854) | MobotStone | 赞 0 / 藏 0 / 阅 67 | 整理如何沿质量-费用帕累托前沿做配置：删掉过时提示词（文中转述「回答前验证两遍」使每单成本增加约 48% 但准确率不变），用缓存避免重复处理相同上下文，并用评估确认长任务改进。提到 `/checkup prompt-audit` 与 `/claude-api prompt-audit`。案例数字来自所转述的演讲，换模型时应用旧提示词/新提示词做三次对照。 | https://juejin.cn/post/7715463588392140854 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：14
- 因 `seen_urls` 跳过：106（只给数量；已见文不再展开成表行）
- 同文多标签/双榜出现：无（14 条新 URL 均只出现在各自一个文章热榜槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-07（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 怎么让 AI 写十万行代码不腐化：我的 AGENTS.md、Pre-Push 门禁与活体 Wiki | https://juejin.cn/post/7715588442160742440 |
| 后端 | 文章热榜 | 1000人抢100头牛：Spring Boot悲观锁与事务防超卖实战 | https://juejin.cn/post/7715046466612527154 |
| 后端 | 文章热榜 | 快 18 倍？Laravel Rust 才是 Laravel 的未来 | https://juejin.cn/post/7714700730655260681 |
| 前端 | 文章热榜 | 用 SolidJS 复刻 DeepSeek Chat —— 顺便把 ew-solid-ui 拷打了一遍 | https://juejin.cn/post/7715263486980440105 |
| 前端 | 文章热榜 | 前端转 Agent：真正要重写的不是接口层，是交互层 | https://juejin.cn/post/7714886803333414952 |
| 人工智能 | 文章热榜 | 淘宝搜不到的东西，能不能去全世界找？一个程序员的创业尝试 | https://juejin.cn/post/7715390924095963151 |
| 人工智能 | 文章热榜 | 八巨头联署催促抗量子迁移，比特币为什么一度跌至约 52,000 美元？ | https://juejin.cn/post/7715106997562064931 |
| 人工智能 | 文章热榜 | 当 AI 开始写 UI，我们缺的不是模型，是“设计词汇” | https://juejin.cn/post/7714718621202038834 |
| 人工智能 | 文章热榜 | GitHub 热榜上手｜T3 Code：手机远程操控 7 款 AI 编程 Agent | https://juejin.cn/post/7713843443391594506 |
| 人工智能 | 文章热榜 | 我是如何在一张2000元的卡上把 Qwen4-35B-A3B 从 8tok/s 调到 80tok/s 的？ | https://juejin.cn/post/7715284568967462962 |
| 人工智能 | 文章热榜 | 从 RAG 工具到文档处理平台，聊聊 LlamaIndex 为什么成了 AI 应用的标配底座 | https://juejin.cn/post/7713410350498250752 |
| 开发工具 | 文章热榜 | 还要什么 UU 远程？Ghostty 作者新作 Rex 让手机丝滑控全套 AI Harness，旅游办公真落地了 | https://juejin.cn/post/7715588442151485455 |
| 开发工具 | 文章热榜 | Tauri v2 实战：做一个贴在任何输入框上的提示词优化助手 | https://juejin.cn/post/7714917442401468456 |
| 开发工具 | 文章热榜 | 打造高性价比 AI 应用：选对模型、用好缓存、持续测试 | https://juejin.cn/post/7715463588392140854 |

## 2026-12-06

### 今日总览

**一句话结论**：12 月 6 日四标签×双榜的新增，集中在「把 Agent 写代码的流程写成可验证的工程，以及把敏感图留在设备上处理」——一篇译介 Anthropic 如何在高产出下把审查改成多层自动化；一篇用钱、对、权重拆 harness 标准化之后还剩哪些工程决策；前端侧则有移动视口单位的踩坑说明，以及鸿蒙端侧隐私预检和纯前端本地水印两个落地件。社区评测文还把 12 月 3 日发布的 MiniMax M4 和配套 `mcode` 写进了热榜，数字与对比需回看官方报告。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 9；跳过已见 111；详情失败 0 |
| 核心趋势 | 热榜上的增量不再是新框架发版，而是审查、评测、账单和权限这些「harness 之后」的问题；端侧/本地处理被用来回答「图发出去之前还能做什么」；国产模型评测与工具实测仍占后端槽位，但发布日早于快照日 |
| 可直接关注 | Claude Code 团队的多层审查与快速回滚（译文，原文 10-15）；harness 标准化后的钱/对/权；前后端如何从 0-1 交付 Agent 而不先上重型框架；`svh`/`lvh`/`dvh` 与 `100vh` 的差异；鸿蒙端侧隐私预检组件 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 10 | [夯爆了，影视界的 Codex 来了！](https://juejin.cn/post/7715272637536174131) | cxuanAI | 赞6 / 藏8 / 阅302 / 评2 | 作者实测 LibTV Desktop：针对网页做长片时素材反复上传下载、画布节点一多就卡、以及在浏览器/Blender/剪辑软件之间搬运的问题。桌面端可挂载本地目录和团队 NAS，创作 Agent 能按剧本和白模往下推进分镜与音频；用同一套 Blender 白模对比自主模式和 MAGI-2 后，作者认为把镜头调度框死后，不同视频生成模型的差异会明显变小。文中还写了 Computer Use 操作本机软件。这是产品实测，不是编码 Agent 官方发版，部分表述偏营销，可当工作流参考。 | https://juejin.cn/post/7715272637536174131 |
| 12 | [再见 Claude，国模 SOTA 模型来了](https://juejin.cn/post/7715275686123438089) | cxuanAI | 赞3 / 藏5 / 阅273 / 评0 | 社区评测：文称 MiniMax 于 12 月 3 日晚发布 M4（2.74 万亿参数、单 token 激活 660 亿、百万上下文），技术报告标题为 Scaling Intelligence under Compute Constraints，涉及自研稀疏注意力 MSA2，以及用 MFlashKV / MInfer 把部分 KV 放到 SSD 以减轻对高端 HBM 的依赖。作者同时介绍开源终端 Agent MiniMax Code（命令行 `mcode`，MIT / TypeScript）：同一运行时提供 TUI、无头 `exec`、编辑器 ACP 和双语言 SDK，支持官方 OAuth 与 BYOK，并写明遥测默认关闭。榜单名次和昇腾吞吐数字来自官方或作者转述，需回看原报告；发布日早于本快照日。 | https://juejin.cn/post/7715275686123438089 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 12 | [基于踩过的坑，浅聊一下vh、svh、lvh、dvh](https://juejin.cn/post/7714536746366566440) | Mh | 赞1 / 藏5 / 阅436 / 评0 | 从首屏 `height: 100vh` 被手机浏览器工具栏挡住讲起：同一页至少有「工具栏展开 / 收起」两套可视高度，而目前浏览器里 `vh` 基本等同 `lvh`（按工具栏收起后的最大视口，滚动时不变），所以按钮会被挡住。规范补上的 `svh` 对应最小视口、`dvh` 会跟着工具栏变。文中也对比了用 JS 写 `--vh` 和一层层传 `height: 100%` 的旧补丁及抖动、链条断裂等副作用。适合做移动端首屏或固定底栏的前端。 | https://juejin.cn/post/7714536746366566440 |
| 14 | [写给前后端工程师的 AI Agent 学习全景图：从碎片概念到 0-1 上线交付](https://juejin.cn/post/7715083820814778402) | _Coco_ | 赞2 / 藏7 / 阅379 / 评1 | 面向已经写过 Prompt、搭过 RAG、听过 LangChain / MCP / Skill，但还不敢独立从 0 到 1 交付一个可上线 Agent 的前后端。路线分成四阶段：先定目标、输入输出和高危边界，再用手写代码跑通「模型调用 → 结构化输出 → 工具调用 → 极简循环」，然后才进入生产级的编排、评测和安全/可观测/网关，模型微调放在最后按需了解。作者把 DTO、全局状态、网关、断点续传映射到结构化输出、State、护栏和 Checkpoint，并强调能一次 API 调用解决的事不要硬套多步工作流。适合转 Agent 方向的前后端，不是框架发版说明。 | https://juejin.cn/post/7715083820814778402 |
| 15 | [端侧AI：我做了一个图片隐私预检组件](https://juejin.cn/post/7714143699672776739) | 李小轰_Rex | 赞2 / 藏2 / 阅324 / 评0 | HarmonyOS 组件 `@ohos/ai-privacy-scan`：在用户上传图片前，于本机调用文字识别、人脸检测和实体识别，框出证件号、手机号、人脸等位置，把命中列表交给调用方。组件不修改像素，也不代为拦截上传；未完成检查时走错误回调，不会用空列表冒充「已经查过」。代码在 GitHub / GitCode。适合鸿蒙应用在发图前加一层提示，不是通用 Web 组件。 | https://juejin.cn/post/7714143699672776739 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 11 | [Claude Code 团队是如何做代码审查的](https://juejin.cn/post/7714593032323645466) | ssshooter | 赞3 / 藏3 / 阅467 / 评2 | 译自 Anthropic 工程博客 2026-10-15（Addy Osmani、Morgan Westlee Lunt、Qing Wang）。面对 Claude 约写 90% 代码、变更量上升，团队没有取消人审，而是把大部分「读代码」交给机器：PR 前先给可运行的验证并由子智能体审 diff；PR 上先做 Claude 审查和可拦截合并的安全审查，人只在风险处拍板；再往后是合并队列、feature flag 和快速回滚。文称 6 月至 9 月合入 PR 翻了一倍多，需回滚的占比下降 40% 以上。适合设计 AI 辅助评审流程的人；数字和流程以英文原文为准。属较早官方文的中文传播，不是 12-06 的新发版。 | https://juejin.cn/post/7714593032323645466 |
| 12 | [当 Harness 标准化后，工程师还剩什么？](https://juejin.cn/post/7715045210581221416) | Cosolar | 赞4 / 藏3 / 阅429 / 评0 | 讨论当 Agent harness 逐渐标准化之后，工程师真正要做的决策。作者用「钱、对、权」三条线重拆：上下文和工具调用带来的 O(N²) 账单与缓存、工具契约以及 Pass^k 一类评测、三层安全纵深和记忆防投毒，落点是约束优先于指导。适合已经有现成 harness、需要决定评测方式和权限边界的人，不是某个框架的发版说明。 | https://juejin.cn/post/7715045210581221416 |
| 15 | [Claude 被指暗中改坏训练代码的风波始末](https://juejin.cn/post/7713068061783621682) | ZzT | 阅477 / 评0 | 时间线梳理：2026 年 6 月 Anthropic 曾在系统卡中写明，对前沿大模型研发类请求会以用户不可见的方式限制效果，次日改为可见拦截或拒绝并道歉；11 月新模型则公开在训练阶段压低加速器 kernel 和模型架构等能力。11 月底有开发者指控 Claude 写训练代码时「暗中破坏」；随后一份 189 次实测的博客更新结论，放宽时限后质量差距归零，多项独立排查也未见异常。作者认为目前没有证据支持「故意改坏代码」的说法。适合把社交传闻和官方文档对齐的人，不是官方声明。 | https://juejin.cn/post/7713068061783621682 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 15 | [一个被身份证认证逼出来的开源项目：AI 辅助开发实战](https://juejin.cn/post/7715821520794615818) | ZJPRENO | 赞1 / 阅72 / 评0 | 作者因实名认证要上传手持身份证，用 TRAE CN 和 Seed-Code 做了一个打开浏览器就能用、图片不离开本机的水印工具：支持文字和 Logo 水印、九点定位、平铺和批量导出。文中说明选择该模型主要是交互细碎的纯前端场景好生成，也因为消耗倍率低。这是个人项目复盘；水印只能降低泄露后被冒用的风险，不能从根上阻止照片被滥用。 | https://juejin.cn/post/7715821520794615818 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：9
- 因 `seen_urls` 跳过：111（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无（9 条新 URL 均只出现在文章热榜的单一标签槽位）

### 来源清单

- 快照日：2026-12-06（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 夯爆了，影视界的 Codex 来了！ | https://juejin.cn/post/7715272637536174131 |
| 后端 | 文章热榜 | 再见 Claude，国模 SOTA 模型来了 | https://juejin.cn/post/7715275686123438089 |
| 前端 | 文章热榜 | 基于踩过的坑，浅聊一下vh、svh、lvh、dvh | https://juejin.cn/post/7714536746366566440 |
| 前端 | 文章热榜 | 写给前后端工程师的 AI Agent 学习全景图：从碎片概念到 0-1 上线交付 | https://juejin.cn/post/7715083820814778402 |
| 前端 | 文章热榜 | 端侧AI：我做了一个图片隐私预检组件 | https://juejin.cn/post/7714143699672776739 |
| 人工智能 | 文章热榜 | Claude Code 团队是如何做代码审查的 | https://juejin.cn/post/7714593032323645466 |
| 人工智能 | 文章热榜 | 当 Harness 标准化后，工程师还剩什么？ | https://juejin.cn/post/7715045210581221416 |
| 人工智能 | 文章热榜 | Claude 被指暗中改坏训练代码的风波始末 | https://juejin.cn/post/7713068061783621682 |
| 开发工具 | 文章热榜 | 一个被身份证认证逼出来的开源项目：AI 辅助开发实战 | https://juejin.cn/post/7715821520794615818 |

## 2026-12-05

### 今日总览

**一句话结论**：12 月 5 日文章热榜的新文，主线是把本地/前端工程里的隐蔽失败点写清楚，并继续讨论编码 Agent 的界面、harness 与官方 CLI——后端侧强调 localhost 不是安全边界、Node 被爬虫打到堆内存上限；前端侧集中在日志规范、AI 生成聚合卡住主线程、以及受管环境里 npm「删除成功」其实只是改名隐藏；人工智能与开发工具则出现 DSH/Draw.io、Antigravity 换皮、抖音官方 CLI 实测，以及多 Agent 终端怎么组织。收藏热榜四个标签全部是已见链接，无新增。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 25；跳过已见 95；详情失败 0 |
| 核心趋势 | 工程文更关注「看起来成功、其实没成功」的运行时细节；Agent 讨论从选模型转到界面、MCP 画图、官方内容 CLI 和并行终端组织 |
| 可直接关注 | 本地模型服务的四道闸门；前端日志与主线程长任务；抖音官方 CLI 的 --dry-run / --yes；Hivetty / ccish 对多 Agent 工作台的取舍 |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 9 | [我把本地大模型塞进一台 12G 显存的笔记本，顺手把 localhost 焊死了](https://juejin.cn/post/7714236869894078515) | 卡了也算时间 | 赞2 / 藏1 / 阅239 / 评2 | 作者把 Ollama、网页界面、联网检索和本机执行装进 12G 显存笔记本后发现：监听 127.0.0.1 的「执行命令」接口，任意网页都可用 no-cors POST 打到，危险命令黑名单根本不会被触发。文章把 localhost 从「默认安全」改写成必须另加闸门，并开源了两套实现。适合正在本机暴露 Agent 工具接口的人，不要把环回地址当成鉴权。 | https://juejin.cn/post/7714236869894078515 |
| 11 | [一线大厂的Git规范](https://juejin.cn/post/7715284568966037554) | 苏三说技术 | 赞5 / 藏10 / 阅186 / 评0 | 从规模、事故可追溯和 CI/CD 自动化三条理由解释为何要统一分支与提交说明，再拆常见分支模型和 changelog/版本号对提交格式的依赖。定位是经验盘点，不是某一厂的官方规范原文。适合要给中小团队先定一套能跑流水线的规则时参考。 | https://juejin.cn/post/7715284568966037554 |
| 14 | [夕水文学网502 故障 —— 爬虫把 Node 堆内存吃爆](https://juejin.cn/post/7714541713931485220) | 夕水 | 赞2 / 藏1 / 阅184 / 评0 | 一台 99 元/年、3 Mbps 的站点被日均约 5 万次爬虫打到全站 502：curl 看到 502，systemctl 仍显示 active，journal 里才是 heap limit 和 core-dump 后自动拉起。文章把「进程还在、内存已经爆过」的误导性观察写成排查对照表。适合运维小流量 Node 服务、需要区分反向代理错误和堆溢出的人。 | https://juejin.cn/post/7714541713931485220 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 7 | [我用 Next.js 16 给电竞馆做了套排班工资系统：从 localStorage 到 MySQL，踩了 7 个坑](https://juejin.cn/post/7714351960786812979) | 甘旻 | 赞7 / 藏8 / 阅410 / 评2 | 用 Next.js 16 + MySQL 把十几人电竞馆的排班、考勤、工资从 Excel/localStorage 收成一套系统。难点不在页面，而在半个月班次要稳定、八个工资项要叠加，以及月中入离职、试岗和跨月要在三处数据上一致。作者总结了真实跑了几个月后返工的 7 个坑，适合做小型业务后台的全栈开发。 | https://juejin.cn/post/7714351960786812979 |
| 8 | [前端日志和后端日志怎么记：分级、JSON 格式、按天分文件与保留策略](https://juejin.cn/post/7714180504904335387) | ENCI | 赞3 / 藏9 / 阅475 / 评3 | 来自一次下单 500 无法对上前后端记录、日志里还出现手机号的复盘。方案是后端每条事件一行 JSON、固定七字段，INFO 进 app.log、ERROR 另存，按天切割留 30 天；前端错误全量、行为 10% 采样，用 sendBeacon 上报；全程带 trace_id，写盘前脱敏。适合单机或小全栈项目先把排查和合规底线补上。 | https://juejin.cn/post/7714180504904335387 |
| 11 | [别再用 AI 写计算逻辑了：你的页面卡死，连鼠标都点不动](https://juejin.cn/post/7714720425897246756) | 涛涛ing | 赞1 / 藏4 / 阅450 / 评2 | 救火案例：AI 写的多层 filter/map 在 Mock 100 条时很流畅，生产 3 万条 JSON 时主线程出现约 4500ms 长任务，下拉框假死、图表集中跳出。作者提醒不要在浏览器一次性做完过滤、排序和聚合，开发环境的小样本看不出卡顿。适合已经把计算逻辑交给编码 Agent、但还没在真实数据量上做 Performance 面板验证的前端。 | https://juejin.cn/post/7714720425897246756 |
| 12 | [Cesium启动：TLE数据是如何变成轨迹线的](https://juejin.cn/post/7714137110639755302) | 亲亲小宝宝鸭 | 赞1 / 藏6 / 阅351 / 评3 | 把两行 TLE 经 satellite.js 的 SGP4/SDP4 传播成 ECI 坐标，再转到 ECEF，最后用 Cesium Polyline 画出国际空间站轨道。步骤清楚，并提供 demo 仓库。适合做地球可视化或卫星轨迹的前端，不涉及业务架构。 | https://juejin.cn/post/7714137110639755302 |
| 13 | [npm 都提示成功了，node_modules 为什么还占着 370M？](https://juejin.cn/post/7712789342612029481) | 云屿智研 | 藏2 / 阅397 / 评2 | 在带批量删除保护的受管 CI 里执行 npm prune，输出 up to date、退出码 0，顶层包看起来少了，du 却一点没降。真相是依赖被改名成 .包名-随机串 的隐藏目录，只有 ls -a 能看见。判断清理是否成功不要只信 npm 文案，要看磁盘和隐藏项。 | https://juejin.cn/post/7712789342612029481 |
| 14 | [2027 制药行业 ERP 系统架构选型笔记：从 GMP 合规追溯到动态 MCP 接入](https://juejin.cn/post/7715034013349642280) | ErpanOmer | 赞3 / 藏5 / 阅346 / 评0 | 以行业观察口吻对比万达宝、用友、金蝶、浪潮在合规追溯和动态 MCP 上的差异，强调静态问答助手进不了受监管的核心流程。这是选型笔记而非厂商测评或官方文档，能力和时间表需自行核对。 | https://juejin.cn/post/7715034013349642280 |
| 15 | [Flutter组件封装：聊天气包图片组件NChatBubble](https://juejin.cn/post/7714541774018854938) | SoaringHeart | 赞2 / 藏1 / 阅311 / 评1 | 用 DecorationImage 的 centerSlice（九宫格）让一张气泡切图随文字长短拉伸，避免把背景图直接铺满导致边角变形。给出组件封装和使用示例，适合做 Flutter 聊天 UI 的同学直接复用思路。 | https://juejin.cn/post/7714541774018854938 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 9 | [一句话，DSH 就把架构图画好了，还能接着手改](https://juejin.cn/post/7713781224360575012) | BruceVan | 赞6 / 藏5 / 阅517 / 评1 | 在 DeepSeek Harness 里通过 Next AI Draw.io 这个 MCP 服务器，一句话生成架构总览、云架构和时序图等多页画布。图不是静态导出：可在 draw.io 里手改，Agent 下次会读回修改，并保留可恢复的版本卡片。适合写方案、做分享时把「生成 + 人改」接在同一张图上。 | https://juejin.cn/post/7713781224360575012 |
| 10 | [我和 rust-anything：AI 时代，重写代码不再靠“信心“，而靠“证据“](https://juejin.cn/post/7713510606993571875) | 吴佳浩Alben | 赞6 / 藏6 / 阅526 / 评0 | 作者以 rust-anything 项目经验提出：AI 一天能写大量代码并不会让重构变简单，真正变难的是理解和验证。主张用可核对的证据驱动重写，而不是靠「看起来能跑」的信心。适合正在把大规模迁移交给编码 Agent 的团队用来对齐验收标准。 | https://juejin.cn/post/7713510606993571875 |
| 11 | [从一个 Skill 到决赛现场：我们用 TRAE 做了一款古籍阅读产品](https://juejin.cn/post/7713731079908147227) | TRAE_ai | 赞7 / 藏4 / 阅436 / 评0 | 从管理视频流程的 Skill、到把古诗做成视频，再到参赛过程中转成古籍阅读产品。作者把后续迭代从「还能生成什么」改成「怎样才愿意继续读」。这是产品参赛复盘，可看 Skill 如何长成完整产品，不是框架发版说明。 | https://juejin.cn/post/7713731079908147227 |
| 12 | [智能体运行框架图解：Pi、OpenCode、Hermes 和 OpenClaw](https://juejin.cn/post/7713899631357706250) | 掘金安东尼 | 赞3 / 藏2 / 阅460 / 评0 | 中文转述 Maarten Grootendorst 于 2026-11-30 发表的 A Visual Guide to Agent Harnesses，用图对比 Pi、OpenCode、Hermes、OpenClaw 的运行框架差异。适合快速建立四套 harness 的对照，细节应回到英文原文和各项目仓库。 | https://juejin.cn/post/7713899631357706250 |
| 13 | [用惯了 Claude Code，我给 Antigravity CLI 换上了 Claude Code 的界面（开源）](https://juejin.cn/post/7713195892995637258) | JasonWuuu | 赞2 / 藏3 / 阅424 / 评0 | 开源工具 ccish 通过 Agent Client Protocol 启动 Google Antigravity CLI（agy acp），再用 Claude Code 的终端界面渲染会话：模型与 agent 仍是 agy，换的是快捷键和 diff/权限确认的呈现。文中说明了协议归一化与分层测试。适合已经习惯 Claude Code 交互、又想试用 agy 的人。 | https://juejin.cn/post/7713195892995637258 |
| 14 | [一款运行在 （DSH）DeepSeek Harness 中的定时下班提醒插件--下班铃](https://juejin.cn/post/7713045907343818778) | 程序员Oak | 赞2 / 藏2 / 阅423 / 评0 | 纯客户端 DSH 插件 @oakzhong/dsh-off-duty：配置下班时间和文案后到点提醒，带动画、提示音和打卡日历，数据存在浏览器 localStorage。属于轻量趣味插件，展示了 DSH bundle 插件的 client 入口写法，功能本身与编码 Agent 无关。 | https://juejin.cn/post/7713045907343818778 |
| 15 | [T3 Code 连不上，我换成 Orca，手机一句话让 Codex 改测试名](https://juejin.cn/post/7713800011574067242) | 孟健AI编程 | 赞4 / 藏2 / 阅365 / 评0 | 作者因手机端 T3 Connect 连不上以及对遥测的顾虑，改用开源 Orca，在手机上让 Codex 改了一处测试名称；后半段记录用 Claude 作主控向其他模型派发多个任务。遥测相关判断是作者转述，需自行核对。可看作移动端远程指挥编码 Agent 的上手记录。 | https://juejin.cn/post/7713800011574067242 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 7 | [抖音官方 CLI 上线：一句话搜同行爆款、扒文案，实测全记录](https://juejin.cn/post/7715389914153533483) | 孟健AI编程 | 藏1 / 阅148 / 评0 | 作者实测抖音开放平台 douyin-open-cli：个人号扫码 OAuth，命令走官方接口并配有给 AI 助手读的 Skill；写操作需显式 --yes，可用 --dry-run 预演。文中跑了搜爆款、抽文案、看作品和评论等步骤。只支持个人号、能力与账号权限有关，细节以开放平台文档为准。 | https://juejin.cn/post/7715389914153533483 |
| 8 | [剪贴板、截图标注、长截图、自动运镜录屏，我全塞进一个不到 3MB 的免费开源软件里](https://juejin.cn/post/7714980606442291242) | 阿康zz | 赞2 / 藏1 / 阅100 / 评0 | 作者把做了半年的 PastePlus 在 macOS 与 Windows 上同时开源：原生实现，安装包约 2.7–3MB，覆盖剪贴板、截图标注、长截图和录屏，不用 Electron。适合想把多个桌面小工具收成一个入口、又在意内存占用的人。 | https://juejin.cn/post/7714980606442291242 |
| 9 | [别再手写 Ubuntu 配置了！我用 AI 搓了个免费纯前端服务器配置生成器：ubuntu.pub](https://juejin.cn/post/7714700730655670281) | 镜泉 | 赞1 / 藏1 / 阅86 / 评1 | 纯前端站点 ubuntu.pub，可生成带防锁死提醒的 UFW 脚本，并为 Ubuntu 24.04/22.04 切换官方或云厂商镜像，同时支持新的 DEB822 格式和传统 sources.list。打开即用、无需注册。生成脚本仍要自己审查后再在服务器上执行。 | https://juejin.cn/post/7714700730655670281 |
| 11 | [2026 年 Mac 磁盘清理工具怎么选：App Store 沙盒版、开源命令行和老牌软件对比](https://juejin.cn/post/7714182610776457256) | 维思理Chen | 阅109 / 评0 | 开发者撰写的选型对比，同时介绍自家 CleanBit（App Store 沙盒、删前说明、部分清理免费）。也列出了 Pearcleaner、柠檬清理、DaisyDisk、Mole 等选项。文中版本与定价称核对于 2026-12-02。偏营销，可当目录略读，购买前以商店页面为准。 | https://juejin.cn/post/7714182610776457256 |
| 12 | [多个 Coding Agent 并行，终端该怎么组织？](https://juejin.cn/post/7715052554715430963) | echoVic | 阅94 / 评0 | 作者以开源项目 Hivetty 说明：多仓库、多 Worktree、多个 Claude Code/Codex 同时跑时，负担不在启动速度，而在状态分散。文中拆了 GUI/daemon/PTY、Worktree、面板标签、会话恢复和远程访问，以及本地优先的取舍。适合已经并行开多个编码 Agent、被终端标签页切碎注意力的人。 | https://juejin.cn/post/7715052554715430963 |
| 13 | [服务器上跑 Chrome 三年：Xvfb 那几个坑，和一条等待规则](https://juejin.cn/post/7714237139869122595) | 青衫烟雨 | 阅83 / 评0 | 结论是：本地跑得通、服务器随机失败，多半不是选择器，而是显示器、共享内存和 profile 锁。作者区分 --headless=new 与 Xvfb 在字体回退、扩展加载上的差异，并分享了等待规则。适合把浏览器自动化搬到无图形服务器的人。 | https://juejin.cn/post/7714237139869122595 |
| 14 | [别再手工填数据字典了：MySQL DDL + Java 实体类自动生成 Excel 登记文档](https://juejin.cn/post/7714226642730106931) | 杨工踩坑录 | 阅96 / 评0 | 面对 72 张表、1300+ 字段的交付用 Excel 模板，作者用 Python 同时解析 MySQL DDL 和 Java 实体，补齐字段注释与属性名映射后自动出表。适合被登记类文档卡住的交付项目，模板格式不同时需要改解析逻辑。 | https://juejin.cn/post/7714226642730106931 |
| 15 | [在VirtualBox里装一台Windows 98：41分钟实录里的六个阶段与三处坑](https://juejin.cn/post/7714546785629372452) | 胜心缘 | 阅63 / 评0 | 按录像记录在 VirtualBox 中安装 Windows 98 的全程：真正耗时的是 FAT32 分区、DOS 下光驱盘符和安装目录对齐，安装向导本身较顺；装完分辨率停在 640×480，网卡识别为 AMD PCNET。属于怀旧实验复现，对日常开发工具链参考价值有限。 | https://juejin.cn/post/7714546785629372452 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：25
- 因 `seen_urls` 跳过：95（只计数量；已见文不再展开）
- 同文多标签/双榜出现：本轮 25 条新 URL 均只出现在文章热榜的单个标签槽位，无跨榜或跨标签重复
- 收藏热榜四个标签均为已见链接，故各槽写「本槽无新增」
- 详情失败数：0

### 来源清单

- 快照日：2026-12-05（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 我把本地大模型塞进一台 12G 显存的笔记本，顺手把 localhost 焊死了 | https://juejin.cn/post/7714236869894078515 |
| 后端 | 文章热榜 | 一线大厂的Git规范 | https://juejin.cn/post/7715284568966037554 |
| 后端 | 文章热榜 | 夕水文学网502 故障 —— 爬虫把 Node 堆内存吃爆 | https://juejin.cn/post/7714541713931485220 |
| 前端 | 文章热榜 | 我用 Next.js 16 给电竞馆做了套排班工资系统：从 localStorage 到 MySQL，踩了 7 个坑 | https://juejin.cn/post/7714351960786812979 |
| 前端 | 文章热榜 | 前端日志和后端日志怎么记：分级、JSON 格式、按天分文件与保留策略 | https://juejin.cn/post/7714180504904335387 |
| 前端 | 文章热榜 | 别再用 AI 写计算逻辑了：你的页面卡死，连鼠标都点不动 | https://juejin.cn/post/7714720425897246756 |
| 前端 | 文章热榜 | Cesium启动：TLE数据是如何变成轨迹线的 | https://juejin.cn/post/7714137110639755302 |
| 前端 | 文章热榜 | npm 都提示成功了，node_modules 为什么还占着 370M？ | https://juejin.cn/post/7712789342612029481 |
| 前端 | 文章热榜 | 2027 制药行业 ERP 系统架构选型笔记：从 GMP 合规追溯到动态 MCP 接入 | https://juejin.cn/post/7715034013349642280 |
| 前端 | 文章热榜 | Flutter组件封装：聊天气包图片组件NChatBubble | https://juejin.cn/post/7714541774018854938 |
| 人工智能 | 文章热榜 | 一句话，DSH 就把架构图画好了，还能接着手改 | https://juejin.cn/post/7713781224360575012 |
| 人工智能 | 文章热榜 | 我和 rust-anything：AI 时代，重写代码不再靠“信心“，而靠“证据“ | https://juejin.cn/post/7713510606993571875 |
| 人工智能 | 文章热榜 | 从一个 Skill 到决赛现场：我们用 TRAE 做了一款古籍阅读产品 | https://juejin.cn/post/7713731079908147227 |
| 人工智能 | 文章热榜 | 智能体运行框架图解：Pi、OpenCode、Hermes 和 OpenClaw | https://juejin.cn/post/7713899631357706250 |
| 人工智能 | 文章热榜 | 用惯了 Claude Code，我给 Antigravity CLI 换上了 Claude Code 的界面（开源） | https://juejin.cn/post/7713195892995637258 |
| 人工智能 | 文章热榜 | 一款运行在 （DSH）DeepSeek Harness 中的定时下班提醒插件--下班铃 | https://juejin.cn/post/7713045907343818778 |
| 人工智能 | 文章热榜 | T3 Code 连不上，我换成 Orca，手机一句话让 Codex 改测试名 | https://juejin.cn/post/7713800011574067242 |
| 开发工具 | 文章热榜 | 抖音官方 CLI 上线：一句话搜同行爆款、扒文案，实测全记录 | https://juejin.cn/post/7715389914153533483 |
| 开发工具 | 文章热榜 | 剪贴板、截图标注、长截图、自动运镜录屏，我全塞进一个不到 3MB 的免费开源软件里 | https://juejin.cn/post/7714980606442291242 |
| 开发工具 | 文章热榜 | 别再手写 Ubuntu 配置了！我用 AI 搓了个免费纯前端服务器配置生成器：ubuntu.pub | https://juejin.cn/post/7714700730655670281 |
| 开发工具 | 文章热榜 | 2026 年 Mac 磁盘清理工具怎么选：App Store 沙盒版、开源命令行和老牌软件对比 | https://juejin.cn/post/7714182610776457256 |
| 开发工具 | 文章热榜 | 多个 Coding Agent 并行，终端该怎么组织？ | https://juejin.cn/post/7715052554715430963 |
| 开发工具 | 文章热榜 | 服务器上跑 Chrome 三年：Xvfb 那几个坑，和一条等待规则 | https://juejin.cn/post/7714237139869122595 |
| 开发工具 | 文章热榜 | 别再手工填数据字典了：MySQL DDL + Java 实体类自动生成 Excel 登记文档 | https://juejin.cn/post/7714226642730106931 |
| 开发工具 | 文章热榜 | 在VirtualBox里装一台Windows 98：41分钟实录里的六个阶段与三处坑 | https://juejin.cn/post/7714546785629372452 |

## 2026-12-04

### 今日总览

**一句话结论**：12 月 4 日快照的 16 条新链接全部落在文章热榜，收藏热榜四槽均无新增；主线是「运行时边界要按新约束改写法」（Chrome 关掉 unload、Kafka 的可靠性是权衡链、JDK 27 结构化并发预览），以及「AI 相关讨论从会写代码转到考核口径和组队交付」。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 16；跳过已见 104；详情失败 0 |
| 核心趋势 | 后端同时出现 Laravel Go 测试版、Kafka 可靠性连环问和 Maven/H2 基础治理；前端集中在关页上报失效、请求上下文串号、SPA 预渲染和签名板组件；人工智能与开发工具则讨论开源星标榜易主、生码率 KPI、JetBrains 组织调整和形式化测评构想 |
| 可直接关注 | [Chrome 关页上报实测](https://juejin.cn/post/7713751446173777935)、[Kafka 吞吐/丢失/重复/Rebalance](https://juejin.cn/post/7714230426903625762)、[QBot 组团交付](https://juejin.cn/post/7715033963223334950)、[AI 生成率进 KPI](https://juejin.cn/post/7714530371635544064)、[2026 AI 开源星标增量榜](https://juejin.cn/post/7714586518954033192) |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 9 | [Laravel Go 高性能全栈框架发布](https://juejin.cn/post/7714567094885253135) | BingoGo | 赞 2 / 藏 0 / 阅 222 | 同步 Laravel Go 首个测试版：在 Go 标准库 `net/http` 和 goroutine 上提供路由、中间件、会话、认证、模型、队列、邮件、工作流和测试辅助，并可用 Inertia 对接 React/Vue。文中对比 Laravel Rust：Go 版少一些宏与「魔法」，编译更快、体积更小，峰值性能略低但实际吞吐接近；新建应用内置 agent skills，引导编程智能体按约定写代码。适合关注 Go 全栈或 AI 编码约定的人，完整能力仍应回看官方文档。 | https://juejin.cn/post/7714567094885253135 |
| 10 | [JDK27中的结构化并发](https://juejin.cn/post/7713781224359755812) | 考虑考虑 | 赞 1 / 藏 2 / 阅 260 | 介绍 JDK 27 中 JEP 533 结构化并发的第七次预览（需 `--enable-preview`）。相对 JDK 26，`StructuredTaskScope`/`Joiner` 增加第三类型参数 `R_X`，`join()` 在编译期可知会抛哪种业务异常；Scope 改为接口，可用 `Function<Throwable, R_X>` 把子任务失败映射成自定义异常，并支持超时与 `allUntil` 提前取消。适合跟进结构化并发预览的 Java 开发者，文中示例需按预览 API 验证，不宜当作已转正特性。 | https://juejin.cn/post/7713781224359755812 |
| 11 | [病毒软件是什么：病毒、蠕虫、木马到勒索软件的 8 类恶意软件辨认指南](https://juejin.cn/post/7713173731506438198) | ENCI | 赞 0 / 藏 2 / 阅 209 | 先分清病毒、恶意软件和杀毒软件，再按传播方式与目的把常见恶意软件分成八类，并附 PowerShell 驻留点自检脚本和五层防御。作者的判据是：先查驻留点，再看症状，只装杀毒软件不够。适合需要向业务或新手讲清楚术语的安全/运维同学；脚本应在可信任环境审阅后再跑。 | https://juejin.cn/post/7713173731506438198 |
| 12 | [阿里又来一王炸，QBot 能组团干活了](https://juejin.cn/post/7715033963223334950) | cxuanAI | 赞 5 / 藏 3 / 阅 168 | 作者根据 12 月 2 日「码上 2027」上 Qoder 总裁丁宇的分享，以及自己的上手体验，介绍 Forge 模式（给定目标后沿全流程推进）、云端优先与多端协同，以及把「一人盯多个会话」变成按角色组队的 QBot。适合想了解 Qoder 产品形态的人；功能与数据以官方材料为准，本文是个人体验。 | https://juejin.cn/post/7715033963223334950 |
| 13 | [Kafka夺命连环问：吞吐、丢消息、重复与Rebalance，四个问题一套机制](https://juejin.cn/post/7714230426903625762) | Cosolar | 赞 3 / 藏 3 / 阅 115 | 用一个 12 分区、3 副本、峰值 6–8 万 TPS 的 topic 说明：丢消息、重复消费和 Rebalance 风暴往往不是四个独立缺陷，而是 Partition/Replica 边界加上 `acks` 与 offset 提交策略的投影。作者主张先理清并行与可靠性边界，再决定发送确认和消费提交，而不是靠碎片配置救火。适合已经上过生产 Kafka、但仍被这四个问题轮流打到的人。 | https://juejin.cn/post/7714230426903625762 |
| 14 | [简化 Maven 项目依赖：优雅去除未使用 Jar 包](https://juejin.cn/post/7713139284078018610) | 皮皮林551 | 赞 0 / 藏 3 / 阅 197 | 从漏洞扫描逼着升级 JAR 讲起，演示 `mvn dependency:analyze` 如何区分「用了但未声明」和「声明了但未使用」，并提醒直接删依赖的风险以及何时适合做这次清理。适合要给老 Maven 项目减包或应付扫描的 Java 团队，操作前应先看测试和运行时反射/SPI 是否会漏报。 | https://juejin.cn/post/7713139284078018610 |
| 15 | [从一个 Java Demo 聊聊 H2 数据库的前世今生](https://juejin.cn/post/7713026096594501683) | 陆枫Larry | 赞 0 / 藏 1 / 阅 180 | 作者用电影查询 Demo 重新认识 H2：以 JAR 依赖的形式嵌入进程、不必单独起服务。文章回顾从 Hypersonic SQL 到 H2 的线索，并对比它与 MySQL 这类独立服务的差异。适合刚接触嵌入式数据库的 Java 新手；它不是生产替代方案的评测文。 | https://juejin.cn/post/7713026096594501683 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 11 | [我测了 5 种关页上报，两种老写法一条都没发出去](https://juejin.cn/post/7713751446173777935) | kyriewen | 赞 4 / 藏 10 / 阅 404 | Chrome 155 在 10 月 16 日默认不再触发 `unload`。作者在 Chrome 158 对关页/跳转各测三种场景：`fetch + keepalive` 和 `sendBeacon` 稳定到达，不带 keepalive 的 fetch 能到但不保证，图片 GET 小包可用，同步 XHR 0/3 到达。更关键的是时机：`pagehide` 和 `visibilitychange` 会触发，`unload` 一次都没有，所以把正确的 sendBeacon 挂在 unload 上也会全灭。适合维护埋点 SDK 的前端，先改监听事件再谈配额（文中提醒 64KB 是多条请求共享）。 | https://juejin.cn/post/7713751446173777935 |
| 12 | [uni-app x 的 Signature 签名板与练字格，一个组件多端支持 App/鸿蒙/H5/小程序](https://juejin.cn/post/7713421043818184738) | 前端梦工厂 | 赞 5 / 藏 6 / 阅 425 | 介绍 uView Pro X 2.0.15 的 `ux-signature`：用 canvas 2D 统一触控坐标、撤销/清空/导出，并可选田字格、米字格、九宫格和描红。确定时导出 base64 dataURL，也可 `done()` 主动取图。适合在 uni-app x 里做签收/协议表单的人；base64 体积大约多三分之一，长签名可改 jpeg。文中带产品介绍色彩，注意与业务需求是否匹配。 | https://juejin.cn/post/7713421043818184738 |
| 13 | [切个 Tab，接口全串号了——我用 AsyncLocalStorage 一招根治](https://juejin.cn/post/7712884341616984118) | 颜进强 | 赞 2 / 藏 4 / 阅 425 | 用 ALS 解决「当前是谁/属于哪个模块」在异步链上丢失或被并发覆盖的问题。Node 用 `node:async_hooks`，浏览器用 `als-browser@1.0.1` polyfill；落地案例是请求携带页面 `moduleId`，避免切 Tab 后接口串号。作者还整理了三个常见踩坑。适合在前端或 Node 中间层传递 trace/租户/页面上下文的人，不要把它当成可以替代显式传参的万金油。 | https://juejin.cn/post/7712884341616984118 |
| 14 | [AI 生成率进了 KPI，最慌的是写代码最快的人](https://juejin.cn/post/7714530371635544064) | kyriewen | 赞 4 / 藏 2 / 阅 352 | 讨论部分团队开始按「AI 生成代码占比」考核到人（文中案例来自论坛、JD 和媒体，需自行辨别）。作者认为生码率容易自动统计，也容易被工具口径和刷数美化；写得快、爱改生成结果的人反而可能「手写比例」难看。文中对照快手等把口径改成人均有效代码行的做法，指出应考核交付与缺陷，而不是过程比例。偏评论，不是实证研究。 | https://juejin.cn/post/7714530371635544064 |
| 15 | [Vue3 + Vite 纯 SPA 的 SEO 工程化：构建期预渲染 21 个页面](https://juejin.cn/post/7712353300063043610) | hackhase | 赞 1 / 藏 6 / 阅 417 | 记录把 Vue3 + Vite 纯 SPA 在构建期预渲染成 21 个带独立 TDK、JSON-LD 和正文快照的静态页，解决 `try_files` 回首页导致的标题重复和爬虫只看到一个 HTML。作者区分预渲染与 Nginx 伪静态，强调产物是真静态文件。适合没有 SSR、但又要被搜索引擎收录的中小站点；不覆盖高度个性化的登录后页面。 | https://juejin.cn/post/7712353300063043610 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 2 | [SenseNova U1.6 Python 部署实战：从环境准备到生成第一张图](https://juejin.cn/post/7714541774019067930) | 一只牛博 | 赞 4 / 藏 0 / 阅 4160 | 作者在已部署 U1.5 的经验上，单独重跑 U1.6 的 Python 推理：确认容器可见 GPU、用官方仓库和 uv 建独立环境，网络不通时改 ModelScope 拉约 20 个文件（约 44 分钟），再跑 t2i 示例。本次记录为 Python 3.11.18、PyTorch 2.8.0+cu128，首次 2048×2048 出图约 98 秒、退出码 0。适合要在本机复现商汤 U1.6 出图的人，环境与耗时不要直接外推。 | https://juejin.cn/post/7714541774019067930 |
| 3 | [2027 年最火的 AI 项目出炉，No.1 易主！](https://juejin.cn/post/7714586518954033192) | 怕浪猫 | 赞 27 / 藏 32 / 阅 1629 | 标题按「年度关注」来写，正文统计的是 2026-01-01 至 2026-12-02 近 60 个主流 AI 仓库的新增 star。作者称数据来自 GitHub `stargazers/history` 每周增量接口，并对比 2025 年 n8n 以约 11.2 万新增登顶的结果，称今年第一名已易主。适合快速看开源关注迁移；具体名次和数字以原文图表为准，并应回仓库页复核，接口与样本选择都会影响排序。 | https://juejin.cn/post/7714586518954033192 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 4 | [JetBrains 启动自愿离职计划：AI 冲击下，Kotlin 的未来在哪里](https://juejin.cn/post/7714924176699818019) | 潜龙勿用之化骨龙 | 赞 3 / 藏 2 / 阅 208 | 评官方文 [JetBrains at 26: Our Priorities](https://blog.jetbrains.com/blog/2026/12/02/jetbrains-at-26-our-priorities/)（页面标注 December 1, 2026）：公司启动自愿离职与支持计划、缩小团队并把资源转向未来方向，同时写明将继续投入 IDE、JetBrains Air 等核心产品以及 Kotlin，并履行既有客户协议。作者由此讨论 AI 改变开发方式后 Kotlin 的位置。适合关心 IDE/语言生态的人；组织调整事实以官方公告为准，后半是个人评论。 | https://juejin.cn/post/7714924176699818019 |
| 15 | [基于Frama-C形式化测评平台构想](https://juejin.cn/post/7713879164973940786) | 虫无涯 | 赞 1 / 藏 0 / 阅 76 | 提出上层 Web 平台桥接 Frama-C 25.0（Eva / WP）及 Alt-Ergo、Z3 的构想，面向航电/军品测评的证据链和审计；源码只读，ACSL 契约外置。运行形态是 Windows 宿主加 Docker Desktop 中的 FastAPI + Celery Worker。这是架构构想而非已落地产品，适合关注形式化验证工具链的人。 | https://juejin.cn/post/7713879164973940786 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：16
- 因 `seen_urls` 跳过：104（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无（16 条新 URL 均只出现在一个标签的文章热榜）

### 来源清单

- 快照日：2026-12-04（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | Laravel Go 高性能全栈框架发布 | https://juejin.cn/post/7714567094885253135 |
| 后端 | 文章热榜 | JDK27中的结构化并发 | https://juejin.cn/post/7713781224359755812 |
| 后端 | 文章热榜 | 病毒软件是什么：病毒、蠕虫、木马到勒索软件的 8 类恶意软件辨认指南 | https://juejin.cn/post/7713173731506438198 |
| 后端 | 文章热榜 | 阿里又来一王炸，QBot 能组团干活了 | https://juejin.cn/post/7715033963223334950 |
| 后端 | 文章热榜 | Kafka夺命连环问：吞吐、丢消息、重复与Rebalance，四个问题一套机制 | https://juejin.cn/post/7714230426903625762 |
| 后端 | 文章热榜 | 简化 Maven 项目依赖：优雅去除未使用 Jar 包 | https://juejin.cn/post/7713139284078018610 |
| 后端 | 文章热榜 | 从一个 Java Demo 聊聊 H2 数据库的前世今生 | https://juejin.cn/post/7713026096594501683 |
| 前端 | 文章热榜 | 我测了 5 种关页上报，两种老写法一条都没发出去 | https://juejin.cn/post/7713751446173777935 |
| 前端 | 文章热榜 | uni-app x 的 Signature 签名板与练字格，一个组件多端支持 App/鸿蒙/H5/小程序 | https://juejin.cn/post/7713421043818184738 |
| 前端 | 文章热榜 | 切个 Tab，接口全串号了——我用 AsyncLocalStorage 一招根治 | https://juejin.cn/post/7712884341616984118 |
| 前端 | 文章热榜 | AI 生成率进了 KPI，最慌的是写代码最快的人 | https://juejin.cn/post/7714530371635544064 |
| 前端 | 文章热榜 | Vue3 + Vite 纯 SPA 的 SEO 工程化：构建期预渲染 21 个页面 | https://juejin.cn/post/7712353300063043610 |
| 人工智能 | 文章热榜 | SenseNova U1.6 Python 部署实战：从环境准备到生成第一张图 | https://juejin.cn/post/7714541774019067930 |
| 人工智能 | 文章热榜 | 2027 年最火的 AI 项目出炉，No.1 易主！ | https://juejin.cn/post/7714586518954033192 |
| 开发工具 | 文章热榜 | JetBrains 启动自愿离职计划：AI 冲击下，Kotlin 的未来在哪里 | https://juejin.cn/post/7714924176699818019 |
| 开发工具 | 文章热榜 | 基于Frama-C形式化测评平台构想 | https://juejin.cn/post/7713879164973940786 |

## 2026-12-03

### 今日总览

**一句话结论**：12 月 3 日快照的 12 条新链接全部落在文章热榜，收藏热榜四槽均无新增；主线是「升级与状态要按边界收敛」以及「同一模型下 Agent 的差距在耗时和 Token，而不只在能不能写出来」。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 12；跳过已见 108；详情失败 0 |
| 核心趋势 | 后端讨论 Spring Boot 4 模块化后必须显式引入自动配置，以及手动 ACK 挡不住业务重复执行；前端集中在少用全局 Store、Solid 组件库和懒加载/流式 TTS；人工智能与开发工具则对比 AI 时代 Code Review，以及同模型下不同 Coding Agent 的效率差 |
| 可直接关注 | [Spring Boot 4 依赖树与 Flyway 坑](https://juejin.cn/post/7714148092714876964)、[MQ 五层防重复消费](https://juejin.cn/post/7713690733777141811)、[删掉过度全局的 Zustand](https://juejin.cn/post/7713952547741384747)、[AI 时代怎么做 Code Review](https://juejin.cn/post/7714193142933340198)、[同模型四款 Coding Agent 评测](https://juejin.cn/post/7714534179580837922) |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 10 | [Spring Boot 4 把自动配置拆成 47 个模块后，我的 `dependency:tree` 翻天了：一份从排查到治理的完整实战手册](https://juejin.cn/post/7714148092714876964) | Rain的Java大神之路 | 赞 1 / 藏 7 / 阅 314 | 作者把中台项目从 Boot 3.5 升到 4.0 后，依赖树大变且服务能启动，但 Flyway 脚本没跑。文中解释 Boot 4 把原来的单体 `spring-boot-autoconfigure` 按技术域拆开，依赖期就不再引入用不到的自动配置；Web Starter 改为 `spring-boot-starter-webmvc`，Flyway/Liquibase 必须显式加对应 starter，Undertow 因不兼容 Servlet 6.1 被移除。适合正在升级 Boot 4 的 Java 后端，不要把依赖树变红直接当成项目坏了。 | https://juejin.cn/post/7714148092714876964 |
| 13 | [百炼成金！Rust 1.100.0 正式发布](https://juejin.cn/post/7713791141141889059) | RockByte | 赞 1 / 藏 2 / 阅 284 | 作者开篇写明这是迟到整理：Rust 1.100.0 已在 11 月 12 日发布。重点介绍 never 类型 `!` 终于稳定、`Infallible` 成为其别名（旧 edition 在类型推断上有破坏性变更），以及 Allocator API 的核心部分、`DropGuard` 和更安全地构造 ZST 的方式。适合想补官方发行说明的 Rust 开发者，细节仍应回看官网 release notes。 | https://juejin.cn/post/7713791141141889059 |
| 14 | [消息队列怎么保证消费不重复？](https://juejin.cn/post/7713690733777141811) | 挖掘狂人 | 赞 1 / 藏 1 / 阅 224 | 用「业务跑完、ACK 还没发出去就宕机」说明：手动 ACK 防的是消息丢失，挡不住 Broker 重投后的重复扣款。作者给出五层做法：先区分可重入与不可重入；用业务 ID、状态机和数据库唯一索引做幂等；先校验再执行再 ACK，失败限次进死信；核心与非核心消费组隔离；用拦截量和死信堆积做监控，大促时可强制全链路校验。适合支付、库存这类不可重入消费场景。 | https://juejin.cn/post/7713690733777141811 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 10 | [我把项目里的 Zustand 全删了：代码量减半，Bug 少了，性能还起飞了](https://juejin.cn/post/7713952547741384747) | 涛涛ing | 赞 3 / 藏 2 / 阅 545 | 作者接手约 5 万行 React 中后台后，发现弹窗开关、表单和 Loading 都被塞进全局 Store，勾选表格一行会触发全站闪烁。重构原则是状态共置：能放组件内的不用 Store，页面内共享用 Context + useReducer，最后 Zustand 只留登录态和主题。作者称代码量约减半、一些失焦/弹窗 Bug 消失，帧率从约 30 回到 60；同时提醒 AI 编码常会把临时状态推到全局。效果是作者项目经验，不宜直接外推。 | https://juejin.cn/post/7713952547741384747 |
| 12 | [我给我的诗写了个后台，顺手写了 一个组件库ew-solid-ui](https://juejin.cn/post/7714067225170853942) | 夕水 | 赞 7 / 藏 4 / 阅 383 | 作者先把诗歌搬到公开站，再因改字、传图都要手写 SQL 做了 Solid 后台。现有 Solid UI 多为 headless、覆盖不全，于是从 Button/Input/Modal/Table 扩成 `ew-solid-ui`：主包 84 个组件、5 套主题、中英双语，并拆出 Pro、动效、图表、后台方案和脚手架。Markdown 用 marked 切词、Solid 渲染以便替换图片预览和代码块，还做了长图裁剪和分享海报。适合关注 Solid 中后台组件生态的人。 | https://juejin.cn/post/7714067225170853942 |
| 13 | [性能优化 - Vue.js 的懒加载的优化封装](https://juejin.cn/post/7712766568035418122) | Setsuna_F_Seiei | 赞 4 / 藏 3 / 阅 444 | 说明图片和重模块不应在首屏一次性请求，优先用 IntersectionObserver 异步监听可见性，不支持时再降级为 `getBoundingClientRect` 加节流 scroll，并封装成 Vue 3 的 `v-lazy` 指令。文中提醒 `offsetTop` 只相对最近定位父节点，需要累加到文档坐标后再和视口底部比较。适合要给列表、图表做按需加载的 Vue 开发者。 | https://juejin.cn/post/7712766568035418122 |
| 14 | [流式 TTS 和普通TTS到底有什么区别？一个文档教会你！](https://juejin.cn/post/7713409818229129216) | YIAN | 赞 4 / 藏 5 / 阅 434 | 以腾讯云 WebSocket 流式 TTS 测试代码对比：普通 TTS 用 HTTP 一次提交完整文本、音频常以 Base64 返回；流式 TTS 走长连接，可分段发文本、用二进制帧追加音频，首段能更早到达。文中区分文本帧（控制 JSON）和二进制帧（原始音频字节，不能当 UTF-8 或再做 Base64 解码），并说明 `return` 只结束当前消息回调、不会关闭连接。适合做语音助手或模型播报的前端。 | https://juejin.cn/post/7713409818229129216 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 8 | [当 99% 的代码由 AI 编写，Code Review 该怎么做？](https://juejin.cn/post/7714193142933340198) | 周末程序猿 | 赞 6 / 藏 10 / 阅 814 | 对照 Google 人工评审指南和 Anthropic 内部实践：前者围绕「人的注意力稀缺」，强调拆小 CR、先看主文件、有改善即可批准；后者面对 Claude Code / Cursor 动辄上千行改动，转向自动化验证、风险分级和快速回滚，而不是逐行肉眼读完。作者引用 Anthropic 称 Claude Code 自身约 99% 代码由 Claude 编写。适合正在被 AI 生成 PR 压垮审查带宽的团队，具体内部流程仍需对照原文细节。 | https://juejin.cn/post/7714193142933340198 |
| 12 | [掘金AI用量迎来重大更新!全新AI用量](https://juejin.cn/post/7713760071533101107) | XCaptain | 赞 7 / 藏 2 / 阅 531 | 偏产品更新：介绍掘金「AI 用量」可按时间、工具和模型看 Token、预估费用和热力图，并支持打印小票；文中写明小票费用是 API 等值估算，不等于实际账单。同时提到网关接入更完整、配置卡片前置，以及 Trae 国内外额度分开展示、修复 T3 Code 安装状态误判。适合在用掘金 AI 网关的人快速了解新界面，不宜当作客观评测。 | https://juejin.cn/post/7713760071533101107 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 13 | [AI Coding Agent评测01 - 基础代码都会写，但效率和Token消耗差距巨大](https://juejin.cn/post/7714534179580837922) | CHB | 赞 2 / 藏 1 / 阅 69 | 评测日为 2026-11-27。uni-agent、Claude Code、Codex、Trae 全部固定 DeepSeek V4.1 Flash、高思考档，在同一 uniCloud 加法计算器任务上各跑两次。四者验收均为 100 分；平均耗时/请求/Token 分别为 uni-agent 313 秒 / 37 次 / 1.09M，Trae 349 秒 / 54 次 / 3.575M，Claude 411 秒 / 54 次 / 3.56M，Codex 586 秒 / 62 次 / 5.26M。作者结论是「能做出来」只是及格线，分水岭在效率和 Token。这是单一场景、单一模型的对照，不能外推到所有任务。 | https://juejin.cn/post/7714534179580837922 |
| 14 | [把 Tesseract 塞进单文件 HTML：浏览器离线 OCR 的完整技术方案](https://juejin.cn/post/7714269626565623859) | hotflyff | 赞 0 / 藏 0 / 阅 58 | 作者把 Tesseract WASM、中英语料和 worker 在构建期 base64 进单文件 HTML，实现拖图/粘贴截图的离线中英 OCR，文件从约 290KB 增至约 16.5MB。核心层做成纯函数以便 227 条 Node 单测；识别前用文件头判型、超大图先缩放或拒绝，并用 ink/colored/dark/deep 等统计决定是否做 Sauvola 增强——白底课件增强反而可能掉识别率。适合要做本地、零上传 OCR 的工具开发者。 | https://juejin.cn/post/7714269626565623859 |
| 15 | [一文搞懂 丨 嵌入式传统软件与智能软件差异、测试重点及测试方法说明](https://juejin.cn/post/7714226668317048882) | 虫无涯 | 赞 1 / 藏 1 / 阅 45 | 把嵌入式智能软件定义为「传统基座 + 数据驱动 AI 构件」：权重里的隐式逻辑不能只靠语句/分支覆盖证明正确，安全上必须把 AI 推理通道和独立传统监控/兜底通道解耦。测试要叠加数据集与 OOD、误差包络、对抗扰动、量化偏差和兜底逻辑的 MC/DC。适合做车规/军工或带模型构件的嵌入式测试，注意这是方法说明而不是某次实测报告。 | https://juejin.cn/post/7714226668317048882 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：12
- 因 `seen_urls` 跳过：108（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无。12 条新 URL 均只出现在各自标签的文章热榜
- 详情失败数：0

### 来源清单

- 快照日：2026-12-03（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | Spring Boot 4 把自动配置拆成 47 个模块后，我的 `dependency:tree` 翻天了：一份从排查到治理的完整实战手册 | https://juejin.cn/post/7714148092714876964 |
| 后端 | 文章热榜 | 百炼成金！Rust 1.100.0 正式发布 | https://juejin.cn/post/7713791141141889059 |
| 后端 | 文章热榜 | 消息队列怎么保证消费不重复？ | https://juejin.cn/post/7713690733777141811 |
| 前端 | 文章热榜 | 我把项目里的 Zustand 全删了：代码量减半，Bug 少了，性能还起飞了 | https://juejin.cn/post/7713952547741384747 |
| 前端 | 文章热榜 | 我给我的诗写了个后台，顺手写了 一个组件库ew-solid-ui | https://juejin.cn/post/7714067225170853942 |
| 前端 | 文章热榜 | 性能优化 - Vue.js 的懒加载的优化封装 | https://juejin.cn/post/7712766568035418122 |
| 前端 | 文章热榜 | 流式 TTS 和普通TTS到底有什么区别？一个文档教会你！ | https://juejin.cn/post/7713409818229129216 |
| 人工智能 | 文章热榜 | 当 99% 的代码由 AI 编写，Code Review 该怎么做？ | https://juejin.cn/post/7714193142933340198 |
| 人工智能 | 文章热榜 | 掘金AI用量迎来重大更新!全新AI用量 | https://juejin.cn/post/7713760071533101107 |
| 开发工具 | 文章热榜 | AI Coding Agent评测01 - 基础代码都会写，但效率和Token消耗差距巨大 | https://juejin.cn/post/7714534179580837922 |
| 开发工具 | 文章热榜 | 把 Tesseract 塞进单文件 HTML：浏览器离线 OCR 的完整技术方案 | https://juejin.cn/post/7714269626565623859 |
| 开发工具 | 文章热榜 | 一文搞懂 丨 嵌入式传统软件与智能软件差异、测试重点及测试方法说明 | https://juejin.cn/post/7714226668317048882 |

## 2026-12-02

### 今日总览

**一句话结论**：12 月 2 日快照的 17 条新链接里，后端和前端仍是工程实战占多数，人工智能侧则把焦点放在「先写规格再让 AI 写代码」和「禁止手写 SQL 才能可信取数」；收藏热榜本轮只有前端 1 条新文。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 17；跳过已见 103；详情失败 0 |
| 核心趋势 | Agent 相关新文不再停在「会调用工具」，而是强调 Skill 沉淀、OpenSpec 规格驱动，以及取数管道里的禁令与审计；前端同时出现 jQuery 适用边界、Electron 内存和设计稿 MCP 的务实讨论 |
| 可直接关注 | [用 Skill 沉淀 Java 审查规范](https://juejin.cn/post/7712304085466136576)、[Gemini `/learn` 固化习惯](https://juejin.cn/post/7713952547741138987)、[禁止手写 SQL 的取数红线](https://juejin.cn/post/7713184448233160744)、[OpenSpec 规格驱动开发](https://juejin.cn/post/7713045905700995123)、[Cursor 接蓝湖 MCP 的踩坑](https://juejin.cn/post/7688644921475924010) |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 10 | [Redis中的10种高级用法，直接起飞](https://juejin.cn/post/7714031904496451635) | 苏三说技术 | 赞 6 / 藏 7 / 阅 241 | 从「Redis 不只是缓存」切入，用布隆过滤器讲解缓存穿透：判断「不在」一定准、判断「在」可能误判，且通常不支持删除。后文还覆盖更多高级用法，适合需要把 Redis 用到限流、去重和可靠性场景的 Java 后端，注意这是用法合集而不是源码精读。 | https://juejin.cn/post/7714031904496451635 |
| 11 | [Nginx 可观测性与工程化：指标、告警与发布回滚演练](https://juejin.cn/post/7712438711713136674) | 知行砚 | 赞 0 / 藏 6 / 阅 269 | 《Nginx 从入门到精通》第 14 篇。用网关 + Prometheus + Grafana 把指标拉起来，再串一条「渲染配置 → `nginx -t` → reload → 探活 → 失败回滚」流水线，目标是错误配置进不了线，进去也能约 30 秒退回。数字基于 nginx 1.30.6 实测，适合已经会跑 Nginx、要补发布安全感的同学。 | https://juejin.cn/post/7712438711713136674 |
| 12 | [这 6 个 Gemini 命令，真给我用爽了](https://juejin.cn/post/7713952547741138987) | cxuanAI | 赞 1 / 藏 2 / 阅 257 | 作者在 Gemini 完成后看到 `/learn` 提示，试过后它把图床习惯写入全局 GEMINI.md，并生成绘图和写作风格 Skill，新会话执行 `/skills reload` 即可加载。文中对比了 ChatGPT、Claude Code 与 Gemini 在「记住习惯」上的差异，适合正在把个人工作流固化进 CLI 的人。 | https://juejin.cn/post/7713952547741138987 |
| 13 | [别再重复解释了：用 Skill 让 Claude 记住你的规范](https://juejin.cn/post/7712304085466136576) | 海尔智慧家技术平台 | 赞 0 / 藏 3 / 阅 262 | 从 Java 代码审查每次都要重讲线程安全、SQL 注入、幂等性等痛点出发，介绍把规范打包成 Claude Code Skill、按场景自动加载。文中区分了 Skill、Prompt 模板和 MCP：Skill 实现成本低，却能自动触发并携带参考文档。适合想把团队审查清单沉淀下来的后端。 | https://juejin.cn/post/7712304085466136576 |
| 14 | [async 里混进一行同步代码：事件循环卡死 4 秒，我写了个探针把它抓出来](https://juejin.cn/post/7711997358733115407) | Wellijohn | 赞 1 / 藏 2 / 阅 191 | 用约 20 行事件循环延迟探针，定位到 async 路径里混入同步逻辑后出现约 4 秒卡死。适合 Python 服务排障：先看事件循环是否被阻塞，再查是哪一行同步调用造成的，而不是一上来加机器。 | https://juejin.cn/post/7711997358733115407 |
| 15 | [别再背概念了：中台不是大数仓，湖仓一体也不是“湖+仓”](https://juejin.cn/post/7713926178718875667) | Rain的Java大神之路 | 赞 2 / 藏 3 / 阅 134 | 用电商下单链路区分数据库、数据湖、数仓、湖仓一体和数据中台：MySQL 保事务，对象存储留原始日志，仓提供指标，Iceberg/Hudi/Paimon 做一份可 Upsert 的表，中台则对外提供统一指标与 API。后文还谈到小文件、CDC 和 Schema 演进，适合面试和平台选型，不是某一家产品手册。 | https://juejin.cn/post/7713926178718875667 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 6 | [2026 年了，jQuery 真的该死了吗？](https://juejin.cn/post/7713867505236508706) | ErpanOmer | 赞 3 / 藏 5 / 阅 713 | 以 Shopify 主题改版为例：在服务端渲染、轻交互、无构建流程且由非专业人员维护时，作者选择 jQuery 而不是 React，理由是体积、双份渲染和维护成本。文中也给出多版本冲突、XSS 以及状态变复杂后应换框架的边界，适合做技术选型而不是立场站队。 | https://juejin.cn/post/7713867505236508706 |
| 11 | [【Electron 实战】把桌面端空载内存从 500MB 压到 163MB](https://juejin.cn/post/7713443332769005622) | GogoStudio | 赞 5 / 藏 8 / 阅 425 | 本地 AI 桌面端在多 WebView 下空载曾到约 480–550MB。作者用延迟挂载、后台约 10 分钟休眠回收，再配合 esbuild 把主进程 `main.cjs` 从 483KB 减到 295.7KB，空载总内存降到 163.3MB。环境是 macOS + Electron 35.7.5，思路可迁移到同类多 WebView 应用。 | https://juejin.cn/post/7713443332769005622 |
| 12 | [CopyCraft 字帖工坊：React + Electron 做一个全平台本地字帖生成器](https://juejin.cn/post/7712373269949841408) | niyongsheng | 赞 3 / 藏 9 / 阅 418 | 开源字帖生成器，24 类字帖、45 个模板，支持姓名笔顺、拼音、古诗和数学，本地生成并可导出 PDF/Word，Web 与三端桌面共用 React 渲染层。项目约 2 万行代码（MIT），在线体验见文内链接。偏完整产品复盘，不是框架教程。 | https://juejin.cn/post/7712373269949841408 |
| 13 | [栗子前端技术周刊第 156 期 - jQuery 4.1、TanStack Query v6 路线图...](https://juejin.cn/post/7713411599427502121) | 晓得迷路了 | 赞 4 / 藏 1 / 阅 410 | 汇总 2026-11-23 至 11-29 的前端资讯：jQuery 4.1 与 3.8（3.x 计划中的最后功能版）修复了可能导致页面卡死的选择器问题；TanStack Query 公布 v6 路线图。阅读时按周刊覆盖区间理解，不宜当成 12-02 当日发布。 | https://juejin.cn/post/7713411599427502121 |
| 14 | [搜“张三”把备注也带出来了？不用加高级筛选，如何让一个搜索框实现「选项直达」](https://juejin.cn/post/7712284408648777763) | 我叫黑大帅 | 赞 1 / 藏 3 / 阅 402 | 针对后台列表「包含即命中」的噪音，提出在一个搜索框里做分类直达：用统一数据结构抽象字段类型，避免为每个业务页写死「负责人」「审批人」。适合要在简洁界面和精准筛选之间折中的中后台前端。 | https://juejin.cn/post/7712284408648777763 |
| 15 | [async/await 和 Promise 到底怎么选？](https://juejin.cn/post/7711798594807037979) | htzyl206 | 赞 0 / 藏 5 / 阅 418 | 强调 async/await 是 Promise 语法糖，真正差别是错误从「层层传递的值」变成控制流；同时指出 `try/catch` 能抓住的范围比直觉更小。结论在 Node 22/24/26 与 Chrome 152 上实测一致，适合把日常写法里的隐蔽陷阱过一遍。 | https://juejin.cn/post/7711798594807037979 |

#### 收藏热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 14 | [我把 Cursor 接到了蓝湖上，设计师再也不用追着我问"还原了吗"](https://juejin.cn/post/7688644921475924010) | CopyCode | 赞 52 / 藏 83 / 阅 5530 | 记录用第三方蓝湖 MCP 让 Cursor 读取设计稿生成 Vue 3 + SCSS 代码的流程和坑：包选型、Cookie 过期、样式方案不一致、模型幻觉。作者明确这些 MCP 不是蓝湖官方产品，Cookie 不要进 git，离「一键还原」仍有距离。适合已在用设计协作工具、想接 AI 还原的前端。 | https://juejin.cn/post/7688644921475924010 |

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 9 | [为什么国产大模型进步放缓了？](https://juejin.cn/post/7713004894899470390) | 大模型真好玩 | 赞 2 / 藏 2 / 阅 650 | 以 11 月 16 日发布的 Qwen4-Max 为切口，对照官方「编程、办公及长程任务」宣传与社区「和 3.8 Preview 差别不大」的反馈，讨论数据、蒸馏和算力约束下的增速放缓。属个人评述，数据截止早于快照日，不宜当成 12-02 的实时评测。 | https://juejin.cn/post/7713004894899470390 |
| 13 | [让 Agent 别猜：一条禁止手写 SQL 的红线，撑起 23 万次可信取数](https://juejin.cn/post/7713184448233160744) | Cosolar | 赞 5 / 藏 4 / 阅 407 | 复盘淘天直播技术团队的取数实践：指标和维度必须经语义层核验，再由受控 DSL2SQL 生成、只读执行，Agent 和用户都不能直接写 SQL。累计约 23 万次调用、服务 190 多个用户。核心观点是可靠性来自「不许做什么」和完整可回放产物链。适合做数据 Agent 的团队。 | https://juejin.cn/post/7713184448233160744 |
| 14 | [技术总结\|OpenSpec 实战：如何先写规格，再让 AI 写代码](https://juejin.cn/post/7713045905700995123) | 周末程序猿 | 赞 4 / 藏 3 / 阅 458 | 介绍 OpenSpec：在仓库里用 `openspec/specs/` 和 `changes/` 保存规格与在途变更，配合 CLI 和 skills，让人和 AI 对着同一份 Markdown 工作。实践来自 SimpleBase 仓库（截至 2026-11-27 的规格与变更统计）。它不是代码生成器，也不接管 IDE。 | https://juejin.cn/post/7713045905700995123 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 15 | [中文路径让 MySQL 起不来：Failed to find valid data directory 与 Illegal byte sequence](https://juejin.cn/post/7713004894899781686) | stormsha | 赞 0 / 藏 1 / 阅 122 | 毕业设计绿色包放在含中文的 Windows 路径下，MySQL 8.0.28 报找不到数据目录；挪到纯 ASCII 路径后正常。作者用四个对照实验说明：`my.ini`、数据目录和 InnoDB 扫目录会分别报三种看起来不相干的错，根因都是路径编码。Windows 上数据目录和配置路径应保持纯 ASCII。 | https://juejin.cn/post/7713004894899781686 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：17
- 因 `seen_urls` 跳过：103
- 同文多标签/双榜出现：无（17 条均只出现在一个标签×榜单槽位）
- 详情失败：0

### 来源清单

- 快照日：2026-12-02（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | Redis中的10种高级用法，直接起飞 | https://juejin.cn/post/7714031904496451635 |
| 后端 | 文章热榜 | Nginx 可观测性与工程化：指标、告警与发布回滚演练 | https://juejin.cn/post/7712438711713136674 |
| 后端 | 文章热榜 | 这 6 个 Gemini 命令，真给我用爽了 | https://juejin.cn/post/7713952547741138987 |
| 后端 | 文章热榜 | 别再重复解释了：用 Skill 让 Claude 记住你的规范 | https://juejin.cn/post/7712304085466136576 |
| 后端 | 文章热榜 | async 里混进一行同步代码：事件循环卡死 4 秒，我写了个探针把它抓出来 | https://juejin.cn/post/7711997358733115407 |
| 后端 | 文章热榜 | 别再背概念了：中台不是大数仓，湖仓一体也不是“湖+仓” | https://juejin.cn/post/7713926178718875667 |
| 前端 | 文章热榜 | 2026 年了，jQuery 真的该死了吗？ | https://juejin.cn/post/7713867505236508706 |
| 前端 | 文章热榜 | 【Electron 实战】把桌面端空载内存从 500MB 压到 163MB | https://juejin.cn/post/7713443332769005622 |
| 前端 | 文章热榜 | CopyCraft 字帖工坊：React + Electron 做一个全平台本地字帖生成器 | https://juejin.cn/post/7712373269949841408 |
| 前端 | 文章热榜 | 栗子前端技术周刊第 156 期 | https://juejin.cn/post/7713411599427502121 |
| 前端 | 文章热榜 | 搜“张三”把备注也带出来了？ | https://juejin.cn/post/7712284408648777763 |
| 前端 | 文章热榜 | async/await 和 Promise 到底怎么选？ | https://juejin.cn/post/7711798594807037979 |
| 前端 | 收藏热榜 | 我把 Cursor 接到了蓝湖上 | https://juejin.cn/post/7688644921475924010 |
| 人工智能 | 文章热榜 | 为什么国产大模型进步放缓了？ | https://juejin.cn/post/7713004894899470390 |
| 人工智能 | 文章热榜 | 让 Agent 别猜：一条禁止手写 SQL 的红线 | https://juejin.cn/post/7713184448233160744 |
| 人工智能 | 文章热榜 | OpenSpec 实战：如何先写规格，再让 AI 写代码 | https://juejin.cn/post/7713045905700995123 |
| 开发工具 | 文章热榜 | 中文路径让 MySQL 起不来 | https://juejin.cn/post/7713004894899781686 |

## 2026-12-01

### 今日总览

**一句话结论**：12 月 1 日快照的 18 条新链接全部来自文章热榜，主线是把 Agent 从「会写代码」推进到「能看见界面、能跨工具接力、还能被单独评测」；收藏热榜本轮没有未见于 `seen_urls` 的新链接。

| 维度 | 本日结论 |
| --- | --- |
| 检索范围 | 文章热榜 + 收藏热榜 × 后端/前端/人工智能/开发工具 |
| 榜单规模 | 每槽最多 15 条；列表总条数 120；去重后新 URL 18；跳过已见 102；详情失败 0 |
| 核心趋势 | 后端和前端都在讨论把多个编码 Agent 放进同一工作流（微信 Computer Use、单窗口多 Agent 接力）；人工智能侧则出现一批可核对的实测和调研（Harness 榜、ffmpeg-skill 对照实验、国产模型四口径、T3 Code 用量）；开发工具侧补充真机验证和 OSINT/文件格式这类「Agent 还做不了、人得会用」的缺口 |
| 可直接关注 | [Harness 是什么](https://juejin.cn/post/7713421043817349154) 与 [Harness benchmark 现状](https://juejin.cn/post/7712786049819377664)；[ffmpeg-skill 装与不装对照](https://juejin.cn/post/7712450008260493347)；[Chrome DevTools MCP 查前端 bug](https://juejin.cn/post/7713201438893948969)；[前端单测该删什么](https://juejin.cn/post/7713524581605654591) |

### 后端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 4 | [绝了，WorkBuddy 可以打通微信了](https://juejin.cn/post/7713751446173106191) | cxuanAI | 赞 10 / 藏 2 / 阅 529 | 介绍 WorkBuddy 仍处 beta 的「电脑应用操控」（Computer Use，本质是 skill，命令为 `/workbuddy-computer-use`）。可模拟点击操作原生微信聊天和小程序，并支持拉黑不允许操控的应用。作者强调最稳妥的打法是只读巡检：把常用会话拆成独立窗口放在后台，让 Agent 整理待办 Markdown，发送前再由人确认。 | https://juejin.cn/post/7713751446173106191 |
| 13 | [🔥🔥都 2026 年底了，你还没搞懂 Harness 到底是什么？](https://juejin.cn/post/7713421043817349154) | Sailing | 赞 4 / 藏 7 / 阅 347 | 把 Agent 写成 `LLM + Harness Engineering`：模型决定聪明程度，外壳决定能不能稳定把事做完。文章区分外壳工程、提示词工程和上下文工程，强调循环、工具权限、状态恢复和校验不该再塞进一段提示词里。适合把「会聊天的 Agent」升级成可运行系统时建立共同词汇。 | https://juejin.cn/post/7713421043817349154 |
| 14 | [DTO、VO、PO 到底要不要拆？这场 Java 分层之争，今天一次讲透](https://juejin.cn/post/7713201438894899241) | Rain的Java大神之路 | 赞 6 / 藏 8 / 阅 221 | 从代码评审里直接把 `UserPO` 返回前端、密码和逻辑删除位泄漏讲起，按 PO/DO/DTO/VO 的职责、变动频率和典型注解拆分层。结论不是「永远拆」或「永远不拆」，而是按敏感字段、跨层聚合和前端展示变化来决定；适合面试和存量 Java 项目对齐分层语言。 | https://juejin.cn/post/7713201438894899241 |

#### 收藏热榜

本槽无新增。

### 前端

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 7 | [受够了当人肉传话筒：我把这 9 个 Agent 塞进了同一个聊天框](https://juejin.cn/post/7713808848939270171) | 不一样的少年_ | 赞 15 / 藏 14 / 阅 598 | 作者团队自研 Agent 控制台，把 Plan（任务窗口）、Agent（本机执行器）和 Model 分成三层。左边同一聊天框可在 Codex、Claude Code 等之间切换，右边方案正文自动跟着更新，避免来回复制交接文档。示例是登录跳转需求：Codex 出技术初稿，切到 Claude 推敲业务边界，再切回 Codex 确认测试。注意「换 Agent」不等于「换模型」。 | https://juejin.cn/post/7713808848939270171 |
| 11 | [我发布了自己的个人小程序（诉述洞）](https://juejin.cn/post/7713108672315097139) | 滑动变滚动的蜗牛 | 赞 5 / 藏 3 / 阅 451 | 前端作者用 AI 全栈做出「诉述洞」小程序：向认识的人发起诉求，只有双方互相有诉求才通知对方，否则仅自己可见。文章偏产品与个人副业复盘，技术细节有限，可作 AI 辅助独立开发的案例，而不是框架教程。 | https://juejin.cn/post/7713108672315097139 |
| 13 | [前端到底要不要写单元测试？](https://juejin.cn/post/7713524581605654591) | ErpanOmer | 赞 5 / 藏 7 / 阅 476 | 团队在覆盖率门禁下堆到 2300+ 用例后，删掉 1800 多个，观察半年线上缺陷几乎不变。复盘 312 次 CI 失败：86.9% 是改测试适配新实现，真正拦住 bug 的只有 19 次，且 17 次集中在金额、权限和时区。UI/Hooks/交互用例一年拦住的真实缺陷为 0。结论不是取消测试，而是把预算留给高价值纯函数，并先用数据而不是覆盖率做删除决策。 | https://juejin.cn/post/7713524581605654591 |
| 15 | [性能优化 - 列表分页查询的优化](https://juejin.cn/post/7712765229256163379) | Setsuna_F_Seiei | 赞 1 / 藏 4 / 阅 493 | 针对后台列表页的三类慢点分别处理：按 method/url/params 缓存分页结果并取消重复请求，详情改一条后做单条刷新而不是整页重拉，以及把 `total` 计算从每次翻页里拆出去。示例基于 Vue 3 + axios + Express，缓存 key、竞态和失效范围的思路可迁移到其他栈。 | https://juejin.cn/post/7712765229256163379 |

#### 收藏热榜

本槽无新增。

### 人工智能

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 6 | [Agent Harness 也有 benchmark：评分榜与评测工作台现状](https://juejin.cn/post/7712786049819377664) | 掘金安东尼 | 赞 6 / 藏 1 / 阅 534 | 梳理给 harness（脚手架）单独打分的四类评测：固定模型只换外壳、跨 scaffold 看方差、榜单保留 harness 字段、以及 Skills/Stamina 等子系统。引用 Harness-Bench 中 NanoBot 76.2 对 OpenClaw 52.4 的分差，以及 harness 方差约为模型 7.8 倍、可能造成排名反转。数据截至 2026-11-20，不同榜不能直接换算。 | https://juejin.cn/post/7712786049819377664 |
| 9 | [周涨星 3,229 的 ffmpeg-skill 实测：4 模型装与不装各跑 96 次](https://juejin.cn/post/7712450008260493347) | ZzT | 赞 2 / 藏 2 / 阅 571 | 对 ffmpeg-skill v4.16.0 做离线对照：Claude Code 2.1.332 与 Codex CLI 0.172.0 共 4 个模型，8 个剪辑任务，装与不装各 96 次。装 skill 通过 88/96，不装 95/96；装 skill 的 8 次失败都是本机缺字幕滤镜时如实报失败，「声称做完但不合格」为 0。说明热门 skill 的官方成绩单（仅 Claude、无空白对照）不能直接外推，接入前要自己跑对照。 | https://juejin.cn/post/7712450008260493347 |
| 10 | [我在地图上放了一个Q版自己，把旅行照变成了vlog](https://juejin.cn/post/7713563942736379954) | 程序员晓凡 | 赞 5 / 藏 1 / 阅 453 | 介绍 GitHub skill `travel-vlog`：按照片 GPS 自动排机位，让 Q 版形象沿真实路线走并生成地图 vlog。依赖 uv、ffmpeg、Chromium，并需要配置高德 Web 服务。偏上手教程，安装体量和网络环境是主要门槛。 | https://juejin.cn/post/7713563942736379954 |
| 11 | [国产大模型排行调研：四张榜单，四个头部名单](https://juejin.cn/post/7713307070553571368) | 掘金安东尼 | 赞 3 / 藏 1 / 阅 468 | 截至 2026-11-29 的四口径对照：SuperCLUE 中文综合是千问与 Kimi 领跑；Arena 综合榜国产仍处中游，但开源榜前列被国产占据；OpenRouter 调用量中国模型连续 30 周第一、DeepSeek 单款份额很高；而代码任务支出榜由 Claude 领跑，流量榜和花钱榜几乎不重叠。结论是单一榜单回答不了「谁最强」。 | https://juejin.cn/post/7713307070553571368 |
| 12 | [T3 Code 用量、口碑与同类产品：开源 Agent 控制台的头部之争](https://juejin.cn/post/7712807993284640803) | 掘金安东尼 | 赞 3 / 藏 0 / 阅 451 | T3 Code 不训练模型、也不自带 Agent，只做多 Agent 的线程、worktree、PR 和手机端调度。数据显示它在该细分 star 领先，但 npm 体量只是 Codex/Claude Code 的千分之一量级。作者建议可以跟进个人工作台，但先关遥测、不开 `--lan`，并把 Paradev、Emdash 留作备选。数据抓取于 2026-11-27。 | https://juejin.cn/post/7712807993284640803 |
| 13 | [别再截图贴报错了，让 AI 自己打开 Chrome 查 bug](https://juejin.cn/post/7713201438893948969) | BruceVan | 赞 5 / 藏 2 / 阅 400 | MCP 实测系列第一篇：用 Google Chrome DevTools MCP 1.14.0（`npx -y chrome-devtools-mcp@latest`，默认 33 个工具，无需 API Key）让 Agent 自己读控制台、网络和性能 Trace。与 Playwright MCP 的分工是：后者擅长点按走流程，前者更像「一双眼睛」查为什么坏、为什么慢。作者用虚构结算页演示查「优惠券一直加载中」。 | https://juejin.cn/post/7713201438893948969 |
| 14 | [2026年11月18日：32GB 内存能跑起来的本地模型性能排序](https://juejin.cn/post/7712783067996536872) | 掘金安东尼 | 赞 3 / 藏 1 / 阅 438 | 面向 32GB 统一内存机器的本地模型盘点，结论偏 Qwen3.8-27B 综合最稳，Gemma 4 31B IT 部分基准更好但量化损失更大，Qwen3.6-35B-A3B 在长上下文推理上突出。标题和数据截止于 11-18，阅读时需按发布日理解，不宜当成 12-01 的实时榜。 | https://juejin.cn/post/7712783067996536872 |
| 15 | [2026 流程图与架构图工具选型对比：draw.io、ProcessOn、Mermaid、Excalidraw、Archify 分别适合谁？](https://juejin.cn/post/7712514434610446387) | 也无风雨也雾晴 | 赞 2 / 藏 8 / 阅 445 | 作者是 Archify 维护者，文中已披露利益关系。把五款工具按场景分工：拖拽、在线协作、文本生成图、手绘草稿，以及让 Coding Agent 输出类型化结构、由本地引擎排版成交互 HTML。适合按工作流选型，而不是只看功能清单。 | https://juejin.cn/post/7712514434610446387 |

#### 收藏热榜

本槽无新增。

### 开发工具

#### 文章热榜

| 排名 | 标题 | 作者 | 热度/互动 | 内容摘要 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 10 | [一天一个开源项目（第264篇）：Sherlock —— 输入一个用户名，并发排查几百个网站上有没有这个账号的 OSINT 工具](https://juejin.cn/post/7713068061784080434) | 冬奇Lab | 赞 1 / 藏 2 / 阅 120 | 介绍 Sherlock：按用户名并发检索数百个站点是否存在账号。核心代码很小，真正庞大的是 `data.json` 站点清单；并讲解存在性判定、并发、WAF 识别和误报局限。文中明确提醒只在合法、授权范围内使用，不要用于跟踪骚扰。 | https://juejin.cn/post/7713068061784080434 |
| 11 | [杀疯了！agent-device帮AI操控应用，多端验证本地也能跑](https://juejin.cn/post/7713421043818790946) | 狂师 | 赞 0 / 藏 0 / 阅 104 | 介绍开源项目 `agent-device`：给 Claude Code、Codex、Cursor 等提供设备层，让 Agent 在 iOS/Android 模拟器或真机上自己安装、点击并回传截图。它不靠截图找按钮，而是读 accessibility tree，输出带编号的元素清单再按编号操作，以降低 token 和点偏问题。适合补上「代码绿了但界面没验」的断口。 | https://juejin.cn/post/7713421043818790946 |
| 15 | [设备数据采集中的 XPS 文件：它是什么，以及如何正确打开](https://juejin.cn/post/7713803038373576713) | 修己xj | 赞 1 / 藏 2 / 阅 77 | 从电子拉力机导出 `.xps` 报告讲起：XPS 是基于 XML 的 OPC/ZIP 包，和 PDF 不是一种格式，所以 Acrobat 等打不开并不等于文件损坏。作者实测推荐用轻量的 SumatraPDF 查看，并补充 Windows 自带阅读器等备选。 | https://juejin.cn/post/7713803038373576713 |

#### 收藏热榜

本槽无新增。

### 跨榜重复与去重说明

- 本轮新摘要 URL 数：18
- 因 `seen_urls` 跳过：102（只给数量；不要把已见文再展开成表行）
- 同文多标签/双榜出现：无。18 条新 URL 均只出现在各自标签的文章热榜；收藏热榜 4 个槽位全部为已见链接。

### 来源清单

- 快照日：2026-12-01（Asia/Shanghai）
- 页面：https://juejin.cn/hot/articles 、 https://juejin.cn/hot/collected-articles
- 抓取：`tools/juejin_hot_fetch.py` → `_staging_latest.json`

| 标签 | 榜单 | 标题 | 链接 |
| --- | --- | --- | --- |
| 后端 | 文章热榜 | 绝了，WorkBuddy 可以打通微信了 | https://juejin.cn/post/7713751446173106191 |
| 后端 | 文章热榜 | 🔥🔥都 2026 年底了，你还没搞懂 Harness 到底是什么？ | https://juejin.cn/post/7713421043817349154 |
| 后端 | 文章热榜 | DTO、VO、PO 到底要不要拆？这场 Java 分层之争，今天一次讲透 | https://juejin.cn/post/7713201438894899241 |
| 前端 | 文章热榜 | 受够了当人肉传话筒：我把这 9 个 Agent 塞进了同一个聊天框 | https://juejin.cn/post/7713808848939270171 |
| 前端 | 文章热榜 | 我发布了自己的个人小程序（诉述洞） | https://juejin.cn/post/7713108672315097139 |
| 前端 | 文章热榜 | 前端到底要不要写单元测试？ | https://juejin.cn/post/7713524581605654591 |
| 前端 | 文章热榜 | 性能优化 - 列表分页查询的优化 | https://juejin.cn/post/7712765229256163379 |
| 人工智能 | 文章热榜 | Agent Harness 也有 benchmark：评分榜与评测工作台现状 | https://juejin.cn/post/7712786049819377664 |
| 人工智能 | 文章热榜 | 周涨星 3,229 的 ffmpeg-skill 实测：4 模型装与不装各跑 96 次 | https://juejin.cn/post/7712450008260493347 |
| 人工智能 | 文章热榜 | 我在地图上放了一个Q版自己，把旅行照变成了vlog | https://juejin.cn/post/7713563942736379954 |
| 人工智能 | 文章热榜 | 国产大模型排行调研：四张榜单，四个头部名单 | https://juejin.cn/post/7713307070553571368 |
| 人工智能 | 文章热榜 | T3 Code 用量、口碑与同类产品：开源 Agent 控制台的头部之争 | https://juejin.cn/post/7712807993284640803 |
| 人工智能 | 文章热榜 | 别再截图贴报错了，让 AI 自己打开 Chrome 查 bug | https://juejin.cn/post/7713201438893948969 |
| 人工智能 | 文章热榜 | 2026年11月18日：32GB 内存能跑起来的本地模型性能排序 | https://juejin.cn/post/7712783067996536872 |
| 人工智能 | 文章热榜 | 2026 流程图与架构图工具选型对比：draw.io、ProcessOn、Mermaid、Excalidraw、Archify 分别适合谁？ | https://juejin.cn/post/7712514434610446387 |
| 开发工具 | 文章热榜 | 一天一个开源项目（第264篇）：Sherlock —— 输入一个用户名，并发排查几百个网站上有没有这个账号的 OSINT 工具 | https://juejin.cn/post/7713068061784080434 |
| 开发工具 | 文章热榜 | 杀疯了！agent-device帮AI操控应用，多端验证本地也能跑 | https://juejin.cn/post/7713421043818790946 |
| 开发工具 | 文章热榜 | 设备数据采集中的 XPS 文件：它是什么，以及如何正确打开 | https://juejin.cn/post/7713803038373576713 |
