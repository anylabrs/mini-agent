# 第 02 课：Token、上下文与模型消息机制

> Rust AI Agent 从 0 到 1 · 第一阶段：LLM 应用与网络基础  
> 课程编号：02｜建议学习时间：10–15 小时｜前置课程：第 01 课

## 0. 本课定位

第 01 课建立了 AI、LLM 和 Agent 的基本认知。本课回答一个工程问题：应用把一段对话发送给模型时，模型实际接收到的是什么？

答案不是简单地把聊天记录拼成字符串。应用需要组织系统指令、用户输入、历史消息、工具调用结果和多模态内容，同时考虑 Token 数量、上下文窗口、消息顺序、角色语义和 Provider 协议差异。

本课结束后，我们将建立 Provider-neutral（不绑定具体模型供应商）的内部消息模型，为第 06 课的 LLM Client 和第二阶段的 Agent Loop、Tool System 做准备。

### 学习目标

完成本课后，你应该能够：

1. 解释 Token、Tokenization、上下文窗口和 Token 预算。
2. 说明为什么字符数、单词数和 Token 数不能简单画等号。
3. 区分输入 Token、输出 Token、缓存 Token 和多模态 Token 等计量概念。
4. 理解 System、Developer、User、Assistant、Tool 等消息角色。
5. 解释多轮对话为什么必须保留消息顺序和工具调用关联关系。
6. 设计 Provider-neutral 的内部消息模型。
7. 使用 Rust、Serde 和 Cargo Workspace 实现消息类型、验证规则和序列化测试。
8. 识别上下文窗口、Token 预算、截断和消息裁剪带来的风险。

### 本课不要求

- 训练 Tokenizer 或语言模型。
- 实现完整 Context Builder。
- 实现 Tool Registry、Agent Loop 或 Memory。
- 接入真实 LLM API。
- 复刻每一家 Provider 的全部消息协议。

---

# 1. Token 是什么

## 1.1 从文本到 Token

人类看到的是字符、词语和句子；语言模型通常处理的是 Token ID 序列。

```text
原始文本
  ↓
Tokenizer
  ↓
Token 切分结果
  ↓
Token ID 序列
  ↓
Embedding / 模型计算
```

例如：

```text
"Tokenization is useful."
```

某个 Tokenizer 可能将它切分为若干片段，再映射为整数 ID。切分结果由 Tokenizer、词表及其版本决定。任何示意切分都不能当作所有模型的真实结果。

Token 不等于一个汉字、一个英文单词、一个 Unicode 字符、一个空格分隔字符串或固定长度字节片段。Token 是特定 Tokenizer 词表中的离散单元。

## 1.2 为什么不直接按字符处理

语言模型需要把离散文本映射到有限词表中的 ID。若词表只包含完整单词，会遇到新词、拼写变化、多语言和代码标识符组合等问题。子词或字节层面的 Tokenization，是在词表规模、表达能力和未登录文本处理之间做折中。

常见思路包括：

- BPE（Byte Pair Encoding）及其变体；
- Unigram Language Model；
- WordPiece；
- 基于字节或字节片段的编码方案。

不要假设所有模型使用相同算法或相同词表。

## 1.3 为什么中文 Token 数不能按汉字数估算

中文、英文、代码、数字、URL 和混合文本的 Token 密度可能不同。即使字符数相近，Token 数也可能差异明显。

因此，不要用“字符数除以固定常数”作为可靠 Token 计数。早期可以粗略估算；真正发送请求前，应使用与目标模型匹配的 Tokenizer，或用 Provider 返回的 usage 信息校准。

## 1.4 编码、解码与特殊 Token

Tokenizer 通常提供：

```text
encode(text) -> token_ids
decode(token_ids) -> text
```

需要注意：

1. 解码文本不一定保留原始输入的所有形式细节。
2. 特殊 Token 可能承担消息边界、角色、工具调用或多模态任务标记等结构语义。
3. 普通文本中出现类似特殊 Token 的可见字符串，不一定等同于真正的特殊 Token ID。
4. 不同模型家族的特殊 Token 体系可能不同。

