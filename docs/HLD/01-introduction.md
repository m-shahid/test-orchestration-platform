# HLD 01: Introduction

## 1. Project Vision

The **Test Orchestration Platform (TOP)** is an open-source, framework-agnostic platform for centralized management of distributed test execution at scale. TOP abstracts away the complexity of test discovery, batch scheduling, container orchestration, result collection, and retry logic — enabling engineering teams to focus on writing tests, not managing infrastructure.

TOP is designed to be **fully customizable** and **loosely coupled**: every integration point (test framework, orchestration engine, CI/CD system) is pluggable via a Service Provider Interface (SPI), allowing organizations to adopt TOP with their existing toolchain without modification.

## 2. Problem Statement

Organizations running large test suites face recurring challenges:

| Challenge | Impact |
|-----------|--------|
| **Fragmented test execution** | Tests scattered across CI pipelines with no unified view |
| **No centralized orchestration** | Manual batch splitting, no intelligent parallelism |
| **Limited visibility** | No real-time progress tracking, results siloed in CI logs |
| **No automated retry** | Failed tests require manual re-runs or full suite re-execution |
| **Framework lock-in** | Orchestration logic tightly coupled to specific test frameworks |
| **Scaling difficulties** | No dynamic scaling of test execution infrastructure |

TOP solves these by providing a single platform that discovers, schedules, distributes, executes, monitors, and retries tests — regardless of the underlying test framework or execution environment.

## 3. Scope

### In Scope

- **Test Discovery** — Catalog tests from frameworks (TestNG default, extensible to others)
- **Session & Batch Management** — Create execution sessions, split tests into parallel batches
- **Schedule Management** — Define recurring test schedules with cron expressions
- **Container Orchestration** — Spin up execution environments per batch (Kubernetes default, extensible)
- **Callback-Based Result Collection** — Receive test results via HTTP callbacks from frameworks
- **Retry Orchestration** — Automatically retry failed tests in new sessions
- **Real-Time Monitoring** — Live execution dashboard via WebSocket
- **Reporting & Analytics** — Historical test results, failure trends, metrics
- **CI/CD Integration** — Trigger test sessions from pipelines (GitLab default, extensible)

### Out of Scope

- **Test framework development** — TOP orchestrates existing frameworks, does not provide a test runner
- **Device management** — Mobile device farms are external systems; TOP integrates but does not manage them
- **Test code authoring** — Writing test cases remains the responsibility of engineering teams
- **CI/CD pipeline design** — TOP is consumed by pipelines, not a CI/CD system itself

## 4. Target Users

| User | Interaction |
|------|-------------|
| **QA Engineers** | Browse tests, trigger on-demand runs, monitor execution, analyze results via the web UI |
| **SDET / Automation Engineers** | Configure test discovery, manage schedules, extend providers |
| **DevOps / Platform Engineers** | Deploy TOP, configure Kubernetes integration, manage infrastructure |
| **CI/CD Pipelines** | Trigger test sessions via REST API, poll/receive results programmatically |
| **Open-Source Contributors** | Implement new SPI providers for additional frameworks, orchestrators, CI/CD systems |

## 5. Glossary

| Term | Definition |
|------|-----------|
| **TOP** | Test Orchestration Platform — the system described in this architecture |
| **Session** | A single test execution run containing one or more batches. A session has a lifecycle: CREATED → IN_PROGRESS → COMPLETED/FAILED |
| **Batch** | A subset of tests within a session, executed as a unit in a single container/pod. Maps 1:1 to an execution environment |
| **Schedule** | A recurring test execution definition with a cron expression, test selection criteria, and configuration |
| **Test Metadata** | Cached information about available tests: ID, name, class, method, tags, platform, team |
| **Provider** | A pluggable implementation of an SPI interface (e.g., `KubernetesOrchestrationProvider`) |
| **SPI** | Service Provider Interface — a Java interface that defines a contract for pluggable components |
| **Callback** | An HTTP POST from a test framework to TOP reporting batch completion and test results |
| **Callback Token** | An HMAC-SHA256 token generated per batch for callback authentication |
| **Retry Session** | A child session created automatically to re-execute failed tests from a parent session |
| **Retry Round** | The iteration number of a retry (0 = original, 1 = first retry, etc.) |
| **Test Discovery** | The process of scanning a test framework to catalog available tests and their metadata |
| **Execution** | The lifecycle of a single batch's container/pod from creation to completion |

## 6. Document Conventions

- **Diagrams**: Rendered using Mermaid syntax, viewable in GitHub, GitLab, and most markdown renderers
- **Status colors**: `PASS` = green, `FAIL` = red, `SKIP` = amber, `ERROR` = indigo, `IN_PROGRESS` = blue
- **Code examples**: Java 17 syntax with Spring Boot 3.x conventions
- **API examples**: REST with JSON request/response bodies
- **Configuration**: Spring Boot `application.yml` format
