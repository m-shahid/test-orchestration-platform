# HLD 03: System Context

## 1. System Context Diagram

The following C4-style context diagram shows TOP and its relationship with external actors and systems. Dashed borders indicate pluggable integrations (swappable via SPI).

```mermaid
graph TB
    subgraph Actors
        ENG["👤 QA / SDET Engineers<br/>(Web UI)"]
        CICD["🔄 CI/CD Pipelines<br/>(REST API)"]
        API["🔌 External API Consumers<br/>(REST API)"]
    end

    subgraph TOP ["Test Orchestration Platform (TOP)"]
        direction TB
        WEBUI["React + Material UI<br/>Frontend SPA"]
        BACKEND["Spring Boot 3.x<br/>Backend Services"]
        DB[("MySQL 8.x<br/>Database")]
        
        WEBUI --> BACKEND
        BACKEND --> DB
    end

    subgraph Pluggable Integrations
        TF["🧪 Test Frameworks<br/>TestNG (default)<br/>─────────────<br/>SPI: TestDiscoveryProvider"]
        ORCH["☸️ Container Orchestration<br/>Kubernetes (default)<br/>─────────────<br/>SPI: OrchestrationProvider"]
        SCM["📦 Source Control / CI/CD<br/>GitLab (default)<br/>─────────────<br/>SPI: CICDProvider"]
    end

    subgraph External Systems
        DMS["📱 Device Management<br/>(Mobile testing only)"]
        ARTIFACT["📁 Artifact Storage<br/>(APK/IPA, test reports)"]
    end

    ENG --> WEBUI
    CICD --> BACKEND
    API --> BACKEND
    
    BACKEND --> TF
    BACKEND --> ORCH
    BACKEND --> SCM
    BACKEND -.-> DMS
    BACKEND -.-> ARTIFACT
    
    TF -- "Callback (HTTP POST)" --> BACKEND

    style TF fill:#fff3e0,stroke:#f57c00,stroke-dasharray: 5 5
    style ORCH fill:#fff3e0,stroke:#f57c00,stroke-dasharray: 5 5
    style SCM fill:#fff3e0,stroke:#f57c00,stroke-dasharray: 5 5
    style DMS fill:#f3e5f5,stroke:#7b1fa2,stroke-dasharray: 5 5
    style ARTIFACT fill:#f3e5f5,stroke:#7b1fa2,stroke-dasharray: 5 5
```

## 2. External Actors

### QA / SDET Engineers (via Web UI)

- **Interaction**: Browse tests, trigger on-demand executions, configure schedules, monitor live sessions, analyze results
- **Protocol**: HTTPS (REST API) + WSS (WebSocket for real-time updates)
- **Authentication**: Bearer token (JWT) via login flow

### CI/CD Pipelines (via REST API)

- **Interaction**: Trigger test sessions programmatically, poll for completion, retrieve results
- **Protocol**: HTTPS (REST API)
- **Authentication**: API key in `X-API-Key` header
- **Example**: GitLab CI job calls `POST /api/v1/sessions` to trigger a test run after deployment

### External API Consumers

- **Interaction**: Any system integrating with TOP via its REST API (dashboards, notification systems, custom tooling)
- **Protocol**: HTTPS (REST API)
- **Authentication**: Bearer token or API key

## 3. Pluggable External Systems

Each pluggable system is accessed through an SPI interface. The default implementation is provided out of the box, but can be replaced by implementing the corresponding interface.

### Test Frameworks

| Aspect | Detail |
|--------|--------|
| **SPI Interface** | `TestDiscoveryProvider` |
| **Default Implementation** | TestNG (scans annotations, parses `testng.xml`) |
| **Interaction Pattern** | TOP calls provider to discover tests; framework calls TOP back with results |
| **Callback Direction** | Framework → TOP (HTTP POST to `/api/v1/callbacks/batch-complete`) |
| **Data Exchanged** | Test metadata (discovery), test results (callback) |
| **Future Providers** | JUnit 5, Pytest, Playwright, Cypress |

### Container Orchestration

