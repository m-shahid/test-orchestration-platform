# HLD 10: Non-Functional Requirements

## 1. Performance

### Response Time Targets

| Operation | Target (p95) | Notes |
|-----------|-------------|-------|
| REST API (CRUD) | < 200ms | Standard read/write operations |
| Session creation | < 500ms | Includes batch division and DB inserts |
| Test search/filter | < 300ms | With MySQL index hits |
| Callback processing | < 200ms | Signature validation + DB insert + event emit |
| WebSocket event delivery | < 100ms | From service emit to browser receipt |
| Pod creation request | < 5s | K8s API call (async; pod scheduling is additional) |
| Dashboard page load | < 2s | Initial load (SPA); subsequent navigation < 500ms |
| Report generation | < 3s | Aggregation queries on indexed columns |

### Throughput Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Concurrent sessions | 100+ | Across all backend replicas |
| Active batches (simultaneously) | 500+ | Limited by K8s cluster capacity |
| Pod creation rate | 100+ pods/minute | Fabric8 async pod creation |
| Callback ingestion rate | 200+ callbacks/minute | Per backend replica |
| WebSocket connections | 500+ | Across all replicas (with sticky sessions) |
| API requests per second | 1000+ | Across all replicas |

### Database Performance

| Query Pattern | Target | Strategy |
|---------------|--------|----------|
| Session lookup by ID | < 5ms | Primary key lookup |
| Session list (paginated) | < 50ms | Index on (status, created_at) |
| Test search by tags | < 100ms | Generated column index on JSON |
| Results by session | < 100ms | Index on (session_id, status) |
| Batch results insert | < 20ms | Batch insert with prepared statements |

## 2. Scalability

### Horizontal Scaling

```mermaid
graph TB
    subgraph "Small (Starter)"
        S1["1 Backend<br/>1 Frontend<br/>Single MySQL<br/>10 concurrent sessions"]
    end
    
    subgraph "Medium (Team)"
        M1["3 Backend (HPA)<br/>2 Frontend<br/>MySQL + Read Replica<br/>50 concurrent sessions"]
    end
    
    subgraph "Large (Enterprise)"
        L1["5-10 Backend (HPA)<br/>3 Frontend<br/>MySQL HA (Multi-AZ)<br/>100+ concurrent sessions"]
    end
    
    S1 --> M1 --> L1
```

### Scaling Dimensions

| Dimension | Scaling Mechanism |
|-----------|------------------|
| **API Load** | HPA on backend pods (CPU/request rate) |
| **WebSocket Connections** | Add backend replicas + sticky sessions |
| **Test Execution** | K8s cluster auto-scaler (node pools) |
| **Database Reads** | MySQL read replicas for reporting queries |
| **Database Writes** | Vertical scaling (larger instance) or write sharding (future) |
| **Scheduled Jobs** | Quartz cluster mode distributes triggers across replicas |

### Scaling Limits

| Component | Practical Limit | Bottleneck |
|-----------|----------------|------------|
| Backend replicas | 10-15 | WebSocket session management complexity |
| Concurrent sessions | 500 | Database connection pool, pod creation rate |
| Test pods | Cluster node count | K8s scheduler, node resources |
| MySQL connections | 500 (HikariCP pool) | Per-replica pool size × replica count |
| WebSocket connections | 1000 per replica | JVM memory for session state |

## 3. Availability

### Target: 99.9% Uptime

| Aspect | Strategy |
|--------|----------|
| **Backend** | 3+ replicas, rolling updates, health checks (readiness + liveness) |
| **Frontend** | 2+ replicas, static assets (no state) |
| **Database** | Managed MySQL with multi-AZ failover (RDS/Cloud SQL) |
| **Kubernetes** | Multi-node cluster, pod disruption budgets |
| **Zero-downtime deploys** | Rolling updates with readiness gates |

