# HLD 07: Integration Patterns

## 1. Communication Patterns Overview

TOP uses four distinct communication patterns, each chosen for a specific interaction type:

| Pattern | Use Case | Latency | Direction |
|---------|----------|---------|-----------|
| **Synchronous REST** | API requests, CRUD operations | < 500ms | Request-Response |
| **Asynchronous Callbacks** | Test result collection from frameworks | Event-driven | One-way (inbound) |
| **WebSocket Push (STOMP)** | Real-time dashboard updates | < 100ms | Server → Client |
| **Kubernetes API** | Pod lifecycle management | < 30s (creation) | Bidirectional |

```mermaid
graph LR
    subgraph "Synchronous"
        UI["Web UI"] -- "REST (HTTPS)" --> API["TOP API"]
        CICD["CI/CD Pipeline"] -- "REST (HTTPS)" --> API
    end
    
    subgraph "Asynchronous"
        POD["Test Pod"] -- "HTTP Callback" --> CB["Callback Handler"]
        API -- "WebSocket (STOMP)" --> UI
    end
    
    subgraph "Infrastructure"
        ORCH["Orchestration Service"] -- "K8s API" --> K8S["Kubernetes"]
        ORCH -- "Git Clone" --> GIT["GitLab"]
    end
```

## 2. Flow 1: On-Demand Test Execution

Triggered when a user selects tests in the UI and clicks "Run Now".

```mermaid
sequenceDiagram
    actor User
    participant UI as Web UI (React)
    participant API as REST API
    participant SMS as Session Service
    participant DB as MySQL
    participant ORCH as Orchestration Service
    participant SPI_O as OrchestrationProvider<br/>(Kubernetes)
    participant SPI_C as CICDProvider<br/>(GitLab)
    participant POD as Test Pod
    participant CB as Callback Handler
    participant SPI_R as ResultCallbackParser
    participant RTS as Real-Time Tracker
    participant RO as Retry Orchestrator

    User->>UI: Select tests → "Run Now"
    UI->>API: POST /api/v1/sessions<br/>{tests, environment, config}
    API->>SMS: createSession(request)
    SMS->>DB: INSERT session (CREATED)
    SMS->>SMS: Divide tests into batches
    SMS->>DB: INSERT batches (PENDING)
    SMS-->>API: Session created
    API-->>UI: 201 {sessionId}
    
    UI->>RTS: SUBSCRIBE /topic/session/{id}
    
    Note over ORCH: Scheduled poll (every 5s)
    ORCH->>DB: Query PENDING batches
    DB-->>ORCH: Batch list
    
    loop For each batch
        ORCH->>SPI_C: getCloneCommand(repo, branch)
        SPI_C-->>ORCH: Clone configuration
        ORCH->>SPI_O: createExecution(batchRequest)
        Note over SPI_O: Creates K8s Pod:<br/>- Init container: git clone<br/>- Main container: mvn test<br/>- Env vars: CALLBACK_URL,<br/>  BATCH_ID, CALLBACK_TOKEN
        SPI_O-->>ORCH: ExecutionHandle
        ORCH->>DB: INSERT execution, UPDATE batch → PROVISIONING
        ORCH->>RTS: emit(BATCH_STARTED)
        RTS-->>UI: WebSocket: batch started
    end
    
    Note over POD: Pod runs tests...
    POD->>CB: POST /api/v1/callbacks/batch-complete<br/>(HMAC-signed results)
    CB->>CB: Validate HMAC signature
    CB->>SPI_R: parse(payload)
    SPI_R-->>CB: List<TestResult>
    CB->>DB: INSERT test_results
    CB->>DB: UPDATE batch → COMPLETED
    CB->>RTS: emit(TEST_RESULTS_RECEIVED)
    CB->>RTS: emit(BATCH_COMPLETED)
    RTS-->>UI: WebSocket: results + batch complete
    
    Note over SMS: All batches complete
    SMS->>DB: UPDATE session → COMPLETED
    SMS->>RTS: emit(SESSION_COMPLETED)
    RTS-->>UI: WebSocket: session complete
    
    SMS->>RO: sessionCompleted(sessionId)
    alt Has failures & retries enabled
        RO->>SMS: createRetrySession(parentId, failedTests)
        RO->>RTS: emit(RETRY_STARTED)
    end
```

## 3. Flow 2: Scheduled Test Execution

Triggered automatically by the Quartz cron engine.

```mermaid
sequenceDiagram
    participant Q as Quartz Cron Engine
    participant SCH as Schedule Service
    participant DB as MySQL
    participant SMS as Session Service
    participant ORCH as Orchestration Service
    participant RTS as Real-Time Tracker

    Note over Q: Cron expression fires<br/>(e.g., 0 0 2 * * ? = daily 2 AM)
    Q->>SCH: triggerSchedule(scheduleId)
    SCH->>DB: Load schedule config
    DB-->>SCH: Schedule {test_selection, environment, batch_size, max_retries}
    
    SCH->>SCH: Validate schedule is enabled
    SCH->>SMS: createSession(scheduleConfig)
    SMS->>DB: INSERT session (schedule_id = X)
    SMS->>DB: INSERT batches
    SMS-->>SCH: Session created
    SCH->>RTS: emit(SESSION_CREATED)
    
    Note over ORCH: Same execution flow<br/>as on-demand (Flow 1)
```

## 4. Flow 3: CI/CD Pipeline Integration

Triggered when a CI/CD pipeline calls the TOP API after a deployment.

