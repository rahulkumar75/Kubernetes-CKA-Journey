# 26 — Kubernetes Network Policies

## Objective

By the end of this topic, you should understand:

* Why Kubernetes NetworkPolicies are required
* Difference between **Ingress** and **Egress**
* How NetworkPolicies select Pods
* How to create **default-deny** and **allow** policies
* How to allow Pod-to-Pod communication using labels and ports
* How to verify and troubleshoot NetworkPolicies
* The role of the **CNI plugin** in enforcing NetworkPolicies

---

# 1. Why Network Policies?

By default, Kubernetes networking generally allows Pods to communicate with each other.

For example:

```text
Frontend ─────→ Backend ─────→ Database
   │               │               │
   └───────────────┴───────────────┘
        Network connectivity
```

In production, we usually want **least-privilege communication**.

For example:

```text
Frontend ─────→ Backend:8080
                    │
                    ↓
                 DB:3306
```

But:

```text
Frontend ─────X────→ Database
Other Pods ────X───→ Database
```

This is where **NetworkPolicy** is used.

> **NetworkPolicy controls which network traffic is allowed to and from selected Pods.**

---

# 2. Ingress vs Egress

The direction is always described **from the perspective of the Pod the policy applies to**.

### Ingress

Incoming traffic **to the selected Pod**.

```text
Frontend
   │
   │ incoming
   ▼
Backend Pod
```

For the Backend Pod:

```text
Ingress = Frontend → Backend
```

### Egress

Outgoing traffic **from the selected Pod**.

```text
Backend Pod
   │
   │ outgoing
   ▼
Database
```

For the Backend Pod:

```text
Egress = Backend → Database
```

### Memory Rule

> **Ingress = IN to the Pod**
> **Egress = OUT from the Pod**

---

# 3. How NetworkPolicy Works

A NetworkPolicy has three important parts:

```text
podSelector
     ↓
Which Pods does the policy apply to?

policyTypes
     ↓
Ingress / Egress

rules
     ↓
Which traffic is allowed?
```

Example:

```yaml
podSelector:
  matchLabels:
    app: backend
```

This means:

> Apply the policy to Pods labelled `app=backend`.

---

# 4. Important NetworkPolicy Behaviour

NetworkPolicies are **additive allow rules**.

There is no explicit `deny` rule.

A common pattern is:

```text
Default Deny
     ↓
Allow only required traffic
```

For example:

```text
Default deny all
        ↓
Allow Frontend → Backend:8080
        ↓
Allow Backend → Database:3306
```

### Important

A NetworkPolicy only affects Pods selected by the policy.

An empty selector:

```yaml
podSelector: {}
```

selects **all Pods in the policy's namespace**.

---

# 5. CNI and NetworkPolicy

Kubernetes defines the NetworkPolicy API, but **does not itself enforce the traffic rules**.

The network plugin/CNI is responsible for enforcement.

Examples of CNIs that support NetworkPolicy include:

* Calico
* Cilium

Not every CNI provides NetworkPolicy enforcement.

### Important Correction

Do not assume:

```text
Kubernetes
   ↓
NetworkPolicy automatically works
```

Instead:

```text
Kubernetes NetworkPolicy
        ↓
CNI / Network Plugin
        ↓
Enforces traffic rules
```

> **NetworkPolicy = rules**
> **CNI = enforcement**

---

# 6. Check Your CNI

Before troubleshooting a NetworkPolicy, identify the CNI.

For example:

```bash
kubectl get pods -A
```

Look for networking components such as:

```text
calico
cilium
```

On a kind cluster, the default networking setup may not provide NetworkPolicy enforcement, so use a CNI that explicitly supports it for your lab.

---

# 7. Hands-on Lab

We will create:

```text
frontend
backend
database
```

Desired communication:

```text
Frontend ─────→ Backend:8080
Backend ──────→ Database:3306
```

But:

```text
Frontend ──X──→ Database
Other Pods ──X→ Database
```

---

# 8. Step 1 — Deploy the Applications

Create:

```text
frontend
backend
db
```

Verify Pods:

```bash
kubectl get pods -o wide
```

Verify Services:

```bash
kubectl get svc
```

Example:

```text
frontend
backend
db
```

Services provide stable DNS names such as:

```text
backend
db
```

---

# 9. Step 2 — Test Connectivity Before Policy

Before applying restrictions, verify the existing connectivity.

From the frontend Pod:

```bash
kubectl exec -it <frontend-pod> -- \
  curl http://backend:8080
```

From the backend Pod, test the database port:

```bash
kubectl exec -it <backend-pod> -- \
  sh
```

Then:

```bash
nc -vz db 3306
```

If `nc` is unavailable, use another suitable TCP testing tool available in the container.

### Why not `curl` for MySQL?

MySQL speaks the MySQL protocol, not HTTP.

Therefore:

```text
HTTP application → curl
MySQL → TCP connectivity test
```

---

# 10. Step 3 — Create Default-Deny Policy

A common production security pattern is to start with deny-by-default.

### Deny all Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: default
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

Apply:

```bash
kubectl apply -f default-deny-ingress.yaml
```

Now all Pods in the namespace are isolated for **Ingress** unless another policy allows the traffic.

### Deny all Egress

