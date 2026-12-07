---
title: Swift 并发编程：GCD、async/await 与 Actor
date: 2026-12-07
tags: [iOS, Swift, 并发]
---

# Swift 并发编程：GCD、async/await 与 Actor
> 一句话：并发的难点不是「开线程」，而是**共享状态**与**任务生命周期**；新代码优先 `async/await + actor`，老代码用 GCD 时要明确队列与同步边界。
> 定位：与 `01-内存管理.md` 配合看，捕获 `self` 的闭包既涉及引用循环，也涉及线程安全。

## 一、先分清三个层次
| 层次 | 单位 | 典型 API |
|---|---|---|
| 线程 | Thread | `Thread`、pthread |
| 队列 | DispatchQueue | `async`、`sync`、`asyncAfter` |
| 任务 | Task | `async/await`、`TaskGroup`、`actor` |

- **队列不是线程**：主队列绑定主线程，其他队列由系统调度到线程池；
- **任务不是线程**：一个 `Task` 可能在多个线程上执行，挂起时不占线程；
- 并发安全的核心是「同一份可变状态，是否可能被同时访问」。

## 二、GCD 基础
### 1. sync 与 async
```swift
// 异步：立即返回，任务稍后执行
DispatchQueue.global(qos: .userInitiated).async {
    let data = loadData()
    DispatchQueue.main.async {
        self.updateUI(data)
    }
}

// 同步：阻塞当前线程，直到任务完成
DispatchQueue.global().sync {
    // 不要在主队列里对主队列 sync，会死锁
}
```

### 2. 串行 / 并发 / 主队列
| 队列 | 特点 |
|---|---|
| `.main` | 串行，UI 必须在这里更新 |
| 自定义串行 | 任务按顺序执行，常用于保护共享状态 |
| `.global()` | 并发，适合不共享状态的耗时任务 |
| `.concurrent` | 并发，需自己控制并发度 |

> 经典死锁：`DispatchQueue.main.sync { ... }` 在主线程执行，主队列等自己，直接卡死。

### 3. 栅栏、延迟与信号量
```swift
let queue = DispatchQueue(label: "cache", attributes: .concurrent)

queue.async { self.read() }
queue.async(flags: .barrier) { self.write() }   // 等前面读完，再独占写
queue.asyncAfter(deadline: .now() + 1) { self.tick() }

let semaphore = DispatchSemaphore(value: 3)     // 限制并发数
semaphore.wait()
defer { semaphore.signal() }
```
- 栅栏适合「多读少写」的缓存；
- 信号量不要在主线程长时间 `wait()`；
- 能用 actor 表达的状态，优先别手写锁。

### 4. 任务组（GCD）
```swift
let group = DispatchGroup()
for url in urls {
    group.enter()
    URLSession.shared.dataTask(with: url) { data, _, _ in
        defer { group.leave() }
        // 处理 data
    }.resume()
}
group.notify(queue: .main) {
    // 全部完成
}
```
> `enter/leave` 必须成对；提前 `return` 时用 `defer` 保证 `leave`。

## 三、async/await
### 1. 基本用法
```swift
func loadProfile() async throws -> Profile {
    let data = try await fetchData()
    return try JSONDecoder().decode(Profile.self, from: data)
}

Task {
    do {
        let profile = try await loadProfile()
        await MainActor.run { self.render(profile) }
    } catch {
        await MainActor.run { self.showError(error) }
    }
}
```

### 2. 并发执行多个请求
```swift
async let user = fetchUser()
async let orders = fetchOrders()
let (u, o) = try await (user, orders)   // 两个请求并行
```
`async let` 适合数量固定的并行任务；动态数量用 `TaskGroup`：

```swift
func fetchAll(_ ids: [Int]) async throws -> [Int] {
    try await withThrowingTaskGroup(of: Int.self) { group in
        for id in ids {
            group.addTask { try await fetch(id) }
        }
        var result: [Int] = []
        for try await value in group {
            result.append(value)
        }
        return result
    }
}
```
- 子任务抛错会取消同组其他任务；
- 结果按完成顺序返回，需要顺序时自己排序；
- 不要无限 `addTask`，必要时分批限流。

