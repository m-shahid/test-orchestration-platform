# HLD 06: Technology Stack

## 1. Stack Overview

| Layer | Technology | Version | License |
|-------|-----------|---------|---------|
| **Language** | Java | 17 (LTS) | GPL v2 + CPE |
| **Framework** | Spring Boot | 3.x (latest) | Apache 2.0 |
| **Database** | MySQL | 8.x | GPL v2 |
| **ORM** | Spring Data JPA / Hibernate | Latest (Spring-managed) | Apache 2.0 / LGPL |
| **Migrations** | Liquibase | Latest | Apache 2.0 |
| **Build Tool** | Maven | 3.9+ | Apache 2.0 |
| **Container Runtime** | Docker | Latest | Apache 2.0 |
| **Orchestration (default)** | Kubernetes | 1.24+ | Apache 2.0 |
| **K8s Client** | Fabric8 Kubernetes Client | Latest | Apache 2.0 |
| **CI/CD (default)** | GitLab | Latest | MIT (CE) |
| **Test Framework (default)** | TestNG | 7.x | Apache 2.0 |
| **Frontend Framework** | React | 18+ | MIT |
| **Frontend Build** | Vite | Latest | MIT |
| **UI Component Library** | Material UI (MUI) | 5.x | MIT |
| **WebSocket** | Spring WebSocket (STOMP) | Spring-managed | Apache 2.0 |
| **WebSocket Client** | SockJS + STOMP.js | Latest | MIT |
| **HTTP Client (Frontend)** | Axios | Latest | MIT |
| **Logging Facade** | SLF4J via Lombok `@Slf4j` | Latest | MIT (Lombok) / MIT (SLF4J) |
| **Logging Runtime** | Logback | Spring-managed | EPL 1.0 / LGPL 2.1 |
| **Metrics** | Micrometer + Prometheus | Spring-managed | Apache 2.0 |
| **Scheduling** | Quartz Scheduler | Latest | Apache 2.0 |
| **API Documentation** | Springdoc OpenAPI | 2.x | Apache 2.0 |
| **Resilience** | Resilience4j | Latest | Apache 2.0 |
| **Code Generation** | Lombok | Latest | MIT |
| **Testing** | JUnit 5 + Mockito + Testcontainers | Latest | EPL 2.0 / MIT / Apache 2.0 |

## 2. Technology Rationale

### 2.1 Java 17

| Factor | Rationale |
|--------|-----------|
| **LTS Release** | Long-term support until 2029+, enterprise-stable |
| **Modern Features** | Records, sealed classes, pattern matching, text blocks — cleaner code |
| **Spring Boot 3 Baseline** | Spring Boot 3.x requires Java 17 minimum |
| **Ecosystem Maturity** | Deep library support, Kubernetes-native tooling (Fabric8), robust test frameworks |
| **Performance** | ZGC / Shenandoah GC options for low-latency workloads |
| **Alternatives Considered** | Kotlin (smaller ecosystem for enterprise testing tools), Go (strong for CLI but weaker for complex ORM/DI patterns) |

### 2.2 Spring Boot 3.x

| Factor | Rationale |
|--------|-----------|
| **Industry Standard** | Most widely adopted Java framework, massive community |
| **Auto-Configuration** | Reduces boilerplate for DB, WebSocket, metrics, actuator |
| **Dependency Injection** | Clean component wiring, perfect for SPI provider injection |
| **Actuator** | Built-in health checks, metrics endpoints, environment info |
| **WebSocket Support** | Native STOMP support with SockJS fallback |
| **Spring Data JPA** | Eliminates repository boilerplate, query derivation |
| **Spring Security** | Comprehensive auth framework (JWT, API keys, RBAC) |
| **Alternatives Considered** | Quarkus (faster startup but smaller ecosystem), Micronaut (similar trade-offs) |

### 2.3 MySQL 8.x

