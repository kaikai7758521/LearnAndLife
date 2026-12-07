---
title: "Concurrent programming in Swift: GCD, async/await and Actors"
date: 2026-12-07
tags: [iOS, Swift, concurrent]
lang: en
translatedFrom: 47407ed3bdca9322e7797d4c67252ece49ec1c1c39b4701e656b6ea8efe0350a
translatedAt: 2026-12-07
---

# Swift concurrent programming: GCD, async/await and Actor
> In a word: The difficulty of concurrency is not "opening threads", but the **shared state** and **task life cycle**; new code takes priority `async/await + actor`, and the queue and synchronization boundaries must be clear when using GCD for old code.
> positioning: Seen in conjunction with `01-内存管理.md`, capturing the closure of `self` involves both reference cycles and thread safety.

## 1. First distinguish the three levels
| Level | Unit | Typical API |
|---|---|---|
| thread | Thread | `Thread`, pthread |
| Queue | DispatchQueue | `async`, `sync`, `asyncAfter` |
| Task | Task | `async/await`、`TaskGroup`、`actor` |

- **queue is not a thread**: The main queue is bound to the main thread, and other queues are scheduled to the thread pool by the system;
- **task is not a thread**: one `Task` may be executed on multiple threads and does not occupy the thread when suspended;
- The core of concurrency security is "whether the same mutable state may be accessed at the same time."

## 2. GCD basics
### 1. sync and async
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

### 2. Serial/Concurrent/Main Queue
| Queue | Features |
|---|---|
| `.main` | Serial, UI must be updated here |
| Custom serial | tasks are executed sequentially, often used to protect shared state |
| `.global()` | Concurrency, suitable for time-consuming tasks that do not share state |
| `.concurrent` | Concurrency, you need to control the concurrency yourself |

> Classic deadlock: `DispatchQueue.main.sync { ... }` is executed in the main thread, waiting for itself in the main queue, and gets stuck directly.

### 3. Fences, delays and semaphores
```swift
let queue = DispatchQueue(label: "cache", attributes: .concurrent)

queue.async { self.read() }
queue.async(flags: .barrier) { self.write() }   // 等前面读完，再独占写
queue.asyncAfter(deadline: .now() + 1) { self.tick() }

let semaphore = DispatchSemaphore(value: 3)     // 限制并发数
semaphore.wait()
defer { semaphore.signal() }
```
- Fence is suitable for "read more and write less" cache;
- The semaphore should not be used in the main thread for a long time `wait()`;
- The state that can be expressed by actors gives priority to handwritten locks.

### 4. Task Group (GCD)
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
> `enter/leave` must be paired; use `defer` to ensure `leave` when advance `return`.

## 3. async/await
### 1. Basic usage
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

### 2. Execute multiple requests concurrently
```swift
async let user = fetchUser()
async let orders = fetchOrders()
let (u, o) = try await (user, orders)   // 两个请求并行
```
`async let` is suitable for a fixed number of parallel tasks; use `TaskGroup` for dynamic numbers:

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
- If a subtask throws an error, other tasks in the same group will be canceled;
- results are returned in completion order, sorted by yourself if order is required;
- Do not limit `addTask`. If necessary, limit the current in batches.

### 3. Cancellation is collaborative
```swift
let task = Task {
    try Task.checkCancellation()
    let data = try await fetchData()
    try Task.checkCancellation()
    return data
}

task.cancel()
```
- `cancel()` only sets the mark and does not kill the task;
- actively checks `Task.isCancelled` in a long cycle;
System APIs such as - `URLSession` will respond to cancellation;
- uses `withTaskCancellationHandler` to clean up resources.

## 4. Actor and data isolation
### 1. Basic usage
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
- Actor internal state is only allowed to be accessed by one task at a time;
- Cross-actor access requires `await`;
- actor is not a "locked class", it protects **'s own variable state**.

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
- The UI status is unified as `@MainActor`, which is clearer than `DispatchQueue.main.async` everywhere;
- `await` will not block the main thread when suspended;
- calls the main actor method from the background actor, the compiler will ask for `await`.

### 3. Sendable
- `Sendable` indicates that the value can be passed safely across concurrent domains;
The - value type (`struct`, `enum`) is usually automatically satisfied when the members are all `Sendable`;
The - variable class is usually not `Sendable` and needs to be locked, changed to actor or marked `@unchecked Sendable` (to ensure your own safety);
- Do not abuse `@unchecked Sendable` to eliminate warnings.

### 4. actor is reentrant
The actor method yields execution rights at `await`, and other tasks may intervene:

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
> Business assumptions across `await` need to be rechecked, and if necessary, put "check + modification" in the same section of non-hanging code.

## 5. How to choose between GCD and async/await
| Scenario | Recommendation |
|---|---|
| New business, readability priority | `async/await` + `actor` |
| Requires fine control of queues/barriers | GCD |
| old callback API access | `withCheckedContinuation` packaging |
| Timer/Delay | `Task.sleep` or `DispatchSourceTimer` |
| Limit the number of concurrencies | `TaskGroup` Batch or semaphore |
| Main thread UI | `@MainActor` |

### Callback bridge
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
> `resume` must and can only be called once. Missing the call will cause the task to hang permanently, and repeated calls will crash.

## 6. Common pitfalls
1. main thread `sync` goes to the main queue, deadlock;
2. `Task { }` inherits the current actor context, thinking that it is actually in the main thread in the background;
3. `Task.detached` loses priority and actor context, do not use them unless necessary;
4. uses the old state across `await` in the actor, resulting in a race condition;
5. closure strongly references `self`, and the task does not end for a long time, resulting in leakage;
6. The semaphore is waiting on the main thread and the UI is stuck;
7. `continuation` Missing adjustment/repeated adjustment;
8. thought `cancel()` would stop the task immediately.

## 7. Debugging and verification
- Enable **Thread Sanitizer** Check data competition;
- **Main Thread Checker** Check UI thread issues;
- Instruments' Time Profiler / os_signpost to see the task time;
- Stress testing shared state is more likely to expose race conditions than reading code;
Seeing the `dispatch_sync` call stack in the - crash log, we first suspected a deadlock.

## 8. Summary
- Concurrency must first distinguish between "queues, tasks, and threads" and don't confuse them together;
- New code takes priority `async/await`, shared status uses `actor` or `@MainActor`;
- Cancellation is collaborative and long tasks must be checked proactively;
- crosses `await`. There is no assumption. When passing values across concurrent domains, `Sendable` is considered first.