### 3. 取消是协作式的
```swift
let task = Task {
    try Task.checkCancellation()
    let data = try await fetchData()
    try Task.checkCancellation()
    return data
}

task.cancel()
```
- `cancel()` 只设置标记，不会强杀任务；
- 长循环里主动检查 `Task.isCancelled`；
- `URLSession` 等系统 API 会响应取消；
- 清理资源用 `withTaskCancellationHandler`。

## 四、Actor 与数据隔离
### 1. 基本用法
```swift
actor Counter {
    private var value = 0

    func increment() {
        value += 1
    }

    func current() -> Int { value }
}

let counter = Counter()
await counter.increment()
let value = await counter.current()
```
- actor 内部状态一次只允许一个任务访问；
- 跨 actor 访问必须 `await`；
- actor 不是「加锁的类」，它保护的是**自己的可变状态**。

### 2. MainActor
```swift
@MainActor
final class ProfileViewModel {
    private(set) var profile: Profile?

    func load() async throws {
        let p = try await api.fetchProfile()   // 挂起，不阻塞主线程
        profile = p                            // 已回到主 actor
    }
}
```
- UI 状态统一放 `@MainActor`，比到处 `DispatchQueue.main.async` 清晰；
- `await` 挂起时不会阻塞主线程；
- 从后台 actor 调主 actor 方法，编译器会要求 `await`。

### 3. Sendable
- `Sendable` 表示值可以安全跨并发域传递；
- 值类型（`struct`、`enum`）在成员都 `Sendable` 时通常自动满足；
- 可变类通常不是 `Sendable`，需要加锁、改成 actor 或标 `@unchecked Sendable`（自己保证安全）；
- 不要为了消警告滥用 `@unchecked Sendable`。

### 4. actor 可重入
actor 方法在 `await` 处会让出执行权，其他任务可能插进来：

```swift
actor BankAccount {
    var balance = 0

    func withdraw(_ amount: Int) async {
        guard balance >= amount else { return }
        await audit()              // 挂起，期间 balance 可能被改
        balance -= amount          // 这里不能再假设余额没变
    }

    func audit() async {}
}
```
> 跨 `await` 的业务假设要重新检查，必要时把「检查 + 修改」放在同一段无挂起代码里。

## 五、GCD 与 async/await 怎么选
| 场景 | 建议 |
|---|---|
| 新业务、可读性优先 | `async/await` + `actor` |
| 需要精细控制队列/屏障 | GCD |
| 旧回调 API 接入 | `withCheckedContinuation` 包装 |
| 定时器/延迟 | `Task.sleep` 或 `DispatchSourceTimer` |
| 限制并发数 | `TaskGroup` 分批或信号量 |
| 主线程 UI | `@MainActor` |

### 回调桥接
```swift
func fetchLegacy() async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        legacyFetch { result in
            switch result {
            case .success(let data): continuation.resume(returning: data)
            case .failure(let error): continuation.resume(throwing: error)
            }
        }
    }
}
```
> `resume` 必须且只能调用一次，漏调会让任务永久挂起，重复调会崩溃。

## 六、常见坑
1. 主线程 `sync` 到主队列，死锁；
2. `Task { }` 继承当前 actor 上下文，以为在后台其实在主线程；
3. `Task.detached` 丢优先级和 actor 上下文，非必要不用；
4. 在 actor 里跨 `await` 使用旧状态，产生竞态；
5. 闭包强引用 `self`，任务又长期不结束，导致泄漏；
6. 信号量在主线程等待，卡住 UI；
7. `continuation` 漏调/重复调；
8. 以为 `cancel()` 会立刻停止任务。

## 七、调试与验证
- 开启 **Thread Sanitizer** 查数据竞争；
- **Main Thread Checker** 查 UI 线程问题；
- Instruments 的 Time Profiler / os_signpost 看任务耗时；
- 对共享状态做压力测试，比读代码更容易暴露竞态；
- 崩溃日志里看到 `dispatch_sync` 调用栈，先怀疑死锁。

## 八、总结
- 并发先分清「队列、任务、线程」，别混为一谈；
- 新代码优先 `async/await`，共享状态用 `actor` 或 `@MainActor`；
- 取消是协作式的，长任务要主动检查；
- 跨 `await` 无假设，跨并发域传值先想 `Sendable`。
