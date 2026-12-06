# Kubernetes Architecture – Complete Guide

## 1. Fun Part – Why K8s?

Kubernetes is often abbreviated as **K8s**.

Why?

- Kubernetes contains 10 letters.
- We keep the first letter `K` and the last letter `s`.
- We replace the 8 middle letters with the number `8`.

So:

`Kubernetes → K + 8 + s → K8s`

This is similar to:

- Internationalization → i18n
- Localization → l10n

---

# 2. What is a Pod?

A **Pod** is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share:

- **Network:** Containers share the same IP address and network namespace. They can communicate using `localhost`.
- **Storage:** Containers can share volumes.
- **Lifecycle:** Containers run as part of the same Pod.

### Example

Suppose we have an application with two containers:

- Main application container
- Log monitoring sidecar container

Both can run inside the same Pod and share storage and networking.

**Important:**

- One Pod can contain multiple containers.
- Each Pod gets its own IP address.
- Containers inside the same Pod communicate using `localhost`.
- Pods are ephemeral. If a Pod is recreated, it can receive a different IP address.
- In production, we generally manage Pods using Deployments, StatefulSets or DaemonSets instead of creating standalone Pods.

---

# 3. Kubernetes Architecture

Kubernetes follows a distributed architecture with two major parts:

<img width="984" height="676" alt="image" src="https://github.com/user-attachments/assets/1ddb556a-fca3-45f0-bd2d-f8314d35958f" />



1. **Control Plane (Master Node):** Manages and controls the Kubernetes cluster.
2. **Data Plane (Worker Nodes):** Runs application workloads.

### Simple understanding

- Control Plane → Decides what should happen.
- Worker Node → Executes the required workload.

The Control Plane continuously works to maintain the desired state of the cluster.

## Architecture Components

### A. Control Plane (Master Node)

The Control Plane is responsible for:

- Managing the entire cluster.
- Accepting Kubernetes API requests.
- Scheduling Pods on suitable worker nodes.
- Maintaining the desired state.
- Monitoring cluster resources and workload status.

There are five major components.

#### 1. API Server (kube-apiserver)

- It is the main entry point for Kubernetes API requests.
- All Kubernetes components communicate through the API Server.
- It exposes the Kubernetes API.
- It validates and processes incoming requests.
- It communicates with etcd to store and retrieve cluster data.

**Example:**

When we execute:

`kubectl get pods`

The request goes to the API Server, which processes the request and returns the Pod information.

The API Server also handles:

- Authentication – Who are you?
- Authorization – What are you allowed to do?
- Admission Control – Should this request be allowed or modified?

**Remember:** API Server is the central communication point of Kubernetes.

#### 2. etcd

- etcd is a distributed key-value store.
- It stores the Kubernetes cluster's configuration and state.
- It stores information about Pods, Deployments, Services, Secrets, ConfigMaps and other Kubernetes objects.
- It provides consistent storage for cluster data.

**Example:**

Suppose we create a Deployment with 3 replicas.

Kubernetes stores the Deployment configuration and related cluster state in etcd.

If the API Server needs cluster information, it reads that information from etcd.

**Important:**

- etcd is the backing store for Kubernetes cluster state.
- Only the API Server normally communicates directly with etcd.
- etcd is critical for cluster recovery.
- Regular etcd backups are important, especially for self-managed clusters.

#### 3. Scheduler (kube-scheduler)

- The Scheduler decides which worker node should run a newly created Pod.
- It checks available CPU and memory resources.
- It considers node selectors, affinity, anti-affinity, taints and tolerations.
- It selects a suitable node and informs the API Server about the scheduling decision.

**Example:**

Suppose we have three worker nodes:

- Worker-1 → 80% CPU utilization
- Worker-2 → 30% CPU utilization
- Worker-3 → 60% CPU utilization

A new Pod requires 2 CPU cores.

The Scheduler evaluates the available resources and constraints and selects a suitable node.

**Important:** Scheduler does not create containers. It only selects the node where the Pod should run.

#### 4. Controller Manager (kube-controller-manager)

- It runs different Kubernetes controllers.
- Controllers continuously monitor the actual state of the cluster.
- They compare the actual state with the desired state.
- If something is missing, they take action to correct it.

**Example:**

Suppose we create a Deployment with 3 replicas.

Expected state:

- 3 Pods should be running.

Actual state:

- Only 2 Pods are running because one Pod was deleted.

The relevant controllers work to bring the cluster back to the desired state.

Some important controllers:

- **Node Controller:** Monitors node availability.
- **ReplicaSet Controller:** Maintains the required number of Pod replicas.
- **Deployment Controller:** Manages Deployment updates and ReplicaSets.
- **EndpointSlice Controller:** Maintains EndpointSlices for Services.
- **Job Controller:** Manages Job execution.

