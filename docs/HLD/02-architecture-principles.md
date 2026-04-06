# HLD 02: Architecture Principles

## Overview

TOP's architecture is governed by five core principles that inform every design decision. These principles ensure the platform remains open, extensible, and operationally sound as it evolves.

---

## Principle 1: Open Source First

TOP is designed from the ground up as an open-source project meant for community adoption and contribution.

### Guidelines

- **Apache 2.0 License** — Permissive licensing allowing commercial use, modification, and distribution
- **Public API Stability** — All public APIs follow [Semantic Versioning](https://semver.org/). Breaking changes only in major versions
- **Documentation-Driven Development** — Every feature is documented before and during implementation, not after
- **Contributor-Friendly Structure** — Clear module boundaries, consistent coding standards, comprehensive test coverage
- **No Vendor Lock-In** — Core platform has zero dependencies on proprietary services or cloud-specific APIs

### Decision Framework

```
Is this feature useful to a single organization only?
  → YES → It belongs in a custom provider, not the core
  → NO  → It may belong in the core platform
```

---

## Principle 2: Full Customizability

Users can adapt TOP to their environment without forking or modifying core code.

### Customization Layers

```mermaid
graph TB
    A[Configuration<br/>application.yml] --> B[Provider Selection<br/>Swap implementations via config]
    B --> C[Custom Providers<br/>Implement SPI interfaces]
    C --> D[Core Extension<br/>Fork + extend for deep changes]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
```

| Layer | Effort | Example |
|-------|--------|---------|
| **Configuration** | Minutes | Change batch size, timeout, cron schedule |
| **Provider Selection** | Minutes | Switch from Kubernetes to Docker Compose |
| **Custom Provider** | Hours/Days | Implement `PytestDiscoveryProvider` for Python tests |
| **Core Extension** | Days/Weeks | Add a new core service (e.g., cost tracking) |

### Guidelines

- **Sensible Defaults** — Every configuration has a default that works out of the box
- **Progressive Disclosure** — Simple use cases require minimal configuration; advanced use cases unlock deeper options
- **Override, Don't Patch** — Users override behavior via providers and config, not by patching core source

---

## Principle 3: Loose Coupling via SPI

Integration points are abstracted behind Service Provider Interfaces, making every external dependency swappable.

### SPI Extension Points

```mermaid
graph LR
    subgraph Core Platform
        TD[Test Discovery<br/>Service]
        PO[Pod Orchestrator<br/>Service]
        CI[CI/CD Integration<br/>Service]
        CB[Callback Handler<br/>Service]
    end
    
    subgraph SPI Layer
        TDP[TestDiscoveryProvider]
        OP[OrchestrationProvider]
        CICDP[CICDProvider]
        RCP[ResultCallbackParser]
    end
    
    subgraph Default Providers
        TNG[TestNG Provider]
        K8S[Kubernetes Provider]
        GL[GitLab Provider]
        TRP[TestNG Result Parser]
    end
    
    subgraph Community Providers
        PYT[Pytest Provider]
        DC[Docker Compose Provider]
        GH[GitHub Provider]
        JRP[JUnit Result Parser]
    end
    
    TD --> TDP
    PO --> OP
    CI --> CICDP
    CB --> RCP
    
    TDP --> TNG
    TDP -.-> PYT
    OP --> K8S
    OP -.-> DC
    CICDP --> GL
    CICDP -.-> GH
    RCP --> TRP
    RCP -.-> JRP
    
    style TDP fill:#fff3e0,stroke:#f57c00
    style OP fill:#fff3e0,stroke:#f57c00
    style CICDP fill:#fff3e0,stroke:#f57c00
    style RCP fill:#fff3e0,stroke:#f57c00
```

### SPI Contract Rules

1. **Interface Segregation** — Each SPI has a single, focused responsibility
2. **Provider Lifecycle** — Every provider implements: `initialize()` → `healthCheck()` → operational methods → `shutdown()`
3. **Configuration Injection** — Providers receive configuration via `ProviderConfiguration`, not by reading `application.yml` directly
4. **Discovery via ServiceLoader** — Providers register via `META-INF/services/` files (standard Java ServiceLoader)
5. **Activation via Config** — The active provider is selected in `application.yml` (e.g., `top.providers.orchestration.active: kubernetes`)

### Decision Framework

```
Does this component interact with an external system?
  → YES → It MUST be behind an SPI interface
  → NO  → Is it a core business rule?
    → YES → It belongs in the core service layer
    → NO  → Evaluate on a case-by-case basis
```

---

## Principle 4: Convention over Configuration

The platform works out of the box with minimal setup while allowing deep customization when needed.

### Conventions

| Area | Convention | Override Via |
|------|-----------|-------------|
| Batch size | 10 tests per batch | `top.session.default-batch-size` |
| Pod timeout | 3600 seconds (1 hour) | `top.orchestration.pod-timeout-seconds` |
| Retry attempts | 1 retry round | `top.retry.max-rounds` |
| WebSocket transport | STOMP over WebSocket | Fallback to SSE/polling automatically |
| Database migrations | Liquibase auto-run on startup | `spring.liquibase.enabled: false` |
| API versioning | `/api/v1/` prefix | Not overridable (contract stability) |
| Logging format | Structured JSON | `logging.pattern.console` |
| Metrics endpoint | `/actuator/prometheus` | Standard Spring Boot Actuator config |

### Guidelines

- **Zero-Config Startup** — `docker-compose up` with default configuration should yield a working system
- **Explicit Over Implicit** — When conventions are used, they are documented and discoverable
- **No Magic** — Spring auto-configuration is used judiciously; critical wiring is explicit

---

## Principle 5: Observability by Default

Every component is instrumented for monitoring, logging, and tracing from day one — not as an afterthought.

### Observability Stack

```mermaid
graph TB
    subgraph Application
        SLF4J["SLF4J via @Slf4j<br/>(Structured Logging)"]
        MIC["Micrometer<br/>(Metrics)"]
        MDC["MDC Context<br/>(Correlation IDs)"]
    end
    
    subgraph Export
        LOG["Logback JSON<br/>→ stdout"]
        PROM["Prometheus<br/>Scrape Endpoint"]
        OTEL["OpenTelemetry<br/>Trace Export"]
    end
    
    subgraph Visualization
        ELK["ELK / Loki<br/>(Log Aggregation)"]
        GRAF["Grafana<br/>(Dashboards)"]
        JAE["Jaeger / Tempo<br/>(Trace Viewer)"]
    end
    
    SLF4J --> LOG --> ELK
    MIC --> PROM --> GRAF
    MDC --> OTEL --> JAE
```

### Observability Rules

1. **Every request gets a correlation ID** — Generated at API entry, propagated through all service calls, included in callbacks, attached to WebSocket events
2. **Every component emits metrics** — Counters for operations (sessions created, batches completed), gauges for state (active sessions, WebSocket connections), histograms for latency (callback processing time, pod creation duration)
3. **Every lifecycle transition is logged** — Session state changes, batch status updates, pod lifecycle events, callback receipt — all logged at INFO level with structured context
4. **Health checks are comprehensive** — `/actuator/health` reports status of database, Kubernetes API, and all active providers
5. **Alerts are actionable** — Every alert rule includes a runbook link and clear remediation steps

---

## Principle Summary

| # | Principle | One-Liner |
|---|-----------|-----------|
| 1 | Open Source First | Build for the community, not a single org |
| 2 | Full Customizability | Configuration → Providers → Extension (progressive depth) |
| 3 | Loose Coupling via SPI | External integrations behind interfaces, always |
| 4 | Convention over Configuration | Works out of the box, deeply configurable when needed |
| 5 | Observability by Default | If it runs, it's monitored; if it fails, it's traced |
