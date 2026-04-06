# HLD 08: Deployment Architecture

## 1. Deployment Overview

TOP is deployed as a containerized application on Kubernetes, with the frontend served as static assets and the backend running as a Spring Boot application.

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "top-system namespace"
            ING["Ingress Controller<br/>(nginx / traefik)"]
            
            subgraph "TOP Application"
                FE1["Frontend Pod 1<br/>(Nginx + React SPA)"]
                FE2["Frontend Pod 2"]
                BE1["Backend Pod 1<br/>(Spring Boot)"]
                BE2["Backend Pod 2"]
                BE3["Backend Pod 3"]
            end
            
            SVC_FE["Service: top-frontend<br/>(ClusterIP)"]
            SVC_BE["Service: top-backend<br/>(ClusterIP)"]
        end
        
        subgraph "top-data namespace"
            MYSQL[("MySQL 8.x<br/>(StatefulSet or External)")]
        end
        
        subgraph "test-execution namespace"
            P1["Test Pod 1<br/>(ephemeral)"]
            P2["Test Pod 2<br/>(ephemeral)"]
            P3["Test Pod N<br/>(ephemeral)"]
        end
        
        subgraph "monitoring namespace"
            PROM["Prometheus"]
            GRAF["Grafana"]
        end
    end
    
    INTERNET["Internet / Corporate Network"] --> ING
    ING --> SVC_FE
    ING --> SVC_BE
    SVC_FE --> FE1 & FE2
    SVC_BE --> BE1 & BE2 & BE3
    BE1 & BE2 & BE3 --> MYSQL
    BE1 & BE2 & BE3 --> P1 & P2 & P3
    PROM --> BE1 & BE2 & BE3
```

## 2. Namespace Strategy

| Namespace | Purpose | Resources |
|-----------|---------|-----------|
| `top-system` | TOP application components | Deployments, Services, Ingress, ConfigMaps, Secrets |
| `top-data` | Database (if in-cluster) | StatefulSet (MySQL), PVC, Secrets |
| `test-execution` | Ephemeral test pods | Pods (created/destroyed by TOP), ServiceAccount |
| `monitoring` | Observability stack | Prometheus, Grafana, AlertManager |

### Namespace Isolation

- `test-execution` has a dedicated ServiceAccount with minimal permissions
- NetworkPolicy restricts test pods: they can only reach the callback endpoint and external test targets
- ResourceQuota on `test-execution` prevents runaway pod creation

## 3. Kubernetes Resources

### 3.1 Backend Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: top-backend
  namespace: top-system
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    spec:
      containers:
        - name: top-backend
          image: top/backend:latest
          ports:
            - containerPort: 8080  # REST API
            - containerPort: 8081  # Actuator
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: SPRING_DATASOURCE_URL
              valueFrom:
                secretKeyRef:
                  name: top-db-credentials
                  key: url
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2"
              memory: "4Gi"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8081
            initialDelaySeconds: 30
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8081
            initialDelaySeconds: 60
            periodSeconds: 30
```

### 3.2 Frontend Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: top-frontend
  namespace: top-system
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: top-frontend
          image: top/frontend:latest
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

### 3.3 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: top-ingress
  namespace: top-system
  annotations:
    nginx.ingress.kubernetes.io/websocket-services: "top-backend"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
spec:
  tls:
    - hosts:
        - top.example.com
      secretName: top-tls-secret
  rules:
    - host: top.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: top-backend
                port:
                  number: 8080
          - path: /ws
            pathType: Prefix
            backend:
              service:
                name: top-backend
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: top-frontend
                port:
                  number: 80
