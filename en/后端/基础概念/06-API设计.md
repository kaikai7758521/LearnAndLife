---
title: "API design: REST, gRPC and error contracts"
lang: en
translatedFrom: 007e0617b0eab13f4142ef7a5aed79ebde159cbd84d37343441dd6f597ba1453
translatedAt: 2026-11-29
---

# API design: REST, gRPC and error contracts
> In one sentence: **API is a long-term contract** between the caller and the provider; determine the resources, status code, error format and compatibility strategy first, and then write the implementation. Once the interface is released, the cost of changing the name and deleting fields is much higher than adding one more field.
> Positioning: Designed for back-end interfaces, covering REST, gRPC, paging, idempotence, errors, authentication and version evolution.

## 1. API is a contract, not a function call
### 1. Three dimensions of contract
| Dimension | Content |
|---|---|
| structure | URL/method/field/type/enumeration |
| Semantics | The meaning of each status code and each field |
| Evolution | Which changes are compatible and which ones must be upgraded to |

### 2. Compatibility rules
| changes whether | is compatible with |
|---|---|
| New optional field | ✅ Usually compatible with |
| New interface/resource | ✅ |
| Relax validation (accept more input) | ✅ |
| Delete/rename fields | ❌ |
| Modify field type/unit | ❌ |
| Optional fields changed to required | ❌ |
| Modify status code semantics | ❌ |
| Adds new value to enumeration | ⚠️ It is a destructive change to the client of "exhaustive enumeration" |

The caller must follow **tolerantly read**: ignore unknown fields, be careful about unknown enumeration values, and do not crash because the server adds fields.

## 2. REST: modeling with resources
### 1. Naming
```
GET    /v1/users/{id}
GET    /v1/users?status=active&limit=20
POST   /v1/users
PATCH  /v1/users/{id}
DELETE /v1/users/{id}
POST   /v1/orders/{id}/cancel     // 动作型接口，用子资源表达
```
- URL uses the noun **to pluralize**, not `getUser`, `deleteUser`;
The - layer should not be too deep. If it exceeds two layers, consider flattening it;
- ID uses opaque strings/UUIDs externally, and does not expose the auto-incrementing primary key and internal structure;
- JSON fields are named uniformly (`snake_case` or `camelCase`), do not mix them;
- time in ISO 8601 UTC (`2026-11-30T10:00:00Z`);
- The amount uses the smallest currency unit integer + currency (`amount: 1999, currency: "CNY"`). Do not use floating point.

### 2. Methods and idempotence
| Method | Security | Idempotent | Purpose |
|---|---|---|---|
| GET | ✅ | ✅ | Query, there should be no side effects |
| HEAD | ✅ | ✅ | Get only the response header |
| POST | ❌ | ❌ | Create/commit, usually non-idempotent |
| PUT | ❌ | ✅ | Full replacement, repeated execution results will be consistent |
| PATCH | ❌ | ⚠️ | Partial update, depending on operation |
| DELETE | ❌ | ✅ | Delete, repeated deletion can return 204/404 |

> "Impotent" means that the same request is executed multiple times, and the final status of the server is consistent; it does not mean "returning the same response every time."

### 3. Status code
| Status code | Semantics | Common scenarios |
|---|---|---|
| 200 | Successful | Query/Update Successful |
| 201 | created | POST created successfully, with `Location` |
| 202 | Accepted | Asynchronous task has been queued |
| 204 | No content | Deletion successful, no body returned |
| 400 | Request format error | JSON parsing failed, missing parameters |
| 401 | not authenticated | without token / token expired |
| 403 | No permission | Authenticated but no permission to access |
| 404 | resource does not exist | path/ID does not exist |
| 409 | conflict | unique key conflict, idempotent key reuse but different parameters |
| 422 | Semantic verification failed | The field format is correct but the business is illegal |
| 429 | Current limiting | with `Retry-After` |
| 500 | Server error | Uncaught exception |
| 503 | Not available yet | overload/maintenance, used with `Retry-After` |

## 3. Paging, filtering and sorting
### 1. Paging
| Method | Advantages | Disadvantages |
|---|---|---|
| Offset/Limit | Simple, page jumpable | Deep paging is slow, data changes will repeat/miss items |
| Cursor | Stable, good performance | Cannot jump pages, the cursor must be opaque |

```http
GET /v1/orders?limit=20&cursor=eyJpZCI6MTAwfQ
```
 response:
