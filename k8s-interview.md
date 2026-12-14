DAY -01


1. Kubernetes (K8s)
Definition: Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, networking, and management of containerized applications.
Why do we need Kubernetes?
Suppose hamare paas 100 Docker containers hain. Manually sabhi containers ko manage karna difficult hoga. Kubernetes ye management automate karta hai.

2. Docker vs Kubernetes
Docker                  	            Kubernetes
Containerization platform	          Container orchestration platform
Containers create aur run karta hai	  Containerized workloads manage karta hai
Images build kar sakta hai	Existing  container images use karta hai
Individual containers manage karta hai	Cluster-level workloads manage karta hai

Control Plane Components
Control Plane Kubernetes cluster ka brain hota hai.

Worker Node Components
Worker node application workloads run karta hai.

kind — Kubernetes in Docker
Kind ek tool hai jo Docker containers ko Kubernetes nodes ke form mein use karta hai.

6. Kubernetes YAML File Structure
Most Kubernetes resource YAML files follow this structure:

Declarative vs Imperative approach
Imperative: Directly command dekar resource create karna.
kubectl create namespace nginx


Declarative: YAML file mein desired state define karna.
kubectl apply -f namespace.yml


Declarative approach production environments aur GitOps workflows mein preferred hai.

7. Namespace
Definition: A Namespace is a logical partition of a Kubernetes cluster used to organize and manage resources independently.

# Create namespace
kubectl apply -f namespace.yml

# List namespaces
kubectl get ns

# Get resources inside namespace
kubectl get all -n nginx

# Get namespace details
kubectl describe ns nginx

# Get pods from all namespaces
kubectl get pods -A

# Delete namespace and its namespaced resources
kubectl delete ns nginx

8. Pod
Definition: A Pod is the smallest deployable unit in Kubernetes that contains one or more containers.
Important properties
- A Pod can contain multiple containers.
- Every Pod has its own IP address.
- Containers inside the same Pod share networking.
- Containers can communicate using localhost.
- Containers can share configured volumes.
- Pods are ephemeral, meaning they can be replaced or deleted.
- Pods are scheduled on nodes

Common Pod errors
Status	Meaning
Pending	Waiting for resources or scheduling
ImagePullBackOff	Unable to pull container image
ErrImagePull	Image download failed
CrashLoopBackOff	Container repeatedly crashes
OOMKilled	Container terminated due to memory shortage
ContainerCreating	Container setup in progress
Terminating	Pod deletion in progress

abels and Selectors
Labels
Labels are key-value pairs attached to Kubernetes resources for identification and grouping.

Selectors
Selectors are used to find and select resources based on their labels.

10. ReplicaSet
Definition: A ReplicaSet ensures that a specified number of matching Pod replicas are maintained.

Suppose tumhe application ke three Pods continuously running chahiye. Agar ek Pod delete ho jata hai, ReplicaSet automatically replacement Pod create karega.

11. Deployment
Definition: A Deployment is a Kubernetes resource that provides declarative management of Pods and ReplicaSets, including scaling, rolling updates and rollback.

13. Rolling Update and Rollback
Rolling Update
Rolling update gradually replaces old Pods with new-version Pods. With proper readiness probes and rollout configuration, it can minimize downtime.