**Remember:** Controllers continuously work to maintain the desired state.

#### 5. Cloud Controller Manager (CCM)

- It connects Kubernetes with the cloud provider.
- It helps Kubernetes manage cloud infrastructure resources.
- It integrates with cloud-specific APIs.

**Example: AWS**

When we create a Kubernetes Service of type `LoadBalancer`, the cloud integration can provision an external load balancer through the cloud provider.

Other responsibilities can include:

- Node information from the cloud provider.
- Cloud route management.
- Load balancer management.

**Important:**

Cloud Controller Manager is NOT the same as Terraform.

- Terraform → Provisions infrastructure using Infrastructure as Code.
- Cloud Controller Manager → Connects Kubernetes with cloud provider infrastructure for Kubernetes operations.

---

### B. Data Plane (Worker Node)

Worker nodes are responsible for running application workloads.

There are three major components to understand.

#### 1. Kubelet

- Kubelet is the primary agent running on each worker node.
- It communicates with the API Server.
- It receives Pod specifications assigned to its node.
- It works with the container runtime to create and manage containers.
- It continuously checks whether the containers are running properly.
- It reports Pod and node status to the API Server.

**Example:**

Suppose the Scheduler assigns a Pod to Worker-1.

1. API Server stores the Pod assignment.
2. Kubelet on Worker-1 observes the assigned Pod.
3. Kubelet instructs the container runtime to create the containers.
4. Kubelet monitors their status.
5. Kubelet reports the status to the API Server.

**Important:** Kubelet does not directly create containers. It works with the container runtime.

#### 2. Kube-proxy

- Kube-proxy runs on worker nodes in many Kubernetes networking implementations.
- It maintains network rules to enable Service-based communication.
- It helps forward traffic from Kubernetes Services to backend Pods.
- It can provide basic load distribution across available endpoints.

**Example:**

Suppose we have:

- One Kubernetes Service.
- Three backend Pods.

When a request reaches the Service, the networking rules direct it to one of the available backend Pods.

**Important:**

- Kube-proxy is not responsible for creating Pod networking.
- Kube-proxy is not a complete network load balancer.
- It generally uses iptables or IPVS to implement Service networking.
- Some Kubernetes networking solutions use eBPF and replace kube-proxy completely.

**Interview point:** NetworkPolicy enforcement is generally implemented by the CNI network plugin, not by kube-proxy.

#### 3. Container Runtime

- The Container Runtime is responsible for running containers inside Pods.
- It pulls container images.
- It creates and starts containers.
- It stops and manages containers.

Common container runtimes:

- containerd
- CRI-O

**Example:**

When Kubelet receives a Pod specification, it communicates with the container runtime through CRI (Container Runtime Interface).

The runtime pulls the required image and starts the container.

**Important:**

- Docker Engine is not directly used as a Kubernetes runtime by default in modern Kubernetes.
- Docker-built images can still run in Kubernetes because they follow the OCI image format.
- containerd is widely used in production Kubernetes environments.

---

# 4. Additional Important Kubernetes Components

Apart from the main Control Plane and Worker Node components, some other components are important for understanding Kubernetes architecture.

### 1. CNI (Container Network Interface)

- CNI is responsible for configuring Pod networking.
- It provides network connectivity between Pods.
- It helps assign IP addresses to Pods.
- Depending on the plugin, it can also enforce network policies.

Examples:

- Calico
- Cilium
- Flannel
- Amazon VPC CNI

**Example:**

When a new Pod is created, the CNI plugin helps configure its network interface and connectivity.

### 2. CoreDNS

- CoreDNS provides DNS-based service discovery inside Kubernetes.
- It allows Pods to communicate with Services using their DNS names instead of manually remembering IP addresses.

**Example:**

Suppose we have a Service named `backend-service` in the `default` namespace.

Another Pod can access it using:

`http://backend-service`

For another namespace:

`http://backend-service.dev.svc.cluster.local`

### 3. Ingress Controller

- It manages external HTTP/HTTPS access to applications inside the cluster.
- It routes incoming traffic to Kubernetes Services based on hostnames and paths.
- It can provide TLS termination and other routing features.

Examples:

- NGINX Ingress Controller
- Traefik
- HAProxy Ingress

**Important:** Creating an Ingress resource alone does not make it work. An Ingress Controller must be installed and configured.

Also, Kubernetes Gateway API is a modern alternative for managing application traffic.

---

# 5. How Kubernetes Components Work Together

This is one of the most important parts of Kubernetes architecture.

