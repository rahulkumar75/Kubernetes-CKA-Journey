# 13 — Namespace-Aware NetworkPolicy

NetworkPolicies can control traffic using:

```text
podSelector
namespaceSelector
podSelector + namespaceSelector
```

The following lab is fully runnable and demonstrates the important CKA namespace-selector patterns.

---

## 13.1 Lab Architecture

We will create:

```text
frontend namespace
    │
    │ HTTP :8080
    ▼
backend namespace
    │
    └── backend Pod
```

We will also create:

```text
other namespace
    └── test Pod
```

Expected behavior:

```text
frontend namespace → backend:8080    ✅
other namespace → backend:8080      ❌
```

---

# 13.2 Complete Lab Manifest

Create one file:

```bash
nano namespace-networkpolicy.yaml
```

Paste the following:

```yaml
# ============================================================
# Namespaces
# ============================================================

apiVersion: v1
kind: Namespace
metadata:
  name: frontend
  labels:
    name: frontend

---
apiVersion: v1
kind: Namespace
metadata:
  name: backend
  labels:
    name: backend

---
apiVersion: v1
kind: Namespace
metadata:
  name: other
  labels:
    name: other


# ============================================================
# Backend Deployment
# ============================================================

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: hashicorp/http-echo:1.0
          args:
            - "-text=Hello from backend"
          ports:
            - containerPort: 8080


# ============================================================
# Backend Service
# ============================================================

---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: backend
spec:
  selector:
    app: backend
  ports:
    - port: 8080
      targetPort: 8080


# ============================================================
# Frontend Test Pod
# ============================================================

---
apiVersion: v1
kind: Pod
metadata:
  name: frontend
  namespace: frontend
  labels:
    app: frontend
spec:
  containers:
    - name: frontend
      image: busybox:1.36
      command:
        - sh
        - -c
        - "sleep 3600"


# ============================================================
# Other Namespace Test Pod
# ============================================================

---
apiVersion: v1
kind: Pod
metadata:
  name: other
  namespace: other
  labels:
    app: test
spec:
  containers:
    - name: other
      image: busybox:1.36
      command:
        - sh
        - -c
        - "sleep 3600"


# ============================================================
# Default Deny Ingress to Backend
# ============================================================

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-backend
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Ingress


# ============================================================
# Allow Frontend Namespace → Backend
# ============================================================

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-namespace
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: frontend
      ports:
        - protocol: TCP
          port: 8080
```

Apply everything:

```bash
kubectl apply -f namespace-networkpolicy.yaml
```

---

# 13.3 Verify Resources

Check namespaces:

```bash
kubectl get namespaces --show-labels
```

Expected:

```text
frontend
backend
other
```

Check Pods:

```bash
kubectl get pods -A
```

Check Service:

```bash
kubectl get svc -n backend
```

Check NetworkPolicies:

```bash
kubectl get networkpolicy -n backend
```

---

# 13.4 Test Before Understanding the Policy

Get the backend Service:

```bash
kubectl get svc -n backend
```

The DNS name is:

```text
backend.backend.svc.cluster.local
```

From the frontend namespace:

```bash
kubectl exec -n frontend frontend -- \
  wget -qO- http://backend.backend.svc.cluster.local:8080
```

Expected:

```text
Hello from backend
```

The request is allowed because:

```text
Source namespace:
    frontend

Destination:
    backend Pod

Port:
    TCP 8080
```

---

# 13.5 Test From Another Namespace

Now test from the `other` namespace:

```bash
kubectl exec -n other other -- \
  wget -qO- --timeout=3 \
  http://backend.backend.svc.cluster.local:8080
```

Expected:

```text
Request fails / timeout
```

Why?

The backend has:

```yaml
default-deny-backend
```

which isolates backend Pods for ingress.

The second policy allows only:

```yaml
namespaceSelector:
  matchLabels:
    name: frontend
```

Therefore:

```text
frontend namespace → backend    ✅
other namespace → backend       ❌
```

---

# 13.6 Test the Policy With Pod + Namespace Selector

Now change the policy so that **only a specific Pod from the frontend namespace** is allowed.

Replace:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        name: frontend
```

with:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        name: frontend
    podSelector:
      matchLabels:
        app: frontend
```

Complete policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-specific-frontend
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: frontend
          podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

Apply:

```bash
kubectl apply -f allow-specific-frontend.yaml
```

Now the rule means:

```text
namespace = frontend
        AND
pod label = app=frontend
```

---

# 13.7 OR vs AND — Runnable Example

This is a common CKA trap.

### AND

```yaml
from:
  - namespaceSelector:
      matchLabels:
        name: frontend
    podSelector:
      matchLabels:
        app: frontend
```

Meaning:

```text
frontend namespace
       AND
app=frontend
```

Only Pods satisfying both conditions are allowed.

---

### OR

```yaml
from:
  - namespaceSelector:
      matchLabels:
        name: frontend

  - podSelector:
      matchLabels:
        app: monitoring
```

Meaning:

```text
frontend namespace
       OR
app=monitoring in backend namespace
```

Each `-` creates a separate rule entry.

---

# 13.8 Important Selector Rule

Remember:

```yaml
from:
  - namespaceSelector: ...
    podSelector: ...
```

means:

```text
AND
```

While:

```yaml
from:
  - namespaceSelector: ...

  - podSelector: ...
```

means:

```text
OR
```

### CKA Memory Rule

> **Same list item = AND**
> **Separate list items = OR**

---

# 13.9 Inspect the Policy

```bash
kubectl describe networkpolicy allow-frontend-namespace -n backend
```

Check:

```text
PodSelector
Policy Types
Ingress
From
Ports
```

Also verify labels:

```bash
kubectl get pods -n frontend --show-labels
kubectl get pods -n backend --show-labels
```

And namespace labels:

```bash
kubectl get namespace --show-labels
```

---

# 13.10 Cleanup

Delete the complete lab:

```bash
kubectl delete -f namespace-networkpolicy.yaml
```

If you created the additional policy separately:

```bash
kubectl delete networkpolicy allow-specific-frontend -n backend
```

---

# 13.11 CKA Pattern

When a question says:

> Allow Pods from namespace `frontend` to access backend Pods on port `8080`.

Think:

```text
1. Policy goes in backend namespace
              ↓
2. Select backend Pods
              ↓
3. Ingress
              ↓
4. namespaceSelector = frontend
              ↓
5. TCP 8080
```

Template:

```yaml
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### Final Memory Rule

> **Destination namespace → where the NetworkPolicy lives.**

> **Destination Pods → `podSelector`.**

> **Source namespace → `namespaceSelector`.**

> **Source Pod → `podSelector` inside the same `from/to` entry.**

> **Same entry = AND; separate entries = OR.**
