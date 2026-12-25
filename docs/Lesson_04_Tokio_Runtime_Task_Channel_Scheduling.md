# 第 04 课：Tokio Runtime、Task、Channel 与调度机制

> **课程体系：** Rust AI Agent 从 0 到 1 学习计划 V3  
> **阶段：** 阶段一：LLM 与 Rust 异步网络基础  
> **周次 / 课程：** 第 2 周 · 第 04 课  
> **建议投入：** 5–7 小时（原理 2 小时，实验与编码 2–4 小时，测试和复盘 1 小时）  
> **实践语言：** Rust 2021 Edition  
> **核心依赖：** Tokio 1.x  
> **工程约束：** Cargo Workspace + Multi-Crate；不使用 Reqwest；按需启用 Tokio Features

---

## 目录

1. [本课定位与目标](#1-本课定位与目标)
2. [前置知识与环境](#2-前置知识与环境)
3. [Tokio Runtime 的组成](#3-tokio-runtime-的组成)
4. [Current-thread 与 Multi-thread Runtime](#4-current-thread-与-multi-thread-runtime)
5. [Task、spawn 与 JoinHandle](#5-taskspawn-与-joinhandle)
6. [join!、spawn、JoinSet 与 select!](#6-join-spawn-joinset-与-select)
7. [Tokio Channel：mpsc、oneshot、watch](#7-tokio-channelmpsconeshotwatch)
8. [Semaphore：限制并发访问](#8-semaphore限制并发访问)
9. [取消、超时与取消安全](#9-取消超时与取消安全)
10. [背压、关闭和优雅停机](#10-背压关闭和优雅停机)
11. [阻塞任务与 CPU 密集工作](#11-阻塞任务与-cpu-密集工作)
12. [Workspace 实践：构建有界任务调度器](#12-workspace-实践构建有界任务调度器)
13. [实验、观察与性能分析](#13-实验观察与性能分析)
14. [作业](#14-作业)
15. [验收标准与面试表达](#15-验收标准与面试表达)
16. [本课小结与下一课衔接](#16-本课小结与下一课衔接)
17. [官方参考资料](#17-官方参考资料)

---

## 1. 本课定位与目标

### 1.1 本课在 V3 中的位置

第三课已经回答了 Future 如何被 Poll、Pending 如何借助 Waker 恢复、Pin 和 Send / Sync 分别解决什么问题。本课把这些机制放到 Tokio 中，进一步学习 Runtime、任务调度、异步通道和并发控制。

这也是之后 Hyper Client、HTTP Server、SSE 流式读取、并发 Tool Executor 和 Agent Runtime 的基础。

### 1.2 学习目标

完成本课后，应能够：

1. 说明 Tokio Runtime 与线程池、Executor、I/O Driver、Timer Driver 的关系。
2. 区分 Current-thread 与 Multi-thread Runtime，并能写出显式 Runtime Builder。
3. 区分 Future、Task、JoinHandle；理解 `spawn` 的约束。
4. 正确选择 `join!`、`spawn`、`JoinSet` 和 `select!`。
5. 使用 bounded `mpsc` 组织多生产者、单消费者任务队列。
6. 使用 `oneshot` 返回单个任务的执行结果。
7. 使用 `watch` 观察最新状态或配置，而不是将其误用为事件队列。
8. 使用 Semaphore 对外部资源访问设置并发上限。
9. 理解任务取消、超时、背压和优雅关闭。
10. 使用 Cargo Workspace + Multi-Crate 实现带有固定 Worker、任务队列和并发限制的调度器。

### 1.3 本课最终成果

完成一个本地任务调度器：

```text
多个 Producer
      │
      │ submit Job
      ▼
bounded mpsc queue ── 队列满时产生 backpressure
      │
      ▼
固定数量 Worker Tasks
      │
      ├── Semaphore：限制同一时刻进入受限工作区的任务数
      │
      ├── 异步处理（用 sleep 模拟 I/O 等待）
      │
      └── oneshot：把该 Job 的结果返回给对应 Producer

所有 Producer 退出并释放 Sender
      │
      ▼
Receiver 读完缓冲区后返回 None
      │
      ▼
Worker 退出，主程序 await 所有 JoinHandle
```

**重要：** `sleep` 只模拟等待 I/O 的异步工作，不代表真实业务处理。项目重点是任务生命周期、队列、并发上限和关闭语义。

---

## 2. 前置知识与环境

### 2.1 前置知识

需要掌握第三课的：

- Future、Poll、Waker；
- async / await 与状态机；
- Send、Sync、`'static`；
- Arc / Mutex 的基础。

### 2.2 环境检查

```bash
rustc --version
cargo --version
cargo tree
```

本课使用 Tokio 1.x，Feature 明确列出，不使用 `features = ["full"]`。课程开始前核对当前 Tokio 文档以及项目 `Cargo.lock` 中解析出的版本。

### 2.3 本课不做什么

- 不实现自己的 Runtime；
- 不把 Tokio 的内部队列容量或调度阈值当成稳定 API；
- 不构建分布式任务队列；
- 不引入 Redis、消息中间件或 Agent 框架；
- 不把本课的实验 Scheduler 直接认定为生产级任务系统。

---

## 3. Tokio Runtime 的组成

### 3.1 Runtime 不只是线程池

Tokio Runtime 是一个用于驱动异步程序的执行环境，通常包括：

| 组件 | 职责 | 典型例子 |
|---|---|---|
| Executor / Scheduler | Poll 可运行的异步 Task，决定何时运行 | `tokio::spawn` 创建的任务 |
| Worker Threads | 执行被调度的任务 | Multi-thread Runtime 的工作线程 |
| I/O Driver | 感知异步 I/O 资源何时就绪 | TCP Socket 可读、可写 |
| Timer Driver | 管理定时器和时间事件 | `tokio::time::sleep` |
| Tokio Sync | 提供异步任务间协调原语 | `mpsc`、`oneshot`、`watch`、Semaphore |

这些能力并不是互相独立的进程，而是 Runtime 提供的协作设施。

### 3.2 Runtime、Task、Future 的关系

```text
应用代码
  │
  ├── async fn / async block ──► Future
  │                                  │
  └── tokio::spawn(Future) ─────► Task
                                     │
                                     ▼
                               Tokio Runtime
                                     │
                            Executor / Scheduler
                                     │
                             poll Future / Task
                              ┌──────┴──────┐
                              ▼             ▼
                           Ready        Pending
                              │             │
                           完成任务     注册 Waker
                                            │
                                 I/O / Timer / Channel 事件
                                            │
                                         wake()
                                            │
                                      再次调度
```

Future 是计算对象；Task 是 Runtime 管理的调度单元；Runtime 则提供执行和资源驱动环境。

### 3.3 `#[tokio::main]` 做了什么

```rust
#[tokio::main]
async fn main() {
    println!("hello async world");
}
```

这个宏会为应用建立 Runtime，并在 Runtime 中执行异步主函数。概念上可以理解为：

```rust
fn main() {
    let runtime = tokio::runtime::Builder::new_multi_thread()
        .enable_all()
        .build()
        .expect("build runtime");

    runtime.block_on(async {
        println!("hello async world");
    });
}
```

这是帮助理解的示意，不应依赖宏展开的每个内部细节。若使用手动 Builder，要明确启用应用需要的 I/O 和 Timer Driver；否则网络或定时器操作可能无法使用。

### 3.4 显式创建 Runtime

```rust
use tokio::runtime::Builder;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let runtime = Builder::new_multi_thread()
        .worker_threads(4)
        .thread_name("agent-worker")
        .enable_all()
        .build()?;

    runtime.block_on(async {
        println!("runtime is running");
    });

    Ok(())
}
```

说明：

- `new_multi_thread()` 选择多线程调度器；
- `worker_threads(4)` 指定 Runtime 的 Worker Thread 数量；
- `thread_name` 设置工作线程名称前缀；
- `enable_all()` 启用 Tokio 提供的 I/O 与 Timer Driver；
- `build()` 构造 Runtime；
- `block_on()` 在当前调用线程上驱动给定 Future，直到它完成。

生产项目不一定需要手动指定线程数。默认配置通常更合适，只有在了解负载并进行测量后才调整。

---

## 4. Current-thread 与 Multi-thread Runtime

### 4.1 Current-thread Runtime

Current-thread Runtime 使用单个线程驱动异步任务。多个 Task 会在这个线程上协作推进。

```rust
use tokio::runtime::Builder;
use tokio::time::{sleep, Duration};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let runtime = Builder::new_current_thread()
        .enable_all()
        .build()?;

    runtime.block_on(async {
        tokio::spawn(async {
            sleep(Duration::from_millis(100)).await;
            println!("background task finished");
        })
        .await
        .expect("task should finish");
    });

    Ok(())
}
```

Current-thread 的特点：

- 所有任务在当前线程上执行；
- 不会创建 Runtime 的多线程 Worker Pool；
- 适合单线程约束、简单嵌入式运行环境或单线程应用集成等场景；
- Runtime 需要被驱动时才会运行任务。对 Current-thread Runtime，`block_on` 返回后，后台任务不会继续在另一个 Runtime Worker 上自行运行；再次进入 `block_on` 才会继续得到执行机会。

### 4.2 Multi-thread Runtime

Multi-thread Runtime 使用多个 Worker Thread 调度 Task。默认 Worker 数量通常基于系统可用并行度决定，也可以通过 Builder 配置。

```rust
use tokio::runtime::Builder;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let runtime = Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()?;

    runtime.block_on(async {
        let a = tokio::spawn(async { 10 });
        let b = tokio::spawn(async { 20 });

        println!("{}", a.await.unwrap() + b.await.unwrap());
    });

    Ok(())
}
```

特点：

- 多个 Worker Thread 可以执行不同 Task；
- Runtime 可以通过工作窃取等调度机制平衡任务；
- 适合一般服务端异步应用；
- 任务必须满足 `Send` 等跨线程要求。

### 4.3 对比

| 维度 | Current-thread | Multi-thread |
|---|---|---|
| 任务执行线程 | 单个线程 | 多个 Worker Thread |
| 任务并发 | 支持 | 支持 |
| CPU 并行 | 不通过多个 Runtime Worker 实现 | 有机会实现 |
| Task 的 Send 要求 | `spawn` 仍有 Send 要求；`LocalSet` / `spawn_local` 可处理 `!Send` | 普通 `spawn` 要求 Send |
| `block_on` 返回后的后台任务 | 不会在其他 Runtime Worker 上自行继续 | Worker Thread 可在 Runtime 存活期间继续运行任务 |
| 典型场景 | 单线程约束、嵌入式集成 | 一般服务端应用 |

注意：Current-thread 并不代表只能有一个 Task；Multi-thread 也不代表每个 Task 都在不同线程。调度器会根据任务就绪情况分配执行机会。

### 4.4 不要依赖内部调度数字

Tokio 文档会解释当前版本的任务队列、工作窃取、事件轮询时机等实现细节。这些细节可能随版本调整。业务代码应依赖公开 API 与语义，而不是某个版本的队列容量、轮询次数或内部阈值。

---

## 5. Task、spawn 与 JoinHandle

### 5.1 `tokio::spawn`

```rust
let handle = tokio::spawn(async move {
    do_work().await;
    42
});

let result = handle.await?;
```

`spawn` 会把 Future 提交给当前 Runtime，返回一个 `JoinHandle<T>`。任务会开始在后台运行，不需要等到调用者 `.await` JoinHandle 才开始执行。

普通 `tokio::spawn` 的核心约束是：

```rust
F: Future + Send + 'static,
F::Output: Send + 'static,
```

### 5.2 JoinHandle

JoinHandle 是等待任务结束并取得任务输出的句柄：

```rust
let handle = tokio::spawn(async { "finished" });
let output = handle.await?;
println!("{output}");
```

`JoinHandle::await` 本身会返回一个 `Result`：

- `Ok(output)`：任务正常完成；
- `Err(join_error)`：任务异常结束或被取消。

不要在生产代码中无条件 `.unwrap()`；应明确记录或处理异常边界。

### 5.3 丢弃 JoinHandle 不等于取消 Task

一个非常容易误解的行为：**丢弃 JoinHandle 会让任务脱离（detach），并不会自动终止任务。** 任务仍可能在 Runtime 中继续执行，但调用方失去了通过该句柄等待结果的能力。

如需取消任务，应明确保存句柄并调用 `abort()`，或设计协作式取消协议。对 Agent 任务，通常还要考虑被取消任务是否已经产生外部副作用。

### 5.4 任务 Panic

任务内部 Panic 通常会体现在 JoinHandle 返回的 `JoinError` 中，不应假设任务 Panic 会直接以普通 `Result` 的错误形式返回。

```rust
let handle = tokio::spawn(async {
    panic!("unexpected task failure");
});

match handle.await {
    Ok(()) => println!("task finished normally"),
    Err(error) if error.is_panic() => eprintln!("task panicked: {error}"),
    Err(error) if error.is_cancelled() => eprintln!("task was cancelled: {error}"),
    Err(error) => eprintln!("task failed: {error}"),
}
```

### 5.5 `abort()` 的边界

```rust
let handle = tokio::spawn(async {
    loop {
        tokio::time::sleep(std::time::Duration::from_secs(1)).await;
    }
});

handle.abort();
let result = handle.await;
```

取消信号会在任务下一次让出执行权时被处理。取消不是任意时刻强制打断 CPU 指令；如果任务长时间不 `.await`，取消可能无法及时生效。

### 5.6 spawn_local

有些异步任务包含 `Rc` 或其他 `!Send` 状态，不能放入普通多线程 `spawn`。Tokio 提供 `LocalSet` 与 `spawn_local` 用于把这类 Task 约束在同一线程上。

这一能力是特定场景的工具，不应作为绕过 Send 错误的默认方案。当前主线仍以可跨线程调度的 `Send` Future 为主。

---

## 6. join!、spawn、JoinSet 与 select!

这些 API 经常被误认为“都能并发”，但执行模型和生命周期管理不同。

### 6.1 `tokio::join!`

```rust
use tokio::time::{sleep, Duration};

async fn work(id: u8, millis: u64) -> u8 {
    sleep(Duration::from_millis(millis)).await;
    id
}

#[tokio::main]
async fn main() {
    let (a, b, c) = tokio::join!(
        work(1, 300),
        work(2, 100),
        work(3, 200),
    );
    println!("{a}, {b}, {c}");
}
```

`join!` 在当前 Task 中同时推进多个 Future，等所有分支完成后才返回结果。它不会为每个 Future 单独创建 Task，也不保证并行。若某一个 Future 在 Poll 中阻塞线程，其他分支也无法推进。

适用场景：固定数量、生命周期相同、需要全部结果的异步操作。

### 6.2 `tokio::spawn`

`spawn` 将工作拆成独立 Task，由 Runtime 调度。调用方可以在其他工作进行时继续执行；后续通过 JoinHandle 等待结果。

适用场景：任务需要独立生命周期、并发执行、由其他任务或主流程统一管理。

### 6.3 `JoinSet`

当任务数量是动态的，且希望集中收集所有完成结果，可以考虑 JoinSet：

```rust
use tokio::task::JoinSet;

#[tokio::main]
async fn main() {
    let mut set = JoinSet::new();

    for id in 0..5_u32 {
        set.spawn(async move {
            id * 10
        });
    }

    while let Some(result) = set.join_next().await {
        match result {
            Ok(value) => println!("completed: {value}"),
            Err(error) => eprintln!("task failed: {error}"),
        }
    }
}
```

JoinSet 适合管理一组动态生成的 Task。需要注意任务完成顺序通常不等于创建顺序。

### 6.4 `tokio::select!`

`select!` 等待多个异步分支中的一个先完成，执行获胜分支，并取消其余分支对应的 Future：

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    tokio::select! {
        _ = sleep(Duration::from_millis(100)) => {
            println!("timer won");
        }
        _ = sleep(Duration::from_secs(1)) => {
            println!("long timer won");
        }
    }
}
```

注意：`select!` 中的分支 Future 在当前 Task 上并发推进，但不因此变成多线程并行。如果分支中的代码阻塞了线程，其他分支也会受影响。

### 6.5 select! 与取消语义

假设一个分支正在读取网络流，另一个分支等待超时。超时先完成后，流读取 Future 会被丢弃。

被丢弃的 Future 可能失去其内部进度。某些 API 是 cancellation-safe，某些不是。Tokio 文档列出了常见 API 的取消安全情况。

实践原则：

- 使用 `select!` 循环接收消息时，优先选择文档标注为 cancel-safe 的接收操作；
- 对不具备取消安全性的 `read_exact`、`write_all` 等操作，不要轻率地在循环 select 中取消；
- 对有外部副作用的操作，必须区分“取消等待”和“撤销操作”；
- 需要长期进行的工作，应考虑 spawn 为独立 Task，再通过 JoinHandle 或通道观察结果。

### 6.6 选择速查

| 需求 | 优先考虑 |
|---|---|
| 固定几个 Future，全部完成后继续 | `join!` |
| 一项工作需要独立 Task 生命周期 | `spawn` |
| 动态创建很多 Task，集中收集完成结果 | `JoinSet` |
| 等待多个事件，先发生者胜出 | `select!` |
| 需要上限控制动态并发 | `Semaphore` + `JoinSet` / Worker Pool |
| 单次返回一个结果 | `oneshot` |
| 多生产者提交任务 | bounded `mpsc` |

---

## 7. Tokio Channel：mpsc、oneshot、watch

### 7.1 消息传递的核心思想

Channel 用于在异步 Task 之间传递消息。它让任务通过明确的消息边界交互，而不是无节制地共享可变状态。

本课重点学习三类：

- `mpsc`：多生产者、单消费者；
- `oneshot`：一次发送、一次接收；
- `watch`：观察某个值的最新版本。

### 7.2 bounded mpsc

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<String>(8);

    let producer = tokio::spawn(async move {
        tx.send("task-1".to_string()).await?;
        tx.send("task-2".to_string()).await?;
        Ok::<(), mpsc::error::SendError<String>>(())
    });

    while let Some(message) = rx.recv().await {
        println!("received: {message}");
    }

    producer.await.unwrap().unwrap();
}
```

`mpsc::channel(capacity)` 创建有界队列：

- 最多缓存指定数量的消息；
- 队列满时，`send().await` 会等待可用空间；
- Sender 可以 Clone，多个位置可发送消息；
- 一个 Channel 只有一个 Receiver；
- 所有 Sender 被释放且缓冲区读空后，`recv()` 返回 `None`。

### 7.3 bounded 和 unbounded 的区别

| 类型 | 特征 | 风险 / 适用情况 |
|---|---|---|
| bounded mpsc | 缓冲区有容量上限，满时发送方等待 | 可以提供背压，适合任务队列 |
| unbounded mpsc | 发送不会因队列容量等待 | 生产速度长期大于消费速度时，内存可能持续增长 |

Agent Runtime 不应默认使用无界队列承接外部请求。应明确系统能够缓存多少任务，以及队列满时对上游采取什么策略。

### 7.4 oneshot

`oneshot` 用于发送一个结果，典型用途是提交任务后等待该任务的单次返回：

```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (reply_tx, reply_rx) = oneshot::channel::<u32>();

    tokio::spawn(async move {
        let result = 6 * 7;
        let _ = reply_tx.send(result);
    });

    match reply_rx.await {
        Ok(value) => println!("result = {value}"),
        Err(_) => eprintln!("producer dropped without reply"),
    }
}
```

`oneshot::Sender::send` 本身不是 async；Receiver 可以 `.await` 等待唯一结果。如果 Sender 在发送前被丢弃，Receiver 会返回接收错误。

### 7.5 用 mpsc + oneshot 建立请求 / 响应模式

```text
请求方
  │
  ├── 创建 oneshot(tx, rx)
  │
  ├── mpsc.send(Job { payload, reply: tx })
  │
  └── await rx ─────────────────────────────┐
                                             │
任务 Worker                                  │
  │                                          │
  ├── mpsc.recv()                            │
  ├── 执行 payload                            │
  └── reply.send(result) ────────────────────┘
```

这样做的好处是：任务队列只负责传递任务；每个请求使用自己的 oneshot Receiver 等待与该任务对应的结果。不需要让所有请求都监听同一个结果队列，再自己筛选任务 ID。

### 7.6 watch

`watch` 通道只保留最近一次发送的值。多个 Receiver 各自跟踪自己已经看到的版本，适合配置快照、服务状态、最新进度等“只关心最新值”的场景。

```rust
use tokio::sync::watch;

#[tokio::main]
async fn main() {
    let (tx, mut rx_a) = watch::channel("starting");
    let mut rx_b = rx_a.clone();

    tx.send("running").expect("receivers exist");

    rx_a.changed().await.expect("sender is open");
    rx_b.changed().await.expect("sender is open");

    println!("A sees: {}", *rx_a.borrow_and_update());
    println!("B sees: {}", *rx_b.borrow_and_update());
}
```

### 7.7 watch 不是事件日志

假设发送端连续发送：`10`、`20`、`30`。一个长期没有读取的 Receiver 在之后被唤醒时，重点是看到最新值 `30`，而不是保证依次收到 `10`、`20`、`30`。

因此：

- 配置开关、最新运行状态：适合 `watch`；
- 每一条都必须处理的任务事件：使用 `mpsc` 或其他队列；
- 多个订阅者都需要接收每个事件：评估 `broadcast`，并处理容量和 lag；
- 单次回复：使用 `oneshot`。

### 7.8 三类 Channel 速查

| Channel | 发送方 | 接收方 | 缓冲语义 | 常见用途 |
|---|---|---|---|---|
| `mpsc` | 多个 | 一个 | bounded / unbounded | 工作队列、命令队列 |
| `oneshot` | 一个 | 一个 | 单次值 | 单个请求的结果 |
| `watch` | 多个 Sender 可共享 | 多个 Receiver | 只保留最新值 | 配置、状态快照 |

---

## 8. Semaphore：限制并发访问

### 8.1 为什么有了 Worker 还需要 Semaphore

Worker 数量限制的是调度器同时工作的 Worker 数量；Semaphore 限制的是某个共享资源或某段临界工作区允许多少个并发使用者。

例如：

- Worker Pool 有 8 个 Worker；
- 但模型供应商只允许同时进行 3 个请求；
- 就可以给模型请求单独设置 3 个 Semaphore Permit。

这两种限制维度不同，不必设置成相同数值。

### 8.2 基本用法

```rust
use std::sync::Arc;
use tokio::sync::Semaphore;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let semaphore = Arc::new(Semaphore::new(2));
    let mut handles = Vec::new();

    for id in 0..5 {
        let semaphore = Arc::clone(&semaphore);
        handles.push(tokio::spawn(async move {
            let permit = semaphore
                .acquire_owned()
                .await
                .expect("semaphore is open");

            println!("task {id} entered limited section");
            sleep(Duration::from_millis(200)).await;
            println!("task {id} leaving limited section");

            drop(permit); // 释放 Permit
        }));
    }

    for handle in handles {
        handle.await.expect("task should not panic");
    }
}
```

Semaphore 初始化为 2，表示最多允许两个任务持有 Permit。Permit 被 Drop 后归还，其他等待者才可以进入。

### 8.3 acquire 与 acquire_owned

- `acquire()` 返回借用当前 Semaphore 的 Permit；
- `acquire_owned()` 通常通过 `Arc<Semaphore>` 获取拥有型 Permit，适合把 Permit 移入独立 Task；
- Permit 应在受限资源使用完毕后释放；
- 对外部服务限流时，Permit 的生命周期应覆盖真正的请求区间。

### 8.4 Semaphore 与 Mutex 的区别

| 工具 | 同一时刻允许进入的持有者 | 主要语义 |
|---|---:|---|
| Mutex | 1 | 互斥访问共享状态 |
| Semaphore(N) | 最多 N | 限制同时使用资源的数量 |

如果只是保护一个共享数据结构，应考虑 Mutex / RwLock；如果要限制并发请求数或资源槽位，Semaphore 更贴切。

### 8.5 不要把 Permit 忘在错误的作用域

Permit 应使用 RAII 自动释放。不要手动维护一个计数器，却在错误路径、提前返回或 Panic 时忘记减回去。使用作用域控制 Permit 的生命周期：

```rust
let permit = semaphore.clone().acquire_owned().await?;
let response = call_remote_service().await?;
drop(permit);
```

若 `call_remote_service()` 以 `?` 提前返回，Permit 也会因为作用域退出而释放。

---

## 9. 取消、超时与取消安全

### 9.1 Future 被丢弃就是取消的一种形式

异步计算通常由 Future 表示。若一个 Future 尚未完成就被 Drop，它后续不会再被 Poll。这是 `select!` 和 Timeout 能实现取消语义的基础。

但这只保证本地 Future 不再继续执行，并不自动撤销已经提交到远端的 HTTP 请求、已经写入数据库的事务或已经发送出去的邮件。

### 9.2 Timeout

```rust
use tokio::time::{timeout, Duration};

async fn remote_operation() -> Result<String, &'static str> {
    tokio::time::sleep(Duration::from_secs(2)).await;
    Ok("done".to_string())
}

#[tokio::main]
async fn main() {
    match timeout(Duration::from_millis(300), remote_operation()).await {
        Ok(Ok(value)) => println!("{value}"),
        Ok(Err(error)) => eprintln!("operation failed: {error}"),
        Err(_) => eprintln!("operation timed out"),
    }
}
```

`timeout` 包装一个 Future，超过设定时间后返回 Timeout Error，并丢弃正在等待的 Future。

### 9.3 select! 的分支取消

```rust
tokio::select! {
    result = some_operation() => {
        println!("operation finished: {result:?}");
    }
    _ = tokio::signal::ctrl_c() => {
        println!("shutdown requested");
    }
}
```

若 Ctrl-C 分支获胜，`some_operation()` 对应的 Future 会被取消（丢弃）。这不意味着远端副作用必然撤销。

### 9.4 Cancel Safety

Cancel Safety 关注一个 Future 被取消后，重新创建并再次等待是否会丢失已经取得但尚未交付的数据或内部进度。

例子：Tokio 的 `mpsc::Receiver::recv()` 是 cancel-safe；若在 `select!` 中另一个分支先完成，取消本次 `recv()` 不会悄悄吞掉一条已经接收但未返回给调用者的消息。

相反，一些带内部进度的操作不适合在循环中随意取消，例如某些 `read_exact` / `write_all` 场景。使用前应查看具体 API 文档。

### 9.5 取消与业务状态

对于 Agent Tool：

- 取消了等待模型响应，不一定代表模型服务没有处理请求；
- 取消了数据库调用，不一定代表事务没有提交；
- 取消了 Tool Task，不一定能撤销它已经写入外部系统的副作用；
- 重试一个不幂等操作可能造成重复提交。

因此后续 Agent Runtime 需要引入超时预算、幂等键、工具执行状态、取消信号和可恢复记录。

---

## 10. 背压、关闭和优雅停机

### 10.1 背压 Backpressure

假设 Producer 每秒提交 1000 个任务，而 Worker 每秒只能处理 100 个任务。若队列没有上限，积压和内存占用可能持续增长。

有界队列把容量限制放在系统入口：

```text
Producer ──send().await──► bounded queue ──► Worker
                                  │
                         queue reaches capacity
                                  │
                         Producer waits / slows
```

背压不是错误；它是一种把下游容量反馈给上游的控制机制。

### 10.2 队列关闭条件

对于 Tokio bounded mpsc：

- Sender 全部 Drop 后，队列进入关闭状态；
- Receiver 仍可读取缓冲区内已经发送的消息；
- 缓冲区读空后，`recv()` 返回 `None`；
- 如果 Receiver 被提前 Drop，Sender 的 send 会失败。

### 10.3 优雅关闭的基本顺序

一个有队列和 Worker 的服务，合理的关闭顺序通常是：

1. 停止接收新的外部请求；
2. 停止创建新的 Producer / Job；
3. 释放所有不再使用的 Sender；
4. Worker 继续处理队列中已经接受的任务；
5. 队列读空后 Worker 收到 `None` 并退出；
6. 主程序 await 所有 Worker JoinHandle；
7. 最后释放 Runtime 和进程资源。

### 10.4 立即关闭与优雅关闭的差异

- **优雅关闭：** 不再接收新任务，但尽可能把已接受任务处理完；
- **立即关闭：** 放弃未完成工作、取消部分任务或丢弃队列内容；
- **超时关闭：** 在一定时间内优雅等待，超过预算后再执行明确的强制策略。

不要把 Drop 一个 JoinHandle 当作优雅关闭。它只会 detach Task。

### 10.5 为什么 Drop 不能异步等待

Rust 的 `Drop` 不是 async 函数。不能在 `Drop` 中 `.await` 等待队列清空或 Worker 退出。需要明确提供异步 `shutdown().await` 方法，由应用主流程按顺序调用。

### 10.6 本课项目的关闭约定

最终项目采用明确约定：

- 主程序不再启动新的 Producer；
- Producer 完成任务提交并收集结果后退出；
- 所有 `TaskSubmitter` Sender 都离开作用域；
- `TaskEngine::shutdown(self)` 丢弃 Engine 自己的 Sender 并 await Worker；
- 由于所有 Sender 已关闭，Worker 将处理完缓冲区任务，再从 `recv()` 取得 `None` 并退出。

这是课程实验中的正常关闭路径。生产服务还需要把 OS 信号、接入层请求停止、队列关闭、超时和未完成任务持久化设计在一起。

---

## 11. 阻塞任务与 CPU 密集工作

### 11.1 不要在异步任务中阻塞 Runtime Worker

危险操作包括：

- `std::thread::sleep`；
- 长时间不让出执行权的 CPU 循环；
- 可能阻塞很久的同步 I/O；
- 在 Runtime Worker 上调用阻塞式第三方 SDK。

### 11.2 使用 tokio::time::sleep

异步等待：

```rust
tokio::time::sleep(std::time::Duration::from_secs(1)).await;
```

它会在等待期间让出任务执行机会，由 Timer Driver 在到期时唤醒对应任务。

### 11.3 使用 spawn_blocking

```rust
let result = tokio::task::spawn_blocking(|| {
    // 这里执行有界的阻塞操作或短时 CPU 工作
    std::fs::read_to_string("config.txt")
})
.await??;
```

`spawn_blocking` 会把闭包放到允许阻塞的线程池执行。注意：

- 它适合最终会结束的阻塞工作；
- 已经开始执行的 `spawn_blocking` 任务通常不能通过 abort 中止；
- 不应无上限地提交大量 CPU 密集任务；
- CPU 密集工作应考虑专用线程池，并限制并发。

### 11.4 什么时候使用专用线程

如果任务长期不结束、持续轮询某个同步设备或维护长连接式阻塞循环，`spawn_blocking` 并不一定合适。可以评估专用 `std::thread`，通过通道和异步系统交互。

---

## 12. Workspace 实践：构建有界任务调度器

### 12.1 目标与约束

实现一个可运行、可测试的本地调度器：

- 多个 Producer；
- bounded mpsc 任务队列；
- 固定数量 Worker Task；
- Semaphore 限制进入受限处理区的最大并发数；
- 每个 Job 使用 oneshot 返回单独结果；
- 所有 Producer 结束后关闭 Sender；
- Worker 读完队列后退出；
- 主流程等待所有 Worker 结束。

为了让代码聚焦在 Tokio，本课用 `sleep` 模拟异步等待，不引入外部服务。

### 12.2 Workspace 目录

在第三课 Workspace 基础上新增两个 Crate：

```text
rust-personal-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── async-foundation/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       └── gate.rs
│   └── task-engine/
│       ├── Cargo.toml
│       └── src/
│           ├── lib.rs
│           ├── model.rs
│           └── engine.rs
└── apps/
    ├── future-lab/
    │   ├── Cargo.toml
    │   └── src/main.rs
    └── task-runner/
        ├── Cargo.toml
        └── src/main.rs
```

说明：

- `async-foundation` 保留第三课 Future 实验；
- `task-engine` 放置调度器的模型与执行机制；
- `future-lab` 是第三课实验入口；
- `task-runner` 是第四课的应用入口；
- 不把所有代码堆进一个 `main.rs`；也不为了拆分而把每个小函数拆成独立 Crate。

### 12.3 根目录 Cargo.toml

将 Workspace 更新为：

```toml
[workspace]
resolver = "2"
members = [
    "crates/async-foundation",
    "crates/task-engine",
    "apps/future-lab",
    "apps/task-runner",
]

[workspace.package]
version = "0.1.0"
edition = "2021"
license = "MIT"

[workspace.dependencies]
tokio = { version = "1", features = [
    "macros",
    "rt",
    "rt-multi-thread",
    "time",
    "sync",
] }
```

不要为了省事改成 `features = ["full"]`。每次新增 Tokio API 时，先判断它需要哪个 Feature，再只增加当前项目确实使用的能力。

### 12.4 创建新成员

```bash
cargo new --lib crates/task-engine
cargo new --bin apps/task-runner
```

### 12.5 task-engine/Cargo.toml

```toml
[package]
name = "task-engine"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
tokio.workspace = true
```

### 12.6 model.rs：任务模型与结果模型

```rust
use std::time::Duration;

#[derive(Debug, Clone)]
pub struct Job {
    pub id: u64,
    /// 用 Tokio sleep 模拟一次异步等待，单位为毫秒。
    pub simulated_io_ms: u64,
}

impl Job {
    pub fn new(id: u64, simulated_io_ms: u64) -> Self {
        Self {
            id,
            simulated_io_ms,
        }
    }

    pub fn simulated_duration(&self) -> Duration {
        Duration::from_millis(self.simulated_io_ms)
    }
}

#[derive(Debug, Clone)]
pub struct JobResult {
    pub job_id: u64,
    pub worker_id: usize,
    pub elapsed_ms: u128,
}
```

领域模型这里只表达任务输入和执行结果，不在模型里直接存 Tokio Sender 或 Runtime Handle。通道和调度结构属于执行层。

### 12.7 engine.rs：错误类型、请求句柄与调度器

```rust
use std::{
    error::Error,
    fmt,
    sync::Arc,
    time::Instant,
};

use tokio::{
    sync::{mpsc, oneshot, Mutex, Semaphore},
    task::JoinHandle,
    time::sleep,
};

use crate::model::{Job, JobResult};

struct JobEnvelope {
    job: Job,
    reply: oneshot::Sender<JobResult>,
}

#[derive(Debug)]
pub enum StartError {
    ZeroWorkers,
    ZeroQueueCapacity,
    ZeroConcurrencyLimit,
}

impl fmt::Display for StartError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::ZeroWorkers => write!(f, "worker_count must be greater than zero"),
            Self::ZeroQueueCapacity => write!(f, "queue_capacity must be greater than zero"),
            Self::ZeroConcurrencyLimit => {
                write!(f, "max_in_flight must be greater than zero")
            }
        }
    }
}

impl Error for StartError {}

#[derive(Debug)]
pub enum SubmitError {
    QueueClosed,
    WorkerDroppedReply,
}

impl fmt::Display for SubmitError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::QueueClosed => write!(f, "task queue is closed"),
            Self::WorkerDroppedReply => write!(f, "worker stopped before replying"),
        }
    }
}

impl Error for SubmitError {}

/// Producer 持有的提交端。可 Clone，支持多个生产者。
#[derive(Clone)]
pub struct TaskSubmitter {
    sender: mpsc::Sender<JobEnvelope>,
}

/// 一个 Job 对应一个 Ticket，负责接收该 Job 的唯一结果。
pub struct JobTicket {
    receiver: oneshot::Receiver<JobResult>,
}

impl TaskSubmitter {
    /// 入队成功代表 Job 已交给队列，不代表 Job 已执行完成。
    /// 调用方随后通过 Ticket::wait() 等待对应结果。
    pub async fn enqueue(&self, job: Job) -> Result<JobTicket, SubmitError> {
        let (reply_tx, reply_rx) = oneshot::channel();
        let envelope = JobEnvelope {
            job,
            reply: reply_tx,
        };

        self.sender
            .send(envelope)
            .await
            .map_err(|_| SubmitError::QueueClosed)?;

        Ok(JobTicket {
            receiver: reply_rx,
        })
    }
}

impl JobTicket {
    pub async fn wait(self) -> Result<JobResult, SubmitError> {
        self.receiver
            .await
            .map_err(|_| SubmitError::WorkerDroppedReply)
    }
}

pub struct TaskEngine {
    // 持有主 Sender；shutdown 时释放它。
    sender: mpsc::Sender<JobEnvelope>,
    workers: Vec<JoinHandle<()>>,
}

impl TaskEngine {
    /// 必须在 Tokio Runtime 内调用，因为这里会 spawn Worker Task。
    pub fn start(
        worker_count: usize,
        queue_capacity: usize,
        max_in_flight: usize,
    ) -> Result<Self, StartError> {
        if worker_count == 0 {
            return Err(StartError::ZeroWorkers);
        }
        if queue_capacity == 0 {
            return Err(StartError::ZeroQueueCapacity);
        }
        if max_in_flight == 0 {
            return Err(StartError::ZeroConcurrencyLimit);
        }

        let (sender, receiver) = mpsc::channel::<JobEnvelope>(queue_capacity);
        let receiver = Arc::new(Mutex::new(receiver));
        let semaphore = Arc::new(Semaphore::new(max_in_flight));
        let mut workers = Vec::with_capacity(worker_count);

        for worker_id in 0..worker_count {
            let receiver = Arc::clone(&receiver);
            let semaphore = Arc::clone(&semaphore);

            let handle = tokio::spawn(async move {
                worker_loop(worker_id, receiver, semaphore).await;
            });

            workers.push(handle);
        }

        Ok(Self { sender, workers })
    }

    pub fn submitter(&self) -> TaskSubmitter {
        TaskSubmitter {
            sender: self.sender.clone(),
        }
    }

    /// 优雅关闭：调用前应停止 Producer，并释放所有 TaskSubmitter。
    /// 当最后一个 Sender 被释放后，Worker 会读完队列缓冲区再退出。
    pub async fn shutdown(self) -> Result<(), tokio::task::JoinError> {
        let Self { sender, workers } = self;
        drop(sender);

        for worker in workers {
            worker.await?;
        }

        Ok(())
    }
}

async fn worker_loop(
    worker_id: usize,
    receiver: Arc<Mutex<mpsc::Receiver<JobEnvelope>>>,
    semaphore: Arc<Semaphore>,
) {
    loop {
        // Receiver 不能 Clone。Worker 通过短暂持有异步 Mutex 获取下一条 Job。
        // 关键：拿到 Job 后立刻离开锁作用域，不在处理 Job 时持锁。
        let envelope = {
            let mut receiver = receiver.lock().await;
            receiver.recv().await
        };

        let Some(envelope) = envelope else {
            // Sender 全部关闭并且缓冲区读空。
            break;
        };

        let permit = match Arc::clone(&semaphore).acquire_owned().await {
            Ok(permit) => permit,
            Err(_) => break,
        };

        let started = Instant::now();
        sleep(envelope.job.simulated_duration()).await;

        let result = JobResult {
            job_id: envelope.job.id,
            worker_id,
            elapsed_ms: started.elapsed().as_millis(),
        };

        // 先释放受限资源，再发送结果。permit 也会在提前返回时自动 Drop。
        drop(permit);
        let _ = envelope.reply.send(result);
    }
}
```

#### 代码中的关键设计

**1. 为什么任务队列是 bounded mpsc？**

队列容量可以控制待处理任务数量。队列满时 Producer 的 `enqueue().await` 会等待空间释放，形成背压。

**2. 为什么 JobEnvelope 有 oneshot Sender？**

每个任务对应一个单次结果通道。不同 Producer 不必竞争一个公共结果队列，也不需要用一个全局 Map 自己匹配结果。

**3. 为什么 Receiver 用 Arc<tokio::sync::Mutex<...>>？**

Tokio mpsc 只有一个 Receiver，但这里有多个 Worker Loop。异步 Mutex 用于串行取得下一条 Job。拿到 Job 后立即释放锁，各 Worker 可以并发处理不同 Job。

这是便于学习的共享 Receiver 方案。它会在接收端形成竞争和调度开销；更大规模系统可以评估单独 Dispatcher、每 Worker 子队列或 `JoinSet` 模型。

**4. Worker 数与 Semaphore 限额为何分开？**

Worker 数决定有多少 Worker 可以取任务并推进工作流；Semaphore 控制有多少 Worker 可以同时进入受限区。这里设置 4 个 Worker、最多 2 个 Permit，用来演示两个独立维度。

**5. 为什么 shutdown 前要释放所有 TaskSubmitter？**

只要仍有 Sender 存在，Receiver 就不会因为“所有发送端关闭”而得到 `None`。因此主流程必须先停止 Producer 并等待它们结束，再关闭 Engine。

### 12.8 lib.rs

```rust
mod engine;
mod model;

pub use engine::{JobTicket, StartError, SubmitError, TaskEngine, TaskSubmitter};
pub use model::{Job, JobResult};
```

### 12.9 task-engine 测试

在 `crates/task-engine/Cargo.toml` 增加：

```toml
[dev-dependencies]
tokio.workspace = true
```

创建 `crates/task-engine/tests/engine.rs`：

```rust
use task_engine::{Job, StartError, TaskEngine};

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn submits_job_and_receives_matching_result() {
    let engine = TaskEngine::start(2, 2, 1).expect("engine should start");
    let submitter = engine.submitter();

    let ticket = submitter
        .enqueue(Job::new(100, 1))
        .await
        .expect("enqueue should succeed");

    let result = ticket.wait().await.expect("worker should reply");
    assert_eq!(result.job_id, 100);

    drop(submitter);
    engine.shutdown().await.expect("workers should exit");
}

#[test]
fn rejects_zero_workers() {
    let result = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("runtime")
        .block_on(async { TaskEngine::start(0, 4, 2) });

    assert!(matches!(result, Err(StartError::ZeroWorkers)));
}
```

### 12.10 task-runner/Cargo.toml

```toml
[package]
name = "task-runner"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
task-engine = { path = "../../crates/task-engine" }
tokio.workspace = true
```

### 12.11 task-runner/src/main.rs

```rust
use std::{error::Error, time::Duration};

use task_engine::{Job, TaskEngine, TaskSubmitter};
use tokio::sync::watch;

async fn run_producer(
    producer_id: usize,
    submitter: TaskSubmitter,
) -> Result<(), Box<dyn Error + Send + Sync>> {
    let mut tickets = Vec::new();

    // 每个 Producer 连续提交多个任务，不必在每次入队后立即等待结果。
    for offset in 0..4_u64 {
        let job_id = producer_id as u64 * 100 + offset;
        let simulated_io_ms = 150 + (offset % 3) * 80;

        let ticket = submitter
            .enqueue(Job::new(job_id, simulated_io_ms))
            .await?;

        println!("producer {producer_id}: enqueued job {job_id}");
        tickets.push(ticket);
    }

    // 任务结果通过每个 Job 自己的 oneshot 返回。
    for ticket in tickets {
        let result = ticket.wait().await?;
        println!(
            "producer {producer_id}: job {} finished on worker {} in {}ms",
            result.job_id,
            result.worker_id,
            result.elapsed_ms,
        );
    }

    // submitter 在函数返回时 Drop，释放该 Producer 的 Sender clone。
    Ok(())
}

async fn watch_demo() -> Result<(), Box<dyn Error>> {
    let (config_tx, mut receiver_a) = watch::channel(1_u32);
    let mut receiver_b = receiver_a.clone();

    config_tx.send(2)?;

    receiver_a.changed().await?;
    receiver_b.changed().await?;

    println!("watch receiver A sees latest config: {}", *receiver_a.borrow_and_update());
    println!("watch receiver B sees latest config: {}", *receiver_b.borrow_and_update());

    Ok(())
}

#[tokio::main(flavor = "multi_thread", worker_threads = 4)]
async fn main() -> Result<(), Box<dyn Error>> {
    // 4 个 Worker；队列最多缓存 3 个 Job；同一时刻最多 2 个 Job 在受限区运行。
    let engine = TaskEngine::start(4, 3, 2)?;
    let base_submitter = engine.submitter();
    let mut producers = Vec::new();

    for producer_id in 0..3 {
        let submitter = base_submitter.clone();
        producers.push(tokio::spawn(async move {
            run_producer(producer_id, submitter).await
        }));
    }

    // 不再由主流程保留额外 Sender；Producer 结束后队列才会完全关闭。
    drop(base_submitter);

    for producer in producers {
        producer.await??;
    }

    // 此时所有 Producer 已结束，所有 TaskSubmitter clone 均已释放。
    // Worker 会把队列中的任务处理完，再从 recv() 得到 None 并退出。
    engine.shutdown().await?;
    println!("task engine gracefully stopped");

    watch_demo().await?;

    // 让最终输出与任务结果之间有一个明显间隔，便于观察程序已经完成关闭。
    tokio::time::sleep(Duration::from_millis(20)).await;
    Ok(())
}
```

### 12.12 运行项目

```bash
cargo fmt --all
cargo check --workspace
cargo test --workspace
cargo run -p future-lab
cargo run -p task-runner
```

运行 `task-runner` 时重点观察：

- Producer 的入队日志可能交错；
- 同一时刻进入 Semaphore 受限区的任务不超过 2 个；
- 不同 Worker 可以处理不同任务；
- Job 结果回到发起它的 Producer；
- Producer 全部结束后，Worker 正常退出；
- 最终打印 `task engine gracefully stopped`。

任务完成顺序不保证与 Job 创建顺序一致，这是并发执行的正常现象。

### 12.13 依赖和工程检查

```bash
cargo tree
cargo tree -i tokio
cargo tree -i reqwest
cargo tree -e features -i reqwest
```

要求：

- Workspace 所有成员使用根目录统一管理的 Tokio 版本范围；
- 没有循环依赖；
- `task-engine` 不依赖 `task-runner`；
- `task-runner` 只负责启动和组装；
- 当前项目不应引入 Reqwest；
- 提交 `Cargo.lock`，保留本次解析的确定依赖版本。

---

## 13. 实验、观察与性能分析

### 实验 A：Current-thread 与 Multi-thread

使用 Builder 分别构建两种 Runtime，在任务中输出：

```rust
std::thread::current().id()
```

观察线程 ID。Current-thread 下由该 Runtime 驱动的 Task 应在同一线程上执行；Multi-thread 可能由不同 Worker 执行。

**注意：** 一次实验中没有看到多个线程 ID，不代表 Runtime 一定只有一个线程；任务数量、执行时长和调度时机都会影响观测结果。

### 实验 B：join! 与 spawn

用多个 `sleep` Future 分别测试 `join!` 与 `spawn`。记录从开始到全部完成的耗时，解释二者都能并发推进等待型任务，但 Task 生命周期和调度边界不同。

不要以非常短的 sleep 的毫秒差异推导 Runtime 性能。多次运行并关注数量级即可。

### 实验 C：mpsc 背压

1. 将队列容量设为 1；
2. 让 Producer 快速提交多条消息；
3. 让 Consumer 每条消息等待 300ms 再接收下一条；
4. 分别记录每次 `send().await` 的耗时；
5. 解释什么时候发送方开始等待。

### 实验 D：Semaphore 并发上限

把 `max_in_flight` 改成 1、2、4，观察同一时刻受限区的活跃任务数和总耗时。不要把模拟延迟实验当作真实服务的性能基准。

### 实验 E：取消与 JoinHandle

1. Spawn 一个循环 sleep 的 Task；
2. Drop JoinHandle；
3. 观察任务仍继续运行；
4. 再测试 `abort()` 并 await JoinHandle；
5. 解释二者差异。

### 实验 F：CPU 阻塞

在某个异步任务里加入短时 CPU 密集循环，对比 `spawn_blocking`。观察其他异步任务的响应情况。确保实验工作量适中，不要让机器长时间满载。

---

## 14. 作业

### 作业 1：Runtime 对比

实现两个独立运行入口：

- Current-thread Runtime；
- Multi-thread Runtime（至少配置 2 个 Worker）。

每个入口执行 20 个包含异步等待的任务，并记录开始 / 结束时间和线程 ID。解释并发与并行的差异。

### 作业 2：Channel 练习

分别完成：

1. bounded mpsc：多个 Producer 向一个 Consumer 发送任务；
2. oneshot：每个任务得到独立结果；
3. watch：两个 Receiver 观察同一个配置的最新值；
4. 说明为什么不能用 watch 承担必须逐条处理的任务队列。

### 作业 3：Scheduler 增强

在本课 `task-engine` 基础上增加：

- 任务处理错误类型；
- 任务执行总数、成功数、失败数；
- 最大队列容量配置；
- 超时处理；
- Worker Panic 的处理或隔离策略；
- 队列关闭后新提交任务必须得到明确错误。

不要一次性引入数据库或分布式消息系统。

### 作业 4：优雅关闭

增加明确的应用停止流程：

1. 停止新 Producer；
2. 等待 Producer 结束；
3. 释放 Sender；
4. 等待 Worker 排空队列；
5. 对无法按时结束的任务设定关闭预算，并说明超时后采用什么策略。

### 作业 5：工程质量

- [ ] 采用 Cargo Workspace + Multi-Crate；
- [ ] `cargo fmt --all` 通过；
- [ ] `cargo check --workspace` 通过；
- [ ] `cargo test --workspace` 通过；
- [ ] `cargo tree` 中无 Reqwest；
- [ ] 关键错误路径有测试；
- [ ] 说明 queue capacity、worker count、semaphore limit 的关系；
- [ ] 说明任务结果如何准确回到对应 Producer。

---

## 15. 验收标准与面试表达

### 15.1 验收清单

- [ ] 能画出 Tokio Runtime 的主要组成。
- [ ] 能说明 Current-thread / Multi-thread 的不同。
- [ ] 能解释 `#[tokio::main]` 和 Runtime Builder 的作用。
- [ ] 能解释 `spawn` 与 `join!` 的执行边界。
- [ ] 能处理 JoinHandle 的正常结果、Panic 和取消。
- [ ] 能解释 Drop JoinHandle 不会自动取消任务。
- [ ] 能按需求选择 mpsc、oneshot、watch。
- [ ] 理解 bounded channel 的 backpressure。
- [ ] 能用 Semaphore 限制并发访问。
- [ ] 能解释 `select!` 的分支取消和 cancellation safety。
- [ ] 调度器可以在所有 Producer 退出后排空队列并关闭。
- [ ] Workspace 依赖方向清楚，测试通过且没有 Reqwest。

### 15.2 建议的面试表达

**问：Tokio Runtime 是什么？**

参考回答：Tokio Runtime 是异步任务的执行环境，不只是线程池。它包含任务调度与 Future 执行能力，也提供异步 I/O 和 Timer Driver，以及 Channel、Semaphore 等同步原语。Multi-thread Runtime 通过多个 Worker Thread 执行任务；Current-thread Runtime 则在单个线程上推进任务。

**问：join! 和 spawn 有什么区别？**

参考回答：`join!` 在当前 Task 中同时推进多个 Future，等待全部完成，不会自动创建独立 Task，也不保证并行。`spawn` 会创建独立 Task 交给 Runtime 调度，返回 JoinHandle，通常要求 Future 和输出满足 Send + 'static。

**问：为什么使用 bounded mpsc？**

参考回答：bounded mpsc 有队列容量上限，当队列满时发送端需要等待接收端腾出空间，形成背压，避免生产速度长期超过消费能力时队列无限增长。mpsc 适合多个 Producer、一个 Consumer 的任务队列。

**问：mpsc 和 oneshot 如何配合？**

参考回答：mpsc 用于把任务提交给 Worker；每个任务携带一个 oneshot Sender。Worker 完成任务后通过该 Sender 把结果回给提交方对应的 oneshot Receiver，从而把“任务投递”和“单次响应”分开。

**问：Semaphore 和 Mutex 有什么不同？**

参考回答：Mutex 同一时刻只允许一个持有者进入受保护区域；Semaphore 允许最多 N 个 Permit 同时存在，适合限制数据库连接、模型 API 并发请求或其他共享资源的并发使用量。

---

## 16. 本课小结与下一课衔接

本课从 Tokio 的实际运行环境理解了第三课的 Future / Waker：Runtime 驱动 Task，Channel 在 Task 之间传递消息，Semaphore 控制资源并发，`select!` 与 Timeout 处理多事件等待和取消。

本课项目形成了一个有界任务调度器，具备多 Producer、固定 Worker、背压、单任务结果回传和优雅关闭的基本结构。后续 Agent Runtime 的 Tool Executor、模型请求并发控制、后台任务和服务关闭都可以复用这些设计思路。

下一课是 **第 05 课：HTTP 协议、Hyper 1.x 与 Body**。会从 Request / Response、Method、Header、Status Code 和 Body 讲起，再使用 Hyper 实现本地 HTTP Server，为后续模型 API Client 做准备。

---

## 17. 官方参考资料

1. Tokio：[`Runtime`](https://docs.rs/tokio/latest/tokio/runtime/index.html) —— Runtime 类型、调度器和资源 Driver。
2. Tokio：[`Runtime Builder`](https://docs.rs/tokio/latest/tokio/runtime/struct.Builder.html) —— Current-thread / Multi-thread Builder 与启用 Driver。
3. Tokio：[`spawn`](https://docs.rs/tokio/latest/tokio/task/fn.spawn.html) —— Task 创建与 Send / `'static` 限制。
4. Tokio：[`JoinHandle`](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html) —— 等待、detach、abort。
5. Tokio：[`mpsc`](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html) —— 有界 / 无界多生产者单消费者通道。
6. Tokio：[`oneshot`](https://docs.rs/tokio/latest/tokio/sync/oneshot/index.html) —— 一次性结果通道。
7. Tokio：[`watch`](https://docs.rs/tokio/latest/tokio/sync/watch/index.html) —— 最新值观察通道。
8. Tokio：[`Semaphore`](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html) —— 并发 Permit 管理。
9. Tokio：[`select!`](https://docs.rs/tokio/latest/tokio/macro.select.html) —— 多分支等待与取消安全说明。
10. Tokio：[`spawn_blocking`](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) —— 阻塞工作桥接。
11. Tokio 指南：[`Bridging with sync code`](https://tokio.rs/tokio/topics/bridging) —— Runtime 嵌入和同步 / 异步边界。

> **版本核对说明：** Tokio 公开 API 的核心语义以官方文档为准。内部调度器的数据结构、队列参数和实现细节可能在版本间变化，不能依赖这些内部细节构建业务逻辑。

---

**文档版本：** V1.0  
**编写日期：** 2026-12-25  
**对应总计划：** Rust AI Agent Learning Plan V3