Let's understand what happens when we deploy an application.

### Scenario: Deploy an Nginx application with 3 replicas

We execute:

`kubectl apply -f deployment.yaml`

### Step-by-step execution

**Step 1 – API Server**

- kubectl sends the request to the API Server.
- API Server authenticates and authorizes the request.
- Admission controllers validate or modify the request if required.
- The Deployment configuration is stored in etcd.

**Step 2 – Controller Manager**

- Deployment Controller detects the new Deployment.
- It creates a ReplicaSet.
- ReplicaSet Controller ensures that 3 Pods are requested.

**Step 3 – Scheduler**

- Scheduler detects newly created Pods that do not have a node assigned.
- It checks worker node resources and scheduling constraints.
- It selects suitable worker nodes.

**Step 4 – Kubelet**

- Kubelet on the selected worker nodes observes the Pod assignments.
- It reads the Pod specifications.
- It requests the container runtime to create the containers.

**Step 5 – Container Runtime**

- The runtime pulls the required image if it is not already available.
- It creates and starts the containers.

**Step 6 – CNI Plugin**

- The CNI plugin configures Pod networking.
- It assigns the Pod IP and sets up network connectivity.

**Step 7 – Kubelet**

- Kubelet monitors the container and Pod status.
- It reports the status to the API Server.

**Step 8 – Service Networking**

- We create a Kubernetes Service to expose the application inside the cluster.
- Service networking makes the backend Pods accessible through a stable Service IP and DNS name.
- Kube-proxy or an alternative networking implementation handles the Service traffic forwarding.

**Final Result:**

Our Nginx application runs with 3 replicas, and other applications can access it through its Kubernetes Service.

---

# 6. Practical Understanding – Important Commands

Use these commands during hands-on practice to understand Kubernetes architecture.

### Cluster information

Check cluster information:

`kubectl cluster-info`

Check worker nodes:

`kubectl get nodes -o wide`

Check Kubernetes components and workloads:

`kubectl get pods -A`

### Control Plane components

Check Control Plane Pods (on clusters where they run as static Pods):

`kubectl get pods -n kube-system`

Check etcd:

`kubectl get pods -n kube-system | grep etcd`

Check API Server:

`kubectl get pods -n kube-system | grep kube-apiserver`

Check Scheduler:

`kubectl get pods -n kube-system | grep kube-scheduler`

Check Controller Manager:

`kubectl get pods -n kube-system | grep kube-controller-manager`

Note: These commands are mainly applicable to kubeadm-style clusters. Managed Kubernetes services such as EKS, GKE and AKS manage the Control Plane for you, so you generally cannot inspect its internal Pods directly.

### Worker Node components

Check Kubelet service on a Linux worker node:

`systemctl status kubelet`

Check Kubelet logs:

`journalctl -u kubelet -f`

Check container runtime:

`systemctl status containerd`

Check container runtime information:

`crictl info`

Check kube-proxy Pods:

`kubectl get pods -n kube-system -o wide | grep kube-proxy`

Check CoreDNS:

`kubectl get pods -n kube-system | grep coredns`

Check CNI-related Pods:

`kubectl get pods -n kube-system -o wide`

Note: Actual component names and deployment methods depend on the Kubernetes distribution and networking implementation.

---

# 7. Real-World Troubleshooting Scenarios

For a DevOps/SRE role, understanding troubleshooting is equally important as understanding architecture.

### Scenario 1: Pod is stuck in Pending

Possible reasons:

- Insufficient CPU or memory.
- Node selector does not match any node.
- Taints and tolerations mismatch.
- PVC is not available.

Commands:

`kubectl describe pod <pod-name>`

`kubectl get nodes`

`kubectl describe node <node-name>`

Check the Events section to identify the reason.

### Scenario 2: Pod is stuck in ContainerCreating

Possible reasons:

- Image or container setup issues.
- Volume mounting problems.
- CNI networking issues.
- Container runtime problems.

Commands:

`kubectl describe pod <pod-name>`

`kubectl get events --sort-by=.metadata.creationTimestamp`

Check Kubelet and container runtime logs on the affected node.

### Scenario 3: Pod is in CrashLoopBackOff

Possible reasons:

- Application startup failure.
- Incorrect environment variables.
- Missing configuration.
- Application dependency failure.
- Incorrect startup command.

Commands:

`kubectl logs <pod-name>`

`kubectl logs <pod-name> --previous`

`kubectl describe pod <pod-name>`

### Scenario 4: Pod is Running but application is not accessible

Possible reasons:

- Application is listening on the wrong port.
- Service selector does not match Pod labels.
- Incorrect Service targetPort.
- NetworkPolicy blocking traffic.
- Application process is not healthy.

