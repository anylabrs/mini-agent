# Rust AI Agent 从 0 到 1 学习大纲 V2

> **项目名称：** Rust AI Agent Engineering  
> **目标：** 从 LLM 应用开发出发，使用 Rust 构建可扩展、可测试、可部署的 AI Agent 系统。  
> **计划周期：** 16 周、48 课  
> **建议投入：** 每周 10～15 小时  
> **主要开发语言：** Rust  
> **文档状态：** V2 学习路线与架构决策基线

---

## 目录

- [1. 学习目标与原则](#1-学习目标与原则)
- [2. 已确定的架构决策](#2-已确定的架构决策)
- [3. 技术栈规划](#3-技术栈规划)
- [4. 六阶段、48 课完整大纲](#4-六阶段48-课完整大纲)
- [5. 核心架构设计](#5-核心架构设计)
- [6. Multi-Crate 工程规范](#6-multi-crate-工程规范)
- [7. 贯穿式项目规划](#7-贯穿式项目规划)
- [8. 每课教学与作业规范](#8-每课教学与作业规范)
- [9. 阶段验收标准](#9-阶段验收标准)
- [10. 依赖管理与技术选型约束](#10-依赖管理与技术选型约束)
- [11. 暂不纳入主线的内容](#11-暂不纳入主线的内容)
- [12. 后续执行规则](#12-后续执行规则)

---

## 1. 学习目标与原则

本教程不以“学会调用某个 Agent 框架”为终点，而是以**能够独立设计、实现、测试和部署一套完整的 Rust AI Agent 系统**为目标。

学完后，应具备以下能力：

1. 理解 LLM、Token、上下文、Prompt、结构化输出和模型 API 的基本机制。
2. 使用 Rust 和 Hyper 实现模型 API Client，处理 HTTPS、请求响应、流式输出和异常。
3. 自主实现 Agent Loop、Model Provider 抽象、Tool System 和 Agent Runtime。
4. 设计 Context Builder、Agent State、Session 和 Memory。
5. 实现文档处理、Embedding、向量检索和 RAG。
6. 开发和集成 MCP Server / Client，理解 MCP 传输及工具发现机制。
7. 实现 Workflow、人工审批、任务恢复，并理解 Multi-Agent 协作。
8. 掌握 Agent 安全、测试、评估、可观测性、服务化和部署。
9. 具备使用、阅读和评估 Rust Agent 框架（例如 Rig）的能力，知道框架封装了什么、适合解决什么问题。

### 1.1 教学原则

- **原理优先：** 先理解协议、数据结构和运行机制，再使用高层框架。
- **先自主实现，再研究框架：** 先实现简化版 Agent Runtime，再学习 Rig 等框架的抽象和取舍。
- **贯穿式项目：** 各阶段在同一个长期项目上迭代，不为每节课创建互不相关的 Demo。
- **工程实践优先：** 代码必须考虑错误处理、测试、边界、依赖方向和可维护性。
- **逐步增加复杂度：** 先单 Agent 和串行工具执行，再引入并发、MCP、Workflow 和 Multi-Agent。
- **避免过度设计：** 采用清晰的模块边界，但不为了抽象而抽象，也不把每个小模块都拆成 Crate。
- **每次一课：** 不一次生成全部课程讲义；完成当前课并验收后，再按大纲生成下一课。

---

## 2. 已确定的架构决策

以下决策来自学习路线讨论，作为 V2 的默认工程约束。

| 主题 | 已确定方案 |
|---|---|
| 主语言 | Rust |
| HTTP 主线 | Hyper 1.x 及其生态组件 |
| HTTP 客户端 | 基于 Hyper 自主实现，不使用 Reqwest |
| HTTPS | 优先使用 hyper-rustls |
| 异步运行时 | Tokio |
| 项目组织 | Cargo Workspace + 多 Crate |
| Runtime 架构 | Agent Core 与具体基础设施解耦，通过必要的 Trait / Port 交互 |
| Tool System | 本地工具与 MCP 工具采用统一 Tool 接口 |
| 工具执行 | Tool Registry 与 Tool Executor 分离 |
| 状态与记忆 | Context、Agent State、Memory 分开设计 |
| Agent 框架学习 | 先自主实现 Runtime，再学习 Rig 并做对比 |
| 项目方式 | 一个贯穿式 Rust Personal Agent，随课程逐步增加能力 |

### 2.1 Hyper 是唯一 HTTP 主线

项目中的 HTTP Client / Server 学习与实现以 Hyper 生态为主，主要包括：

- `hyper`
- `hyper-util`
- `hyper-rustls`
- `http`
- `http-body-util`
- `bytes`
- `futures-util`
- `tokio`

服务端开发后期可以使用 Axum，但要理解其与 Tokio、Hyper、Tower 生态的关系。使用 Axum 不改变 Hyper 作为 HTTP 主线的决定。

### 2.2 不使用 Reqwest

不直接使用 Reqwest，也不接受第三方依赖在启用 Feature 后无意间引入 Reqwest。每次引入新依赖或启用 Feature 时，都要检查依赖树。

```bash
# 检查是否引入 Reqwest
cargo tree -i reqwest

# 检查 Feature 依赖路径
cargo tree -e features -i reqwest

# 查看完整依赖树
cargo tree
```

如果某个库默认启用 Reqwest Backend，应优先研究关闭相关默认 Feature、使用通用传输接口、自定义 Hyper 适配器，或更换依赖方案。不得为了方便而悄悄破坏这项约束。

> 注意：具体 crate 版本、Feature 名称和传输适配能力可能随版本变化。每门课开始前应核验当前文档与 Cargo Feature，不在总大纲中提前锁死版本号。

---

## 3. 技术栈规划

技术分为三个优先级：

- **P0：核心必学。** 构建基础系统必须掌握。
- **P1：重点实践。** 在阶段项目中实际使用。
- **P2：了解或对比。** 需要理解定位，按项目需求选择性实践。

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
| tracing | 结构化日志与 Span | P0 |
| tracing-subscriber | 日志订阅和输出配置 | P0 |
| tokio-util | CancellationToken 等异步辅助能力 | P1 |
| uuid | Session ID、Run ID、Tool Call ID 等 | P1 |
| chrono | 日期时间处理 | P1 |
| clap | CLI 参数解析 | P1 |
| dotenvy | 本地环境变量加载 | P1 |
| secrecy | 敏感信息包装和暴露控制 | P1 |

### 3.2 LLM 与 Agent 核心

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| Hyper 生态 | 模型 API 通信 | P0 |
| Serde / serde_json | 内部消息、请求和响应结构 | P0 |
| Rust Trait | Provider、Tool、Store 等抽象 | P0 |
| `Pin<Box<dyn Future>>` / BoxFuture | 异步 Trait Object 动态分发 | P0 |
| async-trait | 异步 Trait 的宏式实现方案，对比学习 | P1 |
| schemars | 从 Rust 类型生成 JSON Schema | P0 |
| jsonschema | 对工具参数进行 JSON Schema 校验 | P1 |
| Rig Core | 学习 Agent 框架设计与抽象 | P2 |

模型 API Client 先基于 Hyper 自主实现。不同模型供应商通过内部 Provider Trait 适配，不以某个供应商 SDK 作为核心架构依赖。

### 3.3 数据存储与 RAG

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| SQLx | 异步数据库访问 | P0 |
| SQLite | 初期会话、任务和记忆数据存储 | P0 |
| FastEmbed | 本地 Embedding / Rerank 实践 | P1 |
| Qdrant | 向量数据库 | P1 |
| qdrant-client | Qdrant Rust 客户端 | P1 |
| Tokenizer 工具 | Token 计数和上下文预算管理 | P1 |
| 文档解析库 | Markdown、文本及后续 PDF 等文档处理 | P1 |
| PostgreSQL | 更完整部署场景下的关系型数据库 | P2 |
| Redis | 缓存、分布式协调等扩展场景 | P2 |

具体 Tokenizer 和文档解析 crate 在相应课程开始前，根据模型兼容性、维护状态和 Feature 依赖再选定，不提前固定。

### 3.4 MCP、服务化与可观测性

| 技术 / Crate | 主要用途 | 优先级 |
|---|---|---:|
| rmcp | Rust MCP Server / Client SDK | P1 |
| Axum | Agent HTTP 服务和 API | P1 |
| Tower | Service 与 Middleware 抽象 | P1 |
| tower-http | HTTP 中间件 | P1 |
| OpenTelemetry | 分布式可观测性标准 | P2 |
| tracing-opentelemetry | tracing 与 OpenTelemetry 集成 | P2 |
| Docker | 服务部署与运行环境 | P1 |

MCP 的 HTTP Transport 需要特别检查底层客户端实现，优先使用通用传输接口或自定义 Hyper 适配，不启用 Reqwest Backend。

---

## 4. 六阶段、48 课完整大纲

## 阶段一：LLM 应用与网络基础

**时间：第 1～2 周｜课程：01～06｜阶段目标：** 理解 LLM 基础，掌握 Rust 异步与 Hyper 网络开发，完成自己的 LLM API Client。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 01 | AI、LLM、Agent 基础认知 | AI / LLM 基础概念 | 建立整体认知 |
| 02 | Token、上下文与模型消息机制 | Token、Prompt、Context、Serde | 理解模型消息结构 |
| 03 | Rust 异步编程与项目工程结构 | Tokio、Cargo Workspace | 建立多 Crate 项目基础 |
| 04 | Hyper 1.x 架构与 HTTP 核心原理 | Hyper、http、Bytes | 理解 HTTP 请求、响应和 Body |
| 05 | Hyper Client、HTTPS 与连接管理 | hyper-util、hyper-rustls | 实现 HTTPS Client |
| 06 | LLM API Client 与流式响应 | Hyper、Serde、http-body-util、futures-util | 完成流式 LLM Client |

**阶段项目：LLM CLI Client**

实现一个终端 AI 对话程序，至少支持：

- 配置模型服务地址、模型名称和 API Key。
- 通过 Hyper 发送 HTTP 请求。
- 解析模型请求与响应结构。
- 支持流式输出。
- 处理 HTTP 状态码、网络错误、超时和模型 API 错误。
- 将模型供应商差异放在 Provider 适配层，不散落在 CLI 中。

## 阶段二：Agent Runtime 与 Tool System

**时间：第 3～5 周｜课程：07～15｜阶段目标：** 自主实现 Agent Loop、统一工具接口、注册中心和执行器。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 07 | LLM Provider 抽象与消息模型设计 | Trait、Serde、llm-core | 统一模型接口 |
| 08 | Function Calling 原理与协议设计 | JSON、Tool Call、Provider Adapter | 解析模型工具调用 |
| 09 | Tool Definition 与 JSON Schema | Schemars、jsonschema | 生成并校验工具 Schema |
| 10 | Tool Trait 与异步动态分发 | Rust Trait、BoxFuture、async-trait 对比 | 统一工具接口 |
| 11 | Tool Registry 工具注册中心 | HashMap、Arc、tool-core | 实现工具注册和发现 |
| 12 | Tool Executor 执行引擎 | Tokio、参数校验、Policy | 实现统一工具执行入口 |
| 13 | Agent Loop 从零实现 | Tokio、Hyper、agent-runtime | 实现 Agent 执行循环 |
| 14 | Tool 错误、超时和取消控制 | thiserror、tokio-util | 增加执行可靠性 |
| 15 | 多工具调用与并发执行 | JoinSet、Semaphore、Tracing | 支持多工具执行和结果映射 |

**阶段项目：Agent Runtime v1**

实现一个能够根据用户任务调用 LLM、自主决定是否使用工具，并将工具结果反馈给模型继续执行的 Agent。

最低要求：

- Model Provider Trait。
- 统一消息和工具调用内部模型。
- Tool Definition 与 JSON Schema。
- Tool Trait 支持异步动态分发。
- Tool Registry 与 Tool Executor 分离。
- 至少实现计算器、日期时间、天气模拟等本地工具。
- Agent Loop 支持多轮工具调用。
- 限制最大执行轮次。
- 支持超时、取消、错误返回和基本日志。
- 第一版串行执行；并发工具执行作为后续增强，并明确处理调用 ID 和执行结果映射。

## 阶段三：Context、State、Memory 与 RAG

**时间：第 6～9 周｜课程：16～27｜阶段目标：** 管理 Agent 上下文和运行状态，实现会话持久化、长期记忆和 RAG。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 16 | Context Builder 架构设计 | Rust、Serde、内部 Message Model | 统一上下文构建 |
| 17 | Agent State 与 Run 生命周期 | Tokio、状态机、Run ID | 管理任务执行状态 |
| 18 | Session 与对话历史持久化 | SQLx、SQLite、storage-core | 保存和读取会话 |
| 19 | Token Budget 与上下文裁剪 | Tokenizer、Context Management | 控制上下文窗口 |
| 20 | Memory 架构设计 | Trait、SQLx、memory-core | 设计记忆抽象 |
| 21 | Memory 写入、检索与管理 | SQLx、Embedding 接口 | 实现记忆读写 |
| 22 | Embedding 原理与向量基础 | Embedding、Tokenizer | 理解向量表示和相似度 |
| 23 | 文档加载与 Chunking | 文档解析、文本处理 | 建立文档处理流程 |
| 24 | 本地 Embedding 实践 | FastEmbed | 生成文本向量 |
| 25 | 向量数据库实践 | Qdrant、qdrant-client | 建立向量索引 |
| 26 | RAG 检索与优化 | Qdrant、FastEmbed、Rerank | 实现检索增强 |
| 27 | RAG 与 Agent 集成及评估 | Agent Runtime、RAG、测试集 | 实现知识增强 Agent |

**阶段项目：Personal Knowledge Agent**

至少支持：

- 多轮会话及历史记录持久化。
- Agent Run 状态记录。
- Context Builder 按预算组装上下文。
- Memory 与聊天历史分离。
- 文档解析、文本切分和向量化。
- 向量检索及检索结果来源记录。
- Agent 在回答问题时使用知识库检索结果。
- 基础检索效果评估。

### Context、Agent State、Memory 的职责边界

| 模块 | 主要职责 | 典型生命周期 |
|---|---|---|
| Context Builder | 决定本轮发送给模型的信息，组合系统提示、历史消息、工具定义、检索结果等 | 每轮请求重新构建 |
| Agent State | 保存当前 Run 的执行状态，例如轮次、待执行调用、工具结果和终止状态 | 一次或多次任务执行 |
| Memory | 保存跨轮次、跨任务可复用的信息和记忆 | 长期 |
| Conversation History | 保存用户与助手之间的消息历史 | 会话生命周期 |

这些模块可以协作，但不能混为一个“大上下文对象”。Agent State 的持久化通过抽象接口完成，具体 SQLite / SQLx 实现放在基础设施适配 Crate。

## 阶段四：Workflow、MCP 与 Multi-Agent

**时间：第 10～12 周｜课程：28～36｜阶段目标：** 掌握复杂任务编排、MCP 标准化工具接入和多 Agent 协作。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 28 | Agent Planning 与 ReAct | Agent Runtime、Prompt | 任务规划与行动循环 |
| 29 | Workflow 架构与执行引擎 | Tokio、Rust Trait、State | 实现基础工作流 |
| 30 | Human-in-the-Loop 与任务恢复 | SQLx、Agent State | 人工审批和恢复执行 |
| 31 | MCP 协议与架构 | MCP Specification、JSON-RPC | 理解协议模型和生命周期 |
| 32 | MCP Server 开发 | rmcp | 发布自己的工具服务 |
| 33 | MCP Client 开发 | rmcp、Hyper 传输适配 | 连接外部 MCP Server |
| 34 | MCP Tool Adapter 集成 | rmcp、Tool Trait、Tool Executor | MCP 工具纳入统一 Tool System |
| 35 | Multi-Agent 架构与 Rig 对比 | Rig Core、Agent Runtime | 理解框架和多 Agent 设计 |
| 36 | Agent Handoff 与协作 | Tokio、Agent State、Rig 对比 | 实现任务委派和结果协作 |

**阶段项目：MCP-enabled Agent**

至少支持：

- 自己开发一个 MCP Server。
- 自己开发或集成 MCP Client。
- 理解并实践适用的 MCP 传输方式，例如 STDIO 和 Streamable HTTP。
- MCP 工具通过 `McpToolAdapter` 实现统一 Tool 接口。
- Agent Runtime 不直接依赖 rmcp 的内部类型。
- 支持工具发现、调用和结果转换。
- 实现一个基础 Workflow。
- 实现人工确认或审批节点。
- 完成一次简单的 Agent 委派协作实践。

### 统一 Tool System 的设计原则

本地 Rust 工具和 MCP 远程工具共用同一套内部工具抽象：

```text
LLM Tool Call
     |
     v
Tool Registry
     |
     v
Tool Executor
     |
     +-------------------+
     |                   |
     v                   v
Local Tool Adapter   MCP Tool Adapter
     |                   |
     v                   v
Rust Function        MCP Client
     |                   |
     +---------+---------+
               |
               v
          Tool Output
               |
               v
          Agent Runtime
```

**统一接口不意味着统一底层执行方式。** 本地工具可直接调用 Rust 函数；MCP 工具通过 MCP Client 进行远程协议调用。两者在 Runtime 看来具有统一的 Definition、Invocation、Output 和 Error 模型。

## 阶段五：Agent 工程化与服务化

**时间：第 13～14 周｜课程：37～42｜阶段目标：** 将 Agent 从实验程序提升为可测试、可观察、可控、可部署的服务。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 37 | Agent 安全与 Prompt Injection | 输入信任边界、Prompt 安全 | 识别主要安全风险 |
| 38 | Tool Policy、权限与执行隔离 | Policy、Tokio、进程隔离概念 | 建立工具安全控制 |
| 39 | 可观测性与调用链追踪 | tracing、tracing-subscriber、OpenTelemetry | 追踪 Agent 执行过程 |
| 40 | Agent 测试与效果评估 | tokio::test、Mock、测试数据集 | 建立测试和评估体系 |
| 41 | Agent HTTP 服务开发 | Hyper、Axum、Tower、tower-http | 提供 HTTP API 和流式接口 |
| 42 | 后台任务、可靠性与性能优化 | Tokio、SQLx、Docker | 支持后台运行与部署 |

**阶段项目：Agent Server**

至少支持：

- 通过 HTTP API 创建和执行 Agent Run。
- 多 Session 管理。
- 流式响应。
- 基础认证或访问控制策略。
- 任务超时、取消和错误处理。
- 结构化日志和执行 Trace。
- 单元测试、集成测试和模型 / 工具 Mock。
- Graceful Shutdown。
- Docker 部署。

## 阶段六：综合项目开发

**时间：第 15～16 周｜课程：43～48｜阶段目标：** 完成一个具备真实使用价值的个人 AI Agent 产品。

| 课次 | 课程名称 | 主要技术 / Crate | 预期成果 |
|---:|---|---|---|
| 43 | 产品需求分析与范围定义 | 产品设计、用户场景 | 确定 MVP 和验收标准 |
| 44 | 项目架构与模块边界设计 | Cargo Workspace、Multi-Crate | 确定依赖图和模块边界 |
| 45 | Agent 核心系统开发 | Hyper、Tokio、Tool System | 完成核心执行能力 |
| 46 | Memory、RAG、MCP 集成 | SQLx、FastEmbed、Qdrant、rmcp | 集成知识与外部工具 |
| 47 | 系统测试、安全与服务集成 | Axum、Tower、Tracing、测试工具 | 完成质量验证 |
| 48 | 项目部署、文档与复盘 | Docker、部署工具 | 完成交付和后续迭代计划 |

**最终项目：Rust Personal Agent**

目标是一个能够进行多轮对话、调用工具、管理长期记忆、检索个人知识、接入 MCP 工具并执行多步骤任务的个人 AI 助手。具体功能以 MVP 需求为准，不要求第一版就实现所有设想。

---

## 5. 核心架构设计

### 5.1 Agent Runtime 与基础设施解耦

采用 Ports & Adapters（端口与适配器）思路。Agent Core 依赖必要的抽象接口；Hyper、SQLite、Qdrant、MCP 等具体实现作为适配器，在应用启动时装配。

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
                 +---- StateStore / ConversationStore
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

设计要求：

- Agent Runtime 不直接依赖 Hyper、SQLx、Qdrant Client 等具体基础设施实现。
- 抽象接口只放在确实需要替换、隔离或测试的边界。
- 不为每个普通模块都创建 Trait。
- 应用入口负责组装具体实现并注入 Runtime。
- 避免 Core 与 Adapter 之间出现循环依赖。

### 5.2 Model Provider 抽象

建议建立内部统一的模型接口和消息类型：

```text
ModelProvider
  ├── complete(request)
  └── stream(request)

Implementations
  ├── OpenAI-compatible Provider
  ├── Anthropic Provider（按需）
  └── Other Provider（按需）
```

Provider Adapter 负责将内部消息结构转换为供应商协议，并将供应商响应转换为内部统一类型。Agent Runtime 不直接处理供应商专有 JSON。

### 5.3 Tool System

Tool System 由以下主要部分组成：

| 组件 | 职责 |
|---|---|
| ToolDefinition | 工具名称、描述、参数 Schema、行为标记 |
| Tool Trait | 统一工具实现接口 |
| ToolRegistry | 工具注册、查找、名称唯一性和定义列表 |
| ToolInvocation | 工具调用 ID、名称和参数 |
| ToolExecutor | 参数校验、权限检查、超时、取消、执行与结果处理 |
| ToolOutput | 统一工具输出，包括文本和可选结构化数据 |
| ToolError | 统一工具异常类型 |
| ToolContext | 为工具提供必要的 Run / Session / Cancellation 等执行上下文 |

推荐的执行流程：

```text
ToolInvocation
  -> Registry 查找工具
  -> JSON Schema 校验
  -> Tool Policy 权限判断
  -> 并发 / 超时 / 取消控制
  -> Local 或 MCP Adapter 执行
  -> 结果归一化
  -> ToolOutput / ToolError
  -> 返回 Agent Loop
```

实现时需要重点掌握 Rust Trait Object、`Send`、`Sync`、Future、Pin、BoxFuture 和异步动态分发。第一版工具执行以串行为主，再逐步支持并发。

工具 Annotation 只能提供描述或辅助决策，不能替代 Executor 的可信权限检查。不可逆或具有副作用的工具需要明确审批、幂等和重复执行策略；不能对所有工具无差别重试。

### 5.4 Context、State、Memory 分离

- **Context Builder：** 将当前请求所需的系统指令、历史消息、工具定义、检索结果和相关记忆组合成模型输入，并控制 Token 预算。
- **Agent State：** 管理一次 Run 的执行状态，包括轮次、待执行调用、工具结果、取消和终止状态。
- **Conversation History：** 保存用户和助手之间的对话记录。
- **Memory：** 保存可跨任务复用的信息，例如用户明确要求保存的偏好或经过筛选的历史事实。
- **RAG：** 从外部文档或知识库中检索与当前任务相关的信息，不等同于 Memory。

### 5.5 Workflow 与 Multi-Agent

先实现固定步骤的 Workflow，再实现可以动态决定下一步的 Agent；先掌握单 Agent，再根据真实分工需求学习 Multi-Agent。

Multi-Agent 不默认优于单 Agent。只有当职责隔离、任务分工或独立上下文确实带来收益时，才引入多 Agent；同时要考虑额外的模型成本、通信开销、状态协调和失败恢复。

---

## 6. Multi-Crate 工程规范

**所有课程代码实践均采用 Cargo Workspace + 多 Crate。** 不使用单体 Crate 将所有业务和基础设施都写在一个 `main.rs` 中。

### 6.1 工程组织规则

- 一个 Cargo Workspace 管理课程项目。
- Library Crate 负责可复用功能和业务模块。
- Binary Crate 只负责应用入口、配置读取和依赖组装。
- Crate 按稳定职责边界拆分，而不是按每个文件或小函数拆分。
- Core / Domain 不依赖具体 Infrastructure Adapter。
- 使用公共类型、Trait 和清晰的 API 进行 Crate 间协作。
- 每个 Crate 至少有适当的单元测试；跨 Crate 行为使用集成测试。
- 每次拆分 Crate 都要说明拆分原因、职责边界和依赖方向。

### 6.2 最终目标目录结构

以下是项目逐步演进后的目标结构，不要求第一周就创建所有 Crate：

```text
personal-agent/
├── Cargo.toml
├── crates/
│   ├── agent-types/          # 公共类型、消息、ID、错误等
│   ├── llm-core/             # ModelProvider 等抽象
│   ├── llm-hyper/            # 基于 Hyper 的模型客户端适配器
│   ├── tool-core/            # Tool Trait、Definition、Invocation、Output
│   ├── tool-runtime/         # Registry、Executor、Policy
│   ├── agent-runtime/        # Agent Loop、Context、State 编排
│   ├── storage-core/         # Store 抽象
│   ├── storage-sqlite/       # SQLx + SQLite 实现
│   ├── memory-core/          # Memory 抽象与管理逻辑
│   ├── rag-core/             # 文档处理、切分和检索编排
│   ├── embedding-fastembed/  # FastEmbed 适配器
│   ├── vector-qdrant/        # Qdrant 适配器
│   ├── mcp-adapter/          # MCP Client / Server 与 Tool 适配
│   ├── workflow/             # 工作流引擎
│   └── observability/        # 日志、事件和 Trace 公共能力
├── apps/
│   ├── agent-cli/            # 命令行应用
│   └── agent-server/         # HTTP 服务应用
├── migrations/
├── tests/
└── docs/
```

### 6.3 分阶段增加 Crate

| 阶段 | 计划逐步建立的 Crate |
|---|---|
| 阶段一 | `agent-types`、`llm-core`、`llm-hyper`、`agent-cli` |
| 阶段二 | `tool-core`、`tool-runtime`、`agent-runtime` |
| 阶段三 | `storage-core`、`storage-sqlite`、`memory-core`、`rag-core`、`embedding-fastembed`、`vector-qdrant` |
| 阶段四 | `mcp-adapter`、`workflow` |
| 阶段五 | `agent-server`、`observability` |
| 阶段六 | 完成依赖整理、集成测试、架构重构和交付 |

必要时可以调整拆分顺序或合并职责过小的 Crate。目录结构是目标参考，不是不可修改的硬性模板。

### 6.4 每个 Crate 的工程练习

根据课程需要，逐步练习：

- `Cargo.toml`、Workspace dependency 和 Feature 管理。
- `lib.rs`、模块可见性和公共 API。
- 跨 Crate Trait、泛型和 Trait Object。
- 依赖方向与循环依赖治理。
- 单元测试、集成测试和 Mock。
- 编译 Feature 检查与依赖树审查。
- `cargo check --workspace`、`cargo test --workspace` 和格式 / Lint 检查。

---

## 7. 贯穿式项目规划

项目暂定名：**Rust Personal Agent**。

目标是构建一个能够理解用户任务、调用外部工具、管理个人知识、执行多步骤流程并保留必要记忆的个人 AI 助手。

### 7.1 计划能力

- 多轮对话和 Session 管理。
- 基于 LLM 的工具选择与调用。
- 本地 Rust 工具和 MCP 工具统一接入。
- 工具权限、超时、取消和错误恢复。
- 对话历史和 Agent State 持久化。
- 长期 Memory。
- 个人文档知识库与 RAG。
- Workflow、人工审批和任务恢复。
- HTTP API 和流式输出。
- 日志、Trace、测试和部署。

### 7.2 按阶段交付

| 阶段 | 交付物 |
|---|---|
| 一 | LLM CLI Client |
| 二 | Agent Runtime v1 |
| 三 | Personal Knowledge Agent |
| 四 | MCP-enabled Agent |
| 五 | Agent Server |
| 六 | 完整 Rust Personal Agent |

项目功能以每阶段的最小可验收范围为准。不要因为最终架构预期很大，就在前期引入尚未需要的数据库、服务或抽象。

---

## 8. 每课教学与作业规范

后续每一课按以下结构生成：

1. **学习目标：** 本课解决的问题、需要达到的能力。
2. **前置知识：** 需要先理解的概念和 Rust 知识。
3. **原理讲解：** 协议、运行机制、架构和关键设计取舍。
4. **库的学习：** 为什么选择该库、核心 API、Feature 和使用边界。
5. **架构分析：** 通过架构图、流程图或时序图说明模块协作。
6. **Multi-Crate 实战：** 给出 Workspace 结构、各 Crate 职责、Cargo.toml 和可运行代码。
7. **项目集成：** 将本课能力合入贯穿式项目。
8. **课后作业：** 独立实现、改造或设计练习。
9. **验收复盘：** 检查代码、设计、测试和知识理解，决定是否进入下一课。

### 8.1 代码质量要求

- 代码示例必须符合当前 Rust 稳定版和所选 crate 版本的实际 API。
- 重要代码应提供必要注释、错误处理和输入校验。
- 不只给单文件代码；应明确代码属于哪个 Crate、哪个文件。
- 示例需说明如何运行、如何测试、预期输出是什么。
- 尽可能提供可编译的 Workspace 级代码，而不是无法拼接的片段。
- 新引入依赖时说明用途、Feature 选择和可能的间接依赖。
- 对尚未讲解的复杂封装，不直接要求学员盲目复制。
- 作业尽量在贯穿式项目中增加能力，避免无意义的重复 Demo。

### 8.2 课程推进规则

- 一次只生成一课的完整教学内容。
- 学员提交作业后，先审查知识理解、代码实现和架构设计。
- 如果存在关键问题，先修正或补充，再进入下一课。
- 通过当前课验收后，才根据本大纲生成下一课。
- 阶段结束时进行小项目验收和必要重构。
- 不因赶进度而跳过核心概念，也不对每个细节无限深挖。

---

## 9. 阶段验收标准

| 阶段 | 验收项目 | 最低验收要求 |
|---|---|---|
| 一 | LLM CLI Client | Hyper 请求、HTTPS、流式响应、配置和异常处理可运行 |
| 二 | Agent Runtime v1 | LLM 决策、统一 Tool、Registry、Executor、Agent Loop 可运行 |
| 三 | Personal Knowledge Agent | 会话、State、Memory、Embedding、向量检索和 RAG 可运行 |
| 四 | MCP-enabled Agent | MCP Server / Client、统一 Tool Adapter、Workflow 基础能力可运行 |
| 五 | Agent Server | HTTP API、流式接口、权限、安全、日志、测试和部署可运行 |
| 六 | Rust Personal Agent | 完成 MVP、集成验收、文档、部署和复盘 |

通过标准不仅是程序能够运行，还要检查：

- 模块职责是否清晰。
- Crate 依赖方向是否合理。
- 错误和边界情况是否有处理。
- 是否有适当的测试。
- 是否能解释关键设计选择。
- 是否满足 Hyper / 不使用 Reqwest 的约束。

---

## 10. 依赖管理与技术选型约束

### 10.1 版本与 Feature 管理

- 不在总大纲中锁定所有 crate 的具体版本。
- 每课开始时核验 crate 当前稳定版本、官方文档、MSRV 和 Feature。
- Workspace 尽量集中管理依赖版本。
- 默认 Feature 不代表一定适合本项目；应逐项评估。
- 对网络、数据库、MCP、向量数据库等依赖检查是否引入不需要的 HTTP Client 或运行时。

### 10.2 Reqwest 禁用检查

课程项目应定期运行：

```bash
cargo tree -i reqwest
cargo tree -e features -i reqwest
cargo tree
cargo check --workspace
cargo test --workspace
```

如果 `cargo tree -i reqwest` 没有对应依赖，说明当前解析图中没有 Reqwest。若出现依赖路径，需要找到启用该依赖的 Crate / Feature 并处理后再继续。

### 10.3 选型原则

选择依赖时优先考虑：

1. 是否解决当前阶段的真实问题。
2. 是否与 Hyper / Tokio 主线兼容。
3. 是否能够关闭不需要的默认 Feature。
4. 是否有稳定 API、文档、测试和维护状态。
5. 是否能通过适配器隔离，避免污染 Agent Core。
6. 引入成本是否值得，是否可以先用标准库或小型自实现方案。

---

## 11. 暂不纳入主线的内容

为避免学习范围持续膨胀，以下主题暂时不作为必修主线：

- 从零训练大语言模型。
- 大规模模型预训练和微调工程。
- CUDA Kernel 和底层 GPU 算子优化。
- 从零实现向量数据库。
- 完整操作系统级沙箱实现。
- 深入研究大量 Python Agent 框架的内部源码。
- 一开始就搭建复杂分布式 Agent 集群。

这些主题可以在主线项目完成后，根据实际需求扩展。

---

## 12. 后续执行规则

1. 本文作为 Rust AI Agent 学习路线 V2 的统一基线。
2. 正式课程从 V2 第 01 课开始；此前旧版第一课可视为预习材料，需要时可按 V2 教学标准重新生成。
3. 每次只展开一课，不提前生成后续课程的完整讲义。
4. 每课代码实践必须采用 Cargo Workspace + 多 Crate 结构。
5. 所有 HTTP 主线使用 Hyper，不使用 Reqwest。
6. Agent Runtime 与基础设施解耦；本地 Tool 与 MCP Tool 使用统一接口。
7. 如果学习过程中发现技术选型或架构存在问题，先说明原因、影响和替代方案，再更新本大纲版本。
8. 课程开始前核验具体 crate 版本、Feature 和依赖树，避免过时 API 或不符合项目约束的间接依赖。

---

**文档结束｜Rust AI Agent Learning Roadmap V2**