If you also want deny-by-default for outgoing traffic:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: default
spec:
  podSelector: {}
  policyTypes:
    - Egress
```

Apply:

```bash
kubectl apply -f default-deny-egress.yaml
```

### Important

Ingress and Egress isolation are independent.

```text
Ingress deny
    ≠
Egress deny
```

If both directions need restriction, define both.

---

# 11. Step 4 — Allow Frontend → Backend

Suppose the Backend Pod has:

```yaml
labels:
  app: backend
```

and Frontend has:

```yaml
labels:
  app: frontend
```

Create:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend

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

Apply:

```bash
kubectl apply -f allow-frontend-to-backend.yaml
```

### Meaning

```text
Policy applies to:
    backend Pods

Allow:
    frontend Pods
        ↓
    TCP 8080
        ↓
    backend Pods
```

Therefore:

```text
Frontend → Backend:8080    ✅
Other Pod → Backend:8080   ❌
```

---

# 12. Step 5 — Allow Backend → Database

Suppose the database Pod has:

```yaml
labels:
  app: mysql
```

Create:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-db
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: mysql

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 3306
```

Apply:

```bash
kubectl apply -f allow-backend-to-db.yaml
```

Now:

```text
Backend → MySQL:3306    ✅
Frontend → MySQL:3306   ❌
Other Pod → MySQL:3306  ❌
```

---

# 13. Important: NetworkPolicy is Additive

Suppose two policies select the same Backend Pods:

```text
Policy A
Frontend → Backend:8080

Policy B
Monitoring → Backend:8080
```

The result is:

```text
Frontend → Backend    ✅
Monitoring → Backend  ✅
```

The policies do not override each other.

> **Multiple matching NetworkPolicies combine their allowed traffic.**

---

# 14. Verify the Policies

List policies:

```bash
kubectl get networkpolicy
```

Detailed information:

```bash
kubectl describe networkpolicy allow-frontend-to-backend
```

Check labels:

```bash
kubectl get pods --show-labels
```

This is important because NetworkPolicies rely heavily on labels.

---

# 15. Test the Policy

### Test Frontend → Backend

```bash
kubectl exec -it <frontend-pod> -- \
  curl http://backend:8080
```

Expected:

```text
Allowed
```

### Test Frontend → Database

```bash
kubectl exec -it <frontend-pod> -- \
  nc -vz db 3306
```

Expected:

```text
Blocked / timeout
```

### Test Backend → Database

```bash
kubectl exec -it <backend-pod> -- \
  nc -vz db 3306
```

Expected:

```text
Allowed
```

---

# 16. NetworkPolicy Troubleshooting

If traffic is unexpectedly blocked:

### 1. Check the policy

```bash
kubectl get networkpolicy
kubectl describe networkpolicy <policy-name>
```

### 2. Check Pod labels

```bash
kubectl get pods --show-labels
```

Make sure selectors match the actual labels.

### 3. Check namespace

NetworkPolicies are namespace-scoped.

```bash
kubectl get networkpolicy -A
```

A selector without a namespace selector refers to Pods in the **same namespace as the policy**.

### 4. Check the CNI

Make sure the installed network plugin supports NetworkPolicy enforcement.

### 5. Test both directions

Remember:

```text
Ingress → destination Pod
Egress  → source Pod
```

If communication requires both sides to be allowed, check both policies.

---

# 17. Enterprise Pattern

A common production approach is:

```text
                    ┌──────────────┐
                    │  Frontend    │
                    └──────┬───────┘
                           │ :8080
                           ▼
                    ┌──────────────┐
                    │   Backend    │
                    └──────┬───────┘
                           │ :3306
                           ▼
                    ┌──────────────┐
                    │   Database   │
                    └──────────────┘
```

Network policies enforce:

```text
Frontend → Backend     ✅
Backend → Database     ✅

Frontend → Database    ❌
Unrelated Pod → DB     ❌
```

This follows the **least-privilege** principle:

> **Allow only the communication that an application actually needs.**

---

# 18. CKA Decision Flow

When you see a NetworkPolicy question:

```text
1. Which Pods should be protected?
          ↓
2. Check their labels
          ↓
3. podSelector
          ↓
4. Is traffic IN or OUT?
          ↓
5. Ingress / Egress
          ↓
6. Who should communicate?
          ↓
7. from / to
          ↓
8. Which port?
          ↓
9. protocol + port
          ↓
10. Test connectivity
```

---

# 19. CKA Cheat Sheet

### Core concepts

```text
Ingress
  → Traffic INTO selected Pod

Egress
  → Traffic OUT OF selected Pod

podSelector
  → Which Pods the policy applies to

policyTypes
  → Ingress / Egress

NetworkPolicy
  → Allow rules

CNI
  → Enforces the policy
```

### Default deny

```yaml
podSelector: {}
policyTypes:
  - Ingress
```

→ Deny all ingress to all Pods in that namespace.

```yaml
podSelector: {}
policyTypes:
  - Egress
```

→ Deny all egress from all Pods in that namespace.

### Memory Rule

> **NetworkPolicy = Who can talk to whom, on which port, in which direction.**

> **Ingress = IN, Egress = OUT.**

> **NetworkPolicy defines the rule; the CNI enforces it.**
