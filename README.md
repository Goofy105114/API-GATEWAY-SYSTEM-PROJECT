# GateFlow — API Gateway System Design

> **B.Tech CSE 2024-28 | System Design | Semester IV**  
> ITM Skills University — Final Examination Project

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Module Descriptions](#3-module-descriptions)
4. [Technology Stack](#4-technology-stack)
5. [Database Design](#5-database-design)
6. [Setup Instructions](#6-setup-instructions)
7. [Dependencies](#7-dependencies)
8. [Execution Steps](#8-execution-steps)
9. [Notebook Walkthrough](#9-notebook-walkthrough)
10. [API Reference](#10-api-reference)
11. [Algorithm Deep-Dives](#11-algorithm-deep-dives)
12. [Design Decisions](#12-design-decisions)
13. [Real-World Comparisons](#13-real-world-comparisons)
14. [Scalability & Fault Tolerance](#14-scalability--fault-tolerance)
15. [Future Scope](#15-future-scope)
16. [Project Structure](#16-project-structure)
17. [Submission Details](#17-submission-details)

---

## 1. Project Overview

**GateFlow** is a complete, runnable simulation of a production-grade **API Gateway** —
the same class of system used by Netflix, Amazon, Stripe, and Cloudflare to handle
millions of microservice API requests per second.

### Problem Being Solved

Modern applications decompose into dozens of independent microservices. Without a
centralised gateway, every client must:
- Know the address of every service
- Implement authentication separately
- Handle rate limiting themselves
- Deal with service failures directly

GateFlow eliminates all of this by acting as the **single entry point** for all traffic.

### What GateFlow Implements

| Feature | Algorithm / Approach |
|---|---|
| **Authentication** | API Key (SHA-256 hash lookup) + JWT (HMAC-SHA256) |
| **Rate Limiting** | Token Bucket — per API key, time-based refill |
| **Response Caching** | LRU Cache with TTL — GET requests only |
| **Request Routing** | Database-driven, longest-prefix URL matching |
| **Load Balancing** | Round Robin with health-aware instance filtering |
| **Request Transformation** | Inject Correlation ID, Forward IP, User identity |
| **Observability** | SQLite-backed request audit log with metrics |
| **Fault Tolerance** | Health checks, graceful degradation via cache |

### Quick Showcase

```
Valid GET /api/products  → HTTP 200  (backend, 44ms)
Same GET  /api/products  → HTTP 200  [CACHE] (<1ms)
Invalid API key          → HTTP 401
Rate limit exceeded      → HTTP 429
Unknown route            → HTTP 404
All instances down       → HTTP 503
```

---

## 2. System Architecture

### High-Level Diagram

```
 ┌────────────────────────────────────────────────────────────────┐
 │                      CLIENT APPLICATIONS                       │
 │           Web Apps  |  Mobile Apps  |  Third-party APIs        │
 └───────────────────────────┬────────────────────────────────────┘
                             │  HTTPS
                             ▼
 ┌────────────────────────────────────────────────────────────────┐
 │                    GATEFLOW API GATEWAY                        │
 │                                                                │
 │  Step 1: ┌─────────────────┐                                  │
 │          │  Authentication  │  API Key (SHA-256 DB lookup)     │
 │          │    Middleware    │  JWT Bearer (HMAC-SHA256 verify)  │
 │          └────────┬────────┘                                  │
 │                   │                                            │
 │  Step 2: ┌────────▼────────┐                                  │
 │          │  Rate Limiter   │  Token Bucket per API key         │
 │          │  (Token Bucket) │  Refill: 10 tokens/second         │
 │          └────────┬────────┘                                  │
 │                   │                                            │
 │  Step 3: ┌────────▼────────┐                                  │
 │          │  Response Cache │  LRU + TTL (30 seconds)           │
 │          │    (LRU/TTL)    │  GET requests only                │
 │          └────────┬────────┘                                  │
 │                   │                                            │
 │  Step 4: ┌────────▼────────┐                                  │
 │          │ Route Registry  │  Longest-prefix SQL match         │
 │          │   (SQLite DB)   │  /api/products → svc-product      │
 │          └────────┬────────┘                                  │
 │                   │                                            │
 │  Step 5: ┌────────▼────────┐                                  │
 │          │ Load Balancer   │  Round Robin, health-aware         │
 │          │ (Round Robin)   │  Skips unhealthy instances        │
 │          └────────┬────────┘                                   │
 │                   │                                            │
 │  Steps   ┌────────▼────────┐                                   │
 │  6-9:    │ Transform/Call  │  Inject headers, call backend,    │
 │          │ Cache/Log       │  store cache, log metrics         │
 │          └────────┬────────┘                                   │
 └──────────────────┼─────────────────────────────────────────── ┘
                    │
    ┌───────────────┼─────────────────────────┐
    ▼               ▼               ▼          ▼
 User Svc      Order Svc       Product Svc  Payment Svc
 (×3 inst)     (×2 inst)       (×4 inst)    (×2 inst)
 :8001         :8002           :8003        :8004
    │               │               │          │
 ┌──────────────────────────────────────────────────┐
 │         SQLite Database (PostgreSQL in prod)      │
 │  services | routes | api_keys | request_logs      │
 └──────────────────────────────────────────────────┘
```

### Request Pipeline (9 Steps)

```
Incoming HTTP Request
        │
 ①     ▼  AUTHENTICATION
        │  API Key  →  SHA-256(key) lookup in api_keys table
        │  JWT      →  HMAC-SHA256 signature + exp verify
        │  FAIL     →  HTTP 401 Unauthorized
        │
 ②     ▼  RATE LIMITING
        │  Token Bucket: tokens = min(cap, tokens + elapsed×rate)
        │  Consume 1 token per request
        │  FAIL     →  HTTP 429 Too Many Requests
        │
 ③     ▼  CACHE LOOKUP  (GET only)
        │  Key = MD5(method:path:query_params)
        │  Check TTL → serve if valid
        │  HIT      →  HTTP 200 from cache (sub-millisecond)
        │
 ④     ▼  ROUTE RESOLUTION
        │  SQL: longest-prefix match on request path
        │  /api/products/P001 → prefix /api/products → svc-product
        │  FAIL     →  HTTP 404 Not Found
        │
 ⑤     ▼  LOAD BALANCING
        │  Round-robin over healthy instance pool
        │  FAIL     →  HTTP 503 Service Unavailable
        │
 ⑥     ▼  REQUEST TRANSFORMATION
        │  Inject: X-Correlation-ID (UUID)
        │          X-Forwarded-For  (client IP)
        │          X-GateFlow-User  (user_id)
        │          X-GateFlow-Role  (role)
        │
 ⑦     ▼  BACKEND CALL
        │  Forward request to selected instance
        │  Receive response body
        │
 ⑧     ▼  CACHE STORE  (GET only)
        │  Store response with TTL for future callers
        │
 ⑨     ▼  REQUEST LOGGING
        │  INSERT: method, path, latency_ms, status_code, cache_hit
        │
        ▼
 HTTP Response → Client
```

---

## 3. Module Descriptions

### `GateFlowDB` — Database Layer

Manages a SQLite database with 5 tables. Provides thread-safe methods for:
- `validate_api_key(raw)` — SHA-256 hash comparison against stored hashes
- `get_route(path)` — longest-prefix SQL match to find target service
- `log_request(...)` — append-only audit log insert
- `get_monitoring_summary()` — aggregate metrics query

**Thread safety:** All write operations use `threading.Lock()`.  
**Row factory:** `sqlite3.Row` enables dict-style column access.

---

### `AuthService` — Authentication & JWT

Provides two stateless authentication mechanisms:

**API Key validation:**
```python
stored_hash = SHA-256(raw_key)
match = SELECT ... WHERE key_hash = stored_hash
```

**JWT generation:**
```python
header  = base64url({"alg":"HS256","typ":"JWT"})
payload = base64url({"sub":user_id,"role":role,"exp":...})
sig     = HMAC-SHA256(secret, header + "." + payload)
token   = header + "." + payload + "." + sig
```

**JWT verification:**
- Re-compute HMAC-SHA256 signature
- Compare using `hmac.compare_digest()` (constant-time — prevents timing attacks)
- Check `exp` claim against current time

---

### `TokenBucketRateLimiter` — Rate Limiting

Implements the **Token Bucket** algorithm independently per API key.

```
State per key:  { tokens: float, capacity: int, last_refill: timestamp }

On each is_allowed() call:
  elapsed    = now - last_refill
  tokens     = min(capacity, tokens + elapsed × refill_rate)
  last_refill = now

  IF tokens >= 1:
    tokens -= 1 → return (True,  remaining)
  ELSE:
    return (False, 0)  → HTTP 429
```

**Key properties:**
- Refill is computed lazily (no background thread)
- Each key has independent capacity (set by `api_keys.rate_limit`)
- Global `refill_rate` = 10 tokens/second

---

### `LRUCache` — Response Cache

Caches GET responses using **Least Recently Used** eviction with TTL expiry.

```python
# Data structure
_store: OrderedDict[md5_key, {"data": ..., "exp": float, "path": str}]

# On GET hit:
_store.move_to_end(key)   # O(1) — marks as recently used

# On SET when full:
_store.popitem(last=False) # O(1) — evicts oldest (LRU) entry

# On GET with expired TTL:
del _store[key]            # Lazy expiry — no background sweep
```

**Cache key design:**
```
key = MD5(f"{method}:{path}:{query_params}")
```

---

### `RoundRobinLoadBalancer` — Load Balancing

Distributes traffic across registered backend instances using **Round Robin**
with health-aware filtering.

```python
healthy = [i for i in instances if health[service][i] == True]
chosen  = healthy[counter[service] % len(healthy)]
counter[service] += 1
```

**Features:**
- Per-service instance pools
- `mark_unhealthy(svc, inst)` / `mark_healthy(svc, inst)` for dynamic health management
- Returns `None` when all instances are down → gateway returns HTTP 503

---

### `APIGateway` — Core Orchestrator

Wires all modules together into the 9-step pipeline. Key design principles:
- **Dependency injection** — all modules passed in at init (swappable)
- **Stateless** — no mutable request state stored on the gateway instance
- **Fail-fast** — early return on auth/rate/route failure (no wasted compute)

---

## 4. Technology Stack

### Simulation Stack (This Project)

| Layer | Technology | Why |
|---|---|---|
| Language | Python 3.10+ | Readable, rich stdlib, widely used for backends |
| Database | SQLite (`sqlite3`) | Zero-dependency relational DB; mirrors PostgreSQL schema |
| Auth signing | `hmac` + `hashlib` | HMAC-SHA256 — same algorithm as real JWTs |
| Token encoding | `base64` | URL-safe base64 as per JWT RFC 7519 |
| Cache | `collections.OrderedDict` | O(1) LRU operations, no Redis required |
| Concurrency | `threading.Lock` | Thread-safe shared state |
| IDs | `uuid` | RFC 4122 UUIDs for correlation IDs |
| Notebook | Jupyter `.ipynb` | Interactive documentation + runnable code |

### Production Equivalent Stack

| Layer | Production Technology |
|---|---|
| API Gateway Runtime | FastAPI / aiohttp (async HTTP) |
| Authentication | Auth0, AWS Cognito, or custom OAuth2/OIDC |
| Response Cache | Redis Cluster (sub-ms, TTL-native) |
| Config Database | PostgreSQL (ACID, relational config store) |
| Log Storage | ClickHouse or TimescaleDB (high-volume time-series) |
| Rate Limit State | Redis (atomic INCR/DECR across all gateway nodes) |
| Load Balancer | NGINX, AWS ALB, or Envoy Proxy |
| Service Discovery | Consul, etcd, or Kubernetes DNS |
| Observability | Prometheus + Grafana + Jaeger (distributed tracing) |
| Deployment | Kubernetes + Horizontal Pod Autoscaler |

---

## 5. Database Design

### Schema Overview

```sql
-- Registered backend microservices
CREATE TABLE services (
    id          TEXT PRIMARY KEY,       -- e.g. 'svc-product'
    name        TEXT NOT NULL,          -- e.g. 'Product Service'
    base_url    TEXT NOT NULL,          -- e.g. 'http://product-svc:8003'
    version     TEXT DEFAULT 'v1',
    is_active   INTEGER DEFAULT 1,      -- soft delete flag
    created_at  TEXT DEFAULT CURRENT_TIMESTAMP
);

-- URL prefix → service routing rules
CREATE TABLE routes (
    id           TEXT PRIMARY KEY,
    path_prefix  TEXT NOT NULL,         -- e.g. '/api/products'
    service_id   TEXT NOT NULL,         -- FK → services.id
    method       TEXT DEFAULT 'ANY',    -- GET, POST, ANY
    FOREIGN KEY (service_id) REFERENCES services(id)
);

-- API credentials (keys stored as SHA-256 hashes ONLY)
CREATE TABLE api_keys (
    id          TEXT PRIMARY KEY,
    key_hash    TEXT UNIQUE NOT NULL,   -- SHA-256(raw_key), never plaintext
    user_id     TEXT NOT NULL,
    role        TEXT DEFAULT 'user',    -- 'user' | 'admin'
    rate_limit  INTEGER DEFAULT 100,    -- requests/second capacity
    is_active   INTEGER DEFAULT 1,
    expires_at  TEXT,                   -- NULL = no expiry
    created_at  TEXT DEFAULT CURRENT_TIMESTAMP
);

-- Immutable request audit log
CREATE TABLE request_logs (
    id           TEXT PRIMARY KEY,
    timestamp    TEXT DEFAULT CURRENT_TIMESTAMP,
    method       TEXT,                  -- GET, POST, etc.
    path         TEXT,
    service_id   TEXT,
    status_code  INTEGER,               -- 200, 401, 429, 404, 503
    latency_ms   REAL,                  -- total gateway latency
    client_ip    TEXT,
    user_id      TEXT,
    cache_hit    INTEGER DEFAULT 0      -- 1 if served from cache
);

-- Token bucket state (persistence across restarts)
CREATE TABLE rate_limit_state (
    key_id      TEXT PRIMARY KEY,
    tokens      REAL DEFAULT 100,
    last_refill TEXT DEFAULT CURRENT_TIMESTAMP
);
```

### Seeded Test Data

| Key | User | Role | Rate Limit |
|---|---|---|---|
| `admin-secret-2024` | user-admin | admin | 1000 req/s |
| `app1-secret-2024` | user-app1 | user | 100 req/s |
| `app2-secret-2024` | user-app2 | user | 5 req/s (tight, for demo) |

### Production Database Strategy

| Data | Engine | Reason |
|---|---|---|
| `services`, `routes`, `api_keys` | PostgreSQL | ACID compliance, joins, admin UI |
| Response cache | Redis | Sub-ms reads, native TTL, Pub/Sub |
| `request_logs` | ClickHouse | Columnar, fast aggregation, time-series |
| Rate limit tokens | Redis | Atomic `INCR`/`DECR`, distributed across gateway nodes |

---

## 6. Setup Instructions

### Prerequisites

- **Python 3.10 or higher** (check: `python3 --version`)
- **Jupyter Notebook** (for `.ipynb`) — optional, the code also runs as plain `.py`
- No external Python packages required

### Step 1 — Clone or Download

```bash
git clone https://github.com/<your-username>/GateFlow_APIGateway.git
cd GateFlow_APIGateway
```

Or unzip the submission ZIP:
```bash
unzip YourName_APIGATEWAY_RollNo.zip
cd YourName_APIGATEWAY_RollNo/
```

### Step 2 — Verify Python Version

```bash
python3 --version
# Required: Python 3.10 or higher
```


---

## 7. Dependencies

The core notebook and gateway simulation are implemented using the Python standard library. No external packages are required to run the notebook itself.

| Module | Purpose |
|---|---|
| `sqlite3` | Database for services, routes, keys, logs |
| `hashlib` | SHA-256 key hashing |
| `hmac` | JWT HMAC-SHA256 signing + `compare_digest` |
| `base64` | URL-safe base64 for JWT encoding |
| `json` | Request/response serialisation |
| `threading` | Thread-safe locks for cache and rate limiter |
| `collections` | `OrderedDict` for LRU cache; `defaultdict` for LB counters |
| `uuid` | Correlation IDs and request IDs |
| `time` | Latency measurement, token bucket timestamps |
| `logging` | Structured request logging |
| `random` | Simulated backend latency |
| `typing` | Type hints (`Dict`, `Optional`, `Tuple`, etc.) |
| `datetime` | Timestamp formatting |

**`requirements.txt`** is provided for any optional extension dependencies but is not required for the standard notebook-based GateFlow simulation.

---

## 8. Execution Steps

### Option A — Run the Jupyter Notebook (Recommended)

```bash
# Launch Jupyter
jupyter notebook

# Or JupyterLab
jupyter lab
```

Open `GateFlow_APIGateway.ipynb` in your browser. Run cells top-to-bottom with:
- `Shift + Enter` — run current cell and move to next
- `Ctrl + Enter` — run current cell and stay
- `Cell → Run All` — run all cells at once

### Option B — Run as Python Script

```bash
python3 src/gateflow_gateway.py
```

### Option C — Import and use programmatically

```python
from src.gateflow_gateway import APIGateway, GatewayRequest

# Create gateway
gw = APIGateway()

# Send a request with API key
req = GatewayRequest(
    method="GET",
    path="/api/products",
    headers={"X-API-Key": "app1-secret-2024"},
    client_ip="10.0.0.1"
)
resp = gw.handle(req)
print(resp.status_code, resp.body)
```

### Option D — Use JWT tokens

```python
# Exchange API key for JWT
token = gw.issue_token("admin-secret-2024")

# Use JWT on subsequent requests
req = GatewayRequest(
    method="POST",
    path="/api/orders",
    headers={"Authorization": f"Bearer {token}"},
    body={"product_id": "P001", "quantity": 2}
)
resp = gw.handle(req)
```

### Option E — Simulate service failures

```python
# Mark instances unhealthy
gw.lb.mark_unhealthy("svc-product", "http://product-1:8003")
gw.lb.mark_unhealthy("svc-product", "http://product-2:8003")

# Gateway auto-routes to remaining healthy instances
req = GatewayRequest("GET", "/api/products", {"X-API-Key": "app1-secret-2024"})
resp = gw.handle(req)

# Restore
gw.lb.mark_healthy("svc-product", "http://product-1:8003")
```

### Option F — View monitoring statistics

```python
import json
stats = gw.stats()
print(json.dumps(stats, indent=2))

# Output includes:
# - total_requests, avg/min/max latency
# - cache_hits, errors
# - requests by service
# - requests by HTTP status code
# - cache hit rate
# - backend health per instance
```

---

## 9. Notebook Walkthrough

The notebook `GateFlow_APIGateway.ipynb` has **26 cells** (15 markdown + 11 code) covering:

| Cell | Type | Content |
|---|---|---|
| 1 | Markdown | Cover page — project metadata |
| 2 | Markdown | Section 0 intro |
| 3 | Code | Environment verification (Python version, module check) |
| 4 | Markdown | Section 1 — Problem statement, architecture diagrams |
| 5 | Markdown | Section 2 intro |
| 6 | Code | Global imports and logging setup |
| 7 | Markdown | Section 3 — Database schema and design rationale |
| 8 | Code | `GateFlowDB` class + smoke tests |
| 9 | Markdown | Section 4 — Auth flows, JWT structure |
| 10 | Code | `AuthService` class + demo (generate, verify, tamper, expire) |
| 11 | Markdown | Section 5 — Rate limiting algorithms comparison |
| 12 | Code | `TokenBucketRateLimiter` class + demo (burst, refill) |
| 13 | Markdown | Section 6 — LRU cache and eviction explanation |
| 14 | Code | `LRUCache` class + demo (miss/hit, eviction, TTL) |
| 15 | Markdown | Section 7 — Load balancing strategies |
| 16 | Code | `RoundRobinLoadBalancer` class + demo (failover, 503) |
| 17 | Markdown | Section 8 — 9-step pipeline diagram |
| 18 | Code | `APIGateway`, `GatewayRequest`, `GatewayResponse` classes |
| 19 | Markdown | Section 9 — 10 scenario table |
| 20 | Code | Live demo (all 10 scenarios) |
| 21 | Markdown | Section 10 intro |
| 22 | Code | Monitoring dashboard (ASCII charts) |
| 23 | Markdown | Section 11 — Fault tolerance patterns |
| 24 | Code | Fault tolerance demo (rolling failure, cache buffer, scaling) |
| 25 | Markdown | Section 12 — All 6 descriptive answers (Q1-Q6) |
| 26 | Markdown | Section 13 — Summary, real-world mapping, key lessons |

---

## 10. API Reference

### `APIGateway`

```python
gateway = APIGateway()
```

| Method | Description |
|---|---|
| `handle(req: GatewayRequest) → GatewayResponse` | Process a request through the 9-step pipeline |
| `issue_token(raw_key: str) → Optional[str]` | Exchange API key for JWT |
| `stats() → Dict` | Return aggregate monitoring metrics |

### `GatewayRequest`

```python
req = GatewayRequest(
    method      = "GET",
    path        = "/api/products",
    headers     = {"X-API-Key": "app1-secret-2024"},
    body        = {},                    # optional
    client_ip   = "10.0.0.1",           # optional
    query_params= "?page=2"             # optional, used for cache key
)
```

### `GatewayResponse`

| Attribute | Type | Description |
|---|---|---|
| `status_code` | `int` | HTTP status (200, 401, 404, 429, 503) |
| `body` | `dict` | Response payload or error message |
| `headers` | `dict` | Gateway-injected headers |
| `from_cache` | `bool` | True if served from LRU cache |

**Response Headers:**
```
X-Correlation-ID        : request UUID for tracing
X-Served-By             : backend instance URL
X-Rate-Limit-Remaining  : remaining tokens in bucket
X-Gateway-Latency-ms    : total processing time
X-Auth                  : authentication method used
```

### `AuthService`

```python
token  = AuthService.generate_token("user-app1", "user", expires_in=3600)
claims = AuthService.verify_token(token)   # Returns dict or None
hash_  = AuthService.hash_key("raw-key")   # SHA-256 hex
```

### `RoundRobinLoadBalancer`

```python
lb.register("svc-product", ["http://p1:8003", "http://p2:8003"])
inst = lb.get_instance("svc-product")      # returns URL or None
lb.mark_unhealthy("svc-product", "http://p1:8003")
lb.mark_healthy("svc-product", "http://p1:8003")
report = lb.health_report()                # dict of service→instance→status
```

---

## 11. Algorithm Deep-Dives

### Token Bucket Rate Limiting

```
Time:    0s       1s       2s       3s
Tokens: [10]    [20]     [30]     [40]  ← refill at 10/s
         ↓↓↓↓↓  ↓↓↓↓↓   ↓↓↓↓↓
        -5req   -5req    -5req         (consuming 5/s → sustainable)

         ↓↓↓↓↓↓↓↓↓↓↓↓↓↓             (burst of 25 requests)
Time 0: 10 tokens → 25 requests → 10 allowed, 15 denied (HTTP 429)
Time 1: refill +10 → 10 tokens → 10 more allowed

Key insight: allows short bursts up to `capacity`,
             enforces `refill_rate` as the long-term average.
```

### LRU Cache Complexity

| Operation | Data Structure | Time Complexity |
|---|---|---|
| `get(key)` | `OrderedDict` lookup | O(1) |
| `move_to_end(key)` | `OrderedDict` reorder | O(1) |
| `set(key, val)` | `OrderedDict` insert | O(1) |
| `popitem(last=False)` | Remove oldest | O(1) |
| TTL check | `time.time()` compare | O(1) |

### Round Robin with Health Filter

```python
# Full instances:  [A, B, C, D]
# Health:          [T, F, T, T]   (B is down)
# Healthy pool:    [A, C, D]      (filtered)
# Counter:         7

chosen = [A, C, D][7 % 3] = [A, C, D][1] = C
```

---

## 12. Design Decisions

### 1. Why Token Bucket over Fixed Window?
Fixed window allows **2× burst** at window boundaries (e.g., 100 requests at 11:59:59 + 100 at 12:00:00 = 200 in 2 seconds). Token Bucket allows controlled bursting up to `capacity` but enforces a real average rate — matching how AWS API Gateway, Cloudflare, and Stripe work.

### 2. Why LRU over FIFO or Random Eviction?
LRU approximates "most recently accessed = most likely to be accessed again" — matching real web traffic patterns (Pareto distribution: 20% of endpoints handle 80% of traffic). FIFO would evict items that are still being actively requested.

### 3. Why Stateless JWT over Server-side Sessions?
Server-side sessions require a shared session store (Redis) for multi-node deployments. JWT tokens carry all necessary claims in the token itself — the gateway validates by re-computing the HMAC, requiring no network call. This is the key to horizontal scalability.

### 4. Why SHA-256 for API Keys?
- One-way: original key cannot be recovered from the hash
- Deterministic: same key always produces same hash
- Fast to compute but computationally expensive to reverse
- Even a full database compromise cannot expose original credentials

### 5. Why SQLite over PostgreSQL/Redis?
SQLite is used purely for simulation simplicity. The schema, query patterns, and data model are identical to what would be used in production PostgreSQL. Swapping the storage backend is a single-class change (`GateFlowDB`) — the rest of the system is unaffected.

---

## 13. Real-World Comparisons

| GateFlow Feature | Netflix | Amazon | Stripe | Cloudflare |
|---|---|---|---|---|
| API Gateway | Zuul / Spring Cloud Gateway | AWS API Gateway | Custom internal | Cloudflare Gateway |
| Rate Limiting | Token Bucket | Token Bucket | Token Bucket | Token Bucket |
| Auth | OAuth2 + JWT | Cognito + JWT | API Keys + OAuth | API Keys |
| Cache | EVCache (Redis) | ElastiCache | Redis | Cloudflare Cache |
| Load Balancer | Ribbon / ALB | ALB / NLB | Custom | Anycast |
| Service Discovery | Eureka | Cloud Map | Internal | DNS |
| Observability | Atlas + Zipkin | CloudWatch + X-Ray | Veneur + DataDog | Logpush |

---

## 14. Scalability & Fault Tolerance

### Horizontal Scaling

GateFlow is designed to run as N identical, stateless instances:

```
                   Cloud Load Balancer (AWS ALB / NGINX)
                          /         |         \
                    GW Node 1   GW Node 2   GW Node 3
                         \          |         /
                          Shared Redis (cache + rate state)
                          Shared PostgreSQL (config)
```

Each gateway node handles requests independently. Shared state (cache, rate limits)
lives in Redis — accessed in < 1ms per request.

### Fault Tolerance Mechanisms

| Mechanism | How It Works | What It Protects Against |
|---|---|---|
| **Health-aware LB** | Skip instances failing `/health` checks | Requests reaching dead instances |
| **Circuit Breaker** | Open circuit when error rate > 50% | Cascading failures, timeout storms |
| **Bulkhead** | Separate thread pools per service | One slow service exhausting all threads |
| **Cache-on-error** | Serve stale cached data when backend is down | Total service outage |
| **Multi-AZ deployment** | Instances across availability zones | Datacenter failures |
| **Rate limiting** | Shed excess traffic at the edge | DDoS, traffic spikes crashing backends |
| **Retry with backoff** | Retry idempotent requests on different instance | Transient failures |

### Circuit Breaker States

```
CLOSED  →  normal operation, requests flow through
  │
  │ error_rate > 50% for 10 seconds
  ▼
OPEN    →  fail-fast, return HTTP 503 immediately (no timeout wait)
  │
  │ after 30 second cooldown
  ▼
HALF-OPEN → probe one request through
  │
  │ success → CLOSED     │ failure → OPEN (reset cooldown)
```

---

## 15. Future Scope

| Feature | Description | Priority |
|---|---|---|
| Async HTTP Proxy | Replace simulated calls with real `aiohttp` forwarding | High |
| Redis Integration | Swap SQLite cache + rate state with Redis Cluster | High |
| Circuit Breaker | Implement Hystrix-style open/half-open/closed states | High |
| WebSocket Support | Proxy long-lived WebSocket connections | Medium |
| GraphQL Gateway | Schema stitching to unify multiple service APIs | Medium |
| OpenTelemetry | Distributed tracing with Jaeger/Zipkin | Medium |
| Admin Dashboard | React UI for live traffic, health, circuit states | Medium |
| Canary Deployments | Route % of traffic to new service versions | Medium |
| mTLS | Mutual TLS for service-to-service authentication | Low |
| Kubernetes Operator | Deploy GateFlow as a CRD with HPA | Low |
| gRPC Support | Proxy gRPC calls between internal services | Low |
| Weighted Round Robin | Assign more traffic to more powerful nodes | Low |

---

## 16. Project Structure

```
final exam project/
│
├── GateFlow_APIGateway.ipynb       ← Main Jupyter Notebook with implementation and demos
├── GateFlow_APIGateway.zip         ← Submission archive
├── README.md                       ← This documentation file
└── requirements.txt                ← Optional dependency placeholder
```

---

## 17. Submission Details

| Field | Value |
|---|---|
| **University** | ITM Skills University |
| **Programme** | B.Tech Computer Science Engineering |
| **Batch** | 2024 – 2028 |
| **Subject** | System Design |
| **Semester** | IV |
| **Assessment** | Final Examination Project |
| **Topic** | Case Study: Designing an API Gateway (GateFlow) |
| **Submission Deadline** | 18 June 2026 |

### Mandatory Deliverables (All Included)

| # | Deliverable | File |
|---|---|---|
| 1 | System Architecture Diagram | In `GateFlow_Documentation.pdf` + `GateFlow_APIGateway.ipynb` Section 1 |
| 2 | Python Source Code | `GateFlow_APIGateway.ipynb` + `src/gateflow_gateway.py` |
| 3 | README.md | `README.md` (this file) |
| 4 | Project Documentation PDF | `docs/GateFlow_Documentation.pdf` |

### Submission Format

```
Rename folder  : YourName_APIGATEWAY_RollNumber
Compress to ZIP: YourName_APIGATEWAY_RollNumber.zip

Example: AnkitVerma_APIGATEWAY_150096724066.zip
```

### GitHub Repository

> **[https://github.com/\<your-username\>/GateFlow_APIGateway](https://github.com/your-username/GateFlow_APIGateway)**

Replace `<your-username>` with your actual GitHub username before submission.

---

*GateFlow API Gateway — B.Tech CSE 2024-28 | System Design Final Project | ITM Skills University | June 2026*