```json
{
  "items": [],
  "next_cursor": "eyJpZCI6ODB9",
  "has_more": true
}
```
- **stable sorting** (such as `created_at DESC, id DESC`) must be specified, otherwise the cursor will drift;
- `limit` Set an upper limit (such as 100), and the default value is clear;
- Do not return the total number by default: `COUNT(*)` is very expensive on large tables, and a separate estimation interface is provided when needed.

### 2. Filtering and sorting
```
GET /v1/orders?status=paid&created_from=...&sort=-created_at
```
- Only allows whitelist field filtering/sorting to prevent SQL injection and full table scan;
- range query uses `from/to`, do not use fuzzy semantics;
- Use a dedicated search interface for complex queries. Do not let the list interface bear all combinations.

## 4. Idempotence: the lifeline of writing interfaces
Client retries, gateway retries, and timeout retransmissions will all result in repeated requests, and the server must be able to identify them.

### 1. Idempotency-Key
```http
POST /v1/payments
Idempotency-Key: 7f3c2a1e-...
```
 server:
1. uses key as the unique index to log into the database and record the request hash and response;
2. same key + same request → directly return the previous response;
3. same key + different request → return `409 Conflict`;
4. Set a reasonable TTL (such as 24 hours), and it can be cleaned after expiration.

### 2. Idempotence at the design level
- uses `PUT` to do "set target state" instead of `POST` to do "incremental modification";
The - state machine only allows legal transitions (to be paid → paid, not reversed);
- unique index (order number, payment serial number);
- Do not use "check first and then insert" to ensure uniqueness. It will still be repeated under high concurrency.

## 5. Wrong Contract
### 1. Unified error format
Recommended RFC 9457 (Problem Details, replacing RFC 7807):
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
 requirements:
- `code` is a stable, machine-readable enumeration of ****, and the caller branches according to it;
- `title/detail` is for human viewing and can be localized;
- `trace_id` is used for troubleshooting;
- field level error is put into `errors`;
- does not return stack, SQL, internal IP, keys.

### 2. Error classification
| Type | Example | Client Action |
|---|---|---|
| Client error | 400/401/403/404/409/422 | Correction request, do not blindly retry |
| current limit | 429 | press `Retry-After` back off |
| Temporary server-side error | 500/502/503/504 | Limited retry under idempotent premise |
| Business failure | Insufficient balance and insufficient inventory | Display business prompts and do not retry |

> Do not use `200 + { "success": false }`: HTTP semantics, monitoring, gateways, and SDK will all be invalid.

## 6. Authentication, authorization and current limiting
- **API Key**: server to server, simple, but must be able to rotate and limit permissions;
- **OAuth 2.1 / OIDC**: The user authorizes third-party access, token short validity period + refresh;
- **JWT**: Self-contained, but difficult to revoke, suitable for short life cycle access token;
- **mTLS**: High security internal service;
- authorization needs to check **object-level permission** (IDOR), and cannot only verify "logged in";
- multi-tenant must bring `tenant_id` and do isolation verification;
- current limit returns `429` + `Retry-After`, and exposes the quota in the response header:
```http
RateLimit-Limit: 100
RateLimit-Remaining: 12
RateLimit-Reset: 30
```
- Do not put token in URL query parameters (it will enter logs, referer, and browser history).

## 7. gRPC: an efficient choice for internal services
### 1. Features
- is based on HTTP/2 + Protobuf, binary, strongly typed, and small in size;
- supports unary and server streaming, client streaming, two-way streaming;
- natively supports deadline, metadata, interceptor, and codegen;
- is suitable for internal services, low latency, high throughput, and streaming scenarios.

```proto
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrders(WatchRequest) returns (stream OrderEvent);
}

message GetOrderRequest {
  string id = 1;
}
```
### 2. Protobuf compatibility rules
Once the field number - is used **, do not reuse**. Use `reserved` to delete the field;
- New fields use new numbers and remain optional;
- Do not modify field types/semantics;
- unknown fields will be retained, and the server can be upgraded smoothly;
The new value of the - enumeration must be taken into account by the client.

