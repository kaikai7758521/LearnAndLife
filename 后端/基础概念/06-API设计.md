# API 设计：REST、gRPC 与错误契约
> 一句话：**API 是调用方与提供方之间的长期契约**；先定资源、状态码、错误格式和兼容策略，再写实现。接口一旦发布，改名和删字段的代价远高于多加一个字段。
> 定位：面向后端接口设计，覆盖 REST、gRPC、分页、幂等、错误、鉴权与版本演进。

## 一、API 是契约，不是函数调用
### 1. 契约的三个维度
| 维度 | 内容 |
|---|---|
| 结构 | URL/方法/字段/类型/枚举 |
| 语义 | 每个状态码、每个字段的含义 |
| 演进 | 哪些改动兼容、哪些必须升版本 |

### 2. 兼容性规则
| 改动 | 是否兼容 |
|---|---|
| 新增可选字段 | ✅ 通常兼容 |
| 新增接口/资源 | ✅ |
| 放宽校验（接受更多输入） | ✅ |
| 删除/重命名字段 | ❌ |
| 修改字段类型/单位 | ❌ |
| 可选字段改为必填 | ❌ |
| 修改状态码语义 | ❌ |
| 给枚举新增值 | ⚠️ 对「穷举枚举」的客户端是破坏性变更 |

调用方要遵循**宽容读取**：忽略未知字段、对未知枚举值有兜底，不要因为服务端加字段就崩溃。

## 二、REST：用资源建模
### 1. 命名
```
GET    /v1/users/{id}
GET    /v1/users?status=active&limit=20
POST   /v1/users
PATCH  /v1/users/{id}
DELETE /v1/users/{id}
POST   /v1/orders/{id}/cancel     // 动作型接口，用子资源表达
```
- URL 用**名词复数**，不要 `getUser`、`deleteUser`；
- 层级不要过深，超过两层考虑扁平化；
- ID 对外用不透明字符串/UUID，不要暴露自增主键与内部结构；
- JSON 字段命名统一（`snake_case` 或 `camelCase`），不要混用；
- 时间用 ISO 8601 UTC（`2026-11-30T10:00:00Z`）；
- 金额用最小货币单位整数 + 币种（`amount: 1999, currency: "CNY"`），不要用浮点。

### 2. 方法与幂等性
| 方法 | 安全 | 幂等 | 用途 |
|---|---|---|---|
| GET | ✅ | ✅ | 查询，不应有副作用 |
| HEAD | ✅ | ✅ | 只取响应头 |
| POST | ❌ | ❌ | 创建/提交，通常非幂等 |
| PUT | ❌ | ✅ | 全量替换，重复执行结果一致 |
| PATCH | ❌ | ⚠️ | 局部更新，取决于操作 |
| DELETE | ❌ | ✅ | 删除，重复删除可返回 204/404 |

> 「幂等」指同一个请求执行多次，服务端最终状态一致；不是「每次都返回同样的响应」。

### 3. 状态码
| 状态码 | 语义 | 常见场景 |
|---|---|---|
| 200 | 成功 | 查询/更新成功 |
| 201 | 已创建 | POST 创建成功，配合 `Location` |
| 202 | 已接受 | 异步任务已入队 |
| 204 | 无内容 | 删除成功，不返回 body |
| 400 | 请求格式错误 | JSON 解析失败、缺参数 |
| 401 | 未认证 | 没带 token / token 过期 |
| 403 | 无权限 | 已认证但无权访问 |
| 404 | 资源不存在 | 路径/ID 不存在 |
| 409 | 冲突 | 唯一键冲突、幂等键复用但参数不同 |
| 422 | 语义校验失败 | 字段格式对但业务不合法 |
| 429 | 限流 | 配合 `Retry-After` |
| 500 | 服务端错误 | 未捕获异常 |
| 503 | 暂不可用 | 过载/维护，配合 `Retry-After` |

## 三、分页、过滤与排序
### 1. 分页
| 方式 | 优点 | 缺点 |
|---|---|---|
| Offset/Limit | 简单、可跳页 | 深分页慢，数据变动会重复/漏项 |
| Cursor | 稳定、性能好 | 不能跳页，游标要不透明 |

```http
GET /v1/orders?limit=20&cursor=eyJpZCI6MTAwfQ
```
响应：
```json
{
  "items": [],
  "next_cursor": "eyJpZCI6ODB9",
  "has_more": true
}
```
- 必须指定**稳定排序**（如 `created_at DESC, id DESC`），否则游标会漂移；
- `limit` 设上限（如 100），默认值明确；
- 不要默认返回总数：`COUNT(*)` 在大表上很贵，需要时单独提供估算接口。

