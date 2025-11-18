# Kubernetes for Senior/Staff Engineers

## Overview

Kubernetes (K8s) is a container orchestration platform that automates deployment, scaling, and management of containerized applications. At senior/staff levels, you're expected to:

- Understand K8s architecture deeply
- Design production-ready K8s deployments
- Troubleshoot complex issues
- Make informed decisions about K8s vs alternatives
- Optimize for cost, reliability, and performance

## Why Kubernetes Matters in Interviews

### For Infrastructure/Platform Roles
- **Core competency** - Expected to design and operate K8s clusters
- Deep questions on architecture, networking, storage
- Production war stories expected

### For Backend/Full-Stack Roles
- **Working knowledge** - Deploy and debug applications on K8s
- Understand how apps run in K8s environment
- Basic troubleshooting skills

### For Senior/Staff Leadership
- **Strategic decisions** - When to use K8s vs alternatives
- Cost and complexity trade-offs
- Team capability assessment

## What Interviewers Look For

1. **Practical Experience**: Have you run K8s in production?
2. **Troubleshooting**: Can you debug real-world issues?
3. **Best Practices**: Do you know production-ready patterns?
4. **Trade-offs**: Do you understand when NOT to use K8s?
5. **Scale**: Have you operated K8s at scale?

## Core Concepts

### 1. Architecture

```
┌─────────────────────────────────────────┐
│           Control Plane                 │
├─────────────────────────────────────────┤
│  ┌──────────────┐  ┌─────────────────┐ │
│  │ API Server   │  │ etcd (Storage)  │ │
│  └──────────────┘  └─────────────────┘ │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │ Scheduler    │  │ Controller Mgr  │ │
│  └──────────────┘  └─────────────────┘ │
└─────────────────────────────────────────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
┌─────────┐          ┌─────────┐
│ Node 1  │          │ Node 2  │
├─────────┤          ├─────────┤
│ kubelet │          │ kubelet │
│ kube-   │          │ kube-   │
│ proxy   │          │ proxy   │
├─────────┤          ├─────────┤
│ Pods    │          │ Pods    │
│ ┌─────┐ │          │ ┌─────┐ │
│ │ C C │ │          │ │ C C │ │
│ └─────┘ │          │ └─────┘ │
└─────────┘          └─────────┘
```

### Control Plane Components

**API Server**
- Entry point for all REST commands
- Authentication, authorization, admission control
- Only component that talks to etcd

**etcd**
- Distributed key-value store
- Stores entire cluster state
- Source of truth for all components

**Scheduler**
- Assigns pods to nodes
- Considers resources, affinity, taints/tolerations

**Controller Manager**
- Runs controllers (reconciliation loops)
- Examples: Deployment, ReplicaSet, Service controllers

### Node Components

**kubelet**
- Agent on each node
- Ensures containers are running in pods
- Reports node/pod status to API server

**kube-proxy**
- Network proxy on each node
- Maintains network rules for services
- Load balancing across pod endpoints

**Container Runtime**
- Software to run containers
- Examples: containerd, CRI-O, Docker (deprecated)

### 2. Core Resources

**Pod**
- Smallest deployable unit
- One or more containers
- Shares network namespace and storage

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

**Deployment**
- Manages ReplicaSets
- Declarative updates for pods
- Rolling updates and rollbacks

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

**Service**
- Stable network endpoint for pods
- Load balancing across pod replicas
- Service discovery (DNS)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: LoadBalancer
```

**Service Types:**
- **ClusterIP**: Internal only (default)
- **NodePort**: Exposes on each node's IP
- **LoadBalancer**: Cloud provider load balancer
- **ExternalName**: DNS CNAME

**ConfigMap & Secret**

```yaml
# ConfigMap - Non-sensitive configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432/mydb"
  log_level: "info"

---
# Secret - Sensitive data (base64 encoded)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64 encoded
```

**Ingress**
- HTTP/HTTPS routing to services
- SSL/TLS termination
- Name-based virtual hosting

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
  tls:
  - hosts:
    - example.com
    secretName: tls-secret
```

**StatefulSet**
- For stateful applications
- Stable network identity
- Ordered deployment and scaling
- Persistent storage

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:14
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

### 3. Networking

**Pod Networking**
- Each pod gets unique IP
- Pods can communicate without NAT
- CNI plugins: Calico, Flannel, Weave, Cilium

**Service Networking**
- Virtual IP (ClusterIP) for service
- kube-proxy manages iptables/IPVS rules
- Load balances to healthy pod endpoints

