# Test Orchestration Platform (TOP) - Architecture Documentation

## Overview

This directory contains the formal architecture documentation for the Test Orchestration Platform, organized into **High-Level Design (HLD)** and **Low-Level Design (LLD)** documents.

**Audience Guide:**
- **HLD** — Architects, tech leads, product managers. Covers system-level decisions, principles, and boundaries.
- **LLD** — Developers, contributors. Covers implementation details, interfaces, schemas, and code-level design.

---

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Java | 17 (LTS) |
| Framework | Spring Boot | 3.x |
| Database | MySQL | 8.x |
| Build | Maven | 3.9+ |
| Frontend | React + Vite | 18+ / Latest |
| UI Library | Material UI (MUI) | 5.x |
| Real-Time | WebSocket (STOMP) | Spring WebSocket |
| Logging | SLF4J via Lombok `@Slf4j` | — |
| Metrics | Micrometer + Prometheus | — |
| Container | Docker | Latest |
| Orchestration | Kubernetes (default, pluggable) | 1.24+ |
| CI/CD | GitLab (default, pluggable) | Latest |
| Test Framework | TestNG (default, pluggable) | 7.x |

---

## Document Map

### High-Level Design (HLD)

| # | Document | Description |
|---|----------|-------------|
| 01 | [Introduction](docs/HLD/01-introduction.md) | Project vision, scope, glossary |
| 02 | [Architecture Principles](docs/HLD/02-architecture-principles.md) | Open source, extensibility, loose coupling |
| 03 | [System Context](docs/HLD/03-system-context.md) | C4-style context diagram, external systems |
| 04 | [Component Architecture](docs/HLD/04-component-architecture.md) | Core components, layered architecture |
| 05 | [Plugin Architecture](docs/HLD/05-plugin-architecture.md) | SPI extension points, plugin lifecycle |
| 06 | [Technology Stack](docs/HLD/06-technology-stack.md) | Stack decisions with rationale |
| 07 | [Integration Patterns](docs/HLD/07-integration-patterns.md) | Communication patterns, data flows |
| 08 | [Deployment Architecture](docs/HLD/08-deployment-architecture.md) | Kubernetes deployment, scaling, Helm |
| 09 | [Security Architecture](docs/HLD/09-security-architecture.md) | Auth, HMAC, RBAC, secrets |
| 10 | [Non-Functional Requirements](docs/HLD/10-non-functional-requirements.md) | Performance, scalability, observability |

### Low-Level Design (LLD)

| # | Document | Description |
|---|----------|-------------|
| 01 | [Backend Component Design](docs/LLD/01-backend-component-design.md) | Package structure, class diagrams |
| 02 | [SPI Definitions](docs/LLD/02-spi-definitions.md) | Java SPI interfaces, provider contracts |
| 03 | [Database Schema](docs/LLD/03-database-schema.md) | MySQL DDL, indexes, migrations |
| 04 | [API Contracts](docs/LLD/04-api-contracts.md) | REST endpoints, OpenAPI specs |
| 05 | [WebSocket Event Model](docs/LLD/05-websocket-event-model.md) | STOMP events, subscription model |
| 06 | [Frontend Architecture](docs/LLD/06-frontend-architecture.md) | React + MUI components, theming |
| 07 | [Orchestration Provider Design](docs/LLD/07-orchestration-provider-design.md) | Kubernetes provider, pod lifecycle |
| 08 | [Error Handling Strategy](docs/LLD/08-error-handling-strategy.md) | Exception hierarchy, circuit breakers |
| 09 | [Configuration Management](docs/LLD/09-configuration-management.md) | Spring profiles, externalized config |
| 10 | [Monitoring & Observability](docs/LLD/10-monitoring-observability.md) | Prometheus metrics, logging, tracing |

---

## Cross-Reference Guide

| If you need to understand... | Start with | Then read |
|------------------------------|-----------|-----------|
| What TOP does and why | docs/HLD/01 Introduction | docs/HLD/03 System Context |
| How to extend TOP with new providers | docs/HLD/05 Plugin Architecture | docs/LLD/02 SPI Definitions |
| Database design and queries | docs/HLD/04 Component Architecture | docs/LLD/03 Database Schema |
| API integration | docs/HLD/07 Integration Patterns | docs/LLD/04 API Contracts |
| Real-time updates | docs/HLD/07 Integration Patterns | docs/LLD/05 WebSocket Event Model |
| Frontend development | docs/HLD/06 Technology Stack | docs/LLD/06 Frontend Architecture |
| Deploying TOP | docs/HLD/08 Deployment Architecture | docs/LLD/09 Configuration Management |
| Monitoring and debugging | docs/HLD/10 NFRs | docs/LLD/10 Monitoring & Observability |
| Error handling and resilience | docs/HLD/09 Security Architecture | docs/LLD/08 Error Handling Strategy |

---