应用层不应把某家模型的特殊 Token 字符串散落在业务代码中，应由 Provider Adapter 负责协议转换。

---

# 2. 上下文窗口与 Token 预算

## 2.1 上下文窗口是什么

上下文窗口（Context Window）表示模型在一次推理中能够处理的上下文容量，通常以 Token 描述，但具体计量规则依模型和服务而异。

一次请求可能包含：

- 系统或开发者指令；
- 当前用户输入；
- 历史对话；
- 工具定义；
- 工具调用和工具结果；
- 图片、音频、视频等多模态输入；
- 模型生成的输出。

所以，上下文窗口不等于“用户最多能输入多少 Token”。

## 2.2 输入预算和输出预算

设：

- `W`：模型允许的上下文容量；
- `I`：本次请求的输入 Token 数；
- `R`：为输出预留的预算；
- `S`：安全余量。

简化预算约束：

```text
I + R + S <= W
```

实际 Provider 可能分别限制输入和输出，也可能采用不同计量方式。这个公式用于理解预算，不是所有 API 的精确规则。

假设可用预算为 32,000 Token，为输出预留 4,000，并留 1,000 安全余量，则输入目标上限可暂按：

```text
32,000 - 4,000 - 1,000 = 27,000
```

规划。这只是计算示例，不代表具体模型规格。

## 2.3 为什么必须留安全余量

Token 估算可能存在误差：

- 本地 Tokenizer 与目标模型不完全匹配；
- 消息角色、分隔符和协议包装可能计入输入；
- 工具定义占用额外 Token；
- 多模态内容不能总按普通文本估算；
- Provider 可能有额外计量规则。

不要把估算值刚好顶到上下文上限。

## 2.4 上下文溢出时怎么办

常见策略：

1. 拒绝请求并明确提示超限；
2. 删除最旧且不再必要的历史消息；
3. 对早期对话生成摘要；
4. 只检索与当前问题相关的历史片段；
5. 压缩结构化工具结果；
6. 限制单个工具输出的最大长度；
7. 为输出预留空间。

每种策略都有信息损失和复杂度。本课先理解数据结构必须支持这些策略；第 16～19 课再系统设计 Context Builder 和 Token Budget。

---

# 3. 模型消息的基本结构

## 3.1 为什么不是简单字符串数组

多轮对话至少需要表达：

- 谁发送了消息；
- 消息内容；
- 消息顺序；
- 是否存在工具调用；
- 工具结果对应哪次调用；
- 是否包含多模态内容；
- 是否有额外元数据。

只保存 `Vec<String>` 会丢失关键语义。更合理的抽象是按顺序保存 `Message` 的 `Conversation`。

## 3.2 常见角色

### System

通常用于设置全局行为、任务背景或高层约束。具体支持方式由 Provider 决定。

### Developer

通常用于应用开发者提供的指令、产品规则或任务约束。部分 API 可能没有独立 Developer 角色，Adapter 需要按目标协议处理。

### User

表示用户输入，可以是文本，也可以包含图片、音频等内容。

### Assistant

表示模型生成的内容。它可能是普通文本、工具调用请求或多模态输出。

### Tool

表示工具执行结果。它应与此前某次 Assistant 发出的工具调用建立关联。

Tool 消息不是“模型自己说的话”，而是外部工具执行后的返回内容。

## 3.3 工具调用是一段消息交互

```text
User:
  帮我计算 12 * 13

Assistant:
  发起 calculator 工具调用
  call_id = call_001
  arguments = {"expression":"12 * 13"}

Tool:
  call_id = call_001
  result = "156"

Assistant:
  计算结果是 156。
```

重要约束：

1. 工具调用请求由 Assistant 发出。
2. 工具结果必须关联正确的 `call_id`。
3. 工具结果之后，模型通常还需要继续生成最终回答。
4. 一个 Assistant 消息可以包含多个工具调用。