```

## 4. Docker Images

### 4.1 Backend (Multi-Stage Build)

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY top-spi/pom.xml top-spi/
COPY top-core/pom.xml top-core/
# ... (all module POMs for dependency caching)
RUN mvn dependency:go-offline -B
COPY . .
RUN mvn package -DskipTests -B

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/top-app/target/top-app-*.jar app.jar
EXPOSE 8080 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 4.2 Frontend (Multi-Stage Build)

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

## 5. Scaling Strategy

### Horizontal Scaling

| Component | Min Replicas | Max Replicas | Scaling Trigger |
|-----------|-------------|-------------|-----------------|
| Backend | 3 | 10 | CPU > 70% or request rate |
| Frontend | 2 | 5 | Request rate |
| MySQL | 1 primary + 1 read replica | 1 primary + 3 read replicas | Read query load |
| Test Pods | 0 | Cluster capacity | Session demand |

### HPA Configuration

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: top-backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: top-backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### WebSocket Sticky Sessions

When running multiple backend replicas, WebSocket connections require session affinity:

```yaml
# Ingress annotation for sticky sessions
nginx.ingress.kubernetes.io/affinity: "cookie"
nginx.ingress.kubernetes.io/affinity-mode: "persistent"
nginx.ingress.kubernetes.io/session-cookie-name: "TOP_AFFINITY"
```

## 6. Environment Promotion

```mermaid
graph LR
    DEV["Development<br/>─────────<br/>1 backend replica<br/>Local MySQL<br/>Minikube / Kind"] --> STAGING["Staging<br/>─────────<br/>2 backend replicas<br/>Managed MySQL<br/>Staging K8s cluster"]
    STAGING --> PROD["Production<br/>─────────<br/>3+ backend replicas<br/>HA MySQL (RDS/CloudSQL)<br/>Production K8s cluster"]
```

| Aspect | Development | Staging | Production |
|--------|------------|---------|------------|
| Backend replicas | 1 | 2 | 3+ (HPA) |
| MySQL | Docker container | Managed (single) | Managed HA (multi-AZ) |
| TLS | Self-signed / none | Let's Encrypt | Organization CA |
| Monitoring | Local Prometheus | Full stack | Full stack + alerting |
| Log level | DEBUG | INFO | INFO (ERROR alerts) |
| Test pod namespace | `default` | `test-execution` | `test-execution` (ResourceQuota) |

## 7. Helm Chart Structure (Overview)

```
top-helm/
├── Chart.yaml
├── values.yaml                    # Default values
├── values-staging.yaml            # Staging overrides
├── values-production.yaml         # Production overrides
└── templates/
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── backend-hpa.yaml
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    ├── secrets.yaml
    ├── serviceaccount.yaml         # For test pod creation
    ├── rbac.yaml                   # ClusterRole for K8s API access
    ├── networkpolicy.yaml          # Restrict test pod network
    └── resourcequota.yaml          # Limit test-execution namespace
```

## 8. Database Deployment Options

| Option | When to Use | Trade-offs |
|--------|------------|------------|
| **In-Cluster StatefulSet** | Development, small deployments | Simple setup; backup/HA is manual |
| **Managed MySQL (RDS, Cloud SQL)** | Production | Automated backups, HA, patching; higher cost |
| **External MySQL** | Existing infrastructure | Leverage existing DBA team; network latency |

### Backup Strategy

| Aspect | Detail |
|--------|--------|
| **Frequency** | Daily full backup, continuous binlog replication |
| **Retention** | 30 days of daily backups |
| **RPO** | < 5 minutes (binlog point-in-time recovery) |
| **RTO** | < 1 hour (restore from backup + replay binlogs) |
| **Testing** | Monthly restore drill to staging |

## 9. CI/CD Pipeline for TOP Itself

```mermaid
graph LR
    PUSH["Git Push"] --> BUILD["Build<br/>─────<br/>mvn package<br/>npm build"]
    BUILD --> TEST["Test<br/>─────<br/>Unit tests<br/>Integration tests<br/>(Testcontainers)"]
    TEST --> SCAN["Scan<br/>─────<br/>SAST<br/>Dependency audit"]
    SCAN --> IMAGE["Docker Build<br/>─────<br/>Backend image<br/>Frontend image"]
    IMAGE --> PUSH_REG["Push to<br/>Container Registry"]
    PUSH_REG --> DEPLOY_STG["Deploy Staging<br/>(Helm upgrade)"]
    DEPLOY_STG --> SMOKE["Smoke Tests"]
    SMOKE --> DEPLOY_PROD["Deploy Production<br/>(Manual approval)"]
```