**Network Policies**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-network-policy
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
```

### 4. Storage

**Volumes**
- Directory accessible to containers in pod
- Lifecycle tied to pod

**Persistent Volumes (PV)**
- Cluster-level storage resource
- Independent of pod lifecycle

**Persistent Volume Claims (PVC)**
- Request for storage by pod
- Binds to available PV

```yaml
# Persistent Volume
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: fast
  hostPath:
    path: /data/postgres

---
# Persistent Volume Claim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: fast
```

**Storage Classes**
- Define different types of storage
- Dynamic provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iopsPerGB: "10"
```

### 5. Scheduling

**Resource Requests & Limits**

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"      # 0.25 CPU cores
  limits:
    memory: "128Mi"
    cpu: "500m"      # 0.5 CPU cores
```

- **Request**: Guaranteed resources, used for scheduling
- **Limit**: Maximum resources, enforced by kubelet

**Node Affinity**

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: instance-type
          operator: In
          values:
          - c5.xlarge
          - c5.2xlarge
```

**Pod Affinity/Anti-Affinity**

```yaml
# Anti-affinity: Spread pods across nodes
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
        - key: app
          operator: In
          values:
          - web
      topologyKey: kubernetes.io/hostname
```

**Taints & Tolerations**

```bash
# Taint node (prevent scheduling)
kubectl taint nodes node1 key=value:NoSchedule

# Toleration (allow scheduling on tainted node)
```

```yaml
tolerations:
- key: "key"
  operator: "Equal"
  value: "value"
  effect: "NoSchedule"
```

### 6. Health Checks

**Liveness Probe**
- Is container alive?
- If fails, kubelet restarts container

**Readiness Probe**
- Is container ready to serve traffic?
- If fails, removed from service endpoints

**Startup Probe**
- Has container started?
- For slow-starting containers

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5

startupProbe:
  httpGet:
    path: /startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
```

### 7. Autoscaling

**Horizontal Pod Autoscaler (HPA)**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Vertical Pod Autoscaler (VPA)**
- Adjusts resource requests/limits
- Requires pod restart

**Cluster Autoscaler**
- Adds/removes nodes based on demand
- Works with cloud providers

## Common Interview Topics

### 1. How does a pod get scheduled?

**Flow:**
1. User creates Deployment
2. Deployment controller creates ReplicaSet
3. ReplicaSet controller creates Pod objects
4. Scheduler watches for unscheduled pods
5. Scheduler filters nodes (resources, affinity, taints)
6. Scheduler scores remaining nodes
7. Scheduler assigns pod to best node
8. kubelet on node pulls image and starts containers

### 2. How does Service networking work?

**ClusterIP Service:**
1. Service created with selector
2. Endpoints controller finds matching pods
3. Creates Endpoints object with pod IPs
4. kube-proxy watches Service and Endpoints
5. kube-proxy programs iptables/IPVS rules
6. Traffic to ClusterIP load balanced to pod IPs

**Example iptables rules:**
```
Client → ClusterIP:80
  → iptables DNAT
    → Pod1:8080 (33% weight)
    → Pod2:8080 (33% weight)
    → Pod3:8080 (33% weight)
```

### 3. What happens during a rolling update?

```
Initial state: 3 replicas (v1)

1. Create 1 new pod (v2)           [v1 v1 v1 v2]
2. Wait for new pod to be ready
3. Terminate 1 old pod (v1)        [v1 v1 v2]
4. Create 1 new pod (v2)           [v1 v1 v2 v2]
5. Wait for new pod to be ready
6. Terminate 1 old pod (v1)        [v1 v2 v2]
7. Create 1 new pod (v2)           [v1 v2 v2 v2]
8. Wait for new pod to be ready
9. Terminate last old pod (v1)     [v2 v2 v2]

Final state: 3 replicas (v2)
```

**Configuration:**
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max pods above desired count
      maxUnavailable: 0  # Max pods below desired count
```

### 4. How do you troubleshoot a pod that won't start?

**Systematic approach:**

```bash
# 1. Check pod status
kubectl get pod <pod-name>

# Common states:
# - Pending: Not scheduled (resource constraints, node selector)
# - ImagePullBackOff: Can't pull image
# - CrashLoopBackOff: Container crashes on start
# - Error: Container exited with error

# 2. Describe pod (events are key)
kubectl describe pod <pod-name>

# Look for:
# - Events (errors, warnings)
# - Node assignment
# - Container states

# 3. Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Logs from crashed container

# 4. Check resource usage
kubectl top pod <pod-name>

# 5. Check node
kubectl describe node <node-name>

# 6. Exec into pod (if running)
kubectl exec -it <pod-name> -- /bin/sh
```