应用必须保留每个调用 ID，并准确映射结果。

---

# 4. 多模态消息：建立可扩展认识

文本不是唯一输入。模型 API 可能支持文本、图片、音频、视频帧、结构化空间数据等。

同一条 User 消息可能包含多个内容片段：

```text
User Message
  ├── Text: "这张图片里有什么？"
  └── Image: <image reference>
```

因此，内部消息模型不宜永远把 `content` 定义成 `String`。

需要区分：

- 应用内部的媒体引用；
- Provider API 要求的媒体载荷；
- 远程 URL；
- 文件 ID；
- Base64 数据；
- 模型内部的多模态 Token 或视觉 Patch。

不要假设所有图片都必须 Base64，也不要假设所有 Provider 接受相同媒体字段。

本课不实现真实图片上传、音频编码或视频传输，只建立可扩展的 Content 类型。

---

# 5. Provider-neutral 内部消息模型

## 5.1 为什么需要内部模型

不同模型服务商的请求格式可能在角色名称、多模态结构、工具调用字段、工具结果关联、JSON 输出模式和流式事件等方面不同。

若业务代码直接使用某个 Provider 的请求 JSON，更换服务商时 Agent Core 就会被迫修改。

建议采用两层模型：

```text
Agent Domain Model
       |
       v
Provider Adapter
       |
       v
Provider-specific API JSON
```

本课只实现 Domain Model。第 06 课实现 LLM Client 时再完成协议映射。

## 5.2 本课 Crate 结构

在第 01 课已有 Workspace 的基础上增量修改，不要另建互不相关的项目。

```text
rust-personal-agent/
├── Cargo.toml
├── crates/
│   └── agent-types/
│       ├── Cargo.toml
│       └── src/
│           ├── lib.rs
│           ├── message.rs
│           ├── content.rs
│           ├── tool.rs
│           ├── conversation.rs
│           └── validation.rs
└── apps/
    └── message-lab/
        ├── Cargo.toml
        └── src/
            └── main.rs
```

| Crate | 类型 | 职责 |
|---|---|---|
| `agent-types` | Library | Provider-neutral 消息和工具调用类型 |
| `message-lab` | Binary | 构造消息、序列化、反序列化和演示 |

依赖方向：

```text
message-lab -> agent-types
```

`agent-types` 不依赖 `message-lab`，也不依赖 Hyper、SQLx 或具体 Provider SDK。

## 5.3 Workspace 根 Cargo.toml

如果第 01 课已创建 Workspace，请保留已有成员，只增量添加本课成员。以下为本课示意配置：

```toml
[workspace]
resolver = "2"
members = [
    "crates/agent-types",
    "apps/message-lab",
]

[workspace.package]
edition = "2024"
license = "MIT"
version = "0.1.0"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
thiserror = "2"
```

版本说明：示例依赖约束不等于永久锁定版本。以项目创建时 crates.io 可用版本和官方文档为准，并使用 `Cargo.lock` 固定本次解析结果。

## 5.4 agent-types/Cargo.toml

```toml
[package]
name = "agent-types"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
serde.workspace = true
serde_json.workspace = true
thiserror.workspace = true
```

## 5.5 定义角色

`crates/agent-types/src/message.rs`：

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Role {
    System,
    Developer,
    User,
    Assistant,
    Tool,
}
```

使用枚举可以减少拼写错误，让编译器检查分支，并明确允许的角色集合。

但 Provider 可能使用不同角色或新增角色。未知角色应在 Adapter 边界处理，不要未经设计就污染核心领域类型。

## 5.6 定义内容类型

`crates/agent-types/src/content.rs`：

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ContentPart {
    Text {
        text: String,
    },
    Image {
        source: MediaSource,
        detail: Option<String>,
    },
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum MediaSource {
    Url {
        url: String,
    },
    FileId {
        file_id: String,
    },
    Opaque {
        reference: String,
    },
}
```

说明：

