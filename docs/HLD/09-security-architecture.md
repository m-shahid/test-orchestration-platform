# HLD 09: Security Architecture

## 1. Security Overview

TOP handles sensitive operations (executing arbitrary code in pods, accessing source repositories, managing test infrastructure) and must enforce defense-in-depth across all layers.

```mermaid
graph TB
    subgraph "Perimeter Security"
        TLS["TLS 1.2+ Everywhere"]
        CORS["CORS Policy"]
        RATE["Rate Limiting"]
    end
    
    subgraph "Authentication & Authorization"
        JWT["JWT Bearer Tokens<br/>(User Sessions)"]
        APIKEY["API Keys<br/>(CI/CD Pipelines)"]
        HMAC["HMAC-SHA256<br/>(Callbacks)"]
        RBAC["Role-Based Access<br/>(Admin/Engineer/Viewer)"]
    end
    
    subgraph "Infrastructure Security"
        K8S_RBAC["Kubernetes RBAC<br/>(Least Privilege)"]
        NS_ISO["Namespace Isolation<br/>(NetworkPolicy)"]
        SECRETS["Secrets Management<br/>(K8s Secrets / Vault)"]
    end
    
    subgraph "Application Security"
        VALID["Input Validation<br/>(Spring Validation)"]
        SQL["Parameterized Queries<br/>(JPA/Hibernate)"]
        XSS["XSS Prevention<br/>(React escaping)"]
        HEADERS["Security Headers<br/>(CSP, X-Frame-Options)"]
    end
```

## 2. Authentication

### 2.1 User Authentication (JWT)

| Aspect | Detail |
|--------|--------|
| **Protocol** | OAuth 2.0 / OpenID Connect (recommended) or local JWT |
| **Token Type** | JWT Bearer token in `Authorization` header |
| **Token Lifetime** | Access token: 15 minutes; Refresh token: 7 days |
| **Storage (Frontend)** | HttpOnly secure cookie (not localStorage) |
| **Claims** | `sub` (user ID), `roles` (ADMIN/ENGINEER/VIEWER), `exp`, `iat` |

**Authentication Flow:**

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant FE as Frontend
    participant API as TOP Backend
    participant IDP as Identity Provider<br/>(Optional: Keycloak, Okta)
    
    U->>FE: Login
    FE->>IDP: Redirect to /authorize
    IDP-->>FE: Authorization code
    FE->>API: POST /api/v1/auth/token {code}
    API->>IDP: Exchange code for tokens
    IDP-->>API: {access_token, refresh_token}
    API-->>FE: Set HttpOnly cookies
    
    FE->>API: GET /api/v1/sessions<br/>Cookie: access_token=...
    API->>API: Validate JWT, extract roles
    API-->>FE: 200 OK {sessions}
```

### 2.2 API Key Authentication (CI/CD)

| Aspect | Detail |
|--------|--------|
| **Header** | `X-API-Key: <key>` |
| **Storage** | Hashed in database (bcrypt) |
| **Scope** | Per-key permissions (which API endpoints, which schedules) |
| **Rotation** | Keys can be rotated without downtime; old key grace period configurable |
| **Audit** | Every API key usage is logged with key ID, endpoint, timestamp |

### 2.3 Callback Authentication (HMAC-SHA256)

| Aspect | Detail |
|--------|--------|
| **Mechanism** | HMAC-SHA256 signature over request body |
| **Header** | `X-Callback-Signature: sha256=<hex-digest>` |
| **Token Generation** | Unique callback token per batch, generated at batch creation |
| **Token Delivery** | Injected as `CALLBACK_TOKEN` environment variable in test pod |
| **Verification** | Backend recomputes HMAC, constant-time comparison |

```
Signature = HMAC-SHA256(callback_token, request_body)
Header: X-Callback-Signature: sha256=<hex(signature)>
```

## 3. Authorization (RBAC)

### Role Definitions

| Role | Permissions |
|------|------------|
| **ADMIN** | All operations: manage users, API keys, schedules, sessions, view all data |
| **ENGINEER** | Create/manage own schedules, trigger sessions, view all test results |
| **VIEWER** | Read-only: browse tests, view sessions, view results, view dashboards |

### Permission Matrix

| Resource | ADMIN | ENGINEER | VIEWER |
|----------|-------|----------|--------|
| Tests (browse, search) | R | R | R |
| Sessions (create) | CRU | CRU | - |
| Sessions (view) | R | R | R |
| Sessions (cancel) | U | U (own) | - |
| Schedules (CRUD) | CRUD | CRUD (own) | R |
| API Keys (manage) | CRUD | R (own) | - |
| Users (manage) | CRUD | - | - |
| Reports (view) | R | R | R |
| System config | RU | - | - |

### Implementation

- Spring Security with `@PreAuthorize` annotations on service methods
- Role hierarchy: ADMIN > ENGINEER > VIEWER
- Resource ownership: Engineers can only modify their own schedules

## 4. Transport Security

| Channel | Protocol | Certificate |
|---------|----------|-------------|
| Browser → TOP | HTTPS (TLS 1.2+) | Organization CA or Let's Encrypt |
| WebSocket | WSS (TLS) | Same as HTTPS |
| TOP → Kubernetes API | HTTPS | K8s cluster CA (auto-mounted) |
| TOP → MySQL | TLS (optional, recommended) | MySQL server certificate |
| TOP → GitLab | SSH / HTTPS | Deploy key / PAT |
| Test Pod → TOP (callback) | HTTPS | Same ingress certificate |

## 5. Kubernetes Security

### Service Account (Least Privilege)

TOP's backend needs a Kubernetes ServiceAccount with permissions to manage pods in the `test-execution` namespace only.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: top-pod-manager
  namespace: test-execution
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["create", "get", "list", "watch", "delete"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["pods/status"]
    verbs: ["get"]
```

