# HLD 04: Component Architecture

## 1. Layered Architecture

TOP follows a layered architecture where each layer has a clear responsibility and communicates only with adjacent layers.

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI["React 18+ / Vite / Material UI<br/>Single Page Application"]
    end
    
    subgraph "API Layer"
        REST["Spring Boot REST Controllers<br/>/api/v1/*"]
        WS["Spring WebSocket (STOMP)<br/>/ws/*"]
    end
    
    subgraph "Service Layer"
        TDS["Test Discovery<br/>Service"]
        SMS["Session & Batch<br/>Management Service"]
        SCH["Schedule Management<br/>& Cron Engine"]
        POS["Orchestration<br/>Service"]
        CBS["Callback Handler<br/>& Results Processor"]
        ROS["Retry<br/>Orchestrator"]
        RTS["Real-Time Status<br/>Tracker & Broadcaster"]
    end
    
    subgraph "SPI Layer"
        TDP["TestDiscoveryProvider"]
        OP["OrchestrationProvider"]
        CICDP["CICDProvider"]
        RCP["ResultCallbackParser"]
    end
    
    subgraph "Provider Layer (Default Implementations)"
        TNG["TestNG<br/>Discovery Provider"]
        K8S["Kubernetes<br/>Orchestration Provider"]
        GL["GitLab<br/>CICD Provider"]
        TNGR["TestNG<br/>Result Parser"]
    end
    
    subgraph "Persistence Layer"
        JPA["Spring Data JPA<br/>Repositories"]
        MYSQL[("MySQL 8.x")]
    end
    
    UI --> REST
    UI --> WS
    REST --> TDS & SMS & SCH & POS & CBS & ROS
    WS --> RTS
    
    TDS --> TDP
    POS --> OP
    POS --> CICDP
    CBS --> RCP
    SMS --> JPA
    SCH --> JPA
    CBS --> JPA
    ROS --> SMS
    RTS --> WS
    
    TDP --> TNG
    OP --> K8S
    CICDP --> GL
    RCP --> TNGR
    JPA --> MYSQL
    
    style TDP fill:#fff3e0,stroke:#f57c00
    style OP fill:#fff3e0,stroke:#f57c00
    style CICDP fill:#fff3e0,stroke:#f57c00
    style RCP fill:#fff3e0,stroke:#f57c00
```

## 2. Core Components

### 2.1 Test Discovery & Metadata Service

**Responsibility**: Catalog available tests from test frameworks and maintain a searchable metadata cache.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | `TestDiscoveryProvider` |
| **State** | Caches test metadata in `test_metadata` table |
| **Triggers** | Manual refresh via API, scheduled refresh, on-demand before session creation |
| **Key Operations** | Discover all tests, search by criteria (platform, team, tags), get test details |

```mermaid
sequenceDiagram
    participant UI as Web UI
    participant TDS as Test Discovery Service
    participant SPI as TestDiscoveryProvider
    participant DB as MySQL
    
    UI->>TDS: GET /api/v1/tests?platform=API&team=payments
    TDS->>DB: Query test_metadata with filters
    DB-->>TDS: Cached test list
    TDS-->>UI: Paginated test results
    
    Note over TDS: Periodic refresh
    TDS->>SPI: discoverTests(context)
    SPI-->>TDS: List<TestMetadata>
    TDS->>DB: Upsert test_metadata
```

### 2.2 Session & Batch Management Service

**Responsibility**: Create and manage test execution sessions, divide tests into batches, track session lifecycle.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | None directly (delegates to Orchestration Service) |
| **State** | `sessions` and `batches` tables |
| **Triggers** | User action (on-demand), schedule trigger, retry trigger, CI/CD API call |
| **Key Operations** | Create session, divide tests into batches, update session/batch status, query session history |

**Session Lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> CREATED: Session created
    CREATED --> IN_PROGRESS: First batch starts executing
    IN_PROGRESS --> COMPLETED: All batches finished (pass or fail)
    IN_PROGRESS --> FAILED: Unrecoverable error
    COMPLETED --> RETRYING: Retry orchestrator creates child session
    FAILED --> RETRYING: Retry orchestrator creates child session
    RETRYING --> [*]: Child session handles retries
    COMPLETED --> [*]
    FAILED --> [*]
```

