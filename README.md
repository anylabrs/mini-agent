# Rust Personal Agent

> 使用 Rust 从零构建 AI Agent：从 LLM API Client、Agent Runtime 和 Tool System，到 Memory、RAG、MCP、Workflow 与工程化部署。

**Rust Personal Agent** 是一个以学习和工程实践为目的的开源项目。项目采用循序渐进的方式，尝试从底层理解并实现 AI Agent 的关键组件，而不是一开始依赖某个高层 Agent 框架。

项目以 **Rust + Tokio + Hyper** 为主要技术路线，采用 **Cargo Workspace + Multi-Crate** 组织代码，并通过贯穿式项目逐步构建一个可扩展、可测试、可部署的个人 AI Agent。

> **项目状态：** 学习与持续开发中。当前仓库结构、模块和功能会随着课程推进逐步完善；文档中的目标架构不代表所有功能已经实现。

## 目录

- [项目目标](#项目目标)
- [设计原则](#设计原则)
- [核心架构](#核心架构)
- [技术栈](#技术栈)
- [Workspace 规划](#workspace-规划)
- [学习路线](#学习路线)
- [开发约定](#开发约定)
- [本地开发](#本地开发)
- [项目边界](#项目边界)
- [参考资料](#参考资料)

## 项目目标

本项目的目标是逐步实现一套具备以下能力的个人 AI Agent：

- **LLM 接入：** 通过统一的 Provider 抽象接入不同模型服务，支持普通响应和流式响应。
- **Agent Runtime：** 自主实现 Agent Loop、上下文构建、状态管理和执行控制。
- **Tool System：** 提供统一工具接口，支持本地 Rust 工具和 MCP 工具。
- **Memory：** 管理会话历史和可跨任务复用的长期记忆。
- **RAG：** 支持文档加载、切分、Embedding、向量检索和知识增强回答。
- **Workflow：** 支持多步骤任务、条件分支、人工审批和任务恢复。
- **MCP：** 实现 MCP Client / Server，并把外部 MCP 工具接入统一 Tool System。
- **工程化：** 提供安全控制、测试、评估、日志追踪、HTTP API 和部署能力。

项目最终目标不是实现一个只会聊天的 Demo，而是理解并构建一个能够在明确权限和约束下调用工具、检索知识、管理状态并完成任务的 Agent 系统。

## 设计原则

1. **原理优先。** 先理解 HTTP、模型协议、Tool Calling 和 Agent Loop 的工作机制，再使用更高层的库或框架。
2. **先自主实现，再学习框架。** 先构建简化版 Agent Runtime，再研究 Rig 等框架的抽象、实现和设计取舍。
3. **Multi-Crate。** 所有正式代码实践均采用 Cargo Workspace 和多个职责清晰的 Crate，不把项目长期堆在单个 `main.rs` 中。
4. **依赖方向清晰。** Agent Core 依赖稳定的抽象，不直接耦合 Hyper、SQLite、Qdrant 等基础设施实现。
5. **统一工具接口。** 本地工具和 MCP 工具对 Runtime 暴露统一接口，底层可以采用不同的执行适配器。
6. **概念边界明确。** Context、Agent State、Conversation History 和 Memory 分开建模，避免混为一体。
7. **渐进式复杂度。** 从单 Agent、串行工具执行开始，再逐步引入并发、MCP、Workflow 和 Multi-Agent。
8. **避免过度设计。** 只有当模块具有清晰职责、稳定边界或独立依赖需求时，才考虑拆分为 Crate。
9. **工程质量优先。** 代码实践包含错误处理、测试、日志、依赖审查和文档，不以“能跑通一次”为完成标准。

## 核心架构

### 分层视图

```mermaid
flowchart TD
    A[Applications<br/>CLI / HTTP Server] --> B[Agent Core]
    B --> C[LLM Provider Abstraction]
    B --> D[Tool System]
    B --> E[Context Builder / State Manager]
    B --> F[Workflow Engine]
    C --> G[Hyper-based LLM Adapter]
    D --> H[Local Tool Adapter]
    D --> I[MCP Tool Adapter]
    E --> J[Storage Abstraction]
    E --> K[Memory / RAG]
    J --> L[SQLite / SQLx]
    K --> M[Embedding / Qdrant]
    I --> N[MCP Server]
```

### 核心模块职责

| 模块 | 职责 |
|---|---|
| `agent-domain` | 共享领域类型、消息、工具调用、状态和错误模型 |
| `llm-core` | 模型 Provider 抽象、统一请求与响应模型 |
| `llm-hyper` | 基于 Hyper 的 HTTP、HTTPS 和流式 LLM Client |
| `tool-core` | Tool 定义、参数 Schema、工具接口和统一输出 |
| `tool-runtime` | Tool Registry、Tool Executor、参数校验和执行策略 |
| `agent-runtime` | Agent Loop、Context Builder、Run 生命周期和执行控制 |
| `storage-core` | 会话、任务和记忆存储抽象 |
| `storage-sqlite` | 基于 SQLx / SQLite 的存储实现 |
| `memory-core` | Memory 的接口、模型和管理逻辑 |
| `rag-core` | 文档处理、检索编排和 RAG 核心流程 |
| `embedding-fastembed` | 基于 FastEmbed 的本地向量生成与相关能力 |
| `vector-qdrant` | Qdrant 向量检索适配器 |
| `mcp-adapter` | MCP Client / Server 与统一 Tool System 的适配 |
| `workflow` | 多步骤任务、流程控制和人工审批 |
| `observability` | 日志、Trace、指标等可观测性集成 |
| `agent-cli` | 命令行应用入口和依赖组装 |
| `agent-server` | HTTP 服务入口、API 和流式响应 |

### 关键架构决策

#### 1. Hyper 是 HTTP 主线

项目使用 Hyper 1.x 及其生态组件构建 HTTP Client / Server 能力：

- `hyper`
- `hyper-util`
- `hyper-rustls`
- `http`
- `http-body-util`
- `bytes`
- `futures-util`
- `tokio`

模型 API Client 将基于 Hyper 自主实现。后期可以使用 Axum 构建应用服务，但仍需理解其与 Tokio、Hyper、Tower 生态的关系。

#### 2. 不使用 Reqwest

不直接依赖 Reqwest，也不希望第三方依赖通过默认 Feature 或传输后端间接引入 Reqwest。新增依赖或调整 Feature 时，应检查完整依赖树：

```bash
# 检查是否存在 Reqwest 依赖路径
cargo tree -i reqwest

# 检查 Feature 引入路径
cargo tree -e features -i reqwest

# 查看完整依赖树
cargo tree
```

如果某个库默认启用 Reqwest Backend，应评估关闭相关 Feature、使用通用传输接口、自行实现 Hyper 适配器，或选择其他依赖方案。具体 crate 版本和 Feature 名称以实际采用版本的官方文档为准。

#### 3. Runtime 与基础设施解耦

Agent Runtime 通过必要的 Trait / Port 与模型、存储等能力交互。Hyper、SQLite、Qdrant 等属于适配器或基础设施实现，不应无理由进入 Agent Core 的依赖。

#### 4. 本地工具与 MCP 工具统一

本地 Rust 工具和远程 MCP 工具统一实现内部 Tool 接口，并由统一 Registry 管理、统一 Executor 调度。底层执行仍然可以不同：本地工具直接调用 Rust 函数，MCP 工具通过 MCP Client 发送协议请求。

#### 5. Context、State 与 Memory 分离

- **Context：** 本轮发送给模型的信息集合，由 Context Builder 按 Token 预算构建。
- **Agent State：** 当前 Run 的执行状态，例如轮次、工具调用和任务状态。
- **Conversation History：** 对话消息及工具调用记录。
- **Memory：** 可跨轮次或跨任务复用的信息，不等同于完整聊天记录。

## 技术栈

以下是规划中的技术栈。实际版本、Feature 和兼容性会在对应模块开始开发前核验，不在 README 中提前固定版本号。

| 领域 | 技术 / Crate | 用途 |
|---|---|---|
| 语言 | Rust | 主要开发语言 |
| 异步运行时 | Tokio | Future、任务调度、并发控制和异步同步原语 |
| HTTP | Hyper、hyper-util | HTTP Client / Server |
| HTTPS | hyper-rustls | TLS 连接 |
| HTTP 类型与 Body | http、http-body-util、bytes | 请求响应、Body 与字节缓冲 |
| 异步流 | futures-util | Stream 与 Future 辅助工具 |
| 数据序列化 | Serde、serde_json | 数据结构和 JSON 处理 |
| Schema | Schemars、jsonschema | JSON Schema 生成和校验 |
| 错误处理 | thiserror、anyhow | 模块错误与应用错误上下文 |
| 日志追踪 | tracing、tracing-subscriber | 结构化日志和 Span |
| 取消控制 | tokio-util | CancellationToken 等异步工具 |
| 数据库 | SQLx、SQLite | 会话、任务和记忆数据持久化 |
| Embedding | FastEmbed | 本地文本向量生成与相关能力 |
| 向量数据库 | Qdrant、qdrant-client | 向量索引与检索 |
| MCP | rmcp | MCP Client / Server |
| HTTP 应用服务 | Axum、Tower、tower-http | API、路由和中间件 |
| 测试 | Rust test、tokio::test、HTTP Mock 工具 | 单元、集成和协议测试 |
| 部署 | Docker | 应用打包与部署 |

## Workspace 规划

项目采用 Cargo Workspace。以下是目标结构示例，实际 Crate 会随着课程推进逐步建立，不要求一开始全部创建。

```text
rust-personal-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── agent-domain/
│   ├── llm-core/
│   ├── llm-hyper/
│   ├── tool-core/
│   ├── tool-runtime/
│   ├── agent-runtime/
│   ├── storage-core/
│   ├── storage-sqlite/
│   ├── memory-core/
│   ├── rag-core/
│   ├── embedding-fastembed/
│   ├── vector-qdrant/
│   ├── mcp-adapter/
│   ├── workflow/
│   └── observability/
├── apps/
│   ├── agent-cli/
│   └── agent-server/
├── migrations/
├── tests/
└── docs/
    ├── ROADMAP_V2.md
    └── architecture/
```

### Crate 设计约定

- Library Crate 承担可复用能力；Binary Crate 负责应用入口和依赖组装。
- Core Crate 定义领域模型和必要抽象，不直接依赖具体基础设施。
- Adapter Crate 实现 Core 定义的接口，并封装外部库或协议。
- 避免循环依赖；公共类型放在职责明确的底层 Crate 中。
- 不因一个小函数或普通内部模块就创建独立 Crate。
- 每个 Crate 应有清晰的 `lib.rs` 公共 API、错误类型和测试。
- Workspace 依赖尽量集中管理，并审查默认 Feature。

## 学习路线

教程规划为 16 周、48 课，每周建议投入 10～15 小时。课程采用逐课推进方式：完成当前课、提交作业并验收后，再学习下一课。

| 阶段 | 周期 | 课次 | 主要内容 | 阶段项目 |
|---|---:|---:|---|---|
| 阶段一：LLM 应用与网络基础 | 第 1～2 周 | 01～06 | LLM、Token、Tokio、Hyper、HTTPS、SSE、LLM Client | LLM CLI Client |
| 阶段二：Agent Runtime 与 Tool System | 第 3～5 周 | 07～15 | Provider、Function Calling、Tool Trait、Registry、Executor、Agent Loop | Agent Runtime v1 |
| 阶段三：Context、State、Memory 与 RAG | 第 6～9 周 | 16～27 | Context Builder、State、SQLx、Memory、Embedding、Qdrant、RAG | Personal Knowledge Agent |
| 阶段四：Workflow、MCP 与 Multi-Agent | 第 10～12 周 | 28～36 | Planning、Workflow、Human-in-the-Loop、MCP、Rig 对比、多 Agent | MCP-enabled Agent |
| 阶段五：工程化与服务化 | 第 13～14 周 | 37～42 | 安全、权限、Tracing、评估测试、HTTP 服务、后台任务和部署 | Agent Server |
| 阶段六：综合项目 | 第 15～16 周 | 43～48 | 需求、架构、核心实现、集成、测试和部署 | Rust Personal Agent |

### 阶段一：LLM 应用与网络基础

| 课次 | 课程名称 |
|---:|---|
| 01 | AI、LLM、Agent 基础认知 |
| 02 | Token、上下文与模型消息机制 |
| 03 | Rust 异步编程与项目工程结构 |
| 04 | Hyper 1.x 架构与 HTTP 核心原理 |
| 05 | Hyper Client、HTTPS 与连接管理 |
| 06 | LLM API Client 与流式响应 |

**验收：** 通过 Hyper 实现支持配置、请求、流式响应和错误处理的 LLM CLI Client。

### 阶段二：Agent Runtime 与 Tool System

| 课次 | 课程名称 |
|---:|---|
| 07 | LLM Provider 抽象与消息模型设计 |
| 08 | Function Calling 原理与协议设计 |
| 09 | Tool Definition 与 JSON Schema |
| 10 | Tool Trait 与异步动态分发 |
| 11 | Tool Registry 工具注册中心 |
| 12 | Tool Executor 执行引擎 |
| 13 | Agent Loop 从零实现 |
| 14 | Tool 错误、超时和取消控制 |
| 15 | 多工具调用与并发执行 |

**验收：** 实现可注册本地工具、接收模型工具调用、执行工具并将结果反馈给模型的 Agent Runtime。

### 阶段三：Context、State、Memory 与 RAG

| 课次 | 课程名称 |
|---:|---|
| 16 | Context Builder 架构设计 |
| 17 | Agent State 与 Run 生命周期 |
| 18 | Session 与对话历史持久化 |
| 19 | Token Budget 与上下文裁剪 |
| 20 | Memory 架构设计 |
| 21 | Memory 写入、检索与管理 |
| 22 | Embedding 原理与向量基础 |
| 23 | 文档加载与 Chunking |
| 24 | 本地 Embedding 实践 |
| 25 | 向量数据库实践 |
| 26 | RAG 检索与优化 |
| 27 | RAG 与 Agent 集成及评估 |

**验收：** 实现具备会话持久化、记忆管理和个人知识库检索能力的 Agent。

### 阶段四：Workflow、MCP 与 Multi-Agent

| 课次 | 课程名称 |
|---:|---|
| 28 | Agent Planning 与 ReAct |
| 29 | Workflow 架构与执行引擎 |
| 30 | Human-in-the-Loop 与任务恢复 |
| 31 | MCP 协议与架构 |
| 32 | MCP Server 开发 |
| 33 | MCP Client 开发 |
| 34 | MCP Tool Adapter 集成 |
| 35 | Multi-Agent 架构与 Rig 对比 |
| 36 | Agent Handoff 与协作 |

**验收：** 将 MCP Server 暴露的工具通过统一 Tool 接口接入 Agent，并实现基础任务编排。

### 阶段五：工程化与服务化

| 课次 | 课程名称 |
|---:|---|
| 37 | Agent 安全与 Prompt Injection |
| 38 | Tool Policy、权限和执行隔离 |
| 39 | 可观测性与调用链追踪 |
| 40 | Agent 测试与效果评估 |
| 41 | Agent HTTP 服务开发 |
| 42 | 后台任务、可靠性与性能优化 |

**验收：** 将 Agent 封装为服务，提供会话管理、流式输出、任务控制、日志追踪和基本安全机制。

### 阶段六：综合项目

| 课次 | 课程名称 |
|---:|---|
| 43 | 产品需求分析与范围定义 |
| 44 | 项目架构与模块边界设计 |
| 45 | Agent 核心系统开发 |
| 46 | Memory、RAG、MCP 集成 |
| 47 | 系统测试、安全与服务集成 |
| 48 | 项目部署、文档与复盘 |

**验收：** 完成一个具备 Agent Runtime、工具系统、记忆、知识检索和外部工具接入能力的可运行项目。

## 开发约定

### 代码实践

- 所有阶段性项目和正式作业均使用 Cargo Workspace + Multi-Crate。
- 示例代码应放在职责对应的 Crate 中，不把完整实现堆在单个 `main.rs`。
- `main.rs` 主要负责配置加载、依赖组装和启动应用。
- 新增 Crate 时说明其职责、公开接口、依赖方向和测试范围。
- 示例应提供必要的配置说明、错误处理和运行方式。

### 测试与质量检查

每个阶段都应根据功能增加单元测试和集成测试。常用命令：

```bash
# 格式检查
cargo fmt --all -- --check

# 静态检查
cargo clippy --workspace --all-targets --all-features

# 编译检查
cargo check --workspace

# 执行所有测试
cargo test --workspace

# 查看依赖树
cargo tree

# 审查 Reqwest 依赖
cargo tree -i reqwest
```

如果某条命令因项目尚未启用相关 Feature 或不存在目标而不适用，应根据当前 Workspace 调整，不要为了通过命令而无理由启用所有 Feature。

### 每课教学结构

每一课按以下结构组织：

1. **学习目标：** 说明本课需要掌握的概念和能力。
2. **前置知识：** 列出必要背景，避免隐含跳步。
3. **原理讲解：** 解释机制、协议、数据结构和架构取舍。
4. **库的学习：** 说明库的定位、选择理由、主要 API 和 Feature。
5. **实现分析：** 分析关键源码或核心设计，不为阅读源码而阅读源码。
6. **Rust 实战：** 在现有 Multi-Crate Workspace 中增加或完善功能。
7. **项目集成：** 将本课成果合入贯穿式项目。
8. **课后作业：** 包含编码任务、设计题或测试任务。
9. **验收复盘：** 检查概念、代码、测试和架构边界。

## 阶段验收标准

| 阶段 | 应达到的能力 |
|---|---|
| 阶段一 | 能解释 LLM 消息机制，并使用 Hyper 构建可流式调用模型的 CLI Client |
| 阶段二 | 能独立实现 Agent Loop、Tool Trait、Registry、Executor 和基础执行控制 |
| 阶段三 | 能区分 Context、State、Memory，完成会话持久化和基本 RAG |
| 阶段四 | 能开发 MCP Client / Server，统一接入 MCP 工具，并理解 Workflow 与 Multi-Agent |
| 阶段五 | 能为 Agent 增加安全、可观测性、测试和 HTTP 服务能力 |
| 阶段六 | 能独立完成一个多 Crate、可测试、可部署的个人 AI Agent 项目 |

## 项目边界

本项目优先聚焦于 **LLM 应用开发和 Agent Infrastructure**，不把以下方向作为当前主线：

- 从零训练大语言模型或进行大规模模型微调。
- CUDA Kernel、GPU 算子和分布式模型推理引擎。
- 从零实现向量数据库或完整搜索引擎。
- 一开始就建设复杂的分布式 Agent 集群。
- 为了覆盖生态而逐个学习大量 Agent 框架。
- 在没有明确需求前引入过多数据库、消息队列和基础设施。

这些方向可以在主线项目稳定后，根据实际需求扩展。

## 本地开发

项目逐步搭建过程中，推荐使用近期稳定版 Rust 工具链。具体最低 Rust 版本应在依赖和 CI 配置确定后写入 `rust-toolchain.toml` 或项目文档。

常用环境检查：

```bash
rustc --version
cargo --version
```

创建或扩展 Workspace 时，优先在根目录统一管理成员和常用依赖版本。具体运行命令会随着 CLI 和 Server 应用逐步实现后补充到本节。

## 参考资料

学习时优先查阅项目对应版本的官方文档和规范：

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [Tokio](https://tokio.rs/)
- [Hyper](https://hyper.rs/)
- [Serde](https://serde.rs/)
- [Schemars](https://docs.rs/schemars/)
- [SQLx](https://docs.rs/sqlx/)
- [Qdrant](https://qdrant.tech/documentation/)
- [FastEmbed](https://github.com/Anush008/fastembed-rs)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [rmcp](https://github.com/modelcontextprotocol/rust-sdk)
- [Axum](https://docs.rs/axum/)
- [Rig](https://docs.rig.rs/)

---

## 学习约定

- 按照课程大纲逐课推进，不一次性生成全部课程讲义。
- 完成当前课程作业并通过验收后，再进入下一课。
- 发现技术选型或架构边界存在问题时，先记录问题、分析取舍，再更新路线文档。
- 新增依赖前检查维护状态、Feature、传输后端和传递依赖，尤其遵守不使用 Reqwest 的约束。
- 所有代码实践持续集成到同一个 Cargo Workspace 中，并保持 Multi-Crate 结构。

欢迎通过 Issue 或 Discussion 记录问题、设计决策和学习笔记。
