# Rust AI Agent 从 0 到 1 学习计划 V3

> **计划名称：** Rust AI Agent Engineering  
> **版本：** V3（统一学习路线）  
> **制定日期：** 2026-12-24  
> **计划周期：** 24 周 / 48 课  
> **建议投入：** 每周 10–15 小时  
> **主要语言：** Rust  
> **核心方向：** LLM 应用工程、Agent Runtime、AI Infrastructure  
> **贯穿式学习项目：** Rust Personal Agent  
> **后续独立业务项目：** 在完成基础路线后，再结合实际业务单独规划，不预先绑定公司项目。

---

## 目录

1. [计划定位与学习目标](#1-计划定位与学习目标)
2. [学习原则与工程约束](#2-学习原则与工程约束)
3. [技术栈与依赖管理](#3-技术栈与依赖管理)
4. [24 周整体路线](#4-24-周整体路线)
5. [48 课详细大纲](#5-48-课详细大纲)
6. [贯穿式项目：Rust Personal Agent](#6-贯穿式项目rust-personal-agent)
7. [Cargo Workspace 与 Multi-Crate 规范](#7-cargo-workspace-与-multi-crate-规范)
8. [课程教学与作业规范](#8-课程教学与作业规范)
9. [阶段验收标准](#9-阶段验收标准)
10. [学习时间与推进机制](#10-学习时间与推进机制)
11. [既有学习进度衔接](#11-既有学习进度衔接)
12. [课程结束后的业务项目与职业应用](#12-课程结束后的业务项目与职业应用)
13. [暂不纳入主线的内容](#13-暂不纳入主线的内容)
14. [官方参考资料](#14-官方参考资料)

---

## 1. 计划定位与学习目标

### 1.1 计划定位

本计划不是某个 Agent 框架的 API 教程，也不是以快速拼出一个聊天 Demo 为目标。学习重点是从协议、数据结构、异步执行、工具调用和状态管理等基础开始，逐步掌握 Agent 系统的设计与工程实现。

**核心目标：使用 Rust 独立设计、实现、测试和部署一套结构清晰、可扩展、可观察、可控的 AI Agent 系统。**

本路线以 Rust 为主语言，以 Tokio 和 Hyper 为基础设施主线，先自主实现核心 Runtime，再学习和比较成熟的 Agent 框架。

### 1.2 完成学习后应具备的能力

1. 理解 LLM、Token、上下文、Prompt、结构化输出和模型 API 的基本机制。
2. 使用 Rust 和 Hyper 实现模型 API Client，处理 HTTP、HTTPS、普通响应、流式输出、超时和异常。
3. 自主实现 Model Provider 抽象、Function Calling、Tool System、Agent Loop 和 Agent Runtime。
4. 理解 Tokio 的 Future、Task、Runtime、Channel、并发控制和取消机制。
5. 设计 Context Builder、Agent State、Session、Conversation History 和 Memory。
6. 实现文档加载、文本切分、Embedding、向量检索和 RAG。
7. 开发和集成 MCP Server / Client，将 MCP 工具接入统一 Tool System。
8. 实现 Workflow、人工审批、任务恢复，并理解 Multi-Agent 的适用场景和代价。
9. 掌握 Agent 安全、权限控制、测试评估、可观测性、服务化和部署。
10. 能够阅读、使用和评估 Rust Agent 框架（例如 Rig），理解框架封装的抽象及其设计取舍。

### 1.3 学习范围

本计划主要聚焦：

- LLM Application Engineering
- Rust Async / Network Programming
- Agent Runtime / Tool Runtime
- Context / State / Memory
- Embedding / RAG
- MCP / Workflow
- Agent Security / Evaluation / Observability
- HTTP Service / Deployment

**本计划不以模型训练、深度学习算法研究或 GPU 算子开发为目标。**

---

## 2. 学习原则与工程约束

### 2.1 教学原则

1. **原理优先：** 先理解协议、数据结构和运行机制，再使用高层库或框架。
2. **先自主实现，再研究框架：** 先实现简化版 Agent Runtime，再学习 Rig 等框架的抽象、实现和取舍。
3. **贯穿式项目：** 各阶段在同一个 Rust Personal Agent Workspace 上迭代，不为每节课创建互不相关的 Demo。
4. **基础优先：** 重点理解 Rust、异步运行时、HTTP、工具执行和系统可靠性，不追逐框架数量。
5. **渐进式复杂度：** 先单 Agent、串行工具执行，再引入并发、持久化、RAG、MCP、Workflow 和 Multi-Agent。
6. **工程实践优先：** 代码必须考虑错误处理、测试、边界、依赖方向和可维护性。
7. **避免过度设计：** 只在职责边界稳定、依赖需要隔离或具备独立复用价值时拆分 Crate。
8. **逐课推进：** 每次只展开一课；当前课完成并验收后，再进入下一课。
9. **不过度深挖：** 对主线所需原理讲透，对非关键底层细节以理解定位和使用边界为主。
10. **可调整但不随意改线：** 发现技术选型或架构问题时，先说明问题、影响和替代方案，再决定是否更新版本。

### 2.2 已确定的技术与架构决策

| 主题 | 约定 |
|---|---|
| 主语言 | Rust |
| 异步运行时 | Tokio |
| HTTP 主线 | Hyper 1.x 及其生态组件 |
| HTTP Client | 基于 Hyper 自主实现，不使用 Reqwest |
| HTTPS | 优先评估 hyper-rustls |
| 工程组织 | Cargo Workspace + 多 Crate |
| Runtime 架构 | Agent Core 与具体基础设施解耦，通过必要的 Trait / Port 交互 |
| Tool System | 本地工具与 MCP 工具采用统一内部 Tool 接口 |
| 工具执行 | Tool Registry 与 Tool Executor 分离 |
| 状态与记忆 | Context、Agent State、Conversation History、Memory 分开设计 |
| Agent 框架 | 先自主实现 Runtime，再研究 Rig 并进行对比 |
| 项目方式 | 一个贯穿式 Rust Personal Agent，按课程逐步增加能力 |
| 业务场景 | 使用通用个人知识和工具场景；不预先绑定公司真实项目 |

### 2.3 Hyper 是 HTTP 主线

HTTP Client / Server 学习与实现以 Hyper 生态为主，主要涉及：

- `hyper`
- `hyper-util`
- `hyper-rustls`
- `http`
- `http-body-util`
- `bytes`
- `futures-util`
- `tokio`

后期可以使用 Axum 构建应用服务，但需要理解 Axum 与 Hyper、Tower、Tokio 的关系。使用 Axum 不改变 Hyper 作为 HTTP 主线的决定。

### 2.4 不使用 Reqwest

不直接使用 Reqwest，也不接受第三方依赖通过默认 Feature 或传输后端无意间引入 Reqwest。

每次新增依赖、启用 Feature 或接入 SDK 时，都应检查依赖树：

```bash
cargo tree -i reqwest
cargo tree -e features -i reqwest
cargo tree
```

如果发现 Reqwest 依赖路径，必须定位引入它的 Crate / Feature，再评估：

1. 是否能够关闭不需要的默认 Feature；
2. 是否可以使用通用传输接口并自行实现 Hyper Adapter；
3. 是否有更符合约束的替代依赖。

不能为了开发方便而忽略这项约束。尤其在引入 Qdrant、MCP 等客户端 SDK 时，需要审查其传输实现和 Feature。

---

## 3. 技术栈与依赖管理

技术按优先级分为：

- **P0：核心必学。** 构建主线系统必须掌握。
- **P1：重点实践。** 在阶段项目中实际使用。
- **P2：了解或对比。** 理解定位，按项目需求选择性实践。

### 3.1 Rust 与基础设施

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| Tokio | 异步运行时、任务调度、同步原语 | P0 |
| Hyper | HTTP Client / Server 核心 | P0 |
| hyper-util | Hyper Client、连接管理和 Runtime 适配 | P0 |
| hyper-rustls | HTTPS / TLS | P0 |
| http | Request、Response、StatusCode 等类型 | P0 |
| http-body-util | HTTP Body 处理 | P0 |
| bytes | 网络字节缓冲 | P0 |
| futures-util | Future / Stream 辅助 | P0 |
| Serde / serde_json | 数据序列化与 JSON 处理 | P0 |
| thiserror | 库级、模块级错误类型 | P0 |
| anyhow | 应用层错误上下文 | P0 |
| tracing / tracing-subscriber | 结构化日志与 Span | P0 |
| tokio-util | CancellationToken 等异步辅助能力 | P1 |
| uuid | Session ID、Run ID、Tool Call ID | P1 |
| chrono | 日期时间处理 | P1 |
| clap | CLI 参数解析 | P1 |
| dotenvy | 本地环境变量加载 | P1 |
| secrecy | 敏感信息包装和暴露控制 | P1 |

### 3.2 LLM 与 Agent 核心

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| Rust Trait | Provider、Tool、Store 等抽象 | P0 |
| Pin<Box<dyn Future>> / BoxFuture | 异步 Trait Object 动态分发 | P0 |
| async-trait | 异步 Trait 宏式方案，对比学习 | P1 |
| schemars | 从 Rust 类型生成 JSON Schema | P0 |
| jsonschema | 工具参数 JSON Schema 校验 | P1 |
| Rig Core | 学习 Agent 框架设计与抽象 | P2 |

模型 API Client 先基于 Hyper 自主实现。不同模型供应商通过内部 Provider Trait 适配，避免某一家 SDK 成为 Agent Core 的架构依赖。

### 3.3 数据存储与 RAG

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| SQLx | 异步数据库访问 | P0 |
| SQLite | 初期会话、任务和记忆存储 | P0 |
| FastEmbed | 本地 Embedding / Rerank 实践 | P1 |
| Qdrant | 向量数据库 | P1 |
| qdrant-client | Qdrant Rust 客户端 | P1 |
| Tokenizer 工具 | Token 计数和上下文预算 | P1 |
| 文档解析库 | Markdown、文本及后续 PDF 等文档处理 | P1 |
| PostgreSQL | 更完整部署场景下的关系型数据库 | P2 |
| Redis | 缓存、队列和分布式协调扩展 | P2 |

具体 Tokenizer 和文档解析 Crate 在对应课程开始前，根据模型兼容性、维护状态、许可证和 Feature 依赖再选定，不提前锁死。

### 3.4 MCP、服务化与可观测性

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| rmcp | MCP Server / Client SDK | P1 |
| Axum | Agent HTTP 服务与 API | P1 |
| Tower | Service 与 Middleware 抽象 | P1 |
| tower-http | HTTP 中间件 | P1 |
| OpenTelemetry | 分布式可观测性标准 | P2 |
| tracing-opentelemetry | tracing 与 OpenTelemetry 集成 | P2 |
| Docker | 应用打包与部署 | P1 |

MCP 的 HTTP Transport 需要检查底层客户端实现，优先使用通用传输接口或自定义 Hyper Adapter，不启用 Reqwest Backend。

### 3.5 版本与 Feature 管理原则

不在 24 周总大纲中固定所有依赖的 Patch 版本。每门课开始前应：

1. 查看 Crate 当前稳定版本和官方文档；
2. 核验 Rust MSRV、Feature 和传递依赖；
3. 说明选择该依赖的理由；
4. 将 Workspace 依赖集中管理；
5. 正式项目提交 `Cargo.lock`；
6. 依赖升级后重新运行格式、编译、测试和依赖审查。

---

## 4. 24 周整体路线

| 阶段 | 周期 | 课程 | 核心目标 | 阶段成果 |
|---|---:|---:|---|---|
| 1. LLM 与 Rust 异步网络基础 | 第 1–3 周 | 01–06 | LLM 消息、Tokio、Hyper、HTTPS、SSE | LLM CLI Client |
| 2. Agent Runtime 与 Tool System | 第 4–8 周 | 07–16 | Provider、Function Calling、Tool、Agent Loop | Agent Runtime v1 |
| 3. Context、State 与 Memory | 第 9–12 周 | 17–24 | Context、Session、持久化、Memory | Persistent Agent |
| 4. Embedding 与 RAG | 第 13–16 周 | 25–32 | 文档处理、Embedding、向量检索、RAG | Personal Knowledge Agent |
| 5. Workflow、MCP 与 Multi-Agent | 第 17–20 周 | 33–40 | Planning、Workflow、MCP、Agent 协作 | MCP-enabled Agent |
| 6. 工程化与综合实践 | 第 21–24 周 | 41–48 | 安全、可观测性、测试、服务化、部署 | Rust Personal Agent |

每周安排两课，每周约 10–15 小时。课程难度较高时可延长，不以赶进度为目的。

---

## 5. 48 课详细大纲

## 阶段一：LLM 与 Rust 异步网络基础（第 1–3 周）

**阶段目标：** 建立 LLM 应用基本认知，掌握 Rust 异步运行机制与 HTTP 网络基础，完成自己的模型客户端。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 01 | AI、LLM、Agent 基础认知 | AI / ML / DL / LLM；普通 LLM 应用、Workflow、Agent 的区别；Model、Tool、Context、State、Memory、Runtime | 概念图与场景分析 |
| 02 | Token、Context、Prompt 与消息机制 | Tokenization、Context Window、Token Budget；消息角色；工具调用消息；Provider-neutral 模型 | 内部消息模型与 Serde 测试 |
| 03 | Rust Future、Poll、Waker、Send、Sync | Future 状态机；Pin 基础；Executor 与 Waker；Send / Sync；`'static` | Future 与并发实验 |
| 04 | Tokio Runtime、Task、Channel 与调度 | Multi-thread / Current-thread；spawn / join! / select!；mpsc / oneshot / watch；Semaphore；优雅关闭 | Tokio 异步任务实验与 Workspace 起步 |
| 05 | HTTP 协议、Hyper 1.x 与 Body | HTTP Request / Response；Method / Header / Status；Body / Frame；HTTP/1.1 基础；Hyper Server | Hyper HTTP Lab |
| 06 | Hyper Client、HTTPS、SSE 与 LLM API | Connector、TLS、超时、连接管理；Body 增量读取；SSE 解析；模型 API DTO | LLM CLI Client |

### 阶段一项目：LLM CLI Client

实现一个终端 AI 对话程序，至少支持：

- 配置模型服务地址、模型名称和 API Key；
- 使用 Hyper 发送 HTTP 请求；
- 内部消息模型与 Provider DTO 分离；
- 解析普通模型响应；
- 支持 SSE 流式输出和增量解析；
- 正确处理 HTTP 状态码、网络错误、超时和模型 API 错误；
- API Key 不写入日志、错误输出或 Git 仓库。

建议阶段结束时形成的工程结构：

```text
rust-ai-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── agent-domain/       # 基础消息、ID、公共错误等
│   ├── llm-core/           # Provider 抽象、请求响应模型
│   ├── llm-hyper/          # Hyper HTTP / HTTPS 实现
│   └── sse-codec/          # 与 Provider 无关的 SSE 增量解析
├── apps/
│   ├── agent-cli/          # CLI 入口
│   └── http-lab/            # 本地 HTTP 实验服务
└── docs/
```

`token-counter` 等实验程序可视课程需要增加，但不强制单独建 Crate；若只是短小实验，可放在已有工具应用或测试中。

## 阶段二：Agent Runtime 与 Tool System（第 4–8 周）

**阶段目标：** 不依赖高层 Agent 框架，自主实现 Provider 抽象、统一工具接口、注册中心、执行器和 Agent Loop。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 07 | Provider 抽象与模型消息设计 | Trait、统一请求响应模型、Provider Adapter、错误模型 | `ModelProvider` Trait |
| 08 | Function Calling 协议与生命周期 | Tool Call、调用 ID、参数与结果关联、协议差异 | Tool Call 解析器 |
| 09 | Tool Definition 与 JSON Schema | Tool 名称、描述、参数结构、Schema 生成和校验 | Tool Definition / Schema |
| 10 | Tool Trait 与异步动态分发 | async Trait 的限制、BoxFuture、动态分发、对象安全 | 统一异步 Tool 接口 |
| 11 | Tool Registry 工具注册中心 | 工具注册、发现、命名冲突、共享所有权 | Tool Registry |
| 12 | Tool Executor 执行引擎 | 参数解析、Schema 校验、执行、输出和错误映射 | Tool Executor |
| 13 | Tool Policy 与执行权限 | 工具白名单、参数约束、危险操作确认、策略边界 | 基础 Tool Policy |
| 14 | Agent Loop 从零实现 | 模型请求、工具调用、结果回传、终止条件、最大轮次 | Agent Runtime v1 |
| 15 | Tool 错误、超时、取消与重试 | 错误分类、超时、CancellationToken、幂等性与重试边界 | 可靠性控制 |
| 16 | 多工具并发执行与结果映射 | JoinSet、Semaphore、并发上限、调用 ID 关联、部分失败 | 并发 Tool Executor |

### 阶段二项目：Agent Runtime v1

实现一个可以根据用户任务调用 LLM、自主决定是否使用工具，并把工具结果反馈给模型继续执行的 Agent。

最低要求：

- Model Provider Trait；
- 统一消息和工具调用内部模型；
- Tool Definition 与 JSON Schema；
- 支持异步动态分发的 Tool Trait；
- Tool Registry 与 Tool Executor 分离；
- 至少实现计算器、日期时间、文本处理等本地工具；
- Agent Loop 支持多轮工具调用；
- 限制最大执行轮次；
- 支持超时、取消、错误返回和基本日志；
- 第一版先串行执行，再完成并发工具执行增强；
- 正确处理多个 Tool Call ID 与结果映射。

## 阶段三：Context、State 与 Memory（第 9–12 周）

**阶段目标：** 让 Agent 从一次性请求程序变为能够管理会话和任务状态的持续运行系统。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 17 | Context Builder 架构设计 | System Prompt、历史消息、工具定义、检索结果的组装 | Context Builder |
| 18 | Token Budget 与上下文裁剪 | Token 预算、消息优先级、截断与摘要策略 | Token Budget Manager |
| 19 | Agent State 与 Run 生命周期 | Run ID、状态机、步骤记录、终止状态 | Agent State Manager |
| 20 | Session 与对话历史持久化 | SQLx、SQLite、迁移、事务、会话与消息关联 | Conversation Store |
| 21 | Memory 架构与数据模型 | Memory 与 History 的边界、记忆类型和生命周期 | Memory 抽象 |
| 22 | Memory 写入、检索与管理 | 写入、查询、更新、删除、元数据 | Memory Store |
| 23 | 记忆压缩、摘要与检索策略 | 摘要、去重、重要性、过期与冲突处理 | Memory Manager |
| 24 | 状态恢复、持久化测试与集成 | 持久化边界、崩溃恢复、测试数据库、集成 | Persistent Agent |

### 关键概念边界

| 概念 | 主要职责 | 典型生命周期 |
|---|---|---|
| Context | 决定本轮发给模型的信息，由 Context Builder 组装 | 每轮请求重新构建 |
| Agent State | 保存当前 Run 的执行状态，例如轮次、待执行调用、工具结果和终止状态 | 一次或多次任务执行 |
| Conversation History | 保存用户、助手及工具之间的历史消息 | 会话生命周期 |
| Memory | 保存跨轮次或跨任务可复用的信息 | 长期 |

这些模块可以协作，但不能混成一个“大上下文对象”。状态与会话的持久化通过抽象接口完成，SQLite / SQLx 实现放在基础设施 Adapter Crate。

## 阶段四：Embedding 与 RAG（第 13–16 周）

**阶段目标：** 理解知识增强生成完整链路，使用 Rust 实现个人知识检索能力。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 25 | Embedding 原理、向量表示与相似度 | 向量表示、维度、相似度、模型与索引兼容性 | 向量基础实验 |
| 26 | 文档加载、清洗与 Chunking | 文档解析、元数据、切片大小、重叠窗口 | Document Pipeline |
| 27 | 本地 Embedding 与 FastEmbed | Embedding Provider 抽象、批量推理、错误处理 | Embedding Adapter |
| 28 | Qdrant 架构与向量数据库操作 | Collection、Point、Payload、索引与过滤 | Vector Store Adapter |
| 29 | Top-K 检索、过滤与相似度策略 | Top-K、阈值、Metadata Filter、召回率 | Retriever |
| 30 | 混合检索、Query 改写与 Rerank | BM25、Vector Search、Hybrid Search、Rerank | 检索优化实验 |
| 31 | RAG Pipeline 与 Agent 集成 | 检索、上下文组装、引用、拒答与 Agent Tool | Knowledge Agent |
| 32 | RAG 评估与结果溯源 | 测试集、检索指标、答案依据、回归评估 | RAG Evaluation |

### 阶段四项目：Personal Knowledge Agent

至少支持：

- 文档加载、清洗和切分；
- Embedding 生成；
- 向量索引和检索；
- 检索结果的元数据过滤；
- RAG 问答与来源引用；
- Agent 通过统一 Tool 接口使用知识检索；
- 建立小型评估数据集，比较不同切片或检索策略。

项目资料采用个人笔记、自行编写的文档或合法公开资料，不使用未授权的公司内部资料。

## 阶段五：Workflow、MCP 与 Multi-Agent（第 17–20 周）

**阶段目标：** 掌握复杂任务编排、标准化工具接入和多 Agent 协作的设计边界。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 33 | ReAct、Planning 与任务分解 | 观察、思考、行动、结果反馈；任务计划与限制 | 简单 Planner |
| 34 | Workflow 架构与执行引擎 | DAG / 步骤模型、状态流转、条件分支 | Workflow Runtime |
| 35 | Human-in-the-Loop 与任务恢复 | 人工确认、暂停、恢复、审批记录 | Human Approval 节点 |
| 36 | MCP 协议、JSON-RPC 与生命周期 | 协议角色、初始化、能力协商、传输和生命周期 | MCP 协议实验 |
| 37 | MCP Server 开发 | 工具暴露、参数 Schema、STDIO / HTTP 传输概念 | 自定义 MCP Server |
| 38 | MCP Client 开发 | Server 连接、工具发现、调用和结果处理 | MCP Client |
| 39 | MCP Tool Adapter 集成 | 将 MCP 工具适配为内部统一 Tool 接口 | MCP Tool Adapter |
| 40 | Multi-Agent、Handoff 与 Rig 对比 | 角色分工、上下文边界、协作成本、框架比较 | 简单 Agent 协作实验 |

### 阶段五项目：MCP-enabled Agent

至少支持：

- 自己开发一个 MCP Server；
- 自己开发或集成 MCP Client；
- 理解并实践适用的 MCP 传输方式，例如 STDIO 和 Streamable HTTP；
- MCP 工具通过 `McpToolAdapter` 实现内部统一 Tool 接口；
- Agent Runtime 不直接依赖 rmcp 的内部类型；
- 支持工具发现、调用和结果转换；
- 实现一个基础 Workflow；
- 实现人工确认或审批节点；
- 完成一次简单 Agent 委派协作实验。

**设计原则：** 统一接口不意味着统一底层执行方式。本地 Rust 工具可以直接调用函数，MCP 工具通过 MCP Client 执行；二者在 Runtime 中共享 Definition、Invocation、Output 和 Error 模型。

Multi-Agent 不默认优于 Single-Agent。只有当职责隔离、任务分工或独立上下文确实带来收益时，才增加多 Agent；同时评估额外模型成本、通信开销、状态协调和失败恢复复杂度。

## 阶段六：工程化与综合实践（第 21–24 周）

**阶段目标：** 将 Agent 从实验程序提升为可测试、可观察、可控和可部署的服务，并完成整体架构复盘。

| 课程 | 课程名称 | 核心内容 | 实践成果 |
|---:|---|---|---|
| 41 | Agent 安全与 Prompt Injection | 输入信任边界、间接注入、数据与指令分离 | 风险分析与防护清单 |
| 42 | Tool Policy、权限与执行隔离 | 工具白名单、授权、危险操作确认、执行隔离概念 | 安全执行策略 |
| 43 | tracing、日志与调用链追踪 | Span、Run / Tool Call 关联、敏感信息脱敏 | Observability 模块 |
| 44 | 单元测试、集成测试与效果评估 | Mock Provider、Mock Tool、测试数据集、回归测试 | 自动化测试体系 |
| 45 | Hyper、Axum、Tower 与 Agent HTTP API | 路由、状态、错误响应、SSE、Middleware | Agent Server |
| 46 | 后台任务、可靠性与性能优化 | 后台执行、超时、取消、限流、Graceful Shutdown | 可靠后台执行 |
| 47 | Docker、配置、安全部署与优雅关闭 | 容器化、配置管理、密钥管理、部署检查 | 可部署版本 |
| 48 | 综合系统集成、架构评审与复盘 | 依赖图、架构决策、测试覆盖、性能与已知限制 | Rust Personal Agent 完整交付 |

### 阶段六最终验收

最终项目至少应具备：

- 多轮对话与模型 Provider 抽象；
- 普通和流式模型响应；
- Agent Loop 与统一 Tool System；
- 工具参数校验、策略控制、超时和取消；
- Context、Run State、会话历史和 Memory；
- 基础文档检索与 RAG；
- MCP 工具接入；
- 一个基础 Workflow 和人工确认节点；
- HTTP API 和流式接口；
- 结构化日志、执行 Trace 和测试；
- Docker 部署与 Graceful Shutdown；
- README、架构图、依赖说明、测试报告和已知限制。

项目不要求每一项达到大型生产系统规模，但关键路径必须由自己实现、能够解释，并有测试或演示验证。

---

## 6. 贯穿式项目：Rust Personal Agent

### 6.1 项目定位

Rust Personal Agent 是一套用于学习和工程实践的个人智能助手。项目重点是构建 Agent 系统的关键基础能力，而不是提前模拟某个公司的企业知识库产品。

### 6.2 项目能力演进

```text
LLM CLI Client
    ↓
Agent Runtime v1
    ↓
Persistent Agent
    ↓
Personal Knowledge Agent
    ↓
MCP-enabled Agent
    ↓
Agent Server
    ↓
Rust Personal Agent 完整交付
```

### 6.3 目标架构

```text
Applications
  ├── agent-cli
  └── agent-server
         |
         v
Agent Runtime / Agent Core
  ├── Agent Loop
  ├── Context Builder
  ├── State Manager
  ├── Tool Registry
  ├── Tool Executor
  └── Workflow Engine
         |
         +---- Core Ports / Traits
                 |
                 +---- ModelProvider
                 |       └── llm-hyper (Hyper Adapter)
                 |
                 +---- ConversationStore / StateStore
                 |       └── storage-sqlite (SQLx Adapter)
                 |
                 +---- Tool
                 |       ├── Local Tool Adapter
                 |       └── MCP Tool Adapter
                 |
                 +---- EmbeddingProvider
                 |       └── embedding-fastembed
                 |
                 +---- VectorStore
                         └── vector-qdrant
```

### 6.4 项目边界

- 先完成单 Agent 和核心执行链路，不一开始建设复杂多 Agent 集群。
- 先使用 SQLite，只有需求明确时再引入 PostgreSQL 或 Redis。
- 不从零实现向量数据库；重点学习检索链路和 Adapter 设计。
- 不训练大语言模型；通过 Provider 接口接入外部模型服务。
- 不把公司内部文档、代码、数据或未公开业务信息放入个人仓库。

---

## 7. Cargo Workspace 与 Multi-Crate 规范

### 7.1 工程组织原则

1. 一个 Cargo Workspace 管理相关项目成员。
2. Library Crate 负责可复用能力和领域模块；Binary Crate 负责应用入口、配置加载和依赖组装。
3. Core / Domain 定义领域模型和必要抽象，不直接依赖具体基础设施。
4. Adapter Crate 实现 Core 定义的接口，并封装外部库或协议。
5. 避免循环依赖；公共类型放在职责明确的底层 Crate。
6. 不因每个文件、小函数或普通内部模块创建独立 Crate。
7. 每个 Crate 应有明确的 `lib.rs` 公共 API、错误类型和测试范围。
8. 每次新增 Crate，都说明拆分原因、职责边界、依赖方向和测试范围。
9. `main.rs` 主要负责配置加载、依赖组装和启动，不堆放业务实现。
10. 课程代码持续集成到同一个 Workspace，而不是为每节课新建互不相关的单体项目。

### 7.2 目标 Workspace 结构

下面是随课程逐步演进后的目标结构，不要求第一周全部创建：

```text
rust-ai-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── agent-domain/          # 公共领域类型、消息、ID、错误等
│   ├── llm-core/              # ModelProvider 抽象和统一消息模型
│   ├── llm-hyper/             # Hyper 模型客户端适配器
│   ├── tool-core/             # Tool Trait、Definition、Invocation、Output
│   ├── tool-runtime/          # Registry、Executor、Policy
│   ├── agent-runtime/         # Agent Loop、Context、State 编排
│   ├── storage-core/          # Store 抽象
│   ├── storage-sqlite/        # SQLx + SQLite 实现
│   ├── memory-core/           # Memory 抽象和管理逻辑
│   ├── rag-core/              # 文档处理、切分和检索编排
│   ├── embedding-fastembed/   # FastEmbed 适配器
│   ├── vector-qdrant/         # Qdrant 适配器
│   ├── mcp-adapter/           # MCP Client / Server 与 Tool 适配
│   ├── workflow/              # 工作流、审批和恢复
│   └── observability/         # 日志、事件和 Trace 公共能力
├── apps/
│   ├── agent-cli/             # CLI 应用入口
│   └── agent-server/          # HTTP 服务入口
├── migrations/
├── tests/
└── docs/
    ├── architecture/
    └── decisions/
```

### 7.3 按阶段渐进建立 Crate

| 阶段 | 逐步建立的 Crate / 应用 |
|---|---|
| 阶段一 | `agent-domain`、`llm-core`、`llm-hyper`、`sse-codec`、`agent-cli`、`http-lab` |
| 阶段二 | `tool-core`、`tool-runtime`、`agent-runtime` |
| 阶段三 | `storage-core`、`storage-sqlite`、`memory-core` |
| 阶段四 | `rag-core`、`embedding-fastembed`、`vector-qdrant` |
| 阶段五 | `mcp-adapter`、`workflow` |
| 阶段六 | `agent-server`、`observability`，并进行整体验收与重构 |

必要时可以合并职责过小的 Crate，或调整创建顺序。目录是架构目标，不是不可更改的模板。

### 7.4 依赖方向示意

```text
apps/*
  ├── agent-runtime
  ├── llm-hyper
  ├── storage-sqlite
  ├── embedding-fastembed
  ├── vector-qdrant
  └── mcp-adapter

agent-runtime
  ├── agent-domain
  ├── llm-core
  ├── tool-core
  ├── tool-runtime
  ├── storage-core
  └── memory-core

llm-hyper       -> llm-core
storage-sqlite  -> storage-core
embedding-*     -> rag / embedding ports
vector-qdrant   -> vector store ports
mcp-adapter     -> tool-core + MCP SDK
```

核心目标是依赖方向清晰，避免 Agent Core 被具体网络、数据库和模型供应商 SDK 绑定。

---

## 8. 课程教学与作业规范

### 8.1 每课固定教学结构

每一课按照以下结构组织：

1. **学习目标：** 本课需要掌握的概念与能力。
2. **前置知识：** 列出必要背景，避免隐含跳步。
3. **问题背景：** 说明要解决的工程问题及其使用场景。
4. **原理讲解：** 解释机制、协议、数据结构和架构取舍。
5. **库与 API 学习：** 说明 Crate 定位、选择理由、核心 API 和 Feature。
6. **实现分析：** 必要时分析关键源码或关键设计，不为阅读源码而阅读源码。
7. **架构设计：** 明确模块边界、依赖方向和数据流。
8. **Rust 实战：** 在现有 Multi-Crate Workspace 中增加或完善功能。
9. **项目集成：** 将本课成果合并到贯穿式项目。
10. **课后作业：** 包含编码、设计、测试或调试任务。
11. **面试知识：** 整理本课相关的典型技术问题。
12. **验收复盘：** 检查概念、代码、测试和架构边界。

### 8.2 代码质量要求

每课代码实践应做到：

- 提供完整 Workspace / Crate 结构；
- 明确每个 Crate 的职责；
- 给出能够编译运行的完整代码，不只提供关键片段；
- 提供必要注释、错误处理和测试；
- 说明运行命令、配置方式和预期结果；
- 不泄露 API Key、Token、密码或其他敏感信息；
- 对复杂方案说明设计理由及可替代方案。

### 8.3 每课常用质量检查

```bash
cargo fmt --all -- --check
cargo check --workspace
cargo test --workspace
cargo clippy --workspace --all-targets
cargo tree
cargo tree -i reqwest
```

如果某条命令因当前项目尚未启用相关 Feature 或目标而不适用，应按当前 Workspace 调整，不为通过命令而无理由启用所有 Feature。

### 8.4 作业验收方式

- 先检查功能是否正确，再检查边界情况。
- 检查异步任务是否可能泄漏、死锁或无法退出。
- 检查错误是否被正确分类和传播。
- 检查 Crate 依赖方向是否合理。
- 对关键逻辑补充单元测试和集成测试。
- 要求能够解释关键代码，而不是只提交能够运行的结果。

---

## 9. 阶段验收标准

每阶段从四个方面验收：原理理解、独立实现、工程质量、技术表达。

| 阶段 | 原理理解 | 独立实现 | 阶段成果 |
|---|---|---|---|
| 1 | 能解释 LLM 消息机制、Future / Runtime、HTTP / Body / SSE | 能基于 Hyper 实现客户端 | LLM CLI Client |
| 2 | 能解释 Provider、Tool、Registry、Executor 和 Agent Loop 的边界 | 能自主实现工具调用 Agent | Agent Runtime v1 |
| 3 | 能区分 Context、State、History、Memory | 能完成持久化和状态管理 | Persistent Agent |
| 4 | 能解释 Embedding、Chunking、检索和 RAG 评估 | 能完成基本知识检索并接入 Agent | Personal Knowledge Agent |
| 5 | 能解释 Workflow、MCP 生命周期和 Multi-Agent 取舍 | 能完成 MCP 工具接入与审批流程 | MCP-enabled Agent |
| 6 | 能说明安全、测试、服务化和可靠性设计 | 能完成测试、部署和架构复盘 | Rust Personal Agent |

### 9.1 阶段通过标准

**原理理解：** 不看讲义，能够用自己的话说明核心机制、数据流和设计取舍。  
**独立实现：** 能在现有 Workspace 中独立实现核心功能，并定位常见错误。  
**工程质量：** 有测试、错误处理、日志和基本边界处理。  
**技术表达：** 能讲清楚为什么这样设计，以及方案的局限和替代方案。

不要求每课都达到高级水平，但阶段结束时应完成对应验收。未通过的知识点安排针对性补课，不必整阶段推倒重来。

---

## 10. 学习时间与推进机制

### 10.1 每周时间安排

建议每周投入 10–15 小时：

| 活动 | 每周建议时间 |
|---|---:|
| 课程学习与原理理解 | 3–4 小时 |
| 编码实践与作业 | 4–6 小时 |
| 项目集成、调试和测试 | 2–3 小时 |
| 复盘与技术表达 | 1–2 小时 |

### 10.2 每周推进流程

1. 学习本周第一课，完成必要实验；
2. 完成第一课作业和检查；
3. 学习本周第二课；
4. 完成第二课作业并集成到 Workspace；
5. 进行周复盘，整理问题、设计决策和未完成项；
6. 只有当前阶段关键能力达到验收标准，才推进高复杂度内容。

### 10.3 进度管理原则

- 课程按 48 课编号，便于跨会话继续。
- 每次只生成当前需要学习的一课，不一次性生成后续所有讲义。
- 已经掌握的课程可以通过代码和概念验收，不必重复学习。
- 如果工作繁忙，允许降低推进速度；不以连续打卡为目标。
- 不额外同时开启多个 Agent 框架学习项目。
- 新技术只有在当前课程确实需要时才引入。

---

## 11. 既有学习进度衔接

本计划整合之前的“指定 AI 学习计划”和“AI Agent 学习计划”中的学习目标、既有实践与工程约束。V3 是后续统一基线，但不代表已有学习内容全部作废。

### 11.1 已有内容的处理方式

| 既有学习内容 | V3 对应位置 | 衔接方式 |
|---|---|---|
| AI、LLM、Agent 基础认知 | 第 01 课 | 对照课程目标验收，已掌握则不重复 |
| Token、上下文和消息模型 | 第 02 课 | 检查消息模型设计与 Serde 实践 |
| Tokio Multi-thread / Current-thread 对比 | 第 03–04 课 | 作为已有实验材料，补齐 Future / Poll 等底层理解 |
| Bounded MPSC 任务调度器 | 第 04、15–16 课 | 保留既有作业，复核队列背压、Worker、Semaphore、关闭流程 |
| Hyper HTTP Server / Client | 第 05–06 课 | 对照 Hyper 1.x 和 Body / Frame 机制检查 |
| SSE 与模型流式响应 | 第 06 课 | 检查增量解析、事件边界、错误和结束标记处理 |

### 11.2 进度恢复规则

开始正式推进 V3 时，先做一次进度盘点：

1. 阅读已有第 01、02 课的教材和作业；
2. 检查已经完成的 Tokio / Hyper 代码；
3. 将每项知识标记为“已通过 / 需要补强 / 未开始”；
4. 从第一个未通过的课程或知识点继续；
5. 不因 V3 版本更新而重新完成所有旧作业。

**当前进度不是由课程编号推断，而以实际代码、作业和理解验收为准。**

---

## 12. 课程结束后的业务项目与职业应用

### 12.1 两阶段策略

本计划将基础能力建设与企业实际业务项目分开，不提前把学习项目包装成公司业务项目。

**第一阶段：24 周基础能力建设**

- 主线：Rust、Tokio、Hyper、Agent Runtime、Tool System、Memory、RAG、MCP、Workflow 和工程化；
- 项目：Rust Personal Agent；
- 目标：具备独立设计和实现 Agent 系统关键模块的能力。

**第二阶段：企业实际业务项目**

完成基础路线后，再根据公司实际的知识库、智能问答或 Agent 业务，选择一个真实、明确且能够参与的模块：

1. 了解实际业务需求和系统架构；
2. 明确自己能够真实承担的职责；
3. 分析现有方案和技术问题；
4. 设计模块方案并完成实现；
5. 参与测试、部署和运行反馈；
6. 记录本人负责的工作、技术难点、方案取舍和可验证结果。

### 12.2 简历叙事原则

未来简历可以形成以下结构：

- **工作经历：** 如实描述国企软件开发工作，重点写本人实际负责的 Vue + TypeScript 业务模块；
- **个人技术项目：** Rust Personal Agent，展示 Rust、Agent Runtime、Tool System、Memory、RAG、MCP 和工程化能力；
- **企业 AI 业务项目：** 只有在实际参与后，才将本人真实负责的模块、技术方案和成果写入工作经历或项目经历。

公司确实存在知识库和 AI Agent 业务，可以作为理解行业场景、识别后续参与机会的背景，但不能将其他团队的成果写成本人工作经历。个人项目不得使用未授权的公司代码、文档、数据或未公开业务资料。

### 12.3 职业目标

课程完成后，可根据实际能力和项目成果重点关注：

- Rust 后端 / 系统工程师；
- Agent Runtime / Agent Platform 工程师；
- AI 应用后端工程师；
- AI Infrastructure 相关研发岗位。

Vue + TypeScript 的既有工作经验仍然是职业资产，可在需要全栈或 AI 产品研发的岗位中发挥作用。

---

## 13. 暂不纳入主线的内容

为避免学习范围持续膨胀，以下主题暂时不作为必修：

- 从零训练大语言模型或大规模微调工程；
- CUDA Kernel、GPU 算子和底层推理引擎优化；
- 从零实现向量数据库或完整搜索引擎；
- 一开始就搭建复杂分布式 Agent 集群；
- 为了覆盖生态而逐个学习大量 Agent 框架；
- 在没有明确需求前引入多个数据库、消息队列和基础设施；
- 一开始就实现完整操作系统级沙箱；
- 为了简历关键词而学习与主线无关的技术。

上述内容可以在主线项目稳定后，根据实际项目需求扩展。

---

## 14. 官方参考资料

学习时优先查阅对应版本的官方文档、规范和 API 文档：

### Rust 与异步

- The Rust Programming Language：https://doc.rust-lang.org/book/
- The Cargo Book：https://doc.rust-lang.org/cargo/
- Tokio：https://tokio.rs/
- Tokio API：https://docs.rs/tokio/

### HTTP 与序列化

- Hyper：https://hyper.rs/
- Hyper API：https://docs.rs/hyper/
- hyper-util：https://docs.rs/hyper-util/
- hyper-rustls：https://docs.rs/hyper-rustls/
- Serde：https://serde.rs/
- http-body-util：https://docs.rs/http-body-util/

### 数据与 RAG

- SQLx：https://docs.rs/sqlx/
- Qdrant Documentation：https://qdrant.tech/documentation/
- Qdrant Rust Client：https://docs.rs/qdrant-client/
- FastEmbed：https://github.com/Anush008/fastembed-rs

### MCP、服务化与框架

- Model Context Protocol：https://modelcontextprotocol.io/
- rmcp：https://github.com/modelcontextprotocol/rust-sdk
- Axum：https://docs.rs/axum/
- Tower：https://docs.rs/tower/
- Rig：https://docs.rig.rs/

---

## 版本维护记录

| 版本 | 日期 | 说明 |
|---|---|---|
| V1 | — | 初始学习路线及分阶段课程实践 |
| V2 | 2026-12-20 | 统一 Hyper、禁用 Reqwest、Multi-Crate、Runtime 解耦等架构约束；形成 16 周 48 课大纲 |
| V3 | 2026-12-24 | 扩展为 24 周 48 课；增加基础学习和工程实践缓冲；整合既有 Tokio / Hyper 学习进度；明确 Personal Agent 与后续企业业务项目分离 |

---

**文档结束｜Rust AI Agent Learning Plan V3**