**Batch Lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> PENDING: Batch created
    PENDING --> PROVISIONING: Execution environment requested
    PROVISIONING --> RUNNING: Environment ready, tests executing
    RUNNING --> COMPLETED: Callback received with results
    RUNNING --> FAILED: Timeout or environment failure
    PROVISIONING --> FAILED: Environment creation failed
    COMPLETED --> [*]
    FAILED --> [*]
```

### 2.3 Schedule Management & Cron Engine

**Responsibility**: Define, manage, and trigger recurring test execution schedules.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | None (triggers Session & Batch Management Service) |
| **State** | `schedules` table |
| **Technology** | Quartz Scheduler (persistent, cluster-aware) |
| **Key Operations** | Create/update/delete schedule, enable/disable, list schedule history |

**Schedule → Session Flow:**

```mermaid
sequenceDiagram
    participant Q as Quartz Cron Engine
    participant SCH as Schedule Service
    participant SMS as Session Management
    participant DB as MySQL
    
    Q->>SCH: Cron trigger fires
    SCH->>DB: Load schedule config
    DB-->>SCH: Schedule (test_selection, environment, etc.)
    SCH->>SMS: createSession(scheduleConfig)
    SMS->>DB: INSERT session + batches
    SMS-->>SCH: Session created
```

### 2.4 Orchestration Service

**Responsibility**: Create, monitor, and manage execution environments (containers/pods) for test batches.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | `OrchestrationProvider`, `CICDProvider` |
| **State** | `executions` table (pod/container lifecycle tracking) |
| **Key Operations** | Create execution environment, monitor status, handle timeout, cleanup |

**Execution Flow:**

```mermaid
sequenceDiagram
    participant PO as Orchestration Service
    participant CICD as CICDProvider
    participant ORCH as OrchestrationProvider
    participant DB as MySQL
    participant RTS as Real-Time Tracker
    
    PO->>DB: Poll PENDING batches
    DB-->>PO: Batch list
    
    loop For each pending batch
        PO->>ORCH: createExecution(batchRequest)
        Note over ORCH: K8s: Creates Pod with<br/>init container (git clone)<br/>+ main container (test run)
        ORCH-->>PO: ExecutionHandle (podName, status)
        PO->>DB: INSERT execution record
        PO->>RTS: emit(BATCH_STARTED)
    end
    
    loop Monitor active executions
        PO->>ORCH: getExecutionStatus(executionId)
        ORCH-->>PO: ExecutionStatus
        alt Timeout exceeded
            PO->>ORCH: cancelExecution(executionId)
            PO->>DB: UPDATE batch status = FAILED
            PO->>RTS: emit(BATCH_FAILED)
        end
    end
```

### 2.5 Callback Handler & Results Processor

**Responsibility**: Receive test results from frameworks via HTTP callbacks, validate, persist, and trigger downstream events.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | `ResultCallbackParser` |
| **State** | Writes to `test_results` table |
| **Security** | HMAC-SHA256 signature validation on every callback |
| **Key Operations** | Validate callback, parse results, persist, emit events, check batch completeness |

**Callback Processing:**

```mermaid
sequenceDiagram
    participant TF as Test Framework (in Pod)
    participant CB as Callback Handler
    participant RCP as ResultCallbackParser
    participant DB as MySQL
    participant RTS as Real-Time Tracker
    participant SMS as Session Service
    
    TF->>CB: POST /api/v1/callbacks/batch-complete<br/>(HMAC-signed payload)
    CB->>CB: Validate HMAC-SHA256 signature
    CB->>RCP: parse(payload)
    RCP-->>CB: List<TestResultData>
    CB->>DB: INSERT test_results (batch)
    CB->>RTS: emit(TEST_RESULT_RECEIVED) per result
    CB->>DB: Check: all tests reported?
    alt All tests received
        CB->>DB: UPDATE batch status = COMPLETED
        CB->>RTS: emit(BATCH_COMPLETED)
        CB->>SMS: checkSessionCompletion(sessionId)
    else Partial results
        Note over CB: Wait for remaining<br/>results or timeout
    end