**Common Issues:**

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Pending | No node with resources | Scale cluster, adjust requests |
| ImagePullBackOff | Wrong image name/tag | Fix image reference |
| CrashLoopBackOff | App crashes on start | Check logs, fix app |
| OOMKilled | Memory limit too low | Increase limit |
| Evicted | Node pressure | Increase node resources |

### 5. How do you secure a Kubernetes cluster?

**Security Layers:**

**1. API Server Security**
- Authentication (certificates, tokens, OIDC)
- Authorization (RBAC)
- Admission control

**2. RBAC (Role-Based Access Control)**

```yaml
# Role: Permissions within namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

---
# RoleBinding: Assigns role to user/group
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**3. Pod Security**
- Security Context (run as non-root)
- Pod Security Standards/Policies
- Network Policies (restrict traffic)

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 2000
  capabilities:
    drop:
    - ALL
  readOnlyRootFilesystem: true
```

**4. Secrets Management**
- Use external secrets managers (Vault, AWS Secrets Manager)
- Encrypt secrets at rest in etcd
- RBAC for secret access

**5. Network Security**
- Network Policies (default deny)
- Service mesh (mTLS)
- Ingress TLS

**6. Image Security**
- Image scanning (vulnerability detection)
- Image signing (verify authenticity)
- Private registries
- Admission controllers (block unapproved images)

## Production Best Practices

### 1. Resource Management

```yaml
# Always set requests and limits
resources:
  requests:
    memory: "256Mi"
    cpu: "500m"
  limits:
    memory: "512Mi"
    cpu: "1000m"
```

**Guidelines:**
- Set requests based on average usage
- Set limits to prevent resource hogging
- Monitor actual usage and adjust

### 2. High Availability

```yaml
# Multiple replicas
replicas: 3

# Pod Disruption Budget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

### 3. Health Checks

- Always define liveness and readiness probes
- Use appropriate timeouts and thresholds
- Test failure scenarios

### 4. Configuration Management

- Use ConfigMaps for config
- Use Secrets for sensitive data
- Mount as volumes, not environment variables (for updates)

### 5. Monitoring & Logging

**Metrics:**
- Prometheus for metrics
- Grafana for visualization
- Key metrics: CPU, memory, request rate, error rate

**Logging:**
- Centralized logging (ELK, Loki)
- Structured logs (JSON)
- Log levels (debug in dev, warn in prod)

### 6. Deployment Strategy

```yaml
# Blue-Green with Services
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
    version: blue  # Switch to green when ready
```

## When NOT to Use Kubernetes

Kubernetes adds complexity. Consider alternatives if:

1. **Small team** (<10 engineers) without K8s expertise
2. **Simple apps** (single service, low traffic)
3. **Serverless** workload (use Lambda, Cloud Run instead)
4. **Tight timeline** (learning curve delays)
5. **Cost-sensitive** (K8s overhead for small workloads)

**Alternatives:**
- **Docker Compose**: Local dev, simple deployments
- **AWS ECS/Fargate**: Simpler container orchestration
- **Serverless**: Lambda, Cloud Functions, Cloud Run
- **PaaS**: Heroku, Google App Engine

## Interview Questions to Expect

### Architecture
1. Explain Kubernetes architecture
2. How does the scheduler work?
3. What is etcd and why is it important?
4. Difference between Deployment and StatefulSet?

### Networking
5. How does Service networking work?
6. Explain ClusterIP vs NodePort vs LoadBalancer
7. What are Network Policies?
8. How does DNS work in Kubernetes?

### Storage
9. Difference between Volume and PersistentVolume?
10. How does dynamic provisioning work?
11. What happens to data when pod is deleted?

### Operations
12. How do you troubleshoot a CrashLoopBackOff?
13. How do you perform zero-downtime deployments?
14. How do you handle secrets securely?
15. How do you monitor Kubernetes clusters?

### Scaling & Performance
16. How does HPA work?
17. What's the difference between HPA and VPA?
18. How do you optimize resource usage?

### Security
19. How do you secure a Kubernetes cluster?
20. Explain RBAC
21. What are Pod Security Policies?

## Study Resources

- [Architecture Deep Dive](architecture/kubernetes-architecture.md)
- [Interview Questions](interview-topics/common-questions.md)
- Official Docs: https://kubernetes.io/docs
- CKAD/CKA Certification (hands-on practice)

## Key Takeaways

1. **Understand fundamentals** - Architecture, networking, storage
2. **Hands-on experience** - Run K8s locally (minikube, kind)
3. **Production knowledge** - Monitoring, security, troubleshooting
4. **Trade-offs** - Know when to use K8s and when not to
5. **Best practices** - Resource limits, health checks, RBAC

Remember: Interviewers value **practical experience** and **troubleshooting skills** over theoretical knowledge.