- `ContentPart` 表达消息中的内容片段。
- `MediaSource` 只表达媒体引用，不负责读取文件或上传媒体。
- `Opaque` 表示内部尚未解释的引用标识，不代表可以直接发送给 Provider。
- 未来可增加 Audio、VideoFrame 等类型。
- Provider 序列化格式由 Adapter 决定。

## 5.7 定义工具调用

`crates/agent-types/src/tool.rs`：

```rust
use serde::{Deserialize, Serialize};
use serde_json::Value;

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct ToolCall {
    pub id: String,
    pub name: String,
    pub arguments: Value,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct ToolResult {
    pub call_id: String,
    pub content: String,
    pub is_error: bool,
}
```

使用 `serde_json::Value` 保存参数，是为了在 Provider Adapter 与 Tool System 之间保留动态 JSON 结构。执行具体工具时，再将 JSON 反序列化为工具自己的强类型参数。

## 5.8 定义消息

`crates/agent-types/src/message.rs`：

```rust
use serde::{Deserialize, Serialize};

use crate::{
    content::ContentPart,
    tool::{ToolCall, ToolResult},
};

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Message {
    pub role: Role,
    pub content: Vec<ContentPart>,

    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub tool_calls: Vec<ToolCall>,

    #[serde(skip_serializing_if = "Option::is_none")]
    pub tool_result: Option<ToolResult>,
}
```

这是教学阶段的基础模型，不是完整最终协议。未来可以增加拒绝标记、消息元数据、音频内容和结构化输出等字段。

### 类型不变量

当前结构体仍允许语义不合理的组合，例如 User 消息携带工具调用、Tool 消息缺少结果等。普通结构体不会自动保证这些业务约束。

本课先通过验证函数约束数据；未来可以考虑使用不同消息变体，让非法状态更难构造。

## 5.9 单条消息验证

`crates/agent-types/src/validation.rs`：

```rust
use thiserror::Error;

use crate::{
    message::{Message, Role},
};

#[derive(Debug, Error, PartialEq, Eq)]
pub enum MessageValidationError {
    #[error("tool message must contain a tool result")]
    MissingToolResult,

    #[error("non-tool message cannot contain a tool result")]
    UnexpectedToolResult,

    #[error("tool result call_id cannot be empty")]
    EmptyToolResultCallId,

    #[error("tool call id cannot be empty")]
    EmptyToolCallId,

    #[error("tool call name cannot be empty")]
    EmptyToolName,

    #[error("tool message cannot contain tool calls")]
    ToolMessageContainsCalls,
}

pub fn validate_message(
    message: &Message,
) -> Result<(), MessageValidationError> {
    match message.role {
        Role::Tool => {
            let result = message
                .tool_result
                .as_ref()
                .ok_or(MessageValidationError::MissingToolResult)?;

            if result.call_id.trim().is_empty() {
                return Err(
                    MessageValidationError::EmptyToolResultCallId
                );
            }

            if !message.tool_calls.is_empty() {
                return Err(
                    MessageValidationError::ToolMessageContainsCalls
                );
            }
        }
        _ => {
            if message.tool_result.is_some() {
                return Err(
                    MessageValidationError::UnexpectedToolResult
                );
            }
        }
    }

    for call in &message.tool_calls {
        if call.id.trim().is_empty() {
            return Err(MessageValidationError::EmptyToolCallId);
        }

        if call.name.trim().is_empty() {
            return Err(MessageValidationError::EmptyToolName);
        }
    }

    Ok(())
}
```

这只是基础验证。还需要在 Conversation 层检查跨消息关系，例如 Tool Result 是否能找到前面的 Tool Call。单条 Message 验证无法完成跨消息验证。

## 5.10 定义 Conversation

`crates/agent-types/src/conversation.rs`：