```

### 2.6 Retry Orchestrator

**Responsibility**: Detect failed tests in completed sessions and automatically create retry sessions.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | None (delegates to Session & Batch Management) |
| **State** | Creates child sessions linked via `parent_session_id` |
| **Trigger** | Session completion with failures (and retries enabled) |
| **Key Operations** | Collect failed tests, create retry session, track retry lineage |

**Retry Flow:**

```mermaid
sequenceDiagram
    participant SMS as Session Service
    participant RO as Retry Orchestrator
    participant DB as MySQL
    participant RTS as Real-Time Tracker
    
    SMS->>RO: sessionCompleted(sessionId)
    RO->>DB: Query failed test_results for session
    DB-->>RO: Failed tests list
    
    alt Has failures AND retry_round < max_rounds
        RO->>SMS: createRetrySession(parentId, failedTests)
        SMS->>DB: INSERT session (parent_session_id, retry_round+1)
        SMS->>DB: INSERT batches for failed tests
        RO->>RTS: emit(RETRY_STARTED)
    else No failures or max retries reached
        RO->>RTS: emit(SESSION_FINALIZED)
    end
```

### 2.7 Real-Time Status Tracker & Event Broadcaster

**Responsibility**: Maintain live session state and push updates to connected clients via WebSocket.

| Aspect | Detail |
|--------|--------|
| **Consumes SPI** | None |
| **Transport** | STOMP over WebSocket (primary), SSE (fallback), REST polling (fallback) |
| **Key Operations** | Accept subscriptions, broadcast events, manage connections, handle reconnection |

**Event Broadcasting:**

```mermaid
sequenceDiagram
    participant SVC as Any Service
    participant RTS as Real-Time Tracker
    participant STOMP as STOMP Broker
    participant UI as Web UI (Browser)
    
    UI->>STOMP: SUBSCRIBE /topic/session/{sessionId}
    
    SVC->>RTS: emit(event)
    RTS->>STOMP: SEND /topic/session/{sessionId}
    STOMP-->>UI: MESSAGE (event payload)
    
    Note over UI: Updates dashboard<br/>in real-time
```

## 3. Component Interaction Matrix

| Component | Depends On | Depended On By |
|-----------|-----------|---------------|
| Test Discovery Service | `TestDiscoveryProvider` SPI, MySQL | Session Management, REST API |
| Session & Batch Management | MySQL | Orchestration Service, Retry Orchestrator, REST API |
| Schedule Management | Quartz, MySQL | Session Management (via trigger) |
| Orchestration Service | `OrchestrationProvider` SPI, `CICDProvider` SPI, MySQL | Session Management (status updates) |
| Callback Handler | `ResultCallbackParser` SPI, MySQL | Real-Time Tracker (event emission) |
| Retry Orchestrator | Session Management | — (triggered by session completion) |
| Real-Time Tracker | STOMP Broker | Web UI (WebSocket clients) |

## 4. Cross-Cutting Concerns

### 4.1 Correlation IDs

Every operation is traceable via a correlation ID (`X-Request-Id` header) that flows through:
- REST API → Service Layer → SPI Providers → Database queries → WebSocket events → Callback processing

### 4.2 Transaction Management

- **Session/Batch creation**: Single database transaction (atomic)
- **Callback processing**: Transaction per batch result set (idempotent via unique constraints)
- **Status updates**: Optimistic locking on session/batch status fields

### 4.3 Asynchronous Processing

- **Pod creation**: Async — Orchestration Service polls for pending batches on a scheduled interval
- **Event broadcasting**: Async — Services emit events; Real-Time Tracker broadcasts non-blocking
- **Retry triggering**: Async — Retry Orchestrator is invoked after session completion, runs independently
