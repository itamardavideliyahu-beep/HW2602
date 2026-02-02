# Kubernetes Homework - Solutions

**Student:** Admin | **Date:** Feb 1, 2026 | **Cluster:** Minikube v1.34.0

---

## Part 0 – Prerequisites

![Prerequisites](photos/0.png)

```bash
kubectl cluster-info
kubectl get nodes
```
✅ Cluster running | Node Ready

---

## Part 1 – Namespace

![Namespace](photos/1.png)

**Created:** `dev` namespace

**What is a namespace?**
Logical separation of resources in a cluster (not physical). Provides scope for names, enables RBAC, and resource quotas per team/environment.

**Why logical, not physical?**
All namespaces share the same physical nodes, CPU, memory, and network. Isolation is enforced by RBAC and policies, not hardware.

---

## Part 2 – Pod

![Pod](photos/2.png)

**Deployed:** `demo-pod` with nginx

**Question: What happens if you delete this Pod?**

**Answer:** Pod is permanently deleted and NOT recreated because it has no controller (Deployment/ReplicaSet). Must manually recreate it. Never use standalone Pods in production—always use Deployments for self-healing.

---

## Part 3 – Deployment

![Deployment](photos/3.png)
![Pod Recreation](photos/31.png)

**Deployed:** `app-deployment` with 3 replicas

**Question 1: Which object ensures the number of Pods?**

**Answer:** **ReplicaSet** maintains the desired Pod count. If a Pod is deleted, ReplicaSet automatically creates a new one.

**Question 2: Why should Pods not be managed directly?**

**Answer:** Direct Pod management provides no:
- Self-healing (Pods not recreated)
- Scaling capability
- Rolling updates
- Rollback capability
- High availability

Always use Deployments/StatefulSets/DaemonSets for production.

---

## Part 4 – Deployment → ReplicaSet → Pod

![Scaling](photos/4.png)

**Scaled to 5 replicas:**
```bash
kubectl scale deployment app-deployment --replicas=5 -n dev
```

**Updated image:**
```bash
kubectl set image deployment/app-deployment app=nginx:latest -n dev
```

**Question 1: How many ReplicaSets exist after update?**

**Answer:** **2 ReplicaSets**
- New RS: 5 Pods (nginx:latest) - active
- Old RS: 0 Pods - kept for rollback

**Question 2: Why create a new ReplicaSet?**

**Answer:** 
- Enables instant rollback (scale old RS up, new RS down)
- Supports rolling updates (gradual Pod replacement)
- Maintains version history
- ReplicaSet Pod template is immutable

---

## Part 5 – Service Types

**Created three Service types:**

1. **ClusterIP** - Internal only
2. **NodePort** - External via port 30000-32767
3. **LoadBalancer** - Cloud Load Balancer

**Question 1: Which Service is internal only?**

**Answer:** **ClusterIP** - Only accessible within the cluster. External traffic cannot reach it.

**Question 2: Which Service is best for production?**

**Answer:** **LoadBalancer** (cloud) or **Ingress + LoadBalancer** (best practice)

**Why?**
- LoadBalancer: Managed, HA, stable IP, standard ports
- Ingress: One LB for many services (cost-efficient), smart routing, SSL termination
- NOT NodePort: Non-standard ports, manual management, no HA

---

## Part 6 – Ingress

**Created:** Ingress routing to `demo.local`

**Question 1: Does Ingress work without an Ingress Controller?**

**Answer:** **No!** Ingress resource is just configuration. Ingress Controller (NGINX, Traefik, etc.) is the actual software that implements routing. Without controller = no routing happens.

**Question 2: Why not expose every Service directly?**

**Answer:**

**Problems with direct exposure:**
- **Cost:** Each LoadBalancer = $15-30/month (10 services = $150-300/month)
- **Management:** Multiple IPs, DNS entries, SSL certificates
- **Security:** Larger attack surface, must secure each service
- **No features:** No path routing, URL rewriting, centralized SSL

**With Ingress:**
- One LoadBalancer for all services ($20/month)
- Clean URLs (myapp.com/api, myapp.com/auth)
- One SSL certificate
- Advanced routing and security features

---

## Part 7 – ConfigMap & Secret

**Created:**
- **ConfigMap:** `app-config` (ENV, LOG_LEVEL)
- **Secret:** `app-secret` (password)

**Used in Deployment via environment variables**

**Question 1: Why separate config from images?**

**Answer:**

1. **Same image everywhere:** One image for dev/staging/prod with different configs
2. **Fast changes:** Update ConfigMap (7 sec) vs rebuild image (30 min)
3. **Security:** Secrets not in Git or Docker registry
4. **Flexibility:** Change config without code changes
5. **Best practice:** 12-Factor App methodology