| Factor | Rationale |
|--------|-----------|
| **Widespread Adoption** | Most deployed open-source RDBMS, easy to find expertise |
| **Self-Hosting Friendly** | Simpler to set up and operate than PostgreSQL for many organizations |
| **JSON Support** | Native `JSON` type with path extraction (`->>`, `JSON_EXTRACT`), functional indexes |
| **Partitioning** | Native `RANGE` partitioning for time-series data (test_results) |
| **Replication** | Built-in read replicas for reporting query offloading |
| **Managed Options** | Available on every cloud (RDS, Cloud SQL, Azure Database) |
| **InnoDB** | ACID-compliant, row-level locking, crash recovery |
| **Alternatives Considered** | PostgreSQL (richer JSON/GIN indexes but higher operational complexity for some teams), MongoDB (schema flexibility not needed — our schema is relational) |

### 2.4 React 18+ / Vite

| Factor | Rationale |
|--------|-----------|
| **Component Model** | Composable UI with hooks, context, and functional components |
| **Ecosystem** | Largest frontend ecosystem — libraries for every need |
| **Vite** | Lightning-fast HMR, ES modules, 10x faster builds than Webpack/CRA |
| **Concurrent Features** | React 18's concurrent rendering for smooth real-time dashboard updates |
| **Alternatives Considered** | Vue (smaller ecosystem), Angular (heavier, longer learning curve), Next.js (SSR unnecessary for internal dashboard) |

### 2.5 Material UI (MUI) 5.x

| Factor | Rationale |
|--------|-----------|
| **Comprehensive Components** | DataGrid, TreeView, DatePicker, Stepper — reduces custom component development |
| **Theming** | Powerful theme system with palette, typography, component overrides |
| **Accessibility** | WCAG 2.1 AA compliant out of the box |
| **Enterprise-Ready** | Used by major organizations, battle-tested at scale |
| **Design System** | Consistent look and feel based on Material Design principles |
| **Alternatives Considered** | Tailwind CSS (utility-first requires more custom component work), Ant Design (less customizable theming), Chakra UI (smaller component library) |

### 2.6 SLF4J via Lombok `@Slf4j`

| Factor | Rationale |
|--------|-----------|
| **Zero Boilerplate** | `@Slf4j` annotation replaces `private static final Logger log = LoggerFactory.getLogger(...)` |
| **Framework Agnostic** | SLF4J is a facade — the runtime binding (Logback) can be swapped |
| **Spring Boot Native** | Spring Boot auto-configures Logback as the SLF4J backend |
| **Structured Logging** | Logback JSON encoder + MDC for correlation IDs |
| **Alternatives Considered** | Log4j2 (recent vulnerabilities damaged trust), java.util.logging (limited features) |

**Note**: Under the hood, Logback remains the SLF4J binding in Spring Boot. Lombok's `@Slf4j` generates the logger field at compile time — the runtime behavior is identical to hand-written SLF4J + Logback.

### 2.7 Micrometer + Prometheus

| Factor | Rationale |
|--------|-----------|
| **Spring Boot Native** | Micrometer is Spring Boot's metrics facade, auto-configured via Actuator |
| **Prometheus Integration** | Pull-based metrics, widely adopted, free and open source |
| **Dimensional Metrics** | Tags/labels for rich filtering (by session, status, provider) |
| **Grafana Compatibility** | Prometheus + Grafana is the de facto monitoring stack |
| **Alternatives Considered** | Datadog (proprietary), CloudWatch (cloud-specific), StatsD (push-based, less rich) |

### 2.8 STOMP over WebSocket

| Factor | Rationale |
|--------|-----------|
| **Structured Messaging** | Topics, subscriptions, message headers — beyond raw WebSocket |
| **Spring Support** | First-class Spring Boot support with `@MessageMapping`, SimpMessagingTemplate |
| **SockJS Fallback** | Automatic fallback for environments where WebSocket is blocked |
| **Client Libraries** | SockJS + STOMP.js provide robust client-side handling |
| **Alternatives Considered** | Raw WebSocket (simpler but no built-in topics/routing), Socket.io (Node.js ecosystem, not Spring-native), SSE-only (unidirectional) |

