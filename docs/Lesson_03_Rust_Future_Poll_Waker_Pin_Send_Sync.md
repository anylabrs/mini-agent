# 第 03 课：Rust 异步编程核心机制——Future、Poll、Waker、Pin、Send 与 Sync

> **课程体系：** Rust AI Agent 从 0 到 1 学习计划 V3  
> **阶段：** 阶段一：LLM 与 Rust 异步网络基础  
> **周次 / 课程：** 第 2 周 · 第 03 课  
> **建议投入：** 4–6 小时（阅读 1.5–2 小时，编码 2–3 小时，复盘 0.5–1 小时）  
> **实践语言：** Rust 2021 Edition  
> **核心依赖：** 标准库；Tokio 仅用于驱动实验和测试  
> **工程约束：** Cargo Workspace + Multi-Crate；不使用 Reqwest

---

## 目录

1. [本课定位与学习目标](#1-本课定位与学习目标)
2. [前置知识与环境](#2-前置知识与环境)
3. [为什么 Rust 需要异步编程](#3-为什么-rust-需要异步编程)
4. [Future：异步计算的表示](#4-future异步计算的表示)
5. [Poll：Future 的推进协议](#5-pollfuture-的推进协议)
6. [Waker 与 Context：任务如何被唤醒](#6-waker-与-context任务如何被唤醒)
7. [Executor：谁负责持续 Poll](#7-executor谁负责持续-poll)
8. [Pin 与 Unpin：为什么 Future 需要 Pin](#8-pin-与-unpin为什么-future-需要-pin)
9. [Send、Sync 与 'static](#9-sendsync-与-static)
10. [async、await 与状态机](#10-asyncawait-与状态机)
11. [常见误区与问题定位](#11-常见误区与问题定位)
12. [Workspace 实践：实现一个可唤醒的 Future](#12-workspace-实践实现一个可唤醒的-future)
13. [实验与调试](#13-实验与调试)
14. [作业](#14-作业)
15. [验收标准与面试表达](#15-验收标准与面试表达)
16. [本课小结与下一课衔接](#16-本课小结与下一课衔接)
17. [官方参考资料](#17-官方参考资料)

---

## 1. 本课定位与学习目标

### 1.1 本课为什么重要

Tokio、Hyper、数据库客户端和 Agent Runtime 都大量使用异步 Rust。若只会写 `async fn` 和 `.await`，遇到以下问题时通常只能依靠试错：

- 为什么 `async fn` 调用后，函数体没有像普通函数那样立即执行完？
- 为什么一个 Future 返回 `Poll::Pending` 后，Runtime 还能去运行其他任务？
- Future 等待网络数据时，谁会在数据到达后通知 Runtime？
- 为什么 `Future::poll` 的接收者是 `Pin<&mut Self>`？
- 为什么 `tokio::spawn` 要求 Future 满足 `Send + 'static`？
- 为什么在 `.await` 之间持有 `Rc` 可能导致编译失败？
- 为什么异步程序中执行 `std::thread::sleep` 或长时间 CPU 循环会拖慢其他任务？

本课要回答的是这些机制问题，而不是记忆某几个 Tokio API。

### 1.2 学习目标

完成本课后，应能够：

1. 区分同步阻塞、异步等待、并发和并行。
2. 解释 `Future<Output = T>` 的含义，以及 `async fn` 调用返回 Future 的事实。
3. 解释 `poll`、`Poll::Ready`、`Poll::Pending` 的契约。
4. 解释 `Waker`、`Context` 如何把异步事件和任务调度连接起来。
5. 描述 Executor 驱动 Future 的基本循环。
6. 解释 `Pin` 保证的是什么、它不保证什么，以及 `Unpin` 的作用。
7. 理解 `Send`、`Sync`、`'static` 与多线程任务调度的关系。
8. 使用标准库实现一个最小的、可以被外部事件唤醒的 Future。
9. 使用 Cargo Workspace 将基础库和实验程序分离。

### 1.3 本课知识地图

```text
async fn / async block
        │ 创建一个 Future 值
        ▼
     Future
        │ Executor 调用 poll
        ▼
  poll(Context)
   ├── Ready(value) ──► Future 完成
   └── Pending
          │ Future 注册 / 保存 Waker
          ▼
     外部事件发生
          │ Waker::wake()
          ▼
    Executor 将任务重新调度
          │ 再次 poll
          └── ...

Pin：约束 Future 在被 Pin 后不被非法移动
Send：值能否安全地在线程间转移
Sync：共享引用能否安全地在线程间共享
' static：类型不包含短生命周期借用
```

---

## 2. 前置知识与环境

### 2.1 前置知识

建议已经掌握：

- Rust 所有权、借用、生命周期的基础规则；
- `struct`、`enum`、Trait、泛型；
- `Result`、`Option`、闭包；
- `Arc`、`Mutex` 的基本用途；
- 第二课的消息类型与 Workspace 基本概念。

若对 Trait、借用或生命周期仍不熟悉，应先补齐对应基础，不要把异步编译错误简单归因于 Tokio。

### 2.2 工具链

```bash
rustc --version
cargo --version
rustup show
```

本课不锁定具体 Patch 版本。项目采用 Rust 2021 Edition。每次正式开始课程时，应查看当前稳定版 Rust 和 Tokio 文档，并把实际解析的依赖版本保存在 `Cargo.lock` 中。

---

## 3. 为什么 Rust 需要异步编程

### 3.1 同步阻塞 I/O

假设程序要请求三个远程服务，每个请求都需要等待网络返回。使用同步阻塞 API 时，当前线程发起请求后，可能一直阻塞到结果返回：

```text
线程 A：请求服务 1 ───────── 等待网络 ───────── 收到结果
线程 B：请求服务 2 ─── 等待网络 ─── 收到结果
线程 C：请求服务 3 ─────────── 等待网络 ─────── 收到结果
```

一种解决方式是为并发请求创建更多线程。线程模型直观，但线程本身需要栈空间、调度与上下文切换；连接数很大时，线程数量也会带来资源成本。

### 3.2 异步 I/O

异步 I/O 的思路不是让“等待”消失，而是让等待时不必一直占用一个线程执行阻塞操作：

```text
任务 A：发起 I/O ── Pending ──────────────── 被唤醒后继续
任务 B：发起 I/O ── Pending ── 被唤醒后继续
任务 C：计算 / 处理数据 ───────── 完成

Runtime：在任务等待时，继续驱动其他已经就绪的任务
```

当任务等待的事件尚未发生时，Future 暂时返回 `Pending`。事件发生后，底层驱动通过 Waker 通知执行器重新调度任务。

### 3.3 异步、并发、并行不是同一个概念

| 概念 | 含义 | 是否要求多个 CPU 核心 |
|---|---|---:|
| 异步 | 等待事件时可以挂起，不必阻塞当前执行线程 | 否 |
| 并发 | 多个任务在同一时间范围内推进，可能交替执行 | 否 |
| 并行 | 多个任务在同一时刻由不同执行单元执行 | 通常是 |
| 多线程 | 使用多个 OS 线程执行工作 | 不代表一定有有效并行 |

单线程 Runtime 也可以并发运行大量异步任务；多线程 Runtime 则有机会把可运行任务分配到不同工作线程上。

### 3.4 异步不等于更快

异步主要改善 I/O 等待期间的线程利用率与并发组织方式。对于纯 CPU 密集计算，写成 `async` 并不会自动增加计算速度。一个不执行 `.await`、长时间占用 CPU 的异步任务，仍可能阻碍同一工作线程上的其他任务。

**判断原则：**

- 等网络、定时器、异步通道：通常适合异步 API；
- 等待同步文件或第三方阻塞 API：评估 `spawn_blocking` 或专用线程；
- 大量纯 CPU 计算：考虑专用计算线程池或 Rayon 等方案；
- 不要为了“看起来异步”把所有函数都改成 `async fn`。

---

## 4. Future：异步计算的表示

### 4.1 Future 是什么

标准库的 Future Trait 可以概括为：

```rust
pub trait Future {
    type Output;

    fn poll(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Self::Output>;
}
```

Future 是一个表示“未来可能产生结果的计算”的值。它可能尚未开始、正在等待外部事件，也可能已经完成。

`Future<Output = T>` 表示：当这个异步计算最终完成时，它会产出一个 `T`。

例如：

```rust
async fn load_user_name() -> String {
    // 实际项目中可能在这里发起数据库或网络操作
    "Ada".to_string()
}

async fn example() {
    let future = load_user_name(); // 得到 Future 值
    let name = future.await;       // 等待 Future 完成
    println!("{name}");
}
```

`load_user_name()` 的调用结果不是 `String`，而是一个实现了 `Future<Output = String>` 的值。只有当这个 Future 被执行器驱动并完成后，才能得到 `String`。

### 4.2 Future 通常是惰性的

调用普通函数时，函数体会立即执行，直到返回或发生控制流转移。调用 `async fn` 时，通常是构造一个表示异步计算的 Future；其函数体由后续的 Poll 推进。

```rust
async fn task() {
    println!("future body is being polled");
}

fn main() {
    let _future = task();
    // 到这里仅创建了 Future；没有在此处把异步函数体执行到完成。
}
```

注意：创建 Future 的表达式本身仍会执行必要的捕获与构造逻辑，但 `async` 函数体中的异步流程要由执行器驱动。

### 4.3 Future 与 Task 的区别

- **Future：** 一个异步计算值，描述“要做什么 / 当前做到哪一步”。
- **Task：** 运行时管理和调度的执行单元，通常包含要驱动的顶层 Future 及调度状态。

一个 Future 不必然已经成为 Tokio Task。直接在另一个异步函数中 `.await` 它时，它通常作为当前 Task 的一部分被推进；调用 `tokio::spawn` 则把 Future 提交为一个独立调度的 Task。

### 4.4 Future 的状态

可以将 Future 的生命周期理解为：

```text
              创建 Future
                   │
                   ▼
              尚未完成
                   │ poll
          ┌────────┴────────┐
          ▼                 ▼
      Pending             Ready(value)
          │                 │
  外部事件 / Waker          完成
          │                 │
          └── 再次 poll      └── 不应再轮询
```

这是概念示意。实际 Future 类型可能包含多个状态、局部变量和子 Future。

---

## 5. Poll：Future 的推进协议

### 5.1 Poll 的定义

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

- `Poll::Ready(value)`：当前 Future 已完成，并给出最终结果。
- `Poll::Pending`：当前 Future 还不能完成；执行器可以先去运行其他任务，之后在收到唤醒通知时再次 Poll。

### 5.2 `poll` 的三个关键要求

**第一：不能把等待写成阻塞。**

Future 的 `poll` 应快速判断当前状态。如果需要等待网络或定时器，应该注册唤醒机制并返回 `Pending`，而不是在 `poll` 里面循环等待。

错误思路：

```rust
// 伪代码：不要这样实现 Future
fn poll(...) -> Poll<()> {
    while !network_data_ready() {
        // 持续占用线程等待，Runtime 无法有效运行其他任务
    }
    Poll::Ready(())
}
```

**第二：返回 `Pending` 时，必须确保有合理的后续推进路径。**

典型做法是把当前 `Context` 中的 Waker 保存到等待状态里；当对应事件发生时，调用它唤醒任务。否则 Future 可能永久停留在 `Pending`，即使外部条件已经满足也没有机会再次运行。

**第三：完成后遵守 Future 契约。**

Future 一旦返回 `Ready`，调用者就应把它视为完成，不应继续轮询同一个已完成 Future。标准库文档明确说明了这一点。

### 5.3 谁调用 poll

应用开发者通常使用 `.await`，而不是自己手工调用 `poll`。执行器负责：

1. 首次 Poll 一个任务；
2. 如果 Future 返回 `Ready`，提取结果并结束该任务；
3. 如果 Future 返回 `Pending`，暂时停止推进它；
4. 等待 Waker 通知任务具备再次运行的可能；
5. 再次 Poll。

### 5.4 `Pending` 不表示“线程睡眠”

`Pending` 是 Future 与执行器之间的协议结果。它本身不会自动让 OS 线程睡眠，也不代表任务一定在等待网络。执行器可继续 Poll 其他就绪任务；当没有可运行任务时，Runtime 的 I/O / Timer Driver 等机制才会等待系统事件。

---

## 6. Waker 与 Context：任务如何被唤醒

### 6.1 Context

`poll` 接收 `&mut Context`。Context 提供与当前任务相关的信息，其中最关键的是 Waker：

```rust
let waker = cx.waker();
```

Future 可以克隆这个 Waker，并在稍后的外部事件回调中调用它。

### 6.2 Waker

Waker 是一个任务唤醒句柄。调用 `wake()` 或 `wake_by_ref()`，是在通知执行器：这个任务可能已经具备继续执行的条件，请把它重新纳入调度。

典型流程：

```text
Future::poll(cx)
   │
   ├─ 条件已满足 ─────────────► Ready(value)
   │
   └─ 条件未满足
         │
         ├─ 保存 cx.waker().clone()
         └─ 返回 Pending
                    │
              外部事件到达
                    │
              保存的 Waker::wake()
                    │
             Executor 重新调度任务
                    │
                再次 poll
```

### 6.3 Waker 不是“直接执行 Future”

`wake()` 不等于直接调用 Future 的 `poll()`。它只是通知 Executor 任务应该再次被调度。具体什么时候执行、由哪个工作线程执行，取决于 Runtime 的调度策略。

Waker 可以从另一个线程被调用。比如：

- I/O Reactor 检测到 Socket 可读；
- 定时器到期；
- 其他线程完成一次阻塞工作；
- 异步通道收到新消息。

### 6.4 为什么要保存最新的 Waker

一个 Future 在不同的 Poll 调用中可能收到不同的 Waker。正确实现通常应保存最近一次 Poll 提供的 Waker（或等价的唤醒目标），而不是永久使用第一次收到的 Waker。

如果已保存的 Waker 与当前 Waker 指向同一唤醒目标，可以用 `will_wake` 避免不必要的替换：

```rust
if !saved_waker
    .as_ref()
    .is_some_and(|saved| saved.will_wake(cx.waker()))
{
    saved_waker = Some(cx.waker().clone());
}
```

这段逻辑仅展示 Waker 更新原则；真正的自定义 Future 还必须保证状态同步和并发安全。

### 6.5 忙轮询与自唤醒

如果 Future 每次 `poll` 都无条件 `wake_by_ref()`，然后立即返回 `Pending`，执行器就可能不断重新调度它，形成高 CPU 的忙循环。

本课的自定义 Future 会等待真实的 `complete()` 事件后再唤醒，不会通过无限自唤醒模拟等待。

---

## 7. Executor：谁负责持续 Poll

### 7.1 Executor 的职责

Executor（执行器）负责把 Future 从“一个值”变成实际推进的计算。简化后可理解为：

- 持有可运行任务的队列；
- 调用任务中的 Future 的 `poll`；
- 处理 `Ready` 完成；
- 处理 `Pending` 与 Waker 注册；
- 接到 Waker 通知后重新安排任务。

### 7.2 极简伪代码

下面是执行器的概念模型，不是可直接用于生产的 Executor 实现：

```rust
loop {
    let Some(task) = ready_queue.pop() else {
        wait_for_io_or_timer_event();
        continue;
    };

    match task.poll() {
        Poll::Ready(output) => finish_task(output),
        Poll::Pending => {
            // 等待 Waker 在任务具备进展条件时重新排队
        }
    }
}
```

真正的 Runtime 还需要处理任务所有权、唤醒并发、队列、I/O 驱动、定时器、取消、任务异常等问题。因此，不建议把自制 Executor 当成 Tokio 的替代品。本课只实现一个 Future，用于理解执行器与 Future 的契约。

### 7.3 Tokio 在这套模型中的位置

Tokio 不只是一个线程池。它提供：

- Future / Task 的执行与调度；
- 异步 I/O 资源驱动；
- 定时器；
- 异步同步原语，例如 `mpsc`、`oneshot`、`Semaphore`；
- 任务管理、阻塞任务桥接等能力。

下一课将从 Runtime、Task、Channel 和调度行为继续展开。

---

## 8. Pin 与 Unpin：为什么 Future 需要 Pin

### 8.1 移动一个值通常意味着什么

Rust 允许大多数值在内存中移动。例如把值从一个变量赋给另一个变量，或把值放入容器时，值的存储位置可能发生变化。对普通拥有数据的结构体，这通常完全安全。

但某些数据结构在内部保存了指向自身字段的引用。如果整个结构体被移动，内部引用可能仍指向旧位置，形成悬垂指针风险。

### 8.2 async Future 为什么可能涉及自引用

考虑：

```rust
async fn example() {
    let text = String::from("hello");
    let borrowed = &text;

    tokio::task::yield_now().await;

    println!("{borrowed}");
}
```

在 `.await` 处，函数可能暂停。为了之后继续执行，编译器生成的 Future 必须保存跨越暂停点仍然存活的局部状态。概念上，保存的状态可能包含拥有的数据和对该数据的借用。

这意味着某些 Future 的内部状态可能具有自引用性质。若这种 Future 在被轮询期间随意移动，内部引用可能失效。

注意：编译器生成的真实状态机布局是编译器实现细节，上面的结构只是帮助理解的概念模型。

### 8.3 Pin 的核心含义

`Pin<P>` 表示通过指针 `P` 访问一个被 Pin 约束的值。对于没有实现 `Unpin` 的类型，安全 API 不允许在 Pin 期间把被指向的值随意移动出来；该值必须保持在原位置直到销毁。

常见写法：

```rust
use std::{future::Future, pin::Pin};

type BoxFuture<T> = Pin<Box<dyn Future<Output = T> + Send + 'static>>;

fn answer() -> BoxFuture<u32> {
    Box::pin(async move { 42 })
}
```

`Box::pin` 把 Future 放在堆分配的 Box 中，并返回 Pin<Box<...>>。Box 的指针值可以移动，但被 Pin 约束的堆上 Future 不会因此被安全代码移动出来。

### 8.4 Pin 不意味着什么

Pin **不等于**：

- 值完全不可变；
- 不能通过 Pin 调用任何方法；
- 所有类型都必须使用 Pin；
- 对象永远不会被释放；
- 可以忽略 Rust 的借用规则。

Pin 关注的是被指向对象的位置稳定性，不是普通意义上的“只读”。

### 8.5 Unpin

`Unpin` 是一个 Marker Trait。大多数普通类型都会自动实现 `Unpin`。实现了 `Unpin` 的类型可以安全地移动，因此 Pin 对它们的移动限制不再提供额外约束。

这也是为什么一些简单 Future 即使使用 `Pin<&mut Self>`，仍然可以通过安全 API 访问其内部字段；它们可能是 `Unpin` 的。

### 8.6 为什么 Future::poll 要 Pin

`Future::poll` 的签名使用：

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
```

该接口允许执行器安全地驱动那些内部可能存在自引用状态的 Future。即使某个具体 Future 是 `Unpin`，Trait 的统一接口仍然使用 Pin。

### 8.7 本阶段的实践规则

- 使用 `async fn` 和 `.await` 时，通常由编译器与 Runtime 处理 Pin 细节。
- 使用 `tokio::pin!`、`Box::pin` 或 Future Trait Object 时，理解 Pin 的目的即可。
- 暂时不手写 `unsafe` Pin Projection。
- 不要随意使用 `Pin::get_unchecked_mut`、`Pin::new_unchecked` 等 unsafe API。
- 后续只有在实现复杂 Future、Stream 或底层 Runtime 时，再深入学习 Pin Projection。

---

## 9. Send、Sync 与 'static

这三个概念经常一起出现在异步编译错误中，但它们解决的是不同问题。

### 9.1 Send：值能否在线程间转移

`Send` 的含义是：一个值可以安全地从一个线程转移到另一个线程。

例子：

- `String` 实现 `Send`；
- `Arc<T>` 是否实现 `Send`，取决于 `T` 的线程安全属性；
- `Rc<T>` 不是 `Send`，因为其引用计数不是为线程间并发访问设计的。

多线程 Runtime 可能在不同工作线程上调度同一个 Task。因此 Tokio 的 `spawn` 要求传入 Future 为 `Send`。

### 9.2 Sync：共享引用能否在线程间共享

`Sync` 的定义可以理解为：若 `T: Sync`，那么 `&T` 可以安全地在线程间转移。

- `Send` 讨论“拥有的值能否跨线程移动”；
- `Sync` 讨论“共享引用能否跨线程共享”。

`Arc<T>` 只提供原子引用计数，不会自动让任何 `T` 都变得线程安全。若内部值不能安全共享，`Arc` 也不能把它变成 `Sync`。

### 9.3 'static：不是“永远不释放”

`'static` 作为 Trait Bound 时，通常表示这个类型不包含受某个较短作用域约束的借用。

```rust
let owned = String::from("hello");
let future = async move {
    println!("{owned}");
};
```

Future 拥有 `String`，不借用外部栈变量，因此有机会满足 `'static`。

对比：

```rust
let text = String::from("hello");
let borrowed = &text;

let future = async {
    println!("{borrowed}");
};
```

这个 Future 借用了局部变量 `text`，因此不能不受限制地被放到比 `text` 更长的任务生命周期里。

`'static` 不代表值必须永远存在于进程中。一个满足 `'static` 的值仍然可以在任务完成后立即被释放。

### 9.4 Tokio::spawn 的边界

Tokio 的典型 `spawn` 签名约束为：

```rust
F: Future + Send + 'static,
F::Output: Send + 'static,
```

原因：

1. Task 可能在线程之间移动，因此 Future 要 `Send`；
2. Task 可能在创建它的函数返回后继续运行，因此不能借用一个已经离开作用域的局部变量；
3. 任务输出也可能跨线程返回给等待者，因此输出要求 `Send + 'static`。

### 9.5 为什么 Rc 跨越 await 会失败

```rust
use std::rc::Rc;

async fn not_send() {
    let value = Rc::new(7);
    tokio::task::yield_now().await;
    println!("{value}");
}
```

这里的 `Rc` 在 `.await` 后仍然会被使用，因此必须被保存到 Future 的状态中。Future 因为包含 `Rc` 而不满足 `Send`，不能传给多线程 `tokio::spawn`。

如果 Rc 在 `.await` 之前已经完全使用并离开作用域，则它未必会成为跨暂停点保存的状态：

```rust
async fn send_compatible() {
    {
        let value = Rc::new(7);
        println!("{value}");
    } // Rc 在 await 前销毁

    tokio::task::yield_now().await;
}
```

是否满足 `Send` 由 Future 真正需要保存的状态决定，而不是简单检查函数源码里是否出现过 `Rc`。

### 9.6 常见解决方式

- 让异步任务拥有必要数据：使用 `async move`、`String`、`Arc`；
- 让 `Rc` 等非 Send 值的作用域结束于 `.await` 之前；
- 需要跨线程共享可变状态时，评估 `Arc<Mutex<T>>` 或 Tokio 同步原语；
- 如果确实需要 `!Send` Future，了解 `LocalSet` / `spawn_local`，不要为了绕过编译器而随意改架构。

### 9.7 `Arc<Mutex<T>>` 的边界

`Arc` 只解决引用计数的跨线程共享；`Mutex` 负责对内部数据的互斥访问。它们不是“加上就线程安全”的魔法组合。

- 临界区应尽量短；
- 不要在持有标准库 Mutex Guard 时执行长时间 `.await`；
- Tokio 的异步 Mutex 允许 Guard 跨 `.await`，但这不意味着应该无节制地长时间持锁；
- 能用消息传递表达所有权转移时，应优先考虑消息传递是否更简单。

---

## 10. async、await 与状态机

### 10.1 async fn 是语法糖

```rust
async fn fetch_name() -> String {
    let user_id = 10;
    tokio::task::yield_now().await;
    format!("user-{user_id}")
}
```

编译器会把异步流程转换成一个实现 Future 的状态机。每个 `.await` 都是潜在的暂停点；暂停点之后还要继续使用的局部状态，需要被保存在 Future 中。

不要把它理解成“编译器开了一个线程”。`async fn` 本身不会创建线程，也不会自动创建独立 Task。

### 10.2 `.await` 的作用

`.await` 表示当前异步流程等待子 Future 完成：

- 子 Future 返回 `Ready`：当前流程取得结果，继续向下执行；
- 子 Future 返回 `Pending`：当前外层 Future 也会暂时返回 `Pending`，由执行器稍后再继续驱动。

`.await` 是协作式挂起点，不是 OS 线程阻塞点。

### 10.3 为什么 CPU 循环很危险

```rust
async fn bad_cpu_task() {
    // 这个循环没有 await，也没有主动让出执行权
    let mut total = 0_u64;
    for n in 0..10_000_000 {
        total = total.wrapping_add(n);
    }
    println!("{total}");
}
```

如果计算足够长，它会占用当前工作线程，直到函数返回或执行到能让出执行权的位置。对 CPU 密集任务应评估 `spawn_blocking` 或专用计算线程池；对异步 I/O 则使用真正的异步 API。

### 10.4 join! 和 spawn 的区别预告

- `tokio::join!`：在当前任务中同时推进多个 Future，等待全部完成；不会自动创建独立 Task，也不保证并行。
- `tokio::spawn`：创建独立 Task，交给 Runtime 调度，受 `Send + 'static` 约束。

第四课会系统比较这两种方式，并实验当前线程与多线程 Runtime。

---

## 11. 常见误区与问题定位

| 误区 | 正确认识 |
|---|---|
| `async` 会自动开线程 | `async` 构造 Future；是否创建 Task、使用多少线程由执行环境决定 |
| Future 返回 `Pending` 就会自动再执行 | Future 必须通过 Waker 等机制保证后续有机会被再次 Poll |
| Waker 会直接执行 Future | Waker 通知 Executor 重新调度任务，不直接调用 `poll` |
| `Pin` 代表不可变 | Pin 约束的是被指向值的位置稳定性，和只读不是一回事 |
| 所有 Future 都不能移动 | 实现 `Unpin` 的类型可移动；Pin 对 `!Unpin` 类型施加位置约束 |
| `'static` 意味着永不释放 | 它主要描述类型不含短生命周期借用；值仍可正常释放 |
| `Arc` 自动使内部值线程安全 | `Arc` 只管理共享所有权，内部类型仍需满足 Send / Sync 要求 |
| `.await` 等于阻塞当前线程 | `.await` 允许当前 Task 挂起，Runtime 可推进其他任务 |
| Future 可以无限次 Poll | Future 返回 Ready 后，调用者不应再次 Poll 同一完成状态的 Future |
| CPU 计算改成 async 就会并行 | async 不会自动增加 CPU 并行度 |

### 常见编译错误排查顺序

1. 检查错误发生在 `tokio::spawn`、`Box<dyn Future>` 还是其他 Trait Bound 位置；
2. 查看编译器指出的具体类型是否实现 `Send` / `Sync`；
3. 检查该值是否跨越 `.await` 存活；
4. 检查 Future 是否借用了局部变量，导致不满足 `'static`；
5. 检查 Trait Object 是否需要显式写出 `Send`、生命周期或输出类型；
6. 最后再考虑 `Arc`、`Mutex`、`Box::pin` 等工具，不要先用包装类型掩盖根因。

---

## 12. Workspace 实践：实现一个可唤醒的 Future

本节不是为了自己实现 Runtime，而是通过一个最小 Future 看清楚 `poll`、`Waker`、外部事件之间的关系。

### 12.1 设计目标

实现 `Gate`：

- `Gate` 被 `.await` 时，如果还未完成，返回 `Pending`；
- `poll` 保存当前任务的 Waker；
- 外部持有的 `GateCompleter` 调用 `complete()`；
- `complete()` 将状态标记为完成，并唤醒已保存的 Waker；
- Future 被再次 Poll 后返回 `Ready(())`。

### 12.2 Workspace 结构

本课只建立支撑当前学习的两个成员，不提前创建未来所有 Crate：

```text
rust-personal-agent/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   └── async-foundation/
│       ├── Cargo.toml
│       └── src/
│           ├── lib.rs
│           └── gate.rs
└── apps/
    └── future-lab/
        ├── Cargo.toml
        └── src/
            └── main.rs
```

创建命令：

```bash
mkdir -p rust-personal-agent
cd rust-personal-agent
cargo new --lib crates/async-foundation
cargo new --bin apps/future-lab
```

### 12.3 根目录 Cargo.toml

```toml
[workspace]
resolver = "2"
members = [
    "crates/async-foundation",
    "apps/future-lab",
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

这里使用 Tokio 1.x 的功能子集，没有启用 `full`。`async-foundation` 里的 Future 直接使用标准库实现；Tokio 只用于应用入口和异步测试。

### 12.4 async-foundation/Cargo.toml

```toml
[package]
name = "async-foundation"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
```

### 12.5 gate.rs：实现 Future

```rust
use std::{
    future::Future,
    pin::Pin,
    sync::{Arc, Mutex},
    task::{Context, Poll, Waker},
};

#[derive(Default)]
struct GateState {
    completed: bool,
    waker: Option<Waker>,
}

/// 一个等待外部事件完成的 Future。
///
/// Gate 本身不负责创建线程，也不负责等待事件发生；
/// 它只在 poll 时检查状态并注册当前任务的 Waker。
pub struct Gate {
    state: Arc<Mutex<GateState>>,
}

/// 外部事件持有的完成端。
#[derive(Clone)]
pub struct GateCompleter {
    state: Arc<Mutex<GateState>>,
}

impl Gate {
    pub fn pair() -> (Self, GateCompleter) {
        let state = Arc::new(Mutex::new(GateState::default()));

        (
            Self {
                state: Arc::clone(&state),
            },
            GateCompleter { state },
        )
    }
}

impl GateCompleter {
    /// 标记 Gate 已完成，并在锁外唤醒任务。
    pub fn complete(&self) {
        let waker = {
            let mut state = self.state.lock().expect("gate mutex poisoned");
            state.completed = true;
            state.waker.take()
        };

        // 不在持有 Mutex Guard 时调用 wake，避免唤醒路径与锁产生不必要的耦合。
        if let Some(waker) = waker {
            waker.wake();
        }
    }
}

impl Future for Gate {
    type Output = ();

    fn poll(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Self::Output> {
        // Gate 没有自引用字段，且内部状态由 Arc<Mutex<...>> 管理，
        // 因而 Gate 自动实现 Unpin。这里 get_mut 不涉及 unsafe。
        let this = self.get_mut();
        let mut state = this.state.lock().expect("gate mutex poisoned");

        if state.completed {
            return Poll::Ready(());
        }

        let should_replace = match state.waker.as_ref() {
            Some(saved) => !saved.will_wake(cx.waker()),
            None => true,
        };

        if should_replace {
            state.waker = Some(cx.waker().clone());
        }

        Poll::Pending
    }
}
```

**实现分析：**

1. `Gate` 与 `GateCompleter` 共享同一个状态；
2. `poll` 检查 `completed`；
3. 未完成时保存当前 Waker 并返回 Pending；
4. `complete` 在锁内更新状态并取出 Waker；
5. 离开锁作用域后调用 `wake()`；
6. 执行器随后再次 Poll，Future 看到完成状态并返回 Ready。

这里使用 `std::sync::Mutex` 是因为临界区很短，只做状态检查和 Waker 替换，没有在持锁期间 `.await`。这不是推荐把同步 Mutex 用于所有异步业务状态的理由。

### 12.6 lib.rs

```rust
mod gate;

pub use gate::{Gate, GateCompleter};
```

### 12.7 async-foundation 测试

在 `crates/async-foundation/Cargo.toml` 增加：

```toml
[dev-dependencies]
tokio.workspace = true
```

新建 `crates/async-foundation/tests/gate.rs`：

```rust
use std::{
    future::Future,
    sync::{
        atomic::{AtomicUsize, Ordering},
        Arc,
    },
    task::{Context, Poll, Wake, Waker},
};

use async_foundation::Gate;

struct WakeCounter(AtomicUsize);

impl Wake for WakeCounter {
    fn wake(self: Arc<Self>) {
        self.0.fetch_add(1, Ordering::SeqCst);
    }

    fn wake_by_ref(self: &Arc<Self>) {
        self.0.fetch_add(1, Ordering::SeqCst);
    }
}

#[test]
fn external_completion_wakes_the_registered_task() {
    let (gate, completer) = Gate::pair();
    let counter = Arc::new(WakeCounter(AtomicUsize::new(0)));
    let waker = Waker::from(Arc::clone(&counter));
    let mut context = Context::from_waker(&waker);
    let mut gate = Box::pin(gate);

    assert!(matches!(gate.as_mut().poll(&mut context), Poll::Pending));

    completer.complete();
    assert_eq!(counter.0.load(Ordering::SeqCst), 1);

    assert!(matches!(gate.as_mut().poll(&mut context), Poll::Ready(())));
}

#[tokio::test]
async fn already_completed_gate_returns_immediately() {
    let (gate, completer) = Gate::pair();
    completer.complete();

    gate.await;
}
```

### 12.8 future-lab/Cargo.toml

```toml
[package]
name = "future-lab"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
async-foundation = { path = "../../crates/async-foundation" }
tokio.workspace = true
```

### 12.9 future-lab/src/main.rs

```rust
use std::{error::Error, future::Future, pin::Pin, time::Duration};

use async_foundation::Gate;

fn boxed_answer() -> Pin<Box<dyn Future<Output = u32> + Send + 'static>> {
    Box::pin(async move { 42 })
}

fn assert_send<T: Send>(_: &T) {}

#[tokio::main(flavor = "multi_thread", worker_threads = 2)]
async fn main() -> Result<(), Box<dyn Error>> {
    println!("1. a Future is a value that the runtime will drive");
    let answer = boxed_answer();
    assert_send(&answer);
    println!("boxed answer = {}", answer.await);

    println!("\n2. wait for an external completion signal");
    let (gate, completer) = Gate::pair();

    let waiter = tokio::spawn(async move {
        println!("waiter: waiting");
        gate.await;
        println!("waiter: resumed after wake");
    });

    tokio::time::sleep(Duration::from_millis(300)).await;
    println!("main: completing gate");
    completer.complete();

    waiter.await?;
    Ok(())
}
```

这里的 300ms 仅用于让输出更容易观察，不是业务同步协议。实际并发测试应优先使用通道、屏障、通知或明确状态，而不是依赖任意 sleep 猜测执行时机。

### 12.10 运行和检查

```bash
cargo fmt --all
cargo check --workspace
cargo test --workspace
cargo run -p future-lab
```

依赖审查：

```bash
cargo tree
cargo tree -i reqwest
cargo tree -e features -i reqwest
```

本课没有引入 HTTP Client，也不应该出现 Reqwest。若 `cargo tree -i reqwest` 没有匹配项，说明当前 Workspace 没有该依赖；命令以 Cargo 输出为准。

---

## 13. 实验与调试

### 实验 A：观察 Future 惰性

1. 在 `async fn` 入口打印一行日志；
2. 只调用函数并保存 Future，不 `.await`；
3. 观察日志是否出现；
4. 再通过 `block_on`、Tokio Runtime 或 `.await` 驱动它；
5. 对比行为。

### 实验 B：观察 Waker 唤醒

运行 `future-lab`，观察：

```text
waiter: waiting
main: completing gate
waiter: resumed after wake
```

解释：`complete()` 不直接执行 `waiter` 的后续代码，而是唤醒任务，任务由 Runtime 再次调度。

### 实验 C：检查 Send

把以下代码加入临时实验，再调用 `tokio::spawn`：

```rust
use std::rc::Rc;

let handle = tokio::spawn(async move {
    let value = Rc::new(9);
    tokio::task::yield_now().await;
    println!("{value}");
});
```

观察编译器指出的 `Send` 约束失败。随后把 `Rc` 放进一个在 `.await` 前结束的内层作用域，再编译对比。

### 实验 D：理解 Pin

查看 `boxed_answer()` 的返回类型，解释为什么是 `Pin<Box<dyn Future<...>>>`，而不是简单的 `Box<dyn Future<...>>`。再查看标准库 `Future::poll` 的签名，说明两者如何对应。

---

## 14. 作业

### 作业 1：概念解释

用自己的话回答：

1. Future 和 Task 有什么区别？
2. `Pending` 和线程阻塞有什么区别？
3. Future 返回 Pending 后，为什么不能只靠“等一会儿再 Poll”？
4. Waker 与 Executor 各自负责什么？
5. `wake()` 是否直接调用 `poll()`？为什么？

### 作业 2：改造 Gate

给 `Gate` 增加以下行为：

- 增加 `is_completed()` 查询接口；
- `complete()` 可以被重复调用，且不会导致错误；
- 编写测试验证先 `complete()` 后 `.await` 仍能立即完成；
- 编写测试验证等待期间收到完成信号后能够恢复。

### 作业 3：Send 与生命周期实验

分别写出满足和不满足 `Send + 'static` 的异步任务，使用注释解释失败原因。至少覆盖：

- `String` 被 `async move` 捕获；
- 局部变量引用跨越 `.await`；
- `Rc` 跨越 `.await`；
- `Rc` 在 `.await` 之前结束作用域。

### 作业 4：类型表达

实现一个函数，返回：

```rust
type BoxFuture<T> = Pin<Box<dyn Future<Output = T> + Send + 'static>>;
```

并在主程序中 `.await` 结果。说明 Box、Pin、dyn Future、Send 和 `'static` 各自解决什么问题。

### 作业 5：工程结构

提交本课 Workspace，必须满足：

- `async-foundation` 是 Library Crate；
- `future-lab` 是 Binary Crate；
- Binary 依赖 Library，Library 不依赖 Binary；
- 无循环依赖；
- `cargo fmt --all`、`cargo check --workspace`、`cargo test --workspace` 全部通过。

---

## 15. 验收标准与面试表达

### 15.1 验收清单

- [ ] 能准确解释 Future 是一个异步计算值，而不是线程。
- [ ] 能说清 `Ready` 与 `Pending` 的差别。
- [ ] 能解释 Pending 后 Waker 为什么重要。
- [ ] 能画出 Future、Executor、Waker 的基本关系。
- [ ] 能解释 Pin 对 `!Unpin` 类型提供的位置稳定性约束。
- [ ] 能解释 Send、Sync、`'static` 的区别。
- [ ] 能定位 `Rc` 跨越 `.await` 导致的 Send 错误。
- [ ] 自定义 Gate 正确注册并触发 Waker。
- [ ] Workspace 多 Crate 结构清晰，测试通过。

### 15.2 建议的面试表达

**问：Rust 的 async/await 是怎么工作的？**

参考回答：Rust 的 `async fn` 会生成实现 `Future` 的状态机类型。调用异步函数通常先得到 Future 值，执行器通过 `poll` 推进它。`poll` 返回 Ready 表示计算完成；返回 Pending 表示当前不能继续，并通过 Context 中的 Waker 建立后续唤醒路径。外部 I/O 或定时器事件发生时，Waker 通知执行器重新调度任务。Tokio 在这套 Future 协议之上提供 Runtime、任务调度和 I/O / Timer Driver。

**问：为什么 Future::poll 使用 Pin？**

参考回答：编译器生成的异步状态机可能保存跨越 await 的局部状态和借用关系，某些 Future 因而可能具有自引用性质。Pin 对未实现 Unpin 的类型约束被指向值的位置稳定性，避免安全代码在轮询期间把它非法移动。大多数业务代码通过 async/await 使用 Future，不需要手动写 unsafe Pin 代码。

**问：Send 和 Sync 有什么区别？**

参考回答：Send 关注一个值能否安全地在线程间转移；Sync 关注共享引用能否安全地在线程间共享。多线程 Tokio spawn 要求 Future 是 Send，因为任务可能被调度到不同工作线程。若某个非 Send 值跨越 await 被保存在 Future 状态中，就会导致 Future 不满足 Send。

---

## 16. 本课小结与下一课衔接

本课建立了 Rust 异步系统的底层心智模型：Future 描述计算，Poll 推进计算，Waker 把外部事件与重新调度连接起来，Executor 负责驱动任务；Pin 处理某些 Future 的位置稳定性；Send、Sync 与 `'static` 则约束跨线程和任务生命周期。

下一课是 **第 04 课：Tokio Runtime、Task、Channel 与调度**。我们将把本课的 Future 放进 Tokio 的实际执行环境，研究：

- Current-thread 与 Multi-thread Runtime；
- `spawn`、`JoinHandle`、`join!`、`select!`；
- bounded `mpsc`、`oneshot`、`watch`；
- Semaphore 与并发上限；
- 任务取消、背压和优雅关闭；
- 用多 Crate Workspace 实现有界任务调度器。

---

## 17. 官方参考资料

以下链接用于核对接口契约和学习更深入的背景。标准库和 Tokio 文档会随版本演进，实际编码时以所用版本对应的文档为准。

1. Rust 标准库：[`std::future::Future`](https://doc.rust-lang.org/std/future/trait.Future.html) —— Future Trait 与 Poll 契约。
2. Rust 标准库：[`std::task::Waker`](https://doc.rust-lang.org/std/task/struct.Waker.html) —— Waker 的含义与使用方式。
3. Rust Async Book：[`Pinning`](https://rust-lang.github.io/async-book/part-reference/pinning.html) —— Pin、Unpin 与异步状态机。
4. Rust Async Book：[`Building an Executor`](https://rust-lang.github.io/async-book/02_execution/04_executor.html) —— Executor 如何调度 Future。
5. Tokio 文档：[`tokio::spawn`](https://docs.rs/tokio/latest/tokio/task/fn.spawn.html) —— Send 与 `'static` 约束。
6. Tokio 文档：[`spawn_blocking`](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) —— 阻塞任务桥接。
7. Tokio 文档：[`Runtime`](https://docs.rs/tokio/latest/tokio/runtime/index.html) —— Runtime 结构和调度模型。

> **版本核对说明：** 本课讲解稳定的 Rust Future / Poll / Waker / Pin 契约，不依赖某个 Tokio 内部队列实现。Tokio 的内部调度细节可能随版本变化，不应把某一版源码中的队列容量或调度阈值当成稳定 API。

---

**文档版本：** V1.0  
**编写日期：** 2026-12-25  
**对应总计划：** Rust AI Agent Learning Plan V3