```rust
use crate::message::Message;

#[derive(Debug, Clone, PartialEq, Default)]
pub struct Conversation {
    messages: Vec<Message>,
}

impl Conversation {
    pub fn new() -> Self {
        Self::default()
    }

    pub fn push(&mut self, message: Message) {
        self.messages.push(message);
    }

    pub fn messages(&self) -> &[Message] {
        &self.messages
    }

    pub fn len(&self) -> usize {
        self.messages.len()
    }

    pub fn is_empty(&self) -> bool {
        self.messages.is_empty()
    }
}
```

将字段设为私有，可以让后续校验、追加和状态管理有明确入口。若需要反序列化，应另行设计构造与校验边界，不能因为反序列化成功就跳过领域验证。

## 5.11 Conversation 跨消息校验规则

建议实现 `Conversation::validate()`，至少覆盖：

1. 验证每条 Message。
2. Assistant 发出 Tool Call 时，将调用 ID 登记为待完成。
3. Tool Result 必须引用一个已登记且尚未完成的调用 ID。
4. 同一个调用 ID 不能重复消费结果。
5. 不允许出现无法关联的 Tool Result。
6. 根据当前执行阶段决定是否允许存在尚未完成的 Tool Call。

注意：真实 Provider 对消息排列可能有特定要求。这里建立的是内部领域规则，Provider Adapter 负责转换成目标协议所要求的结构。

---

# 6. Token 计数：接口先行，具体实现后置

## 6.1 为什么不在 agent-types 中绑定某个 Tokenizer

不同模型可能使用不同 Tokenizer。若领域类型直接依赖某个 Tokenizer：

- 更换模型可能修改核心类型；
- 单元测试会受到词表影响；
- 多 Provider 场景会复杂化；
- 领域模型和基础设施职责混杂。

Token 计数更适合作为独立能力。可以先定义概念接口：

```rust
pub trait TokenCounter: Send + Sync {
    fn count_text(
        &self,
        text: &str,
    ) -> Result<usize, TokenCountError>;
}
```

这里只展示设计方向，不要求本课立即把它加入 `agent-types`。最终归属等到 Context Builder 设计时再确定。

## 6.2 Token 计数的三种来源

| 来源 | 优点 | 局限 |
|---|---|---|
| 本地模型 Tokenizer | 请求前估算 | 必须匹配模型和版本 |
| Provider usage | 反映服务端实际计量 | 通常请求完成后才得到 |
| 粗略估算 | 简单快速 | 不适合严格预算 |

实践建议：

- 请求前：本地估算并留安全余量；
- 请求后：读取 Provider usage；
- 长期运行：比较估算与实际用量，观察偏差；
- 多模态：遵循 Provider 对图片、音频等内容的计量说明。

## 6.3 Mock 计数器练习

本课不需要下载真实 Tokenizer 模型。可以先实现一个 Mock：

```rust
pub struct MockTokenCounter;

impl MockTokenCounter {
    pub fn count(&self, text: &str) -> usize {
        // 仅作为测试占位：按 Unicode 字符数估算。
        // 这不是生产环境 Token 计数算法。
        text.chars().count()
    }
}
```

测试中必须明确它是 Mock，不能把结果称为真实 Token 数。

---

# 7. Serde 与协议边界

Serde 负责 Rust 数据结构与数据格式之间的序列化和反序列化。它不负责：

- 判断消息是否符合某 Provider API；
- 估算 Token；
- 检查工具是否真正执行过；
- 处理网络请求；
- 判断用户是否有权限调用工具。

内部类型能够序列化为 JSON，不代表序列化结果可以直接发送给模型服务。

正确方向：

```text
Internal Message
      |
      v
Provider Adapter
      |
      v
Provider Request DTO
      |
      v
HTTP JSON Body
```

Adapter 负责角色映射、内容映射、工具调用字段映射、Provider 特有参数，以及不支持能力的错误或降级策略。第 06 课会正式实现这个边界。

---

# 8. 测试设计

至少覆盖以下测试：

## 8.1 Message 序列化往返