### 2.9 Fabric8 Kubernetes Client

| Factor | Rationale |
|--------|-----------|
| **Pure Java** | Type-safe, no shell-out to `kubectl` |
| **Non-Blocking I/O** | Async operations for pod creation and monitoring |
| **Rich API** | Supports Pods, Jobs, ConfigMaps, Secrets, Watch API, and custom resources |
| **Spring Integration** | Works naturally with Spring dependency injection |
| **Alternatives Considered** | Official Kubernetes Java Client (less ergonomic API), kubectl exec (shell dependency, harder to manage) |

### 2.10 Quartz Scheduler

| Factor | Rationale |
|--------|-----------|
| **Persistent Scheduling** | Cron definitions survive application restarts (stored in MySQL) |
| **Cluster-Aware** | Built-in distributed locking prevents duplicate triggers across replicas |
| **Cron Expressions** | Standard cron syntax for schedule definitions |
| **Spring Integration** | Spring Boot auto-configuration for Quartz |
| **Alternatives Considered** | Spring `@Scheduled` alone (no persistence, no cluster coordination), db-scheduler (less feature-rich) |

## 3. Maven Module Structure

```
top-platform/
├── pom.xml                        # Parent POM (dependency management)
├── top-spi/                       # SPI interfaces only (no implementations)
│   └── pom.xml
├── top-core/                      # Core services, controllers, config
│   └── pom.xml
├── top-provider-testng/           # TestNG discovery & result parser
│   └── pom.xml
├── top-provider-kubernetes/       # Kubernetes orchestration provider
│   └── pom.xml
├── top-provider-gitlab/           # GitLab CICD provider
│   └── pom.xml
├── top-spi-test/                  # SPI contract test harness
│   └── pom.xml
├── top-app/                       # Spring Boot application (assembles all modules)
│   └── pom.xml
└── top-frontend/                  # React + Vite frontend (built via frontend-maven-plugin)
    └── pom.xml
```

### Key Dependencies (top-core pom.xml)

```xml
<!-- Spring Boot Starters -->
<dependency>spring-boot-starter-web</dependency>
<dependency>spring-boot-starter-data-jpa</dependency>
<dependency>spring-boot-starter-websocket</dependency>
<dependency>spring-boot-starter-security</dependency>
<dependency>spring-boot-starter-actuator</dependency>
<dependency>spring-boot-starter-validation</dependency>
<dependency>spring-boot-starter-quartz</dependency>

<!-- Database -->
<dependency>mysql-connector-j</dependency>
<dependency>liquibase-core</dependency>

<!-- Metrics -->
<dependency>micrometer-registry-prometheus</dependency>

<!-- Resilience -->
<dependency>resilience4j-spring-boot3</dependency>

<!-- API Documentation -->
<dependency>springdoc-openapi-starter-webmvc-ui</dependency>

<!-- Code Generation -->
<dependency>lombok</dependency>

<!-- Testing -->
<dependency>spring-boot-starter-test</dependency>
<dependency>testcontainers (mysql)</dependency>
```

## 4. Frontend Dependencies (package.json)

```json
{
  "dependencies": {
    "react": "^18.x",
    "react-dom": "^18.x",
    "react-router-dom": "^6.x",
    "@mui/material": "^5.x",
    "@mui/icons-material": "^5.x",
    "@mui/x-data-grid": "^6.x",
    "@mui/x-date-pickers": "^6.x",
    "@mui/lab": "^5.x",
    "@emotion/react": "^11.x",
    "@emotion/styled": "^11.x",
    "axios": "^1.x",
    "@stomp/stompjs": "^7.x",
    "sockjs-client": "^1.x",
    "recharts": "^2.x",
    "dayjs": "^1.x",
    "notistack": "^3.x"
  },
  "devDependencies": {
    "vite": "^5.x",
    "@vitejs/plugin-react": "^4.x",
    "typescript": "^5.x",
    "eslint": "latest",
    "vitest": "^1.x",
    "@testing-library/react": "^14.x"
  }
}
```
