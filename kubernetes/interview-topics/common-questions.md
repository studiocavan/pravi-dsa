# Common Kubernetes Interview Questions

## Architecture & Concepts

### Q1: Explain the Kubernetes architecture. What are the main components?

**Answer:**

Kubernetes has a master-worker architecture:

**Control Plane (Master) Components:**
1. **API Server**: Front-end for Kubernetes. All communication goes through it.
2. **etcd**: Distributed key-value store that holds cluster state
3. **Scheduler**: Assigns pods to nodes based on resource requirements
4. **Controller Manager**: Runs controllers (Deployment, ReplicaSet, etc.)
5. **Cloud Controller Manager**: Interfaces with cloud providers (optional)

**Node (Worker) Components:**
1. **kubelet**: Agent that ensures containers are running in pods
2. **kube-proxy**: Network proxy that maintains network rules
3. **Container Runtime**: Software to run containers (containerd, CRI-O)

**Flow Example:**
```
1. User creates Deployment → API Server
2. Deployment controller sees it → creates ReplicaSet
3. ReplicaSet controller → creates Pod specs
4. Scheduler assigns Pod → Node
5. kubelet on Node → starts containers
6. kube-proxy → configures networking
```

### Q2: What is the difference between a Pod and a Container?

**Answer:**

**Container:**
- Single running instance of an image
- Isolated process with its own filesystem
- Managed by container runtime

**Pod:**
- Smallest deployable unit in Kubernetes
- Can contain one or more containers
- Containers in a pod share:
  - Network namespace (same IP, can communicate via localhost)
  - Storage volumes
  - IPC namespace
- Scheduled together on the same node
- Lifecycle managed together

**When to use multiple containers in a pod:**
- Sidecar pattern (logging, monitoring)
- Ambassador pattern (proxy)
- Adapter pattern (normalize output)

**Example:**
```yaml
spec:
  containers:
  - name: app
    image: myapp:1.0
  - name: log-shipper
    image: fluentd:1.0  # Sidecar for logs
```

### Q3: What is the difference between Deployment and StatefulSet?

**Answer:**

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| **Use Case** | Stateless apps | Stateful apps (databases) |
| **Pod Names** | Random (nginx-abc123) | Ordered (postgres-0, postgres-1) |
| **Pod Identity** | No stable identity | Stable, persistent identity |
| **Storage** | Shared or ephemeral | Unique persistent volume per pod |
| **Scaling** | Parallel | Sequential (ordered) |
| **Updates** | Parallel | Sequential |
| **Network** | Random IPs | Stable network identity |

**Deployment Example:**
- Web servers
- API servers
- Stateless microservices

**StatefulSet Example:**
- Databases (PostgreSQL, MySQL)
- Distributed systems (Kafka, Cassandra)
- Applications requiring stable storage

## Networking

### Q4: How does Service networking work in Kubernetes?

**Answer:**

**Service Creation Flow:**
1. Create Service with selector matching pods
2. Endpoints controller finds matching pods
3. Creates Endpoints object with pod IPs
4. kube-proxy watches Service and Endpoints
5. kube-proxy programs iptables or IPVS rules

**Traffic Flow:**
```
Client → Service ClusterIP:80
  ↓ (kube-proxy iptables/IPVS)
  → Load balanced to pod endpoints
    → Pod1:8080 (33%)
    → Pod2:8080 (33%)
    → Pod3:8080 (33%)
```

**kube-proxy Modes:**
- **iptables** (default): Uses iptables rules for load balancing
- **IPVS**: More efficient for large clusters, more load balancing algorithms
- **userspace**: Legacy, not recommended

**Service Discovery:**
- DNS: `<service-name>.<namespace>.svc.cluster.local`
- Environment variables (injected into pods)

### Q5: What are the different types of Services?

**Answer:**

**1. ClusterIP (Default)**
- Internal only, accessible within cluster
- Gets virtual IP
- Use case: Internal microservices communication

**2. NodePort**
- Exposes service on each node's IP at a static port
- Port range: 30000-32767
- Accessible from outside: `<NodeIP>:<NodePort>`
- Use case: Development, testing

**3. LoadBalancer**
- Creates external load balancer (cloud provider)
- Gets external IP
- Use case: Production external access

**4. ExternalName**
- Maps service to DNS name
- No proxying, just DNS CNAME
- Use case: External service abstraction

**Example:**
```yaml
# ClusterIP
type: ClusterIP
clusterIP: 10.96.0.10

# NodePort
type: NodePort
nodePort: 30080

# LoadBalancer
type: LoadBalancer
loadBalancerIP: 203.0.113.1
```

### Q6: What are Network Policies and how do they work?

**Answer:**

Network Policies are firewall rules for pods.

**Default behavior:** All pods can communicate with all pods

**With Network Policy:**
- Deny all by default
- Explicitly allow specific traffic

**Example: API pod only accessible from frontend:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