```rust
#[test]
fn message_json_round_trip() {
    let message = Message {
        role: Role::User,
        content: vec![
            ContentPart::Text {
                text: "hello".to_string(),
            },
        ],
        tool_calls: vec![],
        tool_result: None,
    };

    let json = serde_json::to_string(&message).unwrap();
    let decoded: Message = serde_json::from_str(&json).unwrap();

    assert_eq!(message, decoded);
}
```

## 8.2 Tool Call 关联测试

正向用例：

```text
Assistant:
  ToolCall id = call_001

Tool:
  ToolResult call_id = call_001
```

应通过 Conversation 校验。

反向用例：

```text
Assistant:
  ToolCall id = call_001

Tool:
  ToolResult call_id = call_999
```

应校验失败。

## 8.3 非法消息测试

至少验证：

- Tool 消息没有 Tool Result；
- User 消息包含 Tool Result；
- Tool Call ID 为空；
- Tool Name 为空；
- 同一个 Tool Call 被重复返回结果。

## 8.4 多内容片段测试

构造一条同时包含文本和图片引用的 User 消息，验证序列化往返后内容顺序不变。

---

# 9. 常见误区与设计评审

### 误区一：一个 Token 就是一个词

错误。Token 是 Tokenizer 词表中的离散单元，可能是词、子词、字符片段或字节相关片段。

### 误区二：上下文窗口就是用户输入长度

错误。系统指令、历史消息、工具定义、工具结果和多模态输入都可能占用上下文预算，输出预算也需要考虑。

### 误区三：把历史消息拼成一个字符串就够了

不够。角色、顺序、工具调用 ID、多模态内容和消息边界都有语义。

### 误区四：工具调用就是 Assistant 的普通文本

不准确。工具调用通常是结构化消息，必须保留调用名称、参数和调用 ID。

### 误区五：Serde 反序列化成功就代表消息合法

错误。反序列化成功不等于领域规则成立，更不等于 Provider API 接受该结构。

### 误区六：所有 Provider 都有完全相同的角色

错误。内部领域模型可以统一，但 Adapter 必须处理目标 Provider 的能力差异。

### 误区七：Token 数可以用字符数准确换算

错误。字符数只能作为粗略代理，不能替代目标模型 Tokenizer 或 Provider usage。

### 误区八：历史消息越多，回答一定越好

错误。无关、过时或冲突的信息会增加噪声，也可能挤占有效上下文预算。

---

# 10. 本课作业

作业不是写一个孤立 Demo，而是继续完善 Workspace。

## 作业 A：完善领域消息模型（必做）

在 `agent-types` 中实现：

- `Role`
- `ContentPart`
- `MediaSource`
- `ToolCall`
- `ToolResult`
- `Message`
- `Conversation`

要求：

1. 类型具有合理的 `Debug`、`Clone`、`PartialEq`。
2. 需要序列化的类型实现 Serde。
3. 不依赖 Hyper、Reqwest、SQLx 或具体 Provider SDK。
4. 公共 API 从 `lib.rs` 统一导出。
5. 类型和字段命名表达清楚语义。

## 作业 B：Conversation 校验（必做）

实现单条消息校验、Tool Call / Tool Result 关联、重复结果检测、未完成调用检测和合理错误类型。写出正向与反向测试。

## 作业 C：Token 预算练习（必做）

假设：

```text
上下文预算：24,000
输出预留：3,000
安全余量：1,000
当前固定指令估算：2,500
工具定义估算：1,500
```

回答：

1. 留给历史消息和当前输入的预算是多少？
2. 如果历史消息估算为 15,000，当前输入估算为 3,000，是否满足预算？
3. 如果历史消息增加到 18,000，应该优先考虑哪些策略？
4. 为什么不能只删除最后一条消息？
5. 如果某个工具返回 12,000 Token 的长文本，应该在哪个环节限制它？

写出计算过程和设计理由。

## 作业 D：消息协议分析（选做）

选择一个准备在后续使用的模型 API，阅读其官方消息格式文档，整理：

- 支持哪些角色；
- 工具调用如何表达；
- 工具结果如何关联；
- 多模态内容如何表示；
- 流式响应的事件结构；
- 与本课内部消息模型有哪些差异。

