# HLD 05: Plugin Architecture

## 1. Overview

The plugin architecture is the defining characteristic of TOP. It enables organizations to integrate TOP with their existing toolchain by implementing well-defined Java interfaces — without modifying core platform code.

TOP uses the **Java Service Provider Interface (SPI)** pattern backed by `java.util.ServiceLoader` for provider discovery, combined with Spring Boot's `@ConditionalOnProperty` for configuration-based activation.

## 2. Extension Points Map

```mermaid
graph TB
    subgraph "Core Platform (Non-Pluggable)"
        SM["Session & Batch<br/>Management"]
        SCH["Schedule<br/>Management"]
        RO["Retry<br/>Orchestrator"]
        RT["Real-Time<br/>Tracker"]
        CB["Callback<br/>Handler"]
    end
    
    subgraph "SPI Extension Points (Pluggable)"
        direction TB
        
        subgraph "Test Discovery SPI"
            TDP_I["TestDiscoveryProvider<br/>(interface)"]
            TNG_P["TestNGDiscoveryProvider<br/>(default)"]
            JUNIT_P["JUnit5DiscoveryProvider<br/>(community)"]
            PYT_P["PytestDiscoveryProvider<br/>(community)"]
        end
        
        subgraph "Orchestration SPI"
            OP_I["OrchestrationProvider<br/>(interface)"]
            K8S_P["KubernetesProvider<br/>(default)"]
            DC_P["DockerComposeProvider<br/>(community)"]
            ECS_P["AWSECSProvider<br/>(community)"]
        end
        
        subgraph "CI/CD SPI"
            CICD_I["CICDProvider<br/>(interface)"]
            GL_P["GitLabProvider<br/>(default)"]
            GH_P["GitHubProvider<br/>(community)"]
            BB_P["BitbucketProvider<br/>(community)"]
        end
        
        subgraph "Result Parser SPI"
            RCP_I["ResultCallbackParser<br/>(interface)"]
            TNG_R["TestNGResultParser<br/>(default)"]
            JUNIT_R["JUnitResultParser<br/>(community)"]
            CUSTOM_R["CustomResultParser<br/>(community)"]
        end
    end
    
    SM --> OP_I
    SM --> CICD_I
    CB --> RCP_I
    SM --> TDP_I
    
    TDP_I --> TNG_P
    TDP_I -.-> JUNIT_P
    TDP_I -.-> PYT_P
    
    OP_I --> K8S_P
    OP_I -.-> DC_P
    OP_I -.-> ECS_P
    
    CICD_I --> GL_P
    CICD_I -.-> GH_P
    CICD_I -.-> BB_P
    
    RCP_I --> TNG_R
    RCP_I -.-> JUNIT_R
    RCP_I -.-> CUSTOM_R

    style TDP_I fill:#fff3e0,stroke:#f57c00
    style OP_I fill:#fff3e0,stroke:#f57c00
    style CICD_I fill:#fff3e0,stroke:#f57c00
    style RCP_I fill:#fff3e0,stroke:#f57c00
```

## 3. SPI Interfaces Overview

### 3.1 TestDiscoveryProvider

Responsible for discovering and cataloging available tests from a test framework.

| Method | Purpose |
|--------|---------|
| `getProviderName()` | Returns unique provider identifier (e.g., `"testng"`) |
| `discoverTests(DiscoveryContext)` | Scans framework and returns all available tests |
| `searchTests(SearchCriteria)` | Searches tests by platform, team, tags, or name |
| `supportsFramework(String)` | Returns true if this provider handles the given framework |
| `initialize(ProviderConfiguration)` | One-time setup with injected configuration |
| `healthCheck()` | Returns provider health status |
| `shutdown()` | Graceful cleanup |

**Default**: `TestNGDiscoveryProvider` — scans TestNG annotations (`@Test`), parses `testng.xml`, reads Maven POM for test groups.

### 3.2 OrchestrationProvider

Responsible for creating, monitoring, and cleaning up execution environments for test batches.