### 2. 过滤与排序
```
GET /v1/orders?status=paid&created_from=...&sort=-created_at
```
- 只允许白名单字段过滤/排序，防止 SQL 注入与全表扫描；
- 范围查询用 `from/to`，不要用模糊语义；
- 复杂查询用专门的搜索接口，不要让列表接口承担所有组合。

## 四、幂等：写接口的生命线
客户端重试、网关重试、超时重发都会导致重复请求，服务端必须能识别。

### 1. Idempotency-Key
```http
POST /v1/payments
Idempotency-Key: 7f3c2a1e-...
```
服务端：
1. 以 key 为唯一索引落库，记录请求哈希与响应；
2. 相同 key + 相同请求 → 直接返回之前的响应；
3. 相同 key + 不同请求 → 返回 `409 Conflict`；
4. 设置合理 TTL（如 24 小时），过期后可清理。

### 2. 设计层面的幂等
- 用 `PUT` 做「设置目标状态」，而不是 `POST` 做「增量修改」；
- 状态机只允许合法跃迁（待支付 → 已支付，不能反向）；
- 唯一索引兜底（订单号、支付流水号）；
- 不要用「先查再插」保证唯一，高并发下仍会重复。

## 五、错误契约
### 1. 统一错误格式
推荐 RFC 9457（Problem Details，替代 RFC 7807）：
```json
{
  "type": "https://api.example.com/errors/insufficient-balance",
  "title": "Insufficient balance",
  "status": 422,
  "detail": "账户余额不足，需支付 19.99 CNY",
  "instance": "/v1/payments/req_123",
  "code": "INSUFFICIENT_BALANCE",
  "trace_id": "4bf92f3577b34da6",
  "retryable": false,
  "errors": [
    { "field": "amount", "reason": "greater_than_balance" }
  ]
}
```
要求：
- `code` 是**稳定、机器可读**的枚举，调用方按它分支；
- `title/detail` 给人看，可本地化；
- `trace_id` 用于排查；
- 字段级错误放 `errors`；
- 不返回堆栈、SQL、内部 IP、密钥。

### 2. 错误分类
| 类型 | 例子 | 客户端动作 |
|---|---|---|
| 客户端错误 | 400/401/403/404/409/422 | 修正请求，不要盲目重试 |
| 限流 | 429 | 按 `Retry-After` 退避 |
| 服务端临时错误 | 500/502/503/504 | 幂等前提下有限重试 |
| 业务失败 | 余额不足、库存不足 | 展示业务提示，不重试 |

> 不要用 `200 + { "success": false }`：HTTP 语义、监控、网关、SDK 都会失效。

## 六、认证、授权与限流
- **API Key**：服务端到服务端，简单，但要能轮换、限权限；
- **OAuth 2.1 / OIDC**：用户授权第三方访问，token 短有效期 + refresh；
- **JWT**：自包含，但撤销困难，适合短生命周期 access token；
- **mTLS**：高安全内部服务；
- 授权要检查**对象级权限**（IDOR），不能只校验「登录了」；
- 多租户必须带 `tenant_id` 并做隔离校验；
- 限流返回 `429` + `Retry-After`，并在响应头暴露配额：
```http
RateLimit-Limit: 100
RateLimit-Remaining: 12
RateLimit-Reset: 30
```
- 不要把 token 放 URL 查询参数（会进日志、Referer、浏览器历史）。

## 七、gRPC：内部服务的高效选择
### 1. 特点
- 基于 HTTP/2 + Protobuf，二进制、强类型、体积小；
- 支持 unary、server streaming、client streaming、双向 streaming；
- 天生支持 deadline、metadata、拦截器、codegen；
- 适合内部服务、低延迟、高吞吐、流式场景。

```proto
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrders(WatchRequest) returns (stream OrderEvent);
}

message GetOrderRequest {
  string id = 1;
}
```
### 2. Protobuf 兼容规则
- 字段编号一旦使用**不要复用**，删除字段用 `reserved`；
- 新增字段用新编号，保持可选；
- 不要修改字段类型/语义；
- 未知字段会被保留，服务端可平滑升级；
- 枚举新增值要考虑客户端兜底。