**Requires CNI plugin that supports Network Policies:**
- Calico ✅
- Cilium ✅
- Weave ✅
- Flannel ❌ (doesn't support)

## Storage

### Q7: What is the difference between Volume, PersistentVolume, and PersistentVolumeClaim?

**Answer:**

**Volume:**
- Directory accessible to containers in a pod
- Lifecycle tied to pod
- Defined in pod spec
- Examples: emptyDir, hostPath, configMap

**PersistentVolume (PV):**
- Cluster-level storage resource
- Independent of pod lifecycle
- Created by admin or dynamically provisioned
- Can be reused by different pods

**PersistentVolumeClaim (PVC):**
- Request for storage by a user/pod
- Specifies size and access mode
- Binds to available PV
- Used in pod spec

**Flow:**
```
1. Admin creates PV (or StorageClass for dynamic provisioning)
2. User creates PVC requesting storage
3. K8s binds PVC to suitable PV
4. Pod uses PVC in volume mount
5. When PVC deleted, PV retained/deleted based on reclaim policy
```

**Example:**
```yaml
# PersistentVolume
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-1
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain

---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-1
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---
# Pod using PVC
apiVersion: v1
kind: Pod
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: pvc-1
  containers:
  - name: app
    volumeMounts:
    - name: data
      mountPath: /data
```

## Scheduling & Resource Management

### Q8: How does the Kubernetes scheduler work?

**Answer:**

**Scheduling Process:**

**1. Filtering (Feasibility Check)**
- Remove nodes that can't run the pod
- Checks:
  - Sufficient CPU/memory
  - Node selector match
  - Taints/tolerations
  - Pod/node affinity
  - Volume constraints

**2. Scoring**
- Score remaining nodes
- Factors:
  - Resource availability
  - Spreading (across zones, nodes)
  - Affinity preferences
  - Custom priorities

**3. Binding**
- Select highest-scored node
- Bind pod to node

**Example:**
```
Pending Pod needs: 500m CPU, 1Gi memory

Node1: 2000m CPU available, 4Gi memory ✅
Node2: 200m CPU available, 4Gi memory ❌ (filtered out)
Node3: 1000m CPU available, 2Gi memory ✅

Score Node1: 90 (most resources)
Score Node3: 70

→ Schedule to Node1
```

**Custom Scheduling:**
- Node selectors
- Node affinity/anti-affinity
- Pod affinity/anti-affinity
- Taints and tolerations

### Q9: What are resource requests and limits? How are they used?

**Answer:**

**Requests:**
- Minimum resources guaranteed
- Used by scheduler for placement decisions
- Pod can use more if available

**Limits:**
- Maximum resources allowed
- Enforced by kubelet
- Pod throttled/killed if exceeded

**Example:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "500m"     # 0.5 CPU
  limits:
    memory: "512Mi"
    cpu: "1000m"    # 1 CPU
```

**Behavior:**

**CPU:**
- Request: Guaranteed CPU time
- Limit: Throttled if exceeded (not killed)

**Memory:**
- Request: Minimum guaranteed
- Limit: OOMKilled if exceeded

**QoS Classes:**
1. **Guaranteed**: requests = limits for all containers
2. **Burstable**: requests < limits
3. **BestEffort**: no requests/limits (lowest priority)

**Best Practices:**
- Always set requests (for scheduling)
- Set limits to prevent resource hogging
- Monitor actual usage and adjust

## Troubleshooting

### Q10: How do you troubleshoot a pod stuck in CrashLoopBackOff?

**Answer:**

**Step-by-step approach:**

```bash
# 1. Check pod status and restart count
kubectl get pod <pod-name>

# 2. Describe pod - look at Events
kubectl describe pod <pod-name>
# Check:
# - Exit code (container exit status)
# - Error messages
# - Last state reason

# 3. Check current logs
kubectl logs <pod-name>

# 4. Check previous container logs (crashed container)
kubectl logs <pod-name> --previous

# 5. Check liveness/readiness probes
kubectl describe pod <pod-name> | grep -A 5 Liveness
```

**Common Causes:**

**Exit Code 0:**
- Container completed successfully but shouldn't have
- Missing entrypoint or wrong command

**Exit Code 1:**
- Application error
- Check logs for application errors

**Exit Code 137:**
- OOMKilled (out of memory)
- Increase memory limit

**Exit Code 143:**
- SIGTERM (graceful termination)
- Check if app handles SIGTERM correctly

**Liveness Probe Failing:**
- Probe configured incorrectly
- App not responding to health checks
- initialDelaySeconds too short

**Example:**
```yaml
# Fix: Increase memory limit
resources:
  limits:
    memory: "512Mi"  # was 128Mi

# Fix: Adjust liveness probe
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 60  # was 10
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

### Q11: A pod is stuck in Pending state. How do you troubleshoot?

**Answer:**

**Pending** means scheduler couldn't assign pod to a node.

```bash
# 1. Describe pod - Events section shows why
kubectl describe pod <pod-name>

# Common events:
# - "Insufficient cpu"
# - "Insufficient memory"
# - "No nodes match node selector"
# - "PersistentVolumeClaim not found"
```

**Common Causes & Solutions:**

**1. Insufficient Resources:**
```
Event: 0/3 nodes are available: insufficient memory

Solutions:
- Reduce pod resource requests
- Add more nodes
- Remove other pods
```

**2. Node Selector Mismatch:**
```yaml
# Pod has:
nodeSelector:
  disktype: ssd

# But no node has this label
# Solution: Add label to node or fix selector
kubectl label node <node-name> disktype=ssd
```

**3. Taints on Nodes:**
```bash
# All nodes tainted, pod has no tolerations
# Solution: Add toleration to pod
tolerations:
- key: "key1"
  operator: "Equal"
  value: "value1"
  effect: "NoSchedule"
```

**4. PVC Not Bound:**
```
Event: persistentvolumeclaim "pvc-1" not found

Solutions:
- Create PVC
- Check PVC is in same namespace
- Ensure PV available with matching specs
```

**5. Image Pull Issues:**
```
Event: Failed to pull image "myapp:latest": unauthorized

Solutions:
- Fix image name/tag
- Add image pull secrets
- Check registry credentials
```

## Security

### Q12: How do you secure a Kubernetes cluster?

**Answer:**

**1. API Server Security**

**Authentication:**
- Client certificates
- Bearer tokens
- OIDC/OAuth (Google, GitHub)
- Service account tokens

**Authorization - RBAC:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
```

**Admission Control:**
- Validates/mutates requests
- Pod Security Admission
- Resource quotas
- Image policy

**2. Pod Security**

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  capabilities:
    drop:
    - ALL
```

**3. Network Security**

- Network Policies (default deny)
- Service mesh with mTLS (Istio, Linkerd)
- Ingress TLS

**4. Secrets Management**

- Encrypt secrets at rest in etcd
- External secrets (Vault, AWS Secrets Manager)
- RBAC for secret access
- Don't commit secrets to Git

**5. Image Security**

- Image scanning (Trivy, Clair)
- Only allow trusted registries
- Image signing and verification
- Regular updates

**6. Audit & Monitoring**

- Enable audit logging
- Monitor API server access
- Alert on suspicious activity
- Log aggregation (ELK, Loki)

## Operations

### Q13: How do you perform a zero-downtime deployment?

**Answer:**

**Rolling Update Strategy:**

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max 1 extra pod during update
      maxUnavailable: 0  # Always maintain 3 pods
```

**Process:**
```
Initial: [v1] [v1] [v1]

1. Create 1 v2 pod:     [v1] [v1] [v1] [v2]
2. Wait for v2 ready
3. Delete 1 v1 pod:     [v1] [v1] [v2]
4. Create 1 v2 pod:     [v1] [v1] [v2] [v2]
5. Wait for v2 ready
6. Delete 1 v1 pod:     [v1] [v2] [v2]
7. Create 1 v2 pod:     [v1] [v2] [v2] [v2]
8. Wait for v2 ready
9. Delete last v1 pod:  [v2] [v2] [v2]

Final: [v2] [v2] [v2]
```

**Key Requirements:**

**1. Readiness Probes:**
```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

**2. Graceful Shutdown:**
```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 15"]

terminationGracePeriodSeconds: 30
```

**3. Pod Disruption Budget:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

**Rollback if Issues:**
```bash
kubectl rollout undo deployment/app
kubectl rollout status deployment/app
```

## Scaling

### Q14: How does Horizontal Pod Autoscaler (HPA) work?

**Answer:**

HPA automatically scales pods based on metrics.

**Architecture:**
```
Metrics Server → HPA Controller → Deployment/ReplicaSet → Pods
```

**Process:**
```
1. Metrics Server collects pod metrics
2. HPA Controller queries metrics every 15s
3. Calculates desired replicas based on target metrics
4. Updates Deployment/ReplicaSet if needed
5. Deployment creates/deletes pods
```

**Example:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Calculation:**
```
desiredReplicas = ceil(currentReplicas * (currentMetric / targetMetric))

Example:
- Current replicas: 3
- Current CPU: 90%
- Target CPU: 70%

desiredReplicas = ceil(3 * (90 / 70)) = ceil(3.86) = 4
```

**Cooldown:**
- Scale up: Every 3 minutes
- Scale down: Every 5 minutes
- Prevents flapping

**Metrics Sources:**
- Resource metrics (CPU, memory) - metrics-server
- Custom metrics (requests/sec) - Prometheus
- External metrics (queue length) - external adapters

## Key Takeaways

For senior/staff interviews, focus on:

1. **Deep Understanding**: Not just what, but how and why
2. **Practical Experience**: Real troubleshooting scenarios
3. **Trade-offs**: Understand when to use different approaches
4. **Production Ready**: Security, monitoring, reliability
5. **Operational Excellence**: How to run K8s at scale

**Study Tips:**
- Run K8s locally (minikube, kind)
- Break things and fix them
- Read official docs, not just tutorials
- Follow K8s release notes
- Practice kubectl commands