| Method | Purpose |
|--------|---------|
| `getProviderName()` | Returns unique provider identifier (e.g., `"kubernetes"`) |
| `createExecution(BatchExecutionRequest)` | Creates an execution environment for a batch |
| `getExecutionStatus(String)` | Returns current status of an execution |
| `cancelExecution(String)` | Terminates a running execution |
| `cleanupExecution(String)` | Removes completed execution resources |
| `initialize(ProviderConfiguration)` | One-time setup (e.g., Kubernetes client initialization) |
| `healthCheck()` | Returns provider health (e.g., K8s API reachable?) |
| `shutdown()` | Graceful cleanup |

**Default**: `KubernetesOrchestrationProvider` — creates Kubernetes pods via Fabric8 client, monitors pod status, handles timeouts.

### 3.3 CICDProvider

Responsible for source code retrieval and CI/CD system integration.

| Method | Purpose |
|--------|---------|
| `getProviderName()` | Returns unique provider identifier (e.g., `"gitlab"`) |
| `getCloneCommand(CloneRequest)` | Returns the command/config to clone test code into an execution environment |
| `resolveRef(String repository, String ref)` | Resolves a branch/tag to a commit SHA |
| `triggerPipeline(PipelineRequest)` | Triggers a CI/CD pipeline (optional) |
| `getPipelineStatus(String)` | Returns pipeline status (optional) |
| `initialize(ProviderConfiguration)` | One-time setup |
| `healthCheck()` | Returns provider health |
| `shutdown()` | Graceful cleanup |

**Default**: `GitLabCICDProvider` — clones via Git SSH/HTTPS, resolves refs via GitLab API.

### 3.4 ResultCallbackParser

Responsible for parsing test result payloads from different test framework callback formats.

| Method | Purpose |
|--------|---------|
| `getProviderName()` | Returns unique provider identifier (e.g., `"testng"`) |
| `canParse(String contentType, Map<String, String> headers)` | Returns true if this parser handles the given payload format |
| `parse(byte[] payload, Map<String, String> headers)` | Parses raw callback payload into structured test results |

**Default**: `TestNGResultCallbackParser` — parses TestNG/Maven Surefire JSON callback format.

## 4. Provider Lifecycle

Every provider follows a consistent lifecycle managed by the platform:

```mermaid
stateDiagram-v2
    [*] --> DISCOVERED: ServiceLoader finds provider
    DISCOVERED --> REGISTERED: Provider name matches config
    REGISTERED --> INITIALIZING: initialize(config) called
    INITIALIZING --> ACTIVE: Initialization successful
    INITIALIZING --> FAILED: Initialization error
    ACTIVE --> HEALTH_CHECK: Periodic health check
    HEALTH_CHECK --> ACTIVE: Healthy
    HEALTH_CHECK --> DEGRADED: Unhealthy but recoverable
    DEGRADED --> ACTIVE: Recovery
    DEGRADED --> FAILED: Unrecoverable
    ACTIVE --> SHUTTING_DOWN: Application shutdown
    SHUTTING_DOWN --> [*]: shutdown() called
    FAILED --> [*]: Provider disabled
```

### Lifecycle Details

| Phase | What Happens |
|-------|-------------|
| **Discovery** | At startup, `ServiceLoader` scans classpath for `META-INF/services/` files listing provider implementations |
| **Registration** | Platform matches discovered providers against `top.providers.*.active` config |
| **Initialization** | Platform calls `initialize(ProviderConfiguration)` with provider-specific config from `application.yml` |
| **Health Check** | Platform periodically calls `healthCheck()` and reports via `/actuator/health` |
| **Active Use** | Platform calls operational methods (`discoverTests`, `createExecution`, etc.) |
| **Shutdown** | On application shutdown, platform calls `shutdown()` for graceful resource cleanup |

## 5. Provider Configuration Model

Providers are selected and configured via `application.yml`:

```yaml
top:
  providers:
    # Test Discovery
    test-discovery:
      active: testng                          # Which provider to activate
      testng:                                 # TestNG-specific config
        scan-packages:
          - com.example.tests.api
          - com.example.tests.app
        testng-xml-path: src/test/resources/testng.xml
        refresh-interval-minutes: 60
    
    # Container Orchestration
    orchestration:
      active: kubernetes                      # Which provider to activate
      kubernetes:                             # Kubernetes-specific config
        namespace: test-execution
        pod-timeout-seconds: 3600
        image: maven:3.9-eclipse-temurin-17
        resource-requests:
          cpu: "500m"
          memory: "1Gi"
        resource-limits:
          cpu: "2"
          memory: "4Gi"
        cleanup-delay-seconds: 300
    
    # CI/CD Integration
    cicd:
      active: gitlab                          # Which provider to activate
      gitlab:                                 # GitLab-specific config
        base-url: https://gitlab.example.com
        api-token: ${GITLAB_API_TOKEN}
        ssh-key-path: /secrets/gitlab-ssh-key
        default-branch: main
    
    # Result Callback Parsing
    result-parser:
      active: testng                          # Which parser to activate
      testng:                                 # TestNG-specific config
        expected-content-type: application/json
```

## 6. Provider Discovery Mechanism

TOP uses Java's `ServiceLoader` for automatic provider discovery:

### How It Works

1. A provider JAR includes a file at `META-INF/services/<interface-fully-qualified-name>`
2. The file contains the fully qualified class name of the implementation
3. At startup, `ServiceLoader.load(Interface.class)` finds all implementations on the classpath
4. TOP matches the active provider name from config against `getProviderName()` of each discovered provider

### Example: Registering a Custom Provider

```
my-custom-provider.jar
├── META-INF/
│   └── services/
│       └── com.top.platform.spi.OrchestrationProvider
│           → Contains: com.myorg.top.DockerComposeOrchestrationProvider
└── com/
    └── myorg/
        └── top/
            └── DockerComposeOrchestrationProvider.class
```

Then in `application.yml`:
```yaml
top:
  providers:
    orchestration:
      active: docker-compose
      docker-compose:
        compose-file-path: /etc/top/docker-compose.yml
```

## 7. Plugin Development Guide (Overview)

### Steps to Create a Custom Provider

1. **Create a new Maven module** (or standalone project)
2. **Add TOP SPI dependency**:
   ```xml
   <dependency>
       <groupId>com.top.platform</groupId>
       <artifactId>top-spi</artifactId>
       <version>${top.version}</version>
       <scope>provided</scope>
   </dependency>
   ```
3. **Implement the SPI interface** (e.g., `OrchestrationProvider`)
4. **Register via ServiceLoader** — create `META-INF/services/` file
5. **Add the JAR to TOP's classpath** (or as a Maven dependency)
6. **Configure in `application.yml`** — set `active` to your provider name

### Provider Testing

TOP provides a test harness module (`top-spi-test`) with:
- Abstract test classes for each SPI interface
- Contract verification tests (ensures provider meets SPI contract)
- Mock infrastructure for testing without real external systems

```xml
<dependency>
    <groupId>com.top.platform</groupId>
    <artifactId>top-spi-test</artifactId>
    <version>${top.version}</version>
    <scope>test</scope>
</dependency>
```

## 8. Multi-Provider Support

Some SPI interfaces support multiple active providers simultaneously:

| SPI | Multi-Provider? | Reason |
|-----|----------------|--------|
| `TestDiscoveryProvider` | Yes | Discover tests from multiple frameworks (TestNG + JUnit) |
| `OrchestrationProvider` | No | One orchestration engine per deployment |
| `CICDProvider` | No | One source control system per deployment |
| `ResultCallbackParser` | Yes | Parse callbacks from different framework formats |

For multi-provider SPIs, configuration uses a list:

```yaml
top:
  providers:
    test-discovery:
      active:
        - testng
        - junit5
    result-parser:
      active:
        - testng
        - junit5
```

The platform routes requests to the appropriate provider based on metadata (e.g., framework name in test metadata determines which discovery provider to use).

## 9. SPI Versioning & Compatibility

| Rule | Detail |
|------|--------|
| **SPI interfaces follow semver** | Breaking changes only in major version bumps |
| **Backward compatible additions** | New methods added as `default` methods with no-op implementations |
| **Provider version declaration** | Providers declare which SPI version they target |
| **Compatibility check at startup** | Platform validates provider compatibility during initialization |