Commands:

`kubectl get svc`

`kubectl get endpointslice`

`kubectl describe svc <service-name>`

`kubectl get pods --show-labels`

### Scenario 5: Node is NotReady

Possible reasons:

- Kubelet is down.
- Container runtime is not working.
- Node network problems.
- Disk or memory pressure.
- CNI-related issues.

Commands:

`kubectl get nodes`

`kubectl describe node <node-name>`

On the affected node:

`systemctl status kubelet`

`systemctl status containerd`

`journalctl -u kubelet -f`

---

# 8. Interview Questions – Kubernetes Architecture

### Q1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale and monitor containerized applications.

### Q2. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and storage.

### Q3. What is the difference between Control Plane and Worker Node?

- Control Plane manages the cluster and maintains the desired state.
- Worker Nodes execute application workloads.

### Q4. What happens when you execute kubectl apply?

kubectl sends the request to the API Server. The API Server validates the request and stores the desired configuration in etcd. Controllers create the required workload objects, the Scheduler assigns Pods to nodes, and Kubelet works with the container runtime to start containers.

### Q5. What is the role of etcd?

etcd is a distributed key-value store that maintains Kubernetes cluster data and state.

### Q6. Does Scheduler create Pods?

No. Scheduler only selects a suitable worker node for an unscheduled Pod. Kubelet on that node works with the container runtime to start the containers.

### Q7. What is the difference between Kubelet and Kube-proxy?

- Kubelet manages Pods and containers on a worker node.
- Kube-proxy handles Kubernetes Service networking by maintaining network rules in implementations that use it.

### Q8. What happens if a worker node goes down?

The Node Controller detects that the node is unhealthy. After the relevant node-monitoring and eviction periods, Pods managed by controllers such as Deployments can be recreated on healthy nodes, subject to available resources and scheduling constraints.

### Q9. What is the role of Container Runtime?

It pulls images and creates, starts and manages containers. Examples include containerd and CRI-O.

### Q10. What is CNI?

CNI is used to configure networking for containers and Pods. Examples include Calico, Cilium and Flannel.

### Q11. What is the difference between CNI and Kube-proxy?

- CNI provides Pod networking and connectivity.
- Kube-proxy handles Service traffic forwarding in clusters that use it.

### Q12. What is CoreDNS?

CoreDNS provides DNS-based service discovery inside the Kubernetes cluster.

### Q13. What is the role of Cloud Controller Manager?

It integrates Kubernetes with cloud provider APIs to manage cloud-specific resources such as load balancers, routes and node information.

### Q14. Does Kubernetes use Docker as its container runtime?

Modern Kubernetes does not directly use Docker Engine by default. It commonly uses containerd or CRI-O through CRI. However, Docker-built container images are still supported.

### Q15. Is Kube-proxy mandatory?

No. Some networking implementations, such as Cilium with kube-proxy replacement, provide Service networking without kube-proxy.

---

# 9. Quick Revision – Kubernetes Architecture

| Component                | Main Responsibility                     |
| ------------------------ | --------------------------------------- |
| API Server               | Entry point for Kubernetes API requests |
| etcd                     | Stores cluster state and configuration  |
| Scheduler                | Selects a suitable worker node for Pods |
| Controller Manager       | Maintains the desired state             |
| Cloud Controller Manager | Integrates with cloud providers         |
| Kubelet                  | Manages Pods on worker nodes            |
| Kube-proxy               | Handles Service traffic forwarding      |
| Container Runtime        | Runs containers                         |
| CNI                      | Configures Pod networking               |
| CoreDNS                  | Provides internal DNS resolution        |
| Ingress Controller       | Manages external HTTP/HTTPS routing     |

### Remember This Flow

**Control Plane:**

API Server → etcd → Controllers → Scheduler

**Worker Node:**

Kubelet → Container Runtime → Containers inside Pods

**Networking:**

CNI → Pod Networking

CoreDNS → Service Discovery

Kube-proxy / eBPF Dataplane → Service Traffic Forwarding

---

## 10. Final Understanding

**Control Plane = Managing and controlling the cluster.**

**Data Plane = Running and executing application workloads.**

For a DevOps Engineer, understanding Kubernetes architecture means knowing:

1. How a request reaches the API Server.
2. How Kubernetes stores cluster information in etcd.
3. How Controllers maintain the desired state.
4. How the Scheduler selects a worker node.
5. How Kubelet and the container runtime start containers.
6. How CNI provides Pod networking.
7. How Services, DNS and Ingress provide application connectivity.
8. How to troubleshoot issues using kubectl, Linux commands and logs.