### Pod Disruption Budget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: top-backend-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: top-backend
```

### Graceful Degradation

| Component Down | Impact | Degraded Behavior |
|---------------|--------|-------------------|
| MySQL (read replica) | Reports slower | Fall back to primary for reads |
| MySQL (primary) | Critical | Queue writes, show cached data, return 503 for writes |
| Kubernetes API | No new pods | Existing sessions continue; new sessions queued |
| WebSocket | No live updates | Auto-fallback to SSE, then polling |
| Prometheus | No metrics | Application unaffected; alerting paused |
| Single backend replica | Minimal | Load balancer routes to healthy replicas |

## 4. Reliability

### Data Durability

| Data | Durability Guarantee | Mechanism |
|------|---------------------|-----------|
| Session/Batch records | 99.999% | MySQL InnoDB with fsync, automated backups |
| Test results | 99.999% | Same as above + idempotent callback processing |
| Schedules | 99.999% | Soft delete only; audit trail preserved |
| WebSocket events | Best effort | Missed events recoverable via REST API poll |

### Idempotency Guarantees

| Operation | Idempotency Mechanism |
|-----------|----------------------|
| Callback processing | Unique constraint `(batch_id, test_case_id)` — duplicate inserts ignored |
| Session creation | Client-generated idempotency key in `X-Idempotency-Key` header |
| Pod creation | Check if execution exists for batch before creating |
| Schedule trigger | Quartz distributed lock prevents duplicate trigger across replicas |

### Failure Recovery

| Failure | Detection | Recovery | Time |
|---------|-----------|----------|------|
| Pod crash mid-test | K8s pod status watch | Batch marked FAILED; eligible for retry | < 30s |
| Callback timeout | Scheduled timeout checker | Batch marked FAILED with reason TIMEOUT | At timeout threshold |
| Backend pod crash | K8s liveness probe | New pod auto-scheduled | < 60s |
| MySQL failover | Connection pool health check | Auto-reconnect to new primary | < 30s (managed) |
| Network partition | WebSocket heartbeat failure | Client reconnects; deduplicates events | < 10s |

## 5. Data Retention

| Data | Hot Storage | Archive | Total Retention |
|------|------------|---------|-----------------|
| `test_results` | 90 days (MySQL) | S3/GCS (Parquet) | 2 years |
| `batches` | 90 days (MySQL) | Archived with sessions | 2 years |
| `sessions` | Indefinite (MySQL) | — | Indefinite (compact) |
| `schedules` | Indefinite (MySQL) | — | Indefinite (audit trail) |
| `test_metadata` | Current snapshot | — | Overwritten on refresh |
| `executions` | 90 days (MySQL) | — | 90 days |
| Audit logs | 90 days (structured log) | S3/GCS | 1 year |
| Prometheus metrics | 15 days (local) | Thanos/Cortex (optional) | 90 days |

### Retention Implementation

- MySQL table partitioning by `created_at` (monthly partitions)
- Automated partition drop for expired data (scheduled job)
- Archive job exports to object storage before drop

## 6. Observability

### Logging

| Aspect | Specification |
|--------|--------------|
| **Framework** | SLF4J via Lombok `@Slf4j` |
| **Runtime** | Logback (Spring Boot default) |
| **Format** | Structured JSON to stdout |
| **Correlation** | MDC: `requestId`, `sessionId`, `batchId`, `userId` |
| **Levels** | ERROR (failures), WARN (degraded), INFO (lifecycle), DEBUG (detail) |
| **Aggregation** | ELK Stack or Loki + Grafana |

### Metrics

| Aspect | Specification |
|--------|--------------|
| **Framework** | Micrometer (Spring Boot Actuator) |
| **Export** | Prometheus scrape endpoint (`/actuator/prometheus`) |
| **Dashboards** | Grafana (pre-built dashboard templates provided) |
| **Key Metrics** | Sessions created, batches completed, callback latency, pod creation duration, WebSocket connections, error rates |
| **SLAs** | Alert when p95 latency > 2x target for 5 minutes |

### Distributed Tracing

| Aspect | Specification |
|--------|--------------|
| **Framework** | Micrometer Tracing (Spring Boot 3 native) |
| **Export** | OpenTelemetry Protocol (OTLP) |
| **Backend** | Jaeger or Tempo |
| **Propagation** | W3C Trace Context headers |
| **Sampling** | 10% in production, 100% in staging |

### Health Checks

| Endpoint | Checks |
|----------|--------|
| `/actuator/health/liveness` | Application is running (not deadlocked) |
| `/actuator/health/readiness` | Database connected, K8s API reachable, active providers healthy |
| `/actuator/health` | Full health report (all indicators) |

### Alerting Rules (Examples)

| Alert | Condition | Severity |
|-------|-----------|----------|
| High error rate | > 5% of API requests return 5xx for 5 minutes | Critical |
| Callback timeout spike | > 10 batches timeout in 1 hour | Warning |
| Database connection exhaustion | Pool utilization > 80% for 10 minutes | Warning |
| Pod creation failures | > 5 pod creation failures in 10 minutes | Critical |
| Session stuck in IN_PROGRESS | Session age > 2 hours without completion | Warning |
| WebSocket connection drop | > 50% connections dropped in 5 minutes | Warning |
| Disk space (MySQL) | > 80% partition usage | Warning |

## 7. Capacity Planning

### Estimation Model

For an organization running **1000 tests/day** across **10 sessions**:

| Resource | Estimate |
|----------|----------|
| Sessions/day | 10 |
| Batches/day | 100 (10 batches × 10 sessions) |
| Test results/day | 1,000 |
| Test results/90 days | 90,000 rows |
| Pods/day | 100 (1 per batch) |
| Callbacks/day | 100 |
| WebSocket events/day | ~1,500 (15 events × 100 batches) |
| MySQL storage growth | ~50 MB/month |
| Backend CPU (sustained) | 0.5 vCPU |
| Backend memory (sustained) | 1 GB |

### Scaling Formula

```
Required backend replicas = ceil(concurrent_sessions / 30)
Required DB connections   = backend_replicas × 20 (pool size)
Required cluster nodes    = ceil(max_concurrent_pods / pods_per_node)
```

## 8. Compliance & Standards

| Standard | Relevance | TOP Compliance |
|----------|-----------|---------------|
| **OWASP Top 10** | Web application security | Addressed (see Security Architecture) |
| **12-Factor App** | Cloud-native application design | Followed (config in env, stateless processes, port binding, etc.) |
| **OpenAPI 3.0** | API specification standard | All APIs documented in OpenAPI format |
| **Semantic Versioning** | Release management | All public APIs and SPI interfaces follow semver |
| **WCAG 2.1 AA** | Web accessibility | Material UI provides baseline compliance |