### Network Policy (Test Pod Isolation)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-pod-policy
  namespace: test-execution
spec:
  podSelector: {}
  policyTypes:
    - Egress
    - Ingress
  egress:
    # Allow callback to TOP backend
    - to:
        - namespaceSelector:
            matchLabels:
              name: top-system
      ports:
        - port: 8080
    # Allow DNS
    - to:
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
    # Allow GitLab access (for init container clone)
    - to:
        - ipBlock:
            cidr: <gitlab-ip>/32
      ports:
        - port: 443
        - port: 22
  ingress: []  # No inbound traffic to test pods
```

## 6. Secrets Management

| Secret | Storage | Access |
|--------|---------|--------|
| MySQL credentials | K8s Secret (or Vault) | Backend pods via env var / volume mount |
| GitLab API token | K8s Secret (or Vault) | Backend pods via env var |
| GitLab SSH deploy key | K8s Secret | Mounted into test pod init containers |
| JWT signing key | K8s Secret (or Vault) | Backend pods via env var |
| HMAC callback secret | Generated per batch, stored in DB | Injected into test pod env var |
| API keys | Hashed in MySQL | Compared at request time |

### Secret Rotation

- **JWT signing key**: Rotate monthly; support dual-key validation during rotation window
- **GitLab tokens**: Rotate quarterly; update K8s Secret, rolling restart
- **MySQL password**: Rotate quarterly; coordinated update of Secret + MySQL user
- **API keys**: User-initiated rotation via UI; old key valid for configurable grace period

## 7. Application Security

### Input Validation

- All REST API inputs validated via `@Valid` + Jakarta Bean Validation annotations
- Request size limits: 1MB max body, 100 items max in batch test lists
- SQL injection prevented by JPA parameterized queries (no raw SQL string concatenation)
- Path traversal prevented: no user-controlled file paths

### Security Headers

```java
@Configuration
public class SecurityHeadersConfig {
    // Configured via Spring Security
    // X-Content-Type-Options: nosniff
    // X-Frame-Options: DENY
    // X-XSS-Protection: 0 (modern CSP preferred)
    // Content-Security-Policy: default-src 'self'; connect-src 'self' wss:;
    // Strict-Transport-Security: max-age=31536000; includeSubDomains
    // Referrer-Policy: strict-origin-when-cross-origin
}
```

### CORS Policy

```yaml
top:
  security:
    cors:
      allowed-origins:
        - https://top.example.com
      allowed-methods:
        - GET
        - POST
        - PUT
        - PATCH
        - DELETE
      allowed-headers:
        - Authorization
        - Content-Type
        - X-API-Key
        - X-Request-Id
      allow-credentials: true
      max-age: 3600
```

## 8. Audit Logging

All security-relevant events are logged with structured fields:

| Event | Logged Fields |
|-------|--------------|
| Login success/failure | user_id, ip, timestamp, method (JWT/SSO) |
| API key usage | key_id, endpoint, ip, timestamp |
| Session created | user_id, session_id, test_count |
| Callback received | batch_id, signature_valid (bool), ip |
| Authorization denied | user_id, role, resource, action |
| API key created/revoked | admin_id, key_id, scope |
| Schedule modified | user_id, schedule_id, change_type |

All audit logs include the correlation ID (`X-Request-Id`) for traceability.

## 9. Threat Model Summary

| Threat | Mitigation |
|--------|-----------|
| **Unauthorized API access** | JWT + API key authentication, RBAC |
| **Forged callbacks** | HMAC-SHA256 signature validation, unique tokens per batch |
| **SQL injection** | JPA parameterized queries, input validation |
| **XSS** | React auto-escaping, CSP headers |
| **CSRF** | SameSite cookies, CSRF tokens for state-changing operations |
| **Malicious test code** | Namespace isolation, NetworkPolicy, ResourceQuota |
| **Pod escape** | Kubernetes security context (non-root, read-only FS, no privilege escalation) |
| **Secret leakage** | K8s Secrets/Vault, no secrets in logs, environment variable masking |
| **DDoS** | Rate limiting at ingress, API key quotas |
| **Man-in-the-middle** | TLS everywhere, certificate pinning for internal services |