**Question 2: Why should Secrets be protected with RBAC?**

**Answer:**

**Without RBAC:** Anyone with cluster access can read all passwords, API keys, DB credentials.

**Attack scenarios:**
- Compromised developer account → All secrets stolen
- Malicious insider → Data breach
- Supply chain attack → Infrastructure compromised

**With RBAC:**
- Only authorized users access secrets
- Namespace isolation
- Audit logging
- Compliance (SOC 2, PCI-DSS)
- Principle of Least Privilege enforced

---

## Part 8 – RBAC

![RBAC](photos/8.png)

**Created:**
- **ServiceAccount:** `app-sa`
- **Role:** `pod-reader` (read-only Pods)
- **RoleBinding:** Connects SA to Role

**Verified:**
```bash
kubectl auth can-i get pods --as=system:serviceaccount:dev:app-sa -n dev
# yes

kubectl auth can-i delete pods --as=system:serviceaccount:dev:app-sa -n dev
# no
```

**Question 1: Why is RBAC namespace-scoped?**

**Answer:**

- **Multi-tenancy:** Different teams isolated per namespace
- **Least Privilege:** Limit permissions to specific namespace
- **Environment separation:** Dev vs prod access control
- **Security boundaries:** Compromised account ≠ entire cluster
- **Compliance:** Clear audit trails per namespace

**Question 2: What security principle does RBAC enforce?**

**Answer:** **Principle of Least Privilege (PoLP)**

Users/apps get ONLY minimum permissions needed. Also enforces:
- Defense in Depth (multiple security layers)
- Separation of Duties (different roles for different people)
- Blast Radius Limitation (contain damage from compromised accounts)
- Deny by Default (everything denied unless explicitly allowed)

---

## Part 9 – Production

![Production](photos/9.png)

**Production Deployment includes:**
```yaml
resources:
  limits:
    cpu: "500m"
    memory: "256Mi"
replicas: 3
strategy:
  type: RollingUpdate
```

**Question 1: What changes between dev and prod?**

**Answer:**

| Aspect | Dev | Production |
|--------|-----|------------|
| Replicas | 1 | 3+ (HA) |
| Resources | No limits | Limits + requests |
| Health checks | None | Liveness + readiness |
| Security | Relaxed | Strict (non-root, read-only) |
| Image tags | latest | Specific versions |
| Logging | debug | warn/error |
| Strategy | Recreate | RollingUpdate |
| Monitoring | Basic | Full observability |
| Secrets | In Git | External vault + RBAC |
| Autoscaling | No | HPA enabled |

**Question 2: Why are limits mandatory in production?**

**Answer:**

1. **Prevent resource exhaustion:** One pod can't consume all cluster resources
2. **OOMKiller protection:** Kills over-limit pods, not critical ones
3. **Cost control:** Accurate capacity planning
4. **Proper scheduling:** Kubernetes places pods on nodes with available capacity
5. **Fair distribution:** All teams get fair share
6. **Prevent cascading failures:** Contain failures to single pod
7. **Security:** Prevent resource-based DoS attacks
8. **SLAs:** Predictable performance
9. **Monitoring:** Track usage as % of limit

Without limits = unstable cluster, unpredictable costs, security risks.

---

## Bonus – Combined YAML

![Bonus](photos/bonus.png)

**Created:** `complete-app.yml` - All resources in one file

**Structure:**
```yaml
Namespace → ConfigMap → Secret → ServiceAccount → 
Role → RoleBinding → Deployment → Service → Ingress
```

**Deploy entire stack:**
```bash
kubectl apply -f complete-app.yml
```

**Benefits:**
- Single source of truth
- Atomic deployment/deletion
- Easy version control
- GitOps ready
- Fast disaster recovery

---

## Summary

✅ **All 10 parts completed** (0-9 + Bonus)

### Files Created:
```
k8s/
├── namespace.yml, ConfigMap.yml, Secret.yml
├── ServiceAccount.yml, Role.yml, RoleBinding.yml
├── nginxpod.yml, deployment-demo.yml, prod-deployment.yml
├── clusterIP.yml, nodeport.yml, LB.yml, ingress.yml
└── complete-app.yml (⭐ All-in-one)
```

### Key Learnings:
- Namespaces = logical separation
- Always use Deployments (not standalone Pods)
- ReplicaSet maintains Pod count
- ClusterIP internal, LoadBalancer for prod
- Ingress = cost-efficient routing
- Separate config from images (ConfigMap/Secret)
- RBAC = Least Privilege + namespace isolation
- Production needs: limits, replicas, security, monitoring

---

**Status:** All tasks completed ✅ | Ready for submission