### 3. 状态码
| gRPC 状态 | 含义 | 对应 HTTP |
|---|---|---|
| `INVALID_ARGUMENT` | 参数错误 | 400 |
| `UNAUTHENTICATED` | 未认证 | 401 |
| `PERMISSION_DENIED` | 无权限 | 403 |
| `NOT_FOUND` | 不存在 | 404 |
| `ALREADY_EXISTS` | 已存在 | 409 |
| `FAILED_PRECONDITION` | 状态不允许 | 409/422 |
| `RESOURCE_EXHAUSTED` | 限流/配额 | 429 |
| `DEADLINE_EXCEEDED` | 超时 | 504 |
| `UNAVAILABLE` | 暂不可用 | 503 |
| `INTERNAL` | 内部错误 | 500 |

- deadline 会随调用链传播，下游应使用剩余时间；
- 错误详情用 `google.rpc.Status` + `details`；
- 对外暴露 REST 时可用 grpc-gateway 生成 REST 门面。

## 八、GraphQL 与 Webhook（补充）
### 1. GraphQL
- 单端点，客户端选择字段，减少 over-fetching/under-fetching；
- 代价：N+1 查询、复杂度限制、缓存困难、权限粒度复杂；
- 适合前端需求多变的产品，不适合简单 CRUD 或强缓存场景。

### 2. Webhook
- 用 HMAC 签名 + 时间戳防篡改/重放；
- 每个事件带唯一 `event_id`，接收方去重；
- 重试采用指数退避，顺序不保证；
- 只回调 HTTPS 白名单域名，防 SSRF；
- 失败要能人工重放。

## 九、版本与演进
| 方式 | 示例 | 优点 | 缺点 |
|---|---|---|---|
| URL 版本 | `/v1/users` | 直观、易路由 | URL 变长 |
| Header 版本 | `Accept: application/vnd.api+json;version=1` | URL 干净 | 调试/缓存麻烦 |
| 字段级演进 | 只加可选字段 | 无需升版本 | 大改仍需新版本 |

- 优先做**向后兼容的增量演进**；
- 必须破坏时，提供 `v2`，并给 `v1` 明确的弃用窗口；
- 用 `Deprecation` / `Sunset` 响应头与 changelog 通知；
- 迁移期可双写/双读，确认流量切换后再下线旧接口；
- 契约测试（Pact）与 OpenAPI/Protobuf lint 放进 CI。

## 十、文档与可观测性
- OpenAPI 3.1 描述 REST，Protobuf 描述 gRPC；
- 文档包含：鉴权、分页、错误码、限流、示例、变更记录；
- 每个请求带 `request_id`/`trace_id`，日志与指标按接口维度聚合；
- 监控：QPS、错误率、p95/p99、429 比例、下游依赖；
- 对外 API 要有状态页与弃用公告。

## 十一、设计清单
1. 资源和 URL 是否符合名词/层级规范；
2. 方法的安全性与幂等性是否正确；
3. 状态码是否准确，错误是否有稳定 `code`；
4. 分页是否稳定，是否限制 `limit`；
5. 写接口是否支持 `Idempotency-Key`；
6. 鉴权是否做到对象级；
7. 限流与配额是否返回标准头；
8. 版本与弃用策略是否明确；
9. 文档、示例、SDK 是否同步；
10. 是否有契约测试与监控。

## 十二、常见误区
1. ❌ REST 就是「JSON over HTTP」：资源建模、状态码、幂等性才是核心；
2. ❌ URL 里带动词更直观：`/getUser` 把 RPC 风格混进 REST，后续扩展困难；
3. ❌ 所有错误都返回 200：监控、网关、SDK 全部失真；
4. ❌ 分页用 offset 就够：深分页和大数据量下会慢且不稳定；
5. ❌ 幂等只靠客户端：服务端必须有唯一键/幂等表；
6. ❌ 加字段一定兼容：穷举枚举、严格校验的客户端可能崩；
7. ❌ gRPC 一定比 REST 好：浏览器支持、调试、缓存、公开 API 场景 REST 更合适；
8. ❌ 版本号能解决一切：频繁升版本说明契约设计有问题；
9. ❌ 错误信息越详细越好：可能泄露内部结构，给调用方可读的 `code` 即可；
10. ❌ 文档写完就过期：契约测试和 CI 才能保证文档与实现一致。

## 十三、总结
- API 设计先定**契约**：资源、方法、状态码、错误、分页、幂等；
- REST 适合公开/浏览器/缓存场景，gRPC 适合内部高性能/流式场景；
- 兼容性是长期成本，能加字段就不要改字段；
- 好的 API 让调用方「按文档就能正确重试」，而不是靠猜。