| Aspect | Detail |
|--------|--------|
| **SPI Interface** | `OrchestrationProvider` |
| **Default Implementation** | Kubernetes (Fabric8 Java client) |
| **Interaction Pattern** | TOP creates execution environments, monitors status, cleans up |
| **Model** | One execution environment per batch (1 pod = 1 batch in K8s) |
| **Data Exchanged** | Pod/container specs, status updates, logs |
| **Future Providers** | Docker Compose, AWS ECS, Azure Container Instances |

### Source Control / CI/CD

| Aspect | Detail |
|--------|--------|
| **SPI Interface** | `CICDProvider` |
| **Default Implementation** | GitLab (clone repos, fetch branches/tags) |
| **Interaction Pattern** | TOP clones test code into execution environments |
| **Data Exchanged** | Repository URLs, branch/tag refs, SSH keys |
| **Future Providers** | GitHub, Bitbucket, Azure DevOps |

## 4. Non-Pluggable External Systems

### Device Management System

- **Relevance**: Only for mobile application (APP) testing
- **Interaction**: TOP passes device allocation requests to the device management system; devices are assigned to test pods
- **Integration**: Environment variables injected into test pods (device IDs, connection URLs)
- **Note**: Not behind an SPI currently — may be abstracted in a future version

### Artifact Storage

- **Relevance**: Storing APK/IPA files for mobile tests, archiving test reports
- **Interaction**: Test pods pull artifacts; results may be uploaded post-execution
- **Integration**: URL-based references in session/batch configuration

## 5. Trust Boundaries

```mermaid
graph TB
    subgraph "Public Zone (Internet)"
        BROWSER["Browser<br/>(Engineers)"]
        EXT_API["External API<br/>Consumers"]
    end
    
    subgraph "DMZ (Ingress)"
        INGRESS["Kubernetes Ingress<br/>+ TLS Termination"]
    end
    
    subgraph "Internal Zone (Cluster Network)"
        TOP_API["TOP Backend<br/>(Spring Boot)"]
        TOP_UI["TOP Frontend<br/>(Nginx / Static)"]
        MYSQL[("MySQL")]
    end
    
    subgraph "Execution Zone (Isolated Namespace)"
        PODS["Test Execution Pods<br/>(Ephemeral)"]
    end
    
    subgraph "External Integrations"
        K8S_API["Kubernetes API"]
        GITLAB["GitLab"]
        TF_CB["Test Framework<br/>Callbacks"]
    end
    
    BROWSER --> INGRESS
    EXT_API --> INGRESS
    INGRESS --> TOP_UI
    INGRESS --> TOP_API
    TOP_API --> MYSQL
    TOP_API --> K8S_API
    TOP_API --> GITLAB
    K8S_API --> PODS
    PODS -- "Callback<br/>(HMAC signed)" --> TOP_API
    TF_CB -- "Results<br/>(HMAC signed)" --> TOP_API
```

### Boundary Rules

| Boundary | Protection |
|----------|-----------|
| Public → DMZ | TLS termination, rate limiting, CORS |
| DMZ → Internal | Bearer token / API key authentication |
| Internal → Execution | Kubernetes RBAC, namespace isolation |
| Execution → Internal | HMAC-SHA256 callback signature validation |
| Internal → External Integrations | Service account credentials, encrypted connections |

## 6. Data Flow Summary

| Flow | Direction | Protocol | Auth | Data |
|------|-----------|----------|------|------|
| User browses tests | Browser → TOP | HTTPS | Bearer token | Test metadata |
| User triggers session | Browser → TOP | HTTPS | Bearer token | Session config |
| Live updates | TOP → Browser | WSS (STOMP) | Bearer token | Event stream |
| CI/CD triggers session | Pipeline → TOP | HTTPS | API key | Session config |
| Test discovery | TOP → Framework | Via SPI provider | Provider-specific | Test metadata |
| Pod creation | TOP → Kubernetes | HTTPS (K8s API) | Service account | Pod manifests |
| Code clone | Pod init → GitLab | SSH/HTTPS | Deploy key | Test source code |
| Result callback | Pod → TOP | HTTPS | HMAC-SHA256 | Test results |
| Metrics scrape | Prometheus → TOP | HTTP | None (internal) | Metrics data |