### 3. Status code
| gRPC status | meaning | corresponds to HTTP |
|---|---|---|
| `INVALID_ARGUMENT` | Parameter error | 400 |
| `UNAUTHENTICATED` | Not certified | 401 |
| `PERMISSION_DENIED` | No permission | 403 |
| `NOT_FOUND` | does not exist | 404 |
| `ALREADY_EXISTS` | already exists | 409 |
| `FAILED_PRECONDITION` | Status not allowed | 409/422 |
| `RESOURCE_EXHAUSTED` | Current limit/quota | 429 |
| `DEADLINE_EXCEEDED` | Timeout | 504 |
| `UNAVAILABLE` | Not available yet | 503 |
| `INTERNAL` | Internal error | 500 |

- deadline will be propagated along the call chain, and the remaining time should be used downstream;
- error details use `google.rpc.Status` + `details`;
When - exposes REST to the outside world, grpc-gateway can be used to generate a REST facade.

## 8. GraphQL and Webhook (Supplementary)
### 1. GraphQL
- single endpoint, client selection field, reducing over-fetching/under-fetching;
- Cost: N+1 query, complexity limit, caching difficulty, complex permission granularity;
- is suitable for products with changing front-end requirements and is not suitable for simple CRUD or strong caching scenarios.

### 2. Webhook
- tamper/replay resistant with HMAC signature + timestamp;
- Each event has a unique `event_id`, and the receiver deduplicates;
- uses exponential backoff for retries, and the order is not guaranteed;
- only calls back HTTPS whitelist domain names to prevent SSRF;
- failure requires manual replay.

## 9. Version and evolution
| Method | Example | Advantages | Disadvantages |
|---|---|---|---|
| URL version | `/v1/users` | Intuitive and easy to route | URL Variable length |
| Header version | `Accept: application/vnd.api+json;version=1` | URL clean | Debugging/caching trouble |
| Field-level evolution | Only optional fields are added | No version upgrade is required | Major changes still require a new version |

- gives priority to the backward-compatible incremental evolution of **to**;
When - must be destroyed, provide `v2` and give `v1` a clear deprecation window;
- uses `Deprecation` / `Sunset` response header and changelog notification;
- can be double-written/double-read during the migration period, and the old interface can be taken offline after confirming the traffic switching;
- contract test (Pact) and OpenAPI/Protobuf lint put into CI.

## 10. Documentation and Observability
- OpenAPI 3.1 describes REST, Protobuf describes gRPC;
- document includes: authentication, paging, error codes, current limit, examples, change records;
- Each request carries `request_id`/`trace_id`, and logs and indicators are aggregated according to the interface dimension;
- monitoring: QPS, error rate, p95/p99, 429 ratio, downstream dependencies;
- External API should have status page and deprecation announcement.

## 11. Design list
1. Whether resources and URLs comply with noun/level specifications;
Whether the security and idempotence of the 2. method are correct;
Whether the 3. status code is accurate and whether the error is stable `code`;
Whether 4. paging is stable and whether `limit` is restricted;
Whether the 5. write interface supports `Idempotency-Key`;
6. Whether the authentication is at the object level;
7. Whether current limit and quota return standard header;
Is the 8. version and deprecation policy clear?
Whether 9. documents, examples, and SDK are synchronized;
10. Is there contract testing and monitoring?

## 12. Common misunderstandings
1. ❌ REST is "JSON over HTTP": resource modeling, status codes, and idempotence are the core;
2. ❌ URL with verbs is more intuitive: `/getUser` mixes RPC style into REST, making subsequent expansion difficult;
3. ❌ All errors return 200: monitoring, gateway, and SDK are all distorted;
4. ❌ Offset is enough for paging: deep paging and large data volumes will be slow and unstable;
5. ❌ Idempotence only depends on the client: the server must have a unique key/idempotent table;
6. ❌ Adding fields must be compatible: clients with exhaustive enumeration and strict verification may crash;
7. ❌ gRPC is definitely better than REST: browser support, debugging, caching, public API scenarios REST is more suitable;
8. ❌ The version number can solve everything: frequent version upgrades indicate that there is a problem with the contract design;
9. ❌ The more detailed the error message, the better: it may leak the internal structure, just give the caller readable `code`;
10. ❌ The document expires after it is written: Contract testing and CI can ensure that the document is consistent with the implementation.

## 13. Summary
- API design first determines the **contract**: resources, methods, status codes, errors, paging, idempotence;
- REST is suitable for public/browser/caching scenarios, and gRPC is suitable for internal high-performance/streaming scenarios;
- Compatibility is a long-term cost. If you can add fields, don’t change them;
- A good API allows the caller to "retry correctly according to the document" instead of relying on guessing.