```mermaid
sequenceDiagram
    participant CICD as GitLab CI Pipeline
    participant API as TOP REST API
    participant SMS as Session Service
    participant DB as MySQL

    CICD->>API: POST /api/v1/sessions<br/>X-API-Key: {key}<br/>{tests, environment, branch}
    API->>API: Validate API key
    API->>SMS: createSession(request)
    SMS->>DB: INSERT session + batches
    SMS-->>API: Session created
    API-->>CICD: 201 {sessionId, statusUrl}
    
    loop Poll for completion
        CICD->>API: GET /api/v1/sessions/{id}/status
        API->>DB: Query session status
        DB-->>API: Session status
        API-->>CICD: {status, progress, results_summary}
    end
    
    CICD->>API: GET /api/v1/sessions/{id}/results
    API-->>CICD: Full test results
    
    Note over CICD: Pipeline passes/fails<br/>based on test results
```

## 5. Callback Flow Detail

The callback mechanism is the critical data path for test result collection.

```mermaid
sequenceDiagram
    participant TF as Test Framework<br/>(inside Pod)
    participant CB as Callback Handler
    participant DB as MySQL
    participant RTS as Real-Time Tracker

    Note over TF: Tests complete execution
    TF->>TF: Collect results (pass/fail/skip/error)
    TF->>TF: Build callback payload (JSON)
    TF->>TF: Sign payload with HMAC-SHA256<br/>using CALLBACK_TOKEN env var
    
    TF->>CB: POST /api/v1/callbacks/batch-complete<br/>Headers: X-Callback-Signature, X-Batch-Id<br/>Body: {batch_id, results: [...]}
    
    CB->>CB: Extract X-Callback-Signature
    CB->>DB: Load batch by batch_id → get callback_token
    CB->>CB: Compute HMAC-SHA256(body, callback_token)
    
    alt Signature matches
        CB->>CB: Delegate to ResultCallbackParser
        CB->>DB: INSERT test_results (ON DUPLICATE IGNORE)
        CB->>DB: UPDATE batch status
        CB->>RTS: emit events
        CB-->>TF: 200 OK
    else Signature mismatch
        CB-->>TF: 401 Unauthorized
        CB->>CB: Log security event
    end
```

### Callback Contract

| Aspect | Detail |
|--------|--------|
| **Endpoint** | `POST /api/v1/callbacks/batch-complete` |
| **Auth** | HMAC-SHA256 signature in `X-Callback-Signature` header |
| **Content-Type** | `application/json` |
| **Idempotency** | Unique constraint `(batch_id, test_case_id)` — duplicate callbacks are safely ignored |
| **Timeout** | If no callback within `pod-timeout-seconds` (default: 3600s), batch is marked FAILED |
| **Retry** | Test frameworks should retry callback with exponential backoff on 5xx responses |

## 6. WebSocket Event Flow

Real-time updates flow from services to the browser via STOMP over WebSocket.

```mermaid
graph LR
    subgraph "Backend Services"
        SVC["Any Service<br/>(Session, Batch, Callback)"]
    end
    
    subgraph "Event Infrastructure"
        EB["Event Bus<br/>(Spring ApplicationEvent)"]
        RTS["Real-Time Tracker"]
        STOMP["STOMP Message Broker<br/>(Simple/RabbitMQ)"]
    end
    
    subgraph "Frontend"
        WS["SockJS + STOMP.js Client"]
        COMP["React Components<br/>(re-render on event)"]
    end
    
    SVC -- "emit(event)" --> EB
    EB -- "handle" --> RTS
    RTS -- "convertAndSend<br/>/topic/session/{id}" --> STOMP
    STOMP -- "MESSAGE frame" --> WS
    WS -- "callback" --> COMP
```

### Transport Fallback Chain

```mermaid
graph TD
    START["Client Connects"] --> WS{"WebSocket<br/>available?"}
    WS -- "Yes" --> STOMP_WS["STOMP over WebSocket<br/>(< 100ms latency)"]
    WS -- "No" --> SSE{"SSE<br/>available?"}
    SSE -- "Yes" --> SSE_EP["Server-Sent Events<br/>(100-300ms latency)"]
    SSE -- "No" --> POLL["REST Polling<br/>(2-10s interval)"]
```

## 7. Database Access Patterns

| Pattern | Use Case | Isolation |
|---------|----------|-----------|
| **Read-Through Cache** | Test metadata (frequently queried, rarely changes) | Read committed |
| **Transactional Write** | Session/batch creation (atomic multi-table insert) | Repeatable read |
| **Idempotent Upsert** | Callback result persistence (ON DUPLICATE IGNORE) | Read committed |
| **Optimistic Locking** | Status updates (version field prevents lost updates) | Read committed |
| **Paginated Query** | Session/result list APIs (Spring Data Pageable) | Read committed |

## 8. Error Handling in Integrations

| Integration | Failure Mode | Handling |
|-------------|-------------|----------|
| **Kubernetes API** | Unreachable | Circuit breaker (Resilience4j), batch stays PENDING, retry on next poll |
| **GitLab Clone** | Auth failure / repo not found | Batch marked FAILED with reason, event emitted |
| **Callback processing** | Invalid signature | 401 response, security event logged |
| **Callback processing** | Parse failure | 400 response, batch stays in RUNNING (timeout will catch) |
| **WebSocket** | Client disconnect | SockJS auto-reconnect, client deduplicates events |
| **MySQL** | Connection lost | HikariCP connection pool retry, Spring transaction retry |
| **Quartz** | Missed trigger (downtime) | Quartz misfire policy: fire immediately on recovery |