只做协议分析，不实现 HTTP 请求。

---

# 11. 验收标准

## 工程验收

```bash
cargo fmt --all -- --check
cargo check --workspace
cargo test --workspace
cargo tree -i reqwest
```

说明：

- `cargo tree -i reqwest` 若没有对应依赖，应显示没有反向依赖关系。
- 如果 Reqwest 不在依赖树中，命令可能以非零状态结束，这是预期的审计结果之一；不要把它误认为代码编译失败。
- 本课不应引入 HTTP Client 依赖。

## 代码验收

- [ ] Workspace 中至少有 `agent-types` 和 `message-lab` 两个 Crate。
- [ ] 消息类型不依赖具体 Provider。
- [ ] 消息可以 JSON 序列化和反序列化。
- [ ] Conversation 保留消息顺序。
- [ ] Tool Call 与 Tool Result 通过 ID 关联。
- [ ] 非法消息组合能够被检测。
- [ ] 测试覆盖正常、异常和边界情况。
- [ ] 没有将 Mock Token 计数器误当成真实 Tokenizer。

## 概念验收

你应该能够不看资料解释：

1. Token 和字符有什么区别？
2. 为什么不同模型的 Token 数可能不同？
3. 上下文窗口为什么不等于用户输入上限？
4. Tool Call 为什么需要 ID？
5. 为什么内部消息模型不应该直接等于 Provider JSON？
6. 为什么 Message 校验和 Conversation 校验是两件事？
7. Token 估算为什么需要安全余量？

---

# 12. 本课交付物

建议最终目录：

```text
rust-personal-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   └── agent-types/
│       ├── Cargo.toml
│       └── src/
│           ├── lib.rs
│           ├── message.rs
│           ├── content.rs
│           ├── tool.rs
│           ├── conversation.rs
│           └── validation.rs
└── apps/
    └── message-lab/
        ├── Cargo.toml
        └── src/
            └── main.rs
```

提交说明建议包括：

- Workspace 目录树；
- 核心类型设计；
- Conversation 校验规则；
- 测试结果；
- Token 预算题答案；
- 你认为当前消息模型还存在哪些不足。

---

# 13. 本课总结与下一课衔接

本课建立了三个重要认识：

1. **Token 是模型输入与输出的基本计量单位之一。** 上下文容量必须通过预算管理，而不是凭字符数猜测。
2. **消息是结构化数据，不是简单字符串。** 角色、顺序、内容片段和工具调用关联关系都必须保留。
3. **内部领域模型与 Provider 协议必须分离。** Agent Core 依赖稳定的内部类型，具体 API 差异由 Adapter 处理。

本课完成后，项目第一次拥有自己的领域消息类型。

下一课进入 Rust 异步编程与项目工程结构，重点学习：

- Future 与 async / await；
- Tokio Runtime；
- Task 与 JoinHandle；
- 多线程 Runtime 与 current-thread Runtime；
- Channel、背压和任务生命周期；
- Cargo Workspace、多 Crate 依赖组织；
- 错误传播、配置与测试。

下一课会在当前 Workspace 上继续增加 Crate，而不是重新创建单体项目。

---

## 参考资料

- Hugging Face Tokenizers 文档：<https://huggingface.co/docs/tokenizers/>
- Hugging Face NLP Course：<https://huggingface.co/learn/nlp-course/>
- OpenAI Tokenizer：<https://platform.openai.com/tokenizer>
- OpenAI API 文档：<https://platform.openai.com/docs/>
- Serde 文档：<https://serde.rs/>
- serde_json 文档：<https://docs.rs/serde_json/>
- The Rust Book：<https://doc.rust-lang.org/book/>
- Cargo Workspaces：<https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html>

> 课程原则：先理解概念和边界，再设计类型；先实现可测试的内部模型，再接入具体 Provider。不要为了提前实现后续功能而把本课范围无限扩大。
