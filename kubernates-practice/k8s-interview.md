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


# Kubernetes Day 2 – Practical Revision Notes

## 1. Kubernetes Job

A Job is a Kubernetes resource used to execute a specific task until it completes successfully.

Unlike a Deployment, which continuously runs an application, a Job is designed for finite tasks.

### Use cases
- Database migration
- Data processing
- Database backup
- Batch processing
- One-time script execution

### Job YAML

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: demo-job
  namespace: nginx
spec:
  completions: 1
  parallelism: 1
  template:
    spec:
      containers:
        - name: batch-container
          image: busybox
          command: ["sh", "-c", "echo Hello && sleep 10"]
      restartPolicy: Never
```

### Important fields

| Field | Description |
|---|---|
| completions | Number of successful Pod completions required |
| parallelism | Number of Pods allowed to run simultaneously |
| restartPolicy | Never or OnFailure |
| backoffLimit | Retry limit before marking the Job as failed |
| ttlSecondsAfterFinished | Time before automatic cleanup of a finished Job |

### Important commands

```bash
kubectl apply -f job.yml -n nginx
kubectl get jobs -n nginx
kubectl get pods -n nginx
kubectl describe job demo-job -n nginx
kubectl logs job/demo-job -n nginx
kubectl delete job demo-job -n nginx
```

### Execution flow

Job → Pod → Container → Task Execution → Completion

---

## 2. Kubernetes CronJob

A CronJob is a Kubernetes resource used to execute Jobs automatically at scheduled intervals.

### Use cases

- Scheduled database backups
- Daily report generation
- Periodic data synchronization
- Log cleanup
- Scheduled maintenance tasks

### CronJob YAML

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cron-job
  namespace: nginx
spec:
  schedule: "* * * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup-container
              image: busybox
              command:
                - sh
                - -c
                - |
                  echo "Backup started"
                  cp -r /demo-data/. /backups/ &&
                  echo "Backup complete"
              volumeMounts:
                - name: data-volume
                  mountPath: /demo-data
                - name: backup-volume
                  mountPath: /backups
          restartPolicy: OnFailure
          volumes:
            - name: data-volume
              hostPath:
                path: /demo-data
                type: DirectoryOrCreate
            - name: backup-volume
              hostPath:
                path: /backup
                type: DirectoryOrCreate
```

### Cron expression

```text
*       *       *       *       *
Minute  Hour    Day     Month   Weekday
```

| Expression | Meaning |
|---|---|
| * * * * * | Every minute |
| */5 * * * * | Every five minutes |
| 0 * * * * | Every hour |
| 0 0 * * * | Every midnight |
| 0 2 * * * | Every day at 2 AM |
| 0 9 * * 1 | Every Monday at 9 AM |

### Important fields

- schedule: Defines execution frequency.
- jobTemplate: Defines the Job created by CronJob.
- concurrencyPolicy: Controls overlapping Jobs.
- successfulJobsHistoryLimit: Number of successful Jobs retained.
- failedJobsHistoryLimit: Number of failed Jobs retained.
- suspend: Temporarily stops future scheduled executions.

### Concurrency policies

- Allow: Multiple Jobs can run simultaneously.
- Forbid: Skips a scheduled run if the previous Job is running.
- Replace: Replaces the currently running Job.

### Important commands

```bash
kubectl apply -f cron-job.yml -n nginx
kubectl get cronjobs -n nginx
kubectl get jobs -n nginx
kubectl get pods -n nginx
kubectl describe cronjob cron-job -n nginx
```

Manually trigger a CronJob:

```bash
kubectl create job manual-backup \
  --from=cronjob/cron-job -n nginx
```

### Execution flow

CronJob → Scheduled Job → Pod → Container → Task Completion

Note: This backup example overwrites matching destination files. It does not create versioned backups.

---

## 3. PersistentVolume (PV)

A PersistentVolume is a storage resource in Kubernetes that exists independently of an individual Pod.

Normally, data written to a container's writable filesystem can be lost when the container is replaced. Persistent storage allows applications to retain data beyond the Pod lifecycle.

### Use cases

- Database storage
- Application files
- User-uploaded files
- Backup storage
- Persistent application data

### PV YAML

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
```

### Important fields

| Field | Description |
|---|---|
| capacity | Available storage size |
| accessModes | How storage can be mounted |
| storageClassName | Storage class associated with the volume |
| hostPath | Directory on the Kubernetes node |
| persistentVolumeReclaimPolicy | What happens after the PVC is released |

### Access modes

| Mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read/write access from one node |
| ReadOnlyMany (ROX) | Read-only access from multiple nodes |
| ReadWriteMany (RWX) | Read/write access from multiple nodes |
| ReadWriteOncePod (RWOP) | Read/write access from one Pod, with supported CSI storage |

### Reclaim policies

- Retain: Storage and data are retained for manual recovery.
- Delete: The volume and associated storage are deleted where supported.

### PV lifecycle

Available → Bound → Released

### Commands

```bash
kubectl apply -f pv.yml
kubectl get pv
kubectl describe pv local-pv
kubectl delete pv local-pv
```

Important: PV is a cluster-level resource. It does not belong to a namespace.

---

## 4. PersistentVolumeClaim (PVC)

A PersistentVolumeClaim is a request for persistent storage by an application.

The PVC specifies the required storage capacity, access mode and storage class. Kubernetes binds it to a compatible PV or dynamically provisions storage when supported.

### PVC YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
  namespace: nginx
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
```

### Commands

```bash
kubectl apply -f pvc.yml -n nginx
kubectl get pvc -n nginx
kubectl describe pvc local-pvc -n nginx
kubectl get pv
```

### PVC lifecycle

Pending → Bound

Pending means suitable storage has not yet been bound.

### Difference between PV and PVC

| PersistentVolume | PersistentVolumeClaim |
|---|---|
| Actual storage resource | Request for storage |
| Cluster-level resource | Namespace-level resource |
| Created manually or dynamically | Created for an application's storage needs |
| Defines available capacity | Defines required capacity |
| Provides storage | Claims storage |

### Connect PVC with Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: nginx
spec:
  replicas: 2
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
          image: nginx:latest
          ports:
            - containerPort: 80
          volumeMounts:
            - name: my-volume
              mountPath: /usr/share/nginx/html
      volumes:
        - name: my-volume
          persistentVolumeClaim:
            claimName: local-pvc
```

### Storage flow

Container → volumeMounts → Pod Volume → PVC → PV → Actual Storage

### Important concepts

- volumeMounts defines where storage appears inside the container.
- volumes defines which storage the Pod uses.
- The volume name must match in both sections.
- PVC and Pod must belong to the same namespace.
- A mounted volume can hide existing files at the mount location.
- RWO allows multiple Pods on the same node to access a volume, subject to storage support.
- hostPath is suitable for local practice, not generally for production multi-node storage.
- In Kind, hostPath refers to the Kubernetes node container filesystem, not directly to the EC2 host.

---

## 5. Docker Hub – Build and Publish Docker Image

Docker Hub is a container registry used to store and distribute Docker images.

### Step 1: Create Dockerfile

Example Dockerfile for a Django application:

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

This is a development example. Additional system packages may be required for the MySQL Python driver.

### Step 2: Build Docker image

```bash
docker build -t notes-app:1.0 .
```

### Step 3: Check Docker images

```bash
docker images
```

### Step 4: Login to Docker Hub

```bash
docker login
```

### Step 5: Tag Docker image

```bash
docker tag notes-app:1.0 \
  <dockerhub-username>/notes-app:1.0
```

### Step 6: Push image to Docker Hub

```bash
docker push <dockerhub-username>/notes-app:1.0
```

### Step 7: Pull Docker image

```bash
docker pull <dockerhub-username>/notes-app:1.0
```

### Docker image publishing flow

Source Code → Dockerfile → Docker Build → Docker Image → Docker Tag → Docker Push → Docker Hub

### Important concepts

- Docker build creates an image from a Dockerfile.
- Docker tag assigns another name and version to an image.
- Docker push uploads an image to a registry.
- Docker pull downloads an image.
- Image tags help manage application versions.
- Private Docker Hub repositories require authentication.

---

## 6. Deploy Django Notes App in Kubernetes

### Step 1: Create namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes-app
```

```bash
kubectl apply -f namespace.yml
```

### Step 2: Create Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes-app-dep
  namespace: notes-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: notes-app
  template:
    metadata:
      labels:
        app: notes-app
    spec:
      containers:
        - name: notes-app
          image: <dockerhub-username>/notes-app:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8000
```

Replace the Docker Hub username with your actual username. Database environment variables must also be configured before this Django application can start successfully.

### Step 3: Create Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: notes-app-service
  namespace: notes-app
spec:
  selector:
    app: notes-app
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
```

### Step 4: Apply Kubernetes resources

```bash
kubectl apply -f deployment.yml -n notes-app
kubectl apply -f service.yml -n notes-app
```

### Step 5: Verify resources

```bash
kubectl get all -n notes-app
kubectl get pods -n notes-app
kubectl get deployments -n notes-app
kubectl get svc -n notes-app
```

### Step 6: Access application

```bash
kubectl port-forward service/notes-app-service \
  -n notes-app 8000:8000 --address=0.0.0.0
```

Open in browser:

```text
http://<EC2-PUBLIC-IP>:8000
```

Allow TCP port 8000 in the EC2 Security Group for your IP address only.

### Application deployment flow

Developer → Docker Image → Docker Hub → Kubernetes Deployment → ReplicaSet → Pod → Container

### Application access flow

Browser → EC2 Port → kubectl Port Forward → Selected Pod → Django Application

The Service is used to identify the target Pod and port during port forwarding.

---

## 7. Django Database Configuration in Kubernetes

Applications running in separate Pods generally communicate using Kubernetes Service names.

For example:

```text
Django Pod → MySQL Service → MySQL Pod → Persistent Storage
```

Example environment variables in Django Deployment:

```yaml
env:
  - name: DB_HOST
    value: "mysql-service"
  - name: DB_PORT
    value: "3306"
  - name: DB_NAME
    value: "notes"
  - name: DB_USER
    value: "notes-user"
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-secret
        key: password
```

The actual variable names must match Django settings.py. The MySQL Service, database, user and Secret must already exist.

### ConfigMap vs Secret

- ConfigMap: Stores non-sensitive configuration.
- Secret: Stores sensitive configuration such as passwords and tokens.
- Secrets are not automatically encrypted at rest in every cluster configuration.

---

## 8. Errors Faced During Today's Practice

### Error 1: YAML parsing error

```text
did not find expected key
```

Reason: Incorrect YAML indentation.

Solution: Maintain correct indentation and validate YAML.

```bash
kubectl apply -f deployment.yml --dry-run=client
```

### Error 2: Incorrect restartPolicy

```text
unknown field restartpolicy
```

Reason: Kubernetes field names are case-sensitive.

Correct:

```yaml
restartPolicy: OnFailure
```

### Error 3: Kubernetes API connection refused

```text
The connection to the server localhost:8080 was refused
```

Reason: Running kubectl with sudo may cause kubeconfig access problems.

Solution:

```bash
kubectl get nodes
kubectl config current-context
```

If root access is required:

```bash
sudo kubectl --kubeconfig="$HOME/.kube/config" get nodes
```

### Error 4: Port forwarding connection refused

```text
failed to connect to localhost:8000
```

Reason: The application inside the Pod is not accepting connections on port 8000.

Debugging:

```bash
kubectl get pods -n notes-app
kubectl logs deployment/notes-app-dep -n notes-app
kubectl describe pod <pod-name> -n notes-app
```

### Error 5: Django database HOST missing

```text
AttributeError: 'NoneType' object has no attribute 'startswith'
```

Reason: Django's database HOST configuration is None.

Solution: Verify database environment variables and provide the correct MySQL Service hostname.

### Error 6: Pod not found

```text
pods not found in namespace nginx
```

Reason: The Notes App Pod belongs to the notes-app namespace.

Solution:

```bash
kubectl get pods -A
kubectl get pods -n notes-app
```

---

## 9. Important Kubernetes Debugging Commands

```bash
kubectl get nodes
kubectl get namespaces
kubectl get all -n notes-app
kubectl get pods -A
kubectl get pods -n notes-app -o wide
kubectl describe pod <pod-name> -n notes-app
kubectl logs <pod-name> -n notes-app
kubectl logs <pod-name> -n notes-app --previous
kubectl exec -it <pod-name> -n notes-app -- sh
kubectl get events -n notes-app
kubectl get pv
kubectl get pvc -n nginx
kubectl get jobs -n nginx
kubectl get cronjobs -n nginx
kubectl rollout status deployment/notes-app-dep -n notes-app
kubectl rollout restart deployment/notes-app-dep -n notes-app
```

---

# Kubernetes Day 3 – Practical Revision Notes

## 1. StatefulSet

A StatefulSet manages stateful applications that require stable Pod identities, stable network names and persistent storage. Unlike Deployment Pods, StatefulSet Pods have predictable names such as mysql-stateful-0, mysql-stateful-1 and mysql-stateful-2.

Use cases: MySQL, PostgreSQL, MongoDB, Kafka and ZooKeeper.

### StatefulSet vs Deployment

| Deployment | StatefulSet |
|---|---|
| Typically stateless applications | Stateful applications |
| Generated Pod names | Stable ordinal Pod names |
| No automatic per-replica PVC templates | Supports volumeClaimTemplates |
| No guaranteed scaling order | Ordered scaling by default |
| Interchangeable replicas | Stable replica identities |

### Practical MySQL StatefulSet

Create the namespace first:

```bash
kubectl create namespace mysql
```

Create the Secret and headless Service from the following sections before applying this StatefulSet.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-stateful
  namespace: mysql
spec:
  serviceName: mysql-headless
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: password
            - name: MYSQL_DATABASE
              valueFrom:
                configMapKeyRef:
                  name: mysql-config
                  key: MYSQL_DATABASE
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 1Gi
```

Save as stateful.yml. This example requires a default StorageClass or a matching manually provisioned PV. Check with `kubectl get storageclass`.

Important fields:
- serviceName: governing headless Service name.
- replicas: desired number of Pods.
- template: Pod configuration (singular, not templates).
- volumeClaimTemplates: creates a separate PVC for each replica.
- podManagementPolicy: OrderedReady (default) or Parallel.

```bash
kubectl apply -f stateful.yml
kubectl get statefulsets -n mysql
kubectl get pods -n mysql -o wide
kubectl get pvc -n mysql
kubectl describe statefulset mysql-stateful -n mysql
kubectl logs mysql-stateful-0 -n mysql
kubectl delete pod mysql-stateful-0 -n mysql
```

After Pod deletion, the controller recreates mysql-stateful-0 with its existing PVC. PVCs are retained by default when scaling down or deleting a StatefulSet.

Important: Increasing replicas to three does NOT configure MySQL replication. It creates three independent MySQL instances unless replication is configured separately. One replica is used for this practice example.

## 2. Headless Service

A Headless Service is a Service with clusterIP: None. It does not allocate a virtual ClusterIP. With a selector, DNS returns addresses of eligible backend Pods, enabling direct Pod discovery.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
  namespace: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
```

Save as headless-service.yml.

### DNS names

Assuming the default cluster domain cluster.local:

- Service: mysql-headless.mysql.svc.cluster.local
- Pod 0: mysql-stateful-0.mysql-headless.mysql.svc.cluster.local
- Pod 1 (if created): mysql-stateful-1.mysql-headless.mysql.svc.cluster.local

Pod DNS records normally depend on readiness unless publishNotReadyAddresses is enabled.

| ClusterIP Service | Headless Service |
|---|---|
| Virtual Service IP | No virtual Service IP |
| Service-level traffic distribution | Direct Pod discovery through DNS |
| Common for stateless applications | Common for StatefulSets |

```bash
kubectl apply -f headless-service.yml
kubectl get svc -n mysql
kubectl get endpointslices -n mysql
kubectl run dns-test -n mysql --rm -it --restart=Never --image=busybox:1.36 -- nslookup mysql-headless.mysql.svc.cluster.local
```

## 3. ConfigMap

ConfigMap stores non-sensitive application configuration separately from container images. Examples: database host, port, application mode, configuration files.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
  namespace: mysql
data:
  MYSQL_DATABASE: notes
  DB_HOST: mysql-headless.mysql.svc.cluster.local
  DB_PORT: "3306"
```

Save as configmap.yml.

### Inject individual values

```yaml
env:
  - name: DB_HOST
    valueFrom:
      configMapKeyRef:
        name: mysql-config
        key: DB_HOST
```

### Inject all keys as environment variables

```yaml
envFrom:
  - configMapRef:
      name: mysql-config
```

### Mount as files (Pod spec excerpt)

```yaml
containers:
  - name: app
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
      - name: config-volume
        mountPath: /etc/app-config
        readOnly: true
volumes:
  - name: config-volume
    configMap:
      name: mysql-config
```

```bash
kubectl apply -f configmap.yml
kubectl get configmaps -n mysql
kubectl describe configmap mysql-config -n mysql
kubectl edit configmap mysql-config -n mysql
kubectl rollout restart statefulset/mysql-stateful -n mysql
```

Environment variables do not automatically update in running containers. Mounted ConfigMap files generally update eventually, except subPath mounts; applications may need to reload them. ConfigMaps must be in the same namespace as consuming Pods.

## 4. Secret

A Secret stores sensitive configuration such as passwords, API tokens and credentials. Kubernetes Secret data is base64-encoded, not encrypted by base64. Use RBAC, encryption at rest and restricted access.

### Create Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: mysql
type: Opaque
stringData:
  password: REPLACE_WITH_A_STRONG_PASSWORD
```

Save locally as secret.yml, replace the placeholder and do not commit the real password to GitHub.

- data: expects base64-encoded values.
- stringData: accepts plain text; Kubernetes converts it into data.
- Opaque: general-purpose Secret type.
- kubernetes.io/dockerconfigjson: registry credentials.
- kubernetes.io/tls: TLS certificates and keys.

### Use in a container

```yaml
env:
  - name: MYSQL_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-secret
        key: password
```

```bash
kubectl apply -f secret.yml
kubectl get secrets -n mysql
kubectl describe secret mysql-secret -n mysql
```

Secret values can also be mounted as files. Environment variable changes require container recreation. Updating a MySQL initialization Secret does not automatically change the password in an already initialized database.

| ConfigMap | Secret |
|---|---|
| Non-sensitive configuration | Sensitive configuration |
| Plain configuration values | Base64-encoded data in API representation |
| Hostnames, ports, settings | Passwords, tokens, certificates |

## 5. ResourceQuota

ResourceQuota restricts total resource consumption within a namespace. It prevents one namespace from consuming more than its assigned budget.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: practice-quota
  namespace: nginx
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 512Mi
    limits.cpu: "2"
    limits.memory: 1Gi
    pods: "5"
    persistentvolumeclaims: "3"
    requests.storage: 5Gi
```

Save as resourcequota.yml. This is an illustrative namespace budget, not a measured capacity recommendation for your EC2 instance.

### Requests vs Limits

- CPU request: CPU capacity considered during scheduling.
- Memory request: memory capacity considered during scheduling.
- CPU limit: CPU usage above the limit is generally throttled.
- Memory limit: exceeding it can result in an OOM kill.
- 1000m CPU = 1 CPU; 500m = half a CPU.
- 1024Mi = 1Gi.

### Example container resource configuration

```yaml
resources:
  requests:
    cpu: 100m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi
```

Place resources inside the container definition. These values are examples for a small NGINX container, not MySQL sizing recommendations.

```bash
kubectl apply -f resourcequota.yml
kubectl get resourcequota -n nginx
kubectl describe resourcequota practice-quota -n nginx
kubectl get events -n nginx
```

When CPU/memory quotas require requests and limits, Pods without those fields may be rejected unless defaults are supplied by a LimitRange. Quotas reject new resources that exceed the budget; they do not automatically evict existing Pods.

### ResourceQuota vs LimitRange

ResourceQuota controls aggregate namespace usage. LimitRange controls defaults, minimums and maximums for individual resources such as containers or Pods.

## 6. Complete practice flow

```bash
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
kubectl apply -f headless-service.yml
kubectl apply -f stateful.yml
kubectl get pods,svc,pvc -n mysql
kubectl rollout status statefulset/mysql-stateful -n mysql
kubectl exec -it mysql-stateful-0 -n mysql -- mysql -u root -p
```

Enter the configured password when prompted.

Architecture: ConfigMap + Secret -> MySQL StatefulSet -> Stable Pod -> Dedicated PVC -> PV. Headless Service provides stable DNS discovery.

## 7. Common errors and debugging

- unknown field spec.templates: use spec.template (singular).
- PVC Pending: check StorageClass, PV availability and storage quota.
- CreateContainerConfigError: check Secret/ConfigMap names, keys and namespaces.
- CrashLoopBackOff: inspect logs and previous logs.
- DNS lookup failure: check Service selectors, Pod readiness and EndpointSlices.
- exceeded quota: check namespace usage and requested resources.
- OOMKilled: inspect memory limits and actual application usage.

```bash
kubectl get pods -A
kubectl describe pod mysql-stateful-0 -n mysql
kubectl logs mysql-stateful-0 -n mysql --previous
kubectl get events -n mysql
kubectl get pv
kubectl get pvc -n mysql
kubectl get storageclass
kubectl apply -f stateful.yml --dry-run=client
```

## 8. Interview questions

1. Why StatefulSet? Stable identities, ordered lifecycle by default and per-replica storage.
2. Does StatefulSet automatically replicate databases? No, application-level replication must be configured.
3. What is a headless Service? A Service without a virtual ClusterIP that enables direct endpoint discovery.
4. What happens if a StatefulSet Pod is deleted? It is recreated with its stable identity and existing claim, if retained.
5. What is volumeClaimTemplates? A template for creating individual PVCs for StatefulSet replicas.
6. Why ConfigMap? Separate non-sensitive configuration from application images.
7. Are Secrets encrypted by base64? No.
8. Can ConfigMap changes update environment variables automatically? No, recreate the containers.
9. What is ResourceQuota? A namespace-level aggregate resource budget.
10. What is LimitRange? A policy for individual resource defaults and constraints.
11. What happens when CPU limits are exceeded? CPU usage is generally throttled.
12. What happens when memory limits are exceeded? A container may be OOMKilled.

## Day 3 Summary

StatefulSet = stable identity and persistent storage.
Headless Service = direct Pod discovery and stable DNS.
ConfigMap = non-sensitive configuration.
Secret = sensitive configuration.
ResourceQuota = namespace-level resource budget.

These are practice examples, not a verified production MySQL deployment. Actual storage provisioning, cluster capacity and database credentials must be checked in your environment.


# Kubernetes Day 4 – Practical Revision Notes

## 1. Horizontal Pod Autoscaler (HPA)

Horizontal Pod Autoscaler automatically increases or decreases the number of Pod replicas based on resource utilization or other configured metrics.

### Why HPA?

- Handles increasing application traffic.
- Automatically scales applications.
- Reduces unnecessary resource consumption.
- Improves application availability.

### Execution flow

High Traffic → CPU Utilization Increases → HPA → Increase Pod Replicas

Low Traffic → CPU Utilization Decreases → HPA → Decrease Pod Replicas

### Prerequisites

- Metrics Server for CPU and memory metrics.
- Deployment or another scalable workload.
- CPU requests configured for CPU utilization-based scaling.

### HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
  namespace: nginx
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Resource configuration in Deployment

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

### Important fields

| Field | Description |
|---|---|
| scaleTargetRef | Workload to scale |
| minReplicas | Minimum number of replicas |
| maxReplicas | Maximum number of replicas |
| metrics | Metrics used for scaling |
| averageUtilization | Target utilization relative to resource requests |

### HPA formula

```text
Desired Replicas = ceil(
  Current Replicas × Current Metric / Target Metric
)
```

Example:

```text
Current replicas = 2
Current CPU utilization = 90%
Target CPU utilization = 60%

Desired replicas = ceil(2 × 90 / 60)
                 = 3
```

Actual scaling also considers stabilization, missing metrics and scaling policies.

### Important commands

```bash
kubectl apply -f hpa.yml -n nginx

kubectl get hpa -n nginx

kubectl describe hpa nginx-hpa -n nginx

kubectl top pods -n nginx

kubectl top nodes

kubectl get pods -n nginx -w

kubectl delete hpa nginx-hpa -n nginx
```

Create HPA using a command:

```bash
kubectl autoscale deployment nginx-deployment \
  --cpu-percent=70 --min=1 --max=5 -n nginx
```

---

## 2. Vertical Pod Autoscaler (VPA)

Vertical Pod Autoscaler automatically recommends or adjusts CPU and memory requests for containers based on their resource consumption.

HPA increases the number of Pods, whereas VPA adjusts the resources allocated to Pods.

### Use cases

- Database applications.
- Memory-intensive applications.
- Applications with unpredictable resource requirements.
- Resource optimization.
- Avoiding over-provisioning.

### VPA components

- Recommender: Calculates recommended resource requests.
- Updater: Applies resource changes according to the configured update mode.
- Admission Controller: Sets recommended resources when Pods are created.

### VPA YAML

VPA must be installed separately before applying this resource.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nginx-vpa
  namespace: nginx
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  updatePolicy:
    updateMode: "Off"
  resourcePolicy:
    containerPolicies:
      - containerName: nginx
        minAllowed:
          cpu: "100m"
          memory: "128Mi"
        maxAllowed:
          cpu: "1"
          memory: "512Mi"
        controlledResources:
          - cpu
          - memory
```

### Update modes

| Mode | Description |
|---|---|
| Off | Provides recommendations without applying them |
| Initial | Applies recommendations when Pods are created |
| Recreate | May evict Pods to apply new resource requests |
| InPlaceOrRecreate | Attempts in-place updates when supported, otherwise recreates Pods |

Supported modes depend on the installed VPA and Kubernetes versions.

### Important commands

```bash
kubectl apply -f vpa.yml -n nginx

kubectl get vpa -n nginx

kubectl describe vpa nginx-vpa -n nginx

kubectl delete vpa nginx-vpa -n nginx
```

### HPA vs VPA

| HPA | VPA |
|---|---|
| Horizontal scaling | Vertical scaling |
| Changes Pod count | Changes resource requests |
| Adds or removes replicas | Adjusts CPU and memory |
| Suitable for scalable web applications | Useful for resource optimization |
| Built-in Kubernetes resource | Requires separate installation |

Avoid using HPA and VPA to automatically control the same CPU or memory utilization metrics without a coordinated scaling strategy.

---

## 3. Kubernetes Probes

Probes are health checks used by Kubernetes to determine whether an application is running correctly.

### Types of probes

1. Liveness Probe
2. Readiness Probe
3. Startup Probe

### Liveness Probe

Checks whether the application is alive.

If the liveness probe repeatedly fails, Kubernetes restarts the container.

### Readiness Probe

Checks whether the application is ready to receive traffic.

If the readiness probe fails, the Pod is marked NotReady and normally stops receiving Service traffic.

The container is not restarted just because readiness fails.

### Startup Probe

Checks whether the application has successfully started.

Useful for applications that require a long initialization time.

Liveness and readiness probes are disabled until the startup probe succeeds.

### Probes YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-probe-deployment
  namespace: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-probe
  template:
    metadata:
      labels:
        app: nginx-probe
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80

          startupProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 30

          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 5
            failureThreshold: 3
```

### Probe mechanisms

| Mechanism | Description |
|---|---|
| httpGet | Sends an HTTP request |
| tcpSocket | Checks TCP connectivity |
| exec | Executes a command inside the container |
| grpc | Performs a gRPC health check |

### Important fields

| Field | Description |
|---|---|
| initialDelaySeconds | Delay before starting the probe |
| periodSeconds | Interval between health checks |
| timeoutSeconds | Maximum time allowed for a check |
| failureThreshold | Consecutive failures required |
| successThreshold | Consecutive successes required |

### Difference between probes

| Probe | Purpose | Failure action |
|---|---|---|
| Liveness | Is application alive? | Restart container |
| Readiness | Can application accept traffic? | Mark Pod NotReady |
| Startup | Has application started? | Restart container after failure threshold |

### Commands

```bash
kubectl apply -f probes.yml -n nginx

kubectl get pods -n nginx

kubectl describe pod <pod-name> -n nginx

kubectl get events -n nginx

kubectl logs <pod-name> -n nginx --previous
```

---

## 4. Taints and Tolerations

Taints and tolerations control which Pods are allowed to run on particular Kubernetes nodes.

### Taint

A taint is applied to a node to repel Pods that do not have a matching toleration.

### Toleration

A toleration is applied to a Pod to allow it to be scheduled on a node with a matching taint.

A toleration permits scheduling but does not guarantee that the Pod will run on that node.

### Use cases

- Dedicated database nodes.
- GPU nodes.
- Production-specific nodes.
- Isolating special workloads.
- Node maintenance.

### Check available nodes

```bash
kubectl get nodes
```

### Apply taint

```bash
kubectl taint nodes <worker-node> \
  dedicated=database:NoSchedule
```

### Taint effects

| Effect | Description |
|---|---|
| NoSchedule | New Pods without matching toleration cannot be scheduled |
| PreferNoSchedule | Scheduler tries to avoid placing unmatched Pods |
| NoExecute | Unmatched Pods are prevented from scheduling and existing unmatched Pods may be evicted |

### Toleration YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-pod
  namespace: nginx
spec:
  containers:
    - name: nginx
      image: nginx:latest
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "database"
      effect: "NoSchedule"
```

### Toleration operators

- Equal: Key and value must match.
- Exists: Only the specified key needs to match, regardless of value.

### Important commands

```bash
kubectl describe node <worker-node>

kubectl apply -f toleration.yml -n nginx

kubectl get pods -n nginx -o wide
```

Remove taint:

```bash
kubectl taint nodes <worker-node> \
  dedicated=database:NoSchedule-
```

### Execution flow

Node Taint → Scheduler Checks Pod Tolerations → Matching Pod Allowed → Unmatched Pod Restricted

---

## 5. KEDA – Kubernetes Event-Driven Autoscaling

KEDA stands for Kubernetes Event-Driven Autoscaling.

It automatically scales Kubernetes workloads based on external events and application metrics.

Unlike traditional CPU-based autoscaling, KEDA can scale applications based on queue length, messages, scheduled events and other external signals.

### Use cases

- Kafka consumers.
- RabbitMQ workers.
- Background processing.
- Redis queues.
- AWS SQS message processing.
- Scheduled workload scaling.

### KEDA components

- KEDA Operator: Manages scaling resources.
- Metrics Adapter: Exposes external metrics to Kubernetes.
- Scaler: Retrieves metrics from an event source.
- ScaledObject: Defines scaling configuration for a workload.
- ScaledJob: Creates Jobs based on events.

### Execution flow

Event Source → KEDA Scaler → External Metrics → HPA → Pod Scaling

KEDA also manages activation and scaling to zero where supported.

### Install KEDA using Helm

```bash
helm repo add kedacore https://kedacore.github.io/charts

helm repo update

helm install keda kedacore/keda \
  --namespace keda --create-namespace
```

Verify installation:

```bash
kubectl get pods -n keda

kubectl get crd | grep keda
```

### KEDA ScaledObject YAML

Example using the cron scaler:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: nginx-scaler
  namespace: nginx
spec:
  scaleTargetRef:
    name: nginx-deployment

  minReplicaCount: 0
  maxReplicaCount: 5

  pollingInterval: 30
  cooldownPeriod: 60

  triggers:
    - type: cron
      metadata:
        timezone: Asia/Kolkata
        start: "0 9 * * *"
        end: "0 18 * * *"
        desiredReplicas: "3"
```

This example maintains three replicas during the scheduled window and can scale down to zero outside it.

### Important fields

| Field | Description |
|---|---|
| scaleTargetRef | Deployment or workload to scale |
| minReplicaCount | Minimum number of replicas |
| maxReplicaCount | Maximum number of replicas |
| pollingInterval | Interval for checking triggers |
| cooldownPeriod | Wait time before scaling to zero |
| triggers | Event source and scaling conditions |

### Important commands

```bash
kubectl apply -f scaledobject.yml -n nginx

kubectl get scaledobject -n nginx

kubectl describe scaledobject nginx-scaler -n nginx

kubectl get hpa -n nginx

kubectl get pods -n nginx -w

kubectl logs deployment/keda-operator -n keda
```

### HPA vs VPA vs KEDA

| HPA | VPA | KEDA |
|---|---|---|
| Scales replicas | Adjusts resource requests | Scales based on events |
| CPU, memory, custom metrics | CPU and memory consumption | Queues, Kafka, cron and external metrics |
| Usually maintains at least one replica | Does not manage replica count | Supports scaling to zero |
| Built-in resource | External component | External component |

Do not create an independent HPA and a KEDA ScaledObject targeting the same Deployment without explicitly coordinating their ownership.

---

## 6. Node Affinity

Node Affinity controls which nodes a Pod should be scheduled on based on node labels.

It provides more flexible scheduling rules than nodeSelector.

### Use cases

- Scheduling database workloads on storage nodes.
- Scheduling GPU workloads on GPU nodes.
- Separating production and development workloads.
- Scheduling applications in specific availability zones.

### Add labels to nodes

```bash
kubectl get nodes

kubectl label nodes <worker-node> disktype=ssd

kubectl get nodes --show-labels
```

### Types of Node Affinity

**requiredDuringSchedulingIgnoredDuringExecution**

Hard rule: The Pod must be scheduled on a node that satisfies the condition.

**preferredDuringSchedulingIgnoredDuringExecution**

Soft rule: The scheduler prefers matching nodes but can use other suitable nodes.

IgnoredDuringExecution means changing a node label after scheduling does not automatically evict the Pod.

### Node Affinity YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
  namespace: nginx
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd

  containers:
    - name: nginx
      image: nginx:latest
```

### Preferred Node Affinity

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
            - key: disktype
              operator: In
              values:
                - ssd
```

### Node Affinity operators

- In
- NotIn
- Exists
- DoesNotExist
- Gt
- Lt

### Important commands

```bash
kubectl apply -f affinity.yml -n nginx

kubectl get pods -n nginx -o wide

kubectl describe pod affinity-pod -n nginx
```

Remove node label:

```bash
kubectl label nodes <worker-node> disktype-
```

### Taints vs Node Affinity

| Taints and Tolerations | Node Affinity |
|---|---|
| Repels unwanted Pods | Attracts or restricts Pods |
| Taint applied to node | Affinity applied to Pod |
| Toleration permits scheduling | Affinity selects suitable nodes |
| Useful for node isolation | Useful for workload placement |

Both can be used together to dedicate nodes to specific workloads.

---

## 7. Kubernetes Cluster Administrator

A Kubernetes Cluster Administrator is responsible for managing, maintaining, securing and monitoring the Kubernetes cluster.

### Responsibilities

- Cluster installation and configuration.
- Control plane and worker node management.
- Application deployment.
- Resource management.
- Networking and storage configuration.
- Authentication and authorization.
- Cluster monitoring and logging.
- Cluster upgrades.
- Backup and disaster recovery.
- Troubleshooting application and infrastructure issues.

### Kubernetes control plane components

| Component | Responsibility |
|---|---|
| kube-apiserver | Handles Kubernetes API requests |
| etcd | Stores cluster state |
| kube-scheduler | Selects nodes for Pods |
| kube-controller-manager | Runs reconciliation controllers |
| cloud-controller-manager | Integrates with cloud infrastructure when configured |

### Worker node components

| Component | Responsibility |
|---|---|
| kubelet | Manages Pods on the node |
| kube-proxy | Implements Service networking in standard configurations |
| Container Runtime | Runs containers |
| CNI Plugin | Provides Pod networking |

### Cluster administration commands

```bash
kubectl cluster-info

kubectl get nodes

kubectl get nodes -o wide

kubectl describe node <node-name>

kubectl get namespaces

kubectl get pods -A

kubectl get events -A

kubectl top nodes

kubectl top pods -A

kubectl config current-context

kubectl config get-contexts

kubectl api-resources
```

### Node maintenance

Mark a node unschedulable:

```bash
kubectl cordon <node-name>
```

Evict eligible workloads for maintenance:

```bash
kubectl drain <node-name> --ignore-daemonsets
```

Allow scheduling again:

```bash
kubectl uncordon <node-name>
```

### Difference between cordon and drain

- Cordon: Prevents new Pods from scheduling on the node.
- Drain: Marks the node unschedulable and evicts eligible existing workloads.

Drain can disrupt applications and may be blocked by PodDisruptionBudgets or local storage. Use a practice cluster and verify workloads before executing it.

---

## 8. RBAC – Role-Based Access Control

RBAC is a Kubernetes authorization mechanism used to control access to Kubernetes API resources.

It determines which users, groups or ServiceAccounts can perform specific operations.

### Authentication vs Authorization

- Authentication: Who are you?
- Authorization: What are you allowed to do?
- Admission Control: Should this authenticated and authorized request be accepted or modified?

### RBAC components

| Component | Purpose |
|---|---|
| ServiceAccount | Provides an identity to workloads |
| Role | Defines permissions within a namespace |
| ClusterRole | Defines permissions that can be used at cluster or namespace scope |
| RoleBinding | Assigns permissions within a namespace |
| ClusterRoleBinding | Assigns ClusterRole permissions cluster-wide |

### RBAC execution flow

User or ServiceAccount → API Server → Authentication → RBAC Authorization → Admission Control → Resource Operation

### Step 1: Create ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nginx-sa
  namespace: nginx
```

A ServiceAccount provides an identity to applications running inside Kubernetes.

```bash
kubectl apply -f service-account.yml

kubectl get serviceaccounts -n nginx
```

### Step 2: Create Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: nginx
rules:
  - apiGroups:
      - ""
    resources:
      - pods
    verbs:
      - get
      - list
      - watch
```

This Role allows reading Pods but does not allow creating or deleting them.

### Important RBAC verbs

| Verb | Purpose |
|---|---|
| get | Read a specific resource |
| list | List resources |
| watch | Observe resource changes |
| create | Create resources |
| update | Update resources |
| patch | Partially update resources |
| delete | Delete resources |

### Step 3: Create RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: nginx
subjects:
  - kind: ServiceAccount
    name: nginx-sa
    namespace: nginx
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

RoleBinding connects the ServiceAccount with the permissions defined in the Role.

### Step 4: Attach ServiceAccount to Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rbac-pod
  namespace: nginx
spec:
  serviceAccountName: nginx-sa
  containers:
    - name: nginx
      image: nginx:latest
```

For a Deployment, serviceAccountName is placed inside template.spec.

### Step 5: Apply RBAC resources

```bash
kubectl apply -f service-account.yml

kubectl apply -f role.yml

kubectl apply -f role-binding.yml

kubectl apply -f pod.yml
```

### Step 6: Verify permissions

Check whether ServiceAccount can list Pods:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:nginx:nginx-sa \
  -n nginx
```

Expected output:

```text
yes
```

Check whether ServiceAccount can delete Pods:

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:nginx:nginx-sa \
  -n nginx
```

Expected output:

```text
no
```

These commands require impersonation permission. The expected results assume no additional RBAC bindings grant those permissions.

### ClusterRole YAML

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups:
      - ""
    resources:
      - nodes
    verbs:
      - get
      - list
      - watch
```

### ClusterRoleBinding YAML

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-reader-binding
subjects:
  - kind: ServiceAccount
    name: nginx-sa
    namespace: nginx
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: node-reader
```

This grants the ServiceAccount permission to read cluster-level Node resources.

### Role vs ClusterRole

| Role | ClusterRole |
|---|---|
| Namespace-level resource | Cluster-level resource |
| Permissions for namespaced resources | Can define permissions for namespaced and cluster-level resources |
| Used with RoleBinding | Used with RoleBinding or ClusterRoleBinding |

### RoleBinding vs ClusterRoleBinding

| RoleBinding | ClusterRoleBinding |
|---|---|
| Grants permissions within one namespace | Grants permissions cluster-wide |
| References Role or ClusterRole | References ClusterRole |
| Namespace-level resource | Cluster-level resource |

### Important RBAC commands

```bash
kubectl get sa -n nginx

kubectl get roles -n nginx

kubectl get rolebindings -n nginx

kubectl get clusterroles

kubectl get clusterrolebindings

kubectl describe role pod-reader -n nginx

kubectl describe rolebinding pod-reader-binding -n nginx

kubectl auth can-i --list -n nginx
```

### RBAC best practices

- Follow the principle of least privilege.
- Create separate ServiceAccounts for different applications.
- Avoid unnecessary cluster-admin permissions.
- Avoid wildcard permissions unless required.
- Use namespace-level permissions whenever possible.
- Disable automatic ServiceAccount token mounting for workloads that do not need Kubernetes API access.
- Regularly review permissions.

---

## 9. Common Errors and Troubleshooting

### Error 1: HPA shows unknown metrics

```text
TARGETS: <unknown>/70%
```

Possible reasons:

- Metrics Server is not installed or working.
- CPU requests are missing.
- Metrics are not available yet.

Commands:

```bash
kubectl top nodes

kubectl top pods -n nginx

kubectl describe hpa nginx-hpa -n nginx

kubectl get apiservice v1beta1.metrics.k8s.io
```

### Error 2: VPA or KEDA resource not recognized

```text
no matches for kind
```

Reason: Required Custom Resource Definitions or controllers are not installed.

```bash
kubectl get crd
```

### Error 3: Pod stuck in Pending state

Possible reasons:

- Node affinity conditions do not match.
- Node taint is not tolerated.
- Insufficient CPU or memory.
- Storage is unavailable.

```bash
kubectl describe pod <pod-name> -n nginx

kubectl get nodes --show-labels

kubectl get events -n nginx
```

### Error 4: Container restarting repeatedly

Possible reasons:

- Liveness probe failure.
- Startup probe failure.
- Application crash.
- Memory limit exceeded.

```bash
kubectl describe pod <pod-name> -n nginx

kubectl logs <pod-name> -n nginx --previous
```

### Error 5: RBAC Forbidden

```text
Error from server (Forbidden)
```

Reason: User or ServiceAccount does not have the required permissions.

```bash
kubectl auth can-i get pods -n nginx

kubectl get rolebindings -n nginx
```

---

## 10. Important Interview Questions

**Q1. What is HPA?**

HPA automatically scales the number of workload replicas based on configured metrics.

**Q2. What is VPA?**

VPA recommends or adjusts CPU and memory requests based on application resource consumption.

**Q3. What is the difference between horizontal and vertical scaling?**

Horizontal scaling changes the number of instances. Vertical scaling changes the resources allocated to instances.

**Q4. What is Metrics Server?**

Metrics Server collects resource usage metrics from kubelets and exposes them through the Kubernetes Metrics API.

**Q5. What is the difference between liveness and readiness probes?**

Liveness checks whether a container should be restarted. Readiness checks whether a Pod should receive traffic.

**Q6. Why is Startup Probe required?**

It protects slow-starting applications from premature liveness failures during initialization.

**Q7. What is a taint?**

A node-level scheduling restriction that repels Pods without matching tolerations.

**Q8. Does toleration guarantee scheduling on a tainted node?**

No. It only permits scheduling. Other scheduling requirements must also be satisfied.

**Q9. What is Node Affinity?**

A scheduling mechanism that selects or prefers nodes based on their labels.

**Q10. What is KEDA?**

An event-driven autoscaling component for Kubernetes workloads.

**Q11. Can KEDA scale Pods to zero?**

Yes, for supported trigger configurations.

**Q12. What is RBAC?**

Role-Based Access Control is an authorization mechanism that manages Kubernetes API permissions.

**Q13. What is a ServiceAccount?**

A Kubernetes identity used by workloads and other automated processes.

**Q14. What is the difference between Role and ClusterRole?**

Role is namespace-scoped, while ClusterRole is cluster-scoped and can define permissions for both namespaced and cluster-level resources.

**Q15. What is the purpose of RoleBinding?**

It grants permissions defined in a Role or ClusterRole to users, groups or ServiceAccounts within a namespace.

**Q16. What is the difference between cordon and drain?**

Cordon prevents new scheduling. Drain additionally evicts eligible existing workloads.

**Q17. What is the principle of least privilege?**

Granting only the minimum permissions required to perform a task.

---

## 11. Day 4 Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| HPA | Increase or decrease Pod count |
| VPA | Adjust CPU and memory requests |
| Liveness Probe | Restart unhealthy container |
| Readiness Probe | Control application traffic |
| Startup Probe | Protect slow application startup |
| Taint | Repel Pods |
| Toleration | Permit scheduling on tainted nodes |
| Node Affinity | Select nodes using labels |
| KEDA | Event-driven autoscaling |
| ServiceAccount | Workload identity |
| Role | Define namespace permissions |
| RoleBinding | Assign namespace permissions |
| ClusterRole | Define reusable or cluster-level permissions |
| ClusterRoleBinding | Grant permissions cluster-wide |
| Cordon | Stop new scheduling |
| Drain | Evict eligible workloads |
| Uncordon | Enable scheduling |

---

## Day 4 Summary

Today I practiced advanced Kubernetes concepts including Horizontal Pod Autoscaling, Vertical Pod Autoscaling, application health probes, Taints and Tolerations, KEDA, Node Affinity, Cluster Administration and RBAC.

I learned how Kubernetes automatically scales applications, monitors container health, schedules workloads on specific nodes and manages application permissions using ServiceAccounts, Roles and RoleBindings.

These concepts are important for building scalable, reliable, secure and production-ready Kubernetes applications.

### Practice Notes

- Metrics Server, VPA and KEDA require appropriate installation and configuration.
- HPA, VPA and KEDA examples should be practiced separately to avoid conflicting scaling controllers.
- The YAML examples use the nginx namespace and existing nginx-deployment where applicable.
- Replace node names with actual Kind worker node names.
- These are reference configurations and have not been executed against the running cluster.

# Kubernetes Day 5 – Practical Revision Notes

## 1. CRD – Custom Resource Definition

Custom Resource Definition (CRD) is a Kubernetes feature that allows users to extend the Kubernetes API by creating their own resource types.

Kubernetes provides built-in resources such as Pods, Deployments, Services, Jobs and ConfigMaps. Using CRDs, we can introduce additional resources according to application requirements.

### Examples of custom resources

- ScaledObject – KEDA
- VerticalPodAutoscaler – VPA
- VirtualService – Istio
- DestinationRule – Istio
- Certificate – cert-manager
- Prometheus – Prometheus Operator

### Important concepts

| Concept | Description |
|---|---|
| CRD | Defines a new resource type |
| CR (Custom Resource) | Instance of a custom resource type |
| Custom Controller | Watches custom resources and performs operations |
| Operator | Uses controllers and domain-specific knowledge to automate application management |

### CRD execution flow

CRD → Kubernetes API Extended → Custom Resource Created → Controller Watches Resource → Desired State Reconciled

### Create a Custom Resource Definition

File: crd.yml

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: websites.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: websites
    singular: website
    kind: Website
    shortNames:
      - web
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                domain:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
              required:
                - domain
                - replicas
```

### Create Custom Resource

File: website.yml

```yaml
apiVersion: example.com/v1
kind: Website
metadata:
  name: my-website
  namespace: nginx
spec:
  domain: example.com
  replicas: 2
```

### Important commands

```bash
kubectl apply -f crd.yml

kubectl get crd

kubectl describe crd websites.example.com

kubectl apply -f website.yml

kubectl get websites -n nginx

kubectl get web -n nginx

kubectl describe website my-website -n nginx

kubectl api-resources
```

### Important fields

| Field | Description |
|---|---|
| group | API group of custom resource |
| scope | Namespaced or Cluster |
| names | Resource naming configuration |
| versions | Supported API versions |
| served | Whether the API version is available |
| storage | Version used for storing resources |
| schema | Defines and validates resource structure |

### Important point

Creating a CRD does not automatically create Pods, Deployments or Services.

A custom controller must be implemented to watch the custom resource and perform the required operations.

Deleting a CRD also deletes its associated custom resource objects. Be careful when deleting CRDs.

---

## 2. Kubernetes Debugging and Troubleshooting

Troubleshooting is the process of identifying and resolving problems related to Kubernetes applications, containers, networking, storage, scheduling and cluster infrastructure.

### Troubleshooting approach

Check Resource Status → Describe Resource → Check Events → Check Logs → Inspect Container → Analyze Resource Usage → Identify Root Cause → Apply Fix → Verify

### 2.1 Check cluster status

```bash
kubectl cluster-info

kubectl get nodes

kubectl get nodes -o wide

kubectl describe node <node-name>

kubectl get namespaces

kubectl get pods -A

kubectl get events -A
```

### 2.2 Check application resources

```bash
kubectl get all -n nginx

kubectl get pods -n nginx

kubectl get pods -n nginx -o wide

kubectl get deployments -n nginx

kubectl get replicasets -n nginx

kubectl get services -n nginx

kubectl get endpointslices -n nginx

kubectl get pvc -n nginx
```

### 2.3 Describe resources

The describe command provides detailed information about a Kubernetes resource, including configuration, conditions and recent events.

```bash
kubectl describe pod <pod-name> -n nginx

kubectl describe deployment nginx-deployment -n nginx

kubectl describe service nginx-service -n nginx

kubectl describe node <node-name>

kubectl describe pvc local-pvc -n nginx
```

### 2.4 Kubernetes Logs

Logs help identify application-level problems.

View container logs:

```bash
kubectl logs <pod-name> -n nginx
```

Live logs:

```bash
kubectl logs -f <pod-name> -n nginx
```

Previous container logs:

```bash
kubectl logs <pod-name> --previous -n nginx
```

Logs from a specific container:

```bash
kubectl logs <pod-name> -c nginx -n nginx
```

Logs from all containers in a Pod:

```bash
kubectl logs <pod-name> --all-containers=true -n nginx
```

Last 50 lines:

```bash
kubectl logs <pod-name> --tail=50 -n nginx
```

Logs from the last 10 minutes:

```bash
kubectl logs <pod-name> --since=10m -n nginx
```

Deployment logs:

```bash
kubectl logs deployment/nginx-deployment -n nginx
```

Logs from Pods matching a label:

```bash
kubectl logs -l app=nginx --all-containers=true -n nginx
```

### 2.5 Debug using kubectl exec

Used to execute commands inside a running container.

```bash
kubectl exec -it <pod-name> -n nginx -- sh
```

Execute commands directly:

```bash
kubectl exec <pod-name> -n nginx -- ls

kubectl exec <pod-name> -n nginx -- printenv

kubectl exec <pod-name> -n nginx -- cat /etc/resolv.conf
```

For a specific container:

```bash
kubectl exec -it <pod-name> -c nginx -n nginx -- sh
```

Useful Linux debugging commands:

```bash
ps aux
ls -la
df -h
du -sh /var/log
free -h
top
ss -lntp
curl localhost:80
```

These commands require the corresponding utilities to be installed inside the container.

Avoid sharing printenv output publicly because it may contain credentials.

### 2.6 Debug using kubectl debug

Some container images do not contain a shell or debugging tools.

kubectl debug allows us to attach an ephemeral debugging container to an existing Pod.

```bash
kubectl debug -it <pod-name> \
  --image=busybox:1.36 \
  --target=nginx \
  -n nginx -- sh
```

Debug using a networking image:

```bash
kubectl debug -it <pod-name> \
  --image=nicolaka/netshoot \
  -n nginx -- bash
```

Useful networking commands:

```bash
curl
nslookup
dig
ping
traceroute
ss
ip addr
```

Ephemeral containers require appropriate Kubernetes permissions and runtime support.

### Node debugging

```bash
kubectl debug node/<node-name> \
  -it --image=ubuntu -- bash
```

The node filesystem is normally mounted at /host inside the debugging Pod.

Node debugging requires elevated permissions and should be performed carefully.

### 2.7 Resource Usage Analysis

Metrics Server provides CPU and memory usage metrics for Pods and nodes.

```bash
kubectl top nodes

kubectl top pods -n nginx

kubectl top pods -A

kubectl top pods -n nginx --containers

kubectl top pods -n nginx --sort-by=cpu

kubectl top pods -n nginx --sort-by=memory
```

### CPU units

```text
1000m = 1 CPU
500m  = 0.5 CPU
100m  = 0.1 CPU
```

### Memory units

```text
1024Mi = 1Gi
512Mi  = 0.5Gi
```

### Resource requests and limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- Requests: Used by the scheduler to determine resource requirements.
- Limits: Restrict container resource consumption.
- CPU limit exceeded: CPU throttling may occur.
- Memory limit exceeded: Container may be terminated with OOMKilled.

### Kubernetes QoS classes

| Class | Description |
|---|---|
| Guaranteed | All containers have CPU and memory requests equal to their limits |
| Burstable | At least one resource request or limit exists, but Guaranteed conditions are not satisfied |
| BestEffort | No CPU or memory requests or limits are configured |

Check QoS class:

```bash
kubectl get pod <pod-name> -n nginx \
  -o jsonpath='{.status.qosClass}'
```

### 2.8 Common Kubernetes errors

#### CrashLoopBackOff

The container repeatedly crashes and Kubernetes delays subsequent restart attempts.

Possible reasons:

- Incorrect startup command.
- Application exception.
- Database connection failure.
- Missing environment variables.
- Failed liveness probe.

Debug:

```bash
kubectl describe pod <pod-name> -n nginx

kubectl logs <pod-name> -n nginx --previous
```

#### ImagePullBackOff

Kubernetes cannot pull the container image.

Possible reasons:

- Incorrect image name.
- Incorrect image tag.
- Private registry authentication failure.
- Network connectivity issue.

Debug:

```bash
kubectl describe pod <pod-name> -n nginx
```

#### Pending

Pod is waiting to be scheduled or initialized.

Possible reasons:

- Insufficient CPU or memory.
- Unbound PVC.
- Node affinity mismatch.
- Untolerated node taint.

Debug:

```bash
kubectl describe pod <pod-name> -n nginx

kubectl get events -n nginx

kubectl get pvc -n nginx
```

#### OOMKilled

The container was terminated because of an out-of-memory condition.

Debug:

```bash
kubectl describe pod <pod-name> -n nginx

kubectl top pods -n nginx
```

Analyze memory consumption and optimize the application or adjust resource limits.

#### CreateContainerConfigError

Possible reasons:

- Missing ConfigMap.
- Missing Secret.
- Incorrect Secret key.
- Invalid container configuration.

```bash
kubectl describe pod <pod-name> -n nginx

kubectl get configmaps -n nginx

kubectl get secrets -n nginx
```

#### Service connection refused

Possible reasons:

- Application not listening on targetPort.
- Incorrect Service selector.
- Application startup failure.
- Incorrect container configuration.

```bash
kubectl get svc -n nginx

kubectl get endpointslices -n nginx

kubectl get pods -n nginx --show-labels

kubectl logs <pod-name> -n nginx
```

### 2.9 DNS and networking debugging

Create a temporary debugging Pod:

```bash
kubectl run debug-pod \
  --image=busybox:1.36 \
  --restart=Never \
  -it --rm -n nginx -- sh
```

Inside the Pod:

```bash
nslookup nginx-service

nslookup nginx-service.nginx.svc.cluster.local

wget -O- http://nginx-service
```

Check CoreDNS:

```bash
kubectl get pods -n kube-system

kubectl logs deployment/coredns -n kube-system
```

### 2.10 Deployment troubleshooting and rollback

```bash
kubectl rollout status deployment/nginx-deployment -n nginx

kubectl rollout history deployment/nginx-deployment -n nginx

kubectl rollout restart deployment/nginx-deployment -n nginx

kubectl rollout undo deployment/nginx-deployment -n nginx
```

Rollback to a particular revision:

```bash
kubectl rollout undo deployment/nginx-deployment \
  --to-revision=2 -n nginx
```

---

## 3. Helm – Kubernetes Package Manager

Helm is a package manager for Kubernetes that simplifies application installation, configuration, upgrades and management.

Instead of manually maintaining multiple Kubernetes YAML files, Helm packages related resources into reusable charts.

### Why Helm?

- Simplifies Kubernetes deployments.
- Reuses Kubernetes configurations.
- Supports environment-specific values.
- Manages application versions.
- Supports upgrades and rollbacks.
- Manages chart dependencies.
- Reduces repetitive YAML configurations.

### Important Helm concepts

| Concept | Description |
|---|---|
| Chart | Package containing Kubernetes templates |
| Release | Installed instance of a chart |
| Repository | Location containing Helm charts |
| Values | Configuration passed to chart templates |
| Template | Dynamic Kubernetes YAML definition |
| Revision | Version of an installed release |
| Dependency | Another chart required by a chart |

### Helm architecture

Helm CLI → Chart + Values → Rendered Kubernetes YAML → Kubernetes API Server → Resources Created

Helm 3 and later do not require the older Tiller server.

### 3.1 Verify Helm installation

```bash
helm version
```

Official installation documentation:

https://helm.sh/docs/intro/install/

### 3.2 Helm repositories

Add repository:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
```

Update repositories:

```bash
helm repo update
```

List repositories:

```bash
helm repo list
```

Search charts:

```bash
helm search repo prometheus

helm search hub nginx
```

Remove repository:

```bash
helm repo remove prometheus-community
```

### 3.3 Install an application using Helm

Example: Metrics Server

```bash
helm repo add metrics-server \
  https://kubernetes-sigs.github.io/metrics-server/

helm repo update

helm install metrics-server metrics-server/metrics-server \
  --namespace kube-system
```

For a Kind practice cluster, kubelet certificate validation may require additional configuration. Avoid disabling certificate verification in production.

### 3.4 Manage Helm releases

```bash
helm list

helm list -A

helm list -n kube-system

helm status metrics-server -n kube-system

helm history metrics-server -n kube-system

helm get values metrics-server -n kube-system

helm get manifest metrics-server -n kube-system

helm get all metrics-server -n kube-system
```

### 3.5 Helm chart directory structure

```text
mychart/
├── Chart.yaml
├── values.yaml
├── charts/
├── crds/
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   ├── NOTES.txt
│   └── tests/
└── .helmignore
```

### Important files

| File | Purpose |
|---|---|
| Chart.yaml | Chart metadata and version |
| values.yaml | Default configuration |
| templates/ | Kubernetes resource templates |
| charts/ | Chart dependencies |
| crds/ | Custom Resource Definitions |
| _helpers.tpl | Reusable template definitions |
| NOTES.txt | Instructions displayed after installation |
| .helmignore | Files excluded from chart packaging |

### 3.6 Create a custom Helm chart

```bash
helm create nginx-chart

cd nginx-chart

ls
```

The generated chart contains default templates. For the following simplified example, replace the generated templates with the Deployment and Service templates below.

### Chart.yaml

```yaml
apiVersion: v2
name: nginx-chart
description: Helm chart for NGINX application
type: application
version: 0.1.0
appVersion: "1.27"
```

### Chart version vs appVersion

- version: Version of the Helm chart package.
- appVersion: Version of the application deployed by the chart.

### values.yaml

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

### templates/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-nginx
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-nginx
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-nginx
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: 80
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### templates/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-service
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}-nginx
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
```

### 3.7 Helm templating concepts

Helm uses Go templates.

Access values:

```yaml
replicas: {{ .Values.replicaCount }}
```

Access release name:

```yaml
name: {{ .Release.Name }}
```

Access chart name:

```yaml
name: {{ .Chart.Name }}
```

Default values:

```yaml
replicas: {{ .Values.replicaCount | default 1 }}
```

Quote strings:

```yaml
value: {{ .Values.image.tag | quote }}
```

Conditional statements:

```yaml
{{- if .Values.ingress.enabled }}
# Ingress configuration
{{- end }}
```

Loops:

```yaml
{{- range .Values.env }}
- name: {{ .name }}
  value: {{ .value | quote }}
{{- end }}
```

Reusable named templates:

```yaml
{{- define "nginx-chart.name" -}}
{{ .Release.Name }}-nginx
{{- end }}
```

Use the named template:

```yaml
name: {{ include "nginx-chart.name" . }}
```

Important template functions:

| Function | Purpose |
|---|---|
| default | Provides fallback value |
| quote | Converts value into quoted string |
| toYaml | Converts an object into YAML |
| indent | Adds indentation |
| nindent | Adds newline and indentation |
| include | Includes a named template |
| required | Fails rendering when a required value is missing |

### 3.8 Validate and render Helm chart

```bash
helm lint ./nginx-chart

helm template my-nginx ./nginx-chart

helm install my-nginx ./nginx-chart \
  --dry-run --debug -n nginx
```

- helm lint checks chart structure and common problems.
- helm template generates Kubernetes YAML locally.
- Dry run previews installation without persisting resources.

### 3.9 Install custom Helm chart

```bash
helm install my-nginx ./nginx-chart \
  --namespace nginx --create-namespace
```

Verify:

```bash
helm list -n nginx

kubectl get all -n nginx
```

### 3.10 Override Helm values

Using command-line values:

```bash
helm install my-nginx ./nginx-chart \
  --set replicaCount=3 -n nginx
```

Using a separate values file:

File: production-values.yaml

```yaml
replicaCount: 3

resources:
  requests:
    cpu: "200m"
    memory: "256Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

```bash
helm install my-nginx ./nginx-chart \
  -f production-values.yaml -n nginx
```

Values precedence generally follows:

Chart Default Values → User Values Files → Command-line Overrides

Later values files override earlier values files.

### 3.11 Helm upgrade

```bash
helm upgrade my-nginx ./nginx-chart \
  --set replicaCount=4 -n nginx
```

Install if the release does not exist:

```bash
helm upgrade --install my-nginx ./nginx-chart \
  -n nginx --create-namespace
```

Wait for workload readiness:

```bash
helm upgrade --install my-nginx ./nginx-chart \
  -n nginx --wait --timeout 5m
```

### 3.12 Helm rollback

```bash
helm history my-nginx -n nginx

helm rollback my-nginx 1 -n nginx
```

Rollback restores a previous release revision.

It does not automatically restore database contents or persistent application data.

### 3.13 Helm uninstall

```bash
helm uninstall my-nginx -n nginx
```

Some resources, including CRDs and resources with retention policies, may remain after uninstalling.

### 3.14 Helm chart dependencies

Dependencies allow a parent chart to include other charts.

Example Chart.yaml section:

```yaml
dependencies:
  - name: redis
    version: "20.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
```

The dependency version and repository availability must be verified before use.

Commands:

```bash
helm dependency list ./nginx-chart

helm dependency update ./nginx-chart

helm dependency build ./nginx-chart
```

Chart.lock records resolved dependency versions.

### 3.15 Helm hooks

Helm hooks execute resources at specific release lifecycle stages.

Examples:

- pre-install
- post-install
- pre-upgrade
- post-upgrade
- pre-delete
- post-delete
- test

Example hook Job:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ .Release.Name }}-setup
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      containers:
        - name: setup
          image: busybox:1.36
          command: ["sh", "-c", "echo Setup completed"]
      restartPolicy: Never
```

Use cases:

- Database migrations.
- Application initialization.
- Pre-deployment validation.
- Cleanup operations.

### 3.16 Helm testing

Helm charts can contain test resources using the annotation:

```yaml
annotations:
  "helm.sh/hook": test
```

Run tests:

```bash
helm test my-nginx -n nginx
```

The chart must define test hooks for this command to execute meaningful tests.

### 3.17 Package and distribute charts

```bash
helm package ./nginx-chart
```

Output:

```text
nginx-chart-0.1.0.tgz
```

Install packaged chart:

```bash
helm install my-nginx nginx-chart-0.1.0.tgz -n nginx
```

Generate repository index:

```bash
helm repo index .
```

### OCI registry support

Helm charts can also be stored in OCI-compatible registries.

```bash
helm registry login registry.example.com

helm push nginx-chart-0.1.0.tgz \
  oci://registry.example.com/charts

helm pull oci://registry.example.com/charts/nginx-chart \
  --version 0.1.0
```

Replace the registry hostname with an actual configured registry.

### Helm best practices

- Use separate values files for development, testing and production.
- Pin application image versions.
- Validate charts using helm lint and helm template.
- Avoid storing passwords in values.yaml.
- Use Secrets or external secret management systems.
- Configure resource requests and limits.
- Configure readiness and liveness probes.
- Maintain chart version history.
- Review generated manifests before installation.

### Helm vs kubectl

| Helm | kubectl |
|---|---|
| Kubernetes package manager | Kubernetes command-line client |
| Uses charts and templates | Works directly with Kubernetes resources |
| Release management | Individual resource management |
| Chart-level upgrade and rollback | Resource-level operations |
| Reusable configuration | Direct YAML application |

---

## 4. Init Containers

An Init Container is a specialized container that runs before the main application containers start.

Traditional init containers execute sequentially and must complete successfully before application containers are started.

### Use cases

- Database availability checks.
- Downloading configuration files.
- Preparing application directories.
- Setting file permissions.
- Initializing shared storage.
- Running setup scripts.

### Execution flow

Pod Created → Init Container 1 → Init Container 2 → Main Application Containers Start

### Init Container YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
  namespace: nginx
spec:
  initContainers:
    - name: setup-container
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "Initializing application"
          echo "Welcome to Kubernetes" > /shared/index.html
      volumeMounts:
        - name: shared-data
          mountPath: /shared

  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      volumeMounts:
        - name: shared-data
          mountPath: /usr/share/nginx/html

  volumes:
    - name: shared-data
      emptyDir: {}
```

### How it works

1. Init Container starts.
2. It creates an index.html file in shared storage.
3. Init Container completes successfully.
4. NGINX container starts.
5. NGINX reads the file from shared storage.

### Commands

```bash
kubectl apply -f init-container.yml

kubectl get pods -n nginx

kubectl describe pod init-demo -n nginx

kubectl logs init-demo -c setup-container -n nginx

kubectl logs init-demo -c nginx -n nginx

kubectl port-forward pod/init-demo 8080:80 -n nginx
```

### Important points

- Traditional init containers run sequentially.
- They must complete successfully before normal application containers start.
- They can use separate container images.
- They can share volumes with application containers.
- If initialization fails, Kubernetes retries according to Pod restart behavior.
- Initialization scripts should be idempotent.

---

## 5. Sidecar Containers

A Sidecar Container is a supporting container that runs alongside the main application container within the same Pod.

It provides additional functionality without requiring changes to the main application.

### Use cases

- Log collection.
- Monitoring.
- Configuration synchronization.
- Security proxies.
- Service mesh proxies.
- Data synchronization.

### Execution flow

Pod → Main Application Container + Sidecar Container → Shared Network and Shared Volumes

Containers in the same Pod share a network namespace and can communicate using localhost.

### Traditional sidecar YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
  namespace: nginx
spec:
  containers:
    - name: main-app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          while true; do
            echo "$(date) Application running" >> /logs/app.log
            sleep 5
          done
      volumeMounts:
        - name: shared-logs
          mountPath: /logs

    - name: log-sidecar
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          touch /logs/app.log
          tail -n +1 -f /logs/app.log
      volumeMounts:
        - name: shared-logs
          mountPath: /logs

  volumes:
    - name: shared-logs
      emptyDir: {}
```

### Commands

```bash
kubectl apply -f sidecar.yml

kubectl get pods -n nginx

kubectl logs sidecar-demo -c main-app -n nginx

kubectl logs -f sidecar-demo -c log-sidecar -n nginx

kubectl describe pod sidecar-demo -n nginx
```

### Native Kubernetes Sidecar

Kubernetes also supports native sidecar containers using initContainers with restartPolicy: Always.

This feature is available in modern Kubernetes versions, including Kubernetes 1.31 when the relevant feature gate is enabled.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-sidecar-demo
  namespace: nginx
spec:
  initContainers:
    - name: log-sidecar
      image: busybox:1.36
      restartPolicy: Always
      command:
        - sh
        - -c
        - |
          touch /logs/app.log
          tail -n +1 -f /logs/app.log
      volumeMounts:
        - name: shared-logs
          mountPath: /logs

  containers:
    - name: main-app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          while true; do
            echo "$(date) Main application running" >> /logs/app.log
            sleep 5
          done
      volumeMounts:
        - name: shared-logs
          mountPath: /logs

  volumes:
    - name: shared-logs
      emptyDir: {}
```

Unlike traditional init containers, native sidecars continue running while application containers execute.

### Init Container vs Sidecar Container

| Init Container | Sidecar Container |
|---|---|
| Runs before main application | Runs alongside main application |
| Performs initialization | Provides supporting functionality |
| Must complete before normal startup | Continues running during application execution |
| Setup scripts and initialization | Logging, monitoring and proxies |
| Defined in initContainers | Defined in containers or as a native sidecar |

### emptyDir volume

emptyDir is temporary storage shared by containers inside a Pod.

- Created when a Pod is assigned to a node.
- Survives individual container restarts.
- Deleted when the Pod is removed.
- Not suitable for long-term persistent storage.

---

## 6. Service Mesh

A Service Mesh is an infrastructure layer that manages communication between services in a distributed application.

In a microservices architecture, applications frequently communicate with each other. A service mesh provides centralized control over this communication without requiring each application to implement networking, security and observability logic separately.

### Without Service Mesh

```text
Frontend → User Service → Order Service → Payment Service
```

Each application may need to implement:

- Retries.
- Timeouts.
- Authentication.
- Encryption.
- Traffic monitoring.
- Failure handling.

### With Service Mesh

```text
Frontend → Proxy → Proxy → User Service
                  ↓
              Mesh Policies
```

The mesh handles supported network-level communication concerns.

### Why Service Mesh?

- Traffic management.
- Service-to-service encryption.
- Mutual TLS.
- Load balancing.
- Retries and timeouts.
- Circuit breaking.
- Canary deployments.
- Traffic splitting.
- Observability.
- Access control.

### Service Mesh architecture

#### Data Plane

Handles actual network traffic between applications.

In a traditional sidecar mesh, proxies run alongside application containers.

#### Control Plane

Configures and manages data-plane components.

Responsibilities:

- Distributing routing rules.
- Distributing security policies.
- Managing workload identities and certificates.
- Configuring proxies.

### Popular Service Mesh implementations

- Istio
- Linkerd
- Consul Service Mesh
- Kuma

### North-South vs East-West traffic

| Traffic | Description |
|---|---|
| North-South | Communication between external clients and cluster services |
| East-West | Communication between internal services |

Service meshes primarily address service-to-service communication and can also manage ingress and egress traffic.

### Service Mesh vs Kubernetes Service

| Kubernetes Service | Service Mesh |
|---|---|
| Service discovery | Advanced traffic management |
| Basic network abstraction | Fine-grained routing policies |
| Stable service endpoint | Service-to-service security |
| Basic load distribution | Advanced load balancing and observability |

### Service Mesh disadvantages

- Additional infrastructure complexity.
- Increased CPU and memory usage.
- Potential additional network latency.
- More configuration and troubleshooting requirements.
- Requires operational knowledge.

---

## 7. Istio – Service Mesh

Istio is an open-source service mesh used to manage, secure and observe communication between microservices.

Istio integrates with Kubernetes and extends its functionality using Custom Resource Definitions.

### Main features

- Traffic routing.
- Traffic splitting.
- Canary deployment.
- Blue-green deployment.
- Mutual TLS.
- Authentication and authorization.
- Circuit breaking.
- Retries and timeouts.
- Fault injection.
- Traffic mirroring.
- Metrics and distributed tracing.

### 7.1 Istio architecture

#### Control Plane – Istiod

Istiod is responsible for:

- Service discovery.
- Proxy configuration.
- Certificate management.
- Security policy distribution.
- Traffic management configuration.

Historically, Istio used separate components called Pilot, Citadel and Galley. Their major responsibilities are now integrated into Istiod.

#### Data Plane – Envoy Proxy

In Istio sidecar mode, Envoy runs alongside application containers.

Responsibilities:

- Intercepts application network traffic.
- Applies routing policies.
- Performs load balancing.
- Enforces security policies.
- Collects telemetry.

### Architecture flow

```text
                 Istiod
                    |
         Configuration and Policies
                    |
       ----------------------------
       |                          |
   Envoy Proxy                Envoy Proxy
       |                          |
   Service A  <------------>  Service B
```

### 7.2 Istio deployment modes

#### Sidecar mode

- Envoy proxy is injected into application Pods.
- Provides advanced Layer 7 traffic management.
- Requires additional resources per workload.

#### Ambient mode

- Does not require an Envoy sidecar in every application Pod.
- Uses ztunnel for secure Layer 4 communication.
- Uses optional waypoint proxies for Layer 7 processing.
- Reduces per-Pod proxy management.

The following practical examples use Istio sidecar mode.

### 7.3 Install Istio

Official documentation:

https://istio.io/latest/docs/setup/

Download an Istio release compatible with your Kubernetes version.

For an existing downloaded release:

```bash
cd istio-<version>

export PATH=$PWD/bin:$PATH

istioctl version
```

Pre-installation checks:

```bash
istioctl x precheck
```

Install Istio for learning:

```bash
istioctl install --set profile=demo -y
```

The demo profile is intended for learning and experimentation, not production.

Verify installation:

```bash
kubectl get pods -n istio-system

kubectl get svc -n istio-system

kubectl get crd | grep istio

istioctl version
```

### Istio installation profiles

| Profile | Purpose |
|---|---|
| default | Standard starting configuration |
| demo | Learning and demonstration |
| minimal | Minimal control-plane installation |
| ambient | Ambient mesh configuration |
| empty | No components enabled by default |

Available profiles depend on the Istio release.

### 7.4 Install Istio using Helm

Alternative installation method:

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts

helm repo update

kubectl create namespace istio-system

helm install istio-base istio/base \
  -n istio-system --wait

helm install istiod istio/istiod \
  -n istio-system --wait
```

Install an ingress gateway:

```bash
kubectl create namespace istio-ingress

helm install istio-ingress istio/gateway \
  -n istio-ingress --wait
```

For a real installation, pin compatible versions of all Istio charts.

Use either istioctl or Helm as your installation approach rather than independently installing both into the same cluster.

### 7.5 Enable automatic sidecar injection

Create a separate practice namespace:

```bash
kubectl create namespace istio-demo

kubectl label namespace istio-demo istio-injection=enabled
```

Verify labels:

```bash
kubectl get namespace istio-demo --show-labels
```

Create an application:

```bash
kubectl create deployment nginx \
  --image=nginx:1.27 -n istio-demo
```

Expose application:

```bash
kubectl expose deployment nginx \
  --port=80 --target-port=80 -n istio-demo
```

Verify:

```bash
kubectl get pods -n istio-demo
```

Expected result:

```text
NAME                     READY   STATUS
nginx-xxxxxxxxxx-xxxxx   2/2     Running
```

The two containers are typically:

- nginx application container.
- istio-proxy sidecar container.

For existing workloads, recreate Pods to enable injection:

```bash
kubectl rollout restart deployment/nginx -n istio-demo
```

Check injected containers:

```bash
kubectl get pod <pod-name> -n istio-demo \
  -o jsonpath='{.spec.containers[*].name}'
```

Disable injection:

```bash
kubectl label namespace istio-demo istio-injection-
```

Existing Pods must be recreated to remove previously injected sidecars.

### 7.6 Important Istio resources

| Resource | Purpose |
|---|---|
| Gateway | Configures ingress or egress listeners |
| VirtualService | Defines traffic routing |
| DestinationRule | Defines destination subsets and traffic policies |
| ServiceEntry | Registers additional services in the mesh |
| Sidecar | Restricts or configures sidecar proxy scope |
| PeerAuthentication | Configures workload mTLS |
| RequestAuthentication | Validates JWT credentials |
| AuthorizationPolicy | Controls access to workloads |
| Telemetry | Configures metrics, logging and tracing |
| EnvoyFilter | Customizes Envoy configuration |
| WorkloadEntry | Registers non-Kubernetes workloads |
| WorkloadGroup | Defines configuration for groups of workloads |

---

## 8. Istio Traffic Management

### 8.1 Deploy two application versions

File: versions.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-v1
  namespace: istio-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
      version: v1
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-v2
  namespace: istio-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
      version: v2
  template:
    metadata:
      labels:
        app: web
        version: v2
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: istio-demo
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f versions.yml
```

### 8.2 DestinationRule

DestinationRule defines policies applied to traffic after routing decisions are made.

It is used for:

- Defining service subsets.
- Load balancing.
- Connection pooling.
- Outlier detection.
- TLS configuration.

File: destination-rule.yml

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web-destination
  namespace: istio-demo
spec:
  host: web-service.istio-demo.svc.cluster.local
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

### 8.3 VirtualService

VirtualService defines how requests are routed to services.

File: virtual-service.yml

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: web-routing
  namespace: istio-demo
spec:
  hosts:
    - web-service.istio-demo.svc.cluster.local
  http:
    - route:
        - destination:
            host: web-service.istio-demo.svc.cluster.local
            subset: v1
          weight: 80
        - destination:
            host: web-service.istio-demo.svc.cluster.local
            subset: v2
          weight: 20
```

Apply:

```bash
kubectl apply -f destination-rule.yml

kubectl apply -f virtual-service.yml
```

### Traffic splitting flow

```text
Client Request
      |
VirtualService
      |
      |--- 80% ---> Version v1
      |
      |--- 20% ---> Version v2
```

The percentages are statistical routing weights, not guaranteed exact counts for every small group of requests.

### 8.4 Canary deployment

Canary deployment gradually introduces a new application version to a small percentage of users.

Example:

```text
Stage 1: v1 = 100%, v2 = 0%
Stage 2: v1 = 90%,  v2 = 10%
Stage 3: v1 = 50%,  v2 = 50%
Stage 4: v1 = 0%,   v2 = 100%
```

Benefits:

- Reduces deployment risk.
- Allows monitoring of new versions.
- Supports quick traffic rollback.
- Limits the impact of application failures.

### 8.5 Blue-Green deployment

Two application environments are maintained:

- Blue: Current production version.
- Green: New application version.

After validation, traffic is switched from Blue to Green.

```text
Before Release: Blue 100%, Green 0%
After Release:  Blue 0%, Green 100%
```

Rollback can be performed by routing traffic back to Blue.

### 8.6 Header-based routing

Example VirtualService HTTP configuration:

```yaml
http:
  - match:
      - headers:
          user-type:
            exact: beta
    route:
      - destination:
          host: web-service
          subset: v2

  - route:
      - destination:
          host: web-service
          subset: v1
```

Requests containing user-type: beta are routed to version v2.

Other requests are routed to version v1.

### 8.7 Timeout and retries

Example VirtualService HTTP configuration:

```yaml
http:
  - route:
      - destination:
          host: web-service
          subset: v1
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 1s
      retryOn: connect-failure,reset,503
```

- timeout: Maximum overall request duration.
- attempts: Maximum retry attempts.
- perTryTimeout: Timeout for each attempt.

Retries should be used carefully for operations that are not idempotent, such as payment creation.

### 8.8 Fault injection

Fault injection intentionally introduces failures or delays to test application resilience.

Example:

```yaml
http:
  - fault:
      delay:
        percentage:
          value: 20
        fixedDelay: 5s
    route:
      - destination:
          host: web-service
          subset: v1
```

This introduces a five-second delay into approximately 20% of matching requests.

Inject HTTP errors:

```yaml
fault:
  abort:
    percentage:
      value: 10
    httpStatus: 503
```

Use fault injection only in controlled environments.

### 8.9 Circuit breaking and outlier detection

Circuit breaking protects services from excessive traffic and repeated failures.

DestinationRule example:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web-destination
  namespace: istio-demo
spec:
  host: web-service.istio-demo.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

Outlier detection can temporarily eject unhealthy endpoints from the load-balancing pool.

Connection pool limits protect upstream services from excessive connections and requests.

### 8.10 Load balancing

DestinationRule traffic policy example:

```yaml
trafficPolicy:
  loadBalancer:
    simple: LEAST_REQUEST
```

Common strategies:

- ROUND_ROBIN
- LEAST_REQUEST
- RANDOM
- Consistent hashing for supported affinity requirements.

### 8.11 Traffic mirroring

Traffic mirroring sends a copy of production requests to another service version for testing.

```yaml
http:
  - route:
      - destination:
          host: web-service
          subset: v1
    mirror:
      host: web-service
      subset: v2
    mirrorPercentage:
      value: 20
```

Responses from mirrored requests are not returned to the original client.

Mirroring can duplicate side effects. Do not mirror write operations into systems where they could create real transactions.

---

## 9. Istio Gateway and External Traffic

An Istio Gateway configures network listeners for traffic entering or leaving the service mesh.

It works with VirtualService to route incoming traffic to internal services.

### Gateway YAML

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: istio-demo
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "*"
```

The selector must match labels on the installed ingress gateway workload.

### Gateway VirtualService

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: web-external-routing
  namespace: istio-demo
spec:
  hosts:
    - "*"
  gateways:
    - web-gateway
  http:
    - route:
        - destination:
            host: web-service.istio-demo.svc.cluster.local
            subset: v1
          weight: 80
        - destination:
            host: web-service.istio-demo.svc.cluster.local
            subset: v2
          weight: 20
```

### Execution flow

External Client → Istio Ingress Gateway → VirtualService → DestinationRule Subset → Application Pod

### Commands

```bash
kubectl apply -f gateway.yml

kubectl apply -f gateway-virtual-service.yml

kubectl get gateways -n istio-demo

kubectl get virtualservices -n istio-demo

kubectl get destinationrules -n istio-demo

kubectl get svc -n istio-system
```

For a demo installation where the ingress gateway Service is named istio-ingressgateway:

```bash
kubectl port-forward svc/istio-ingressgateway \
  8080:80 -n istio-system
```

Test:

```bash
curl http://localhost:8080
```

### Ingress vs Istio Gateway

| Kubernetes Ingress | Istio Gateway |
|---|---|
| External HTTP/HTTPS routing | Mesh ingress and egress listener configuration |
| Requires Ingress controller | Requires Istio gateway workload |
| Basic routing configuration | Works with advanced mesh routing policies |

Istio also supports Kubernetes Gateway API resources. Istio Gateway and Kubernetes Gateway API Gateway are different resource types.

---

## 10. Istio ServiceEntry and Egress Traffic

ServiceEntry allows additional services to be registered in Istio's service registry.

Useful for managing traffic to:

- External APIs.
- External databases.
- Third-party services.
- Services outside Kubernetes.

### ServiceEntry YAML

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: external-api
  namespace: istio-demo
spec:
  hosts:
    - api.example.com
  ports:
    - number: 443
      name: https
      protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
```

Replace api.example.com with an actual external service hostname.

### Outbound traffic modes

- ALLOW_ANY: Allows traffic to unknown external destinations.
- REGISTRY_ONLY: Restricts normal mesh routing to registered services.

REGISTRY_ONLY alone is not a complete network security boundary. Additional network controls may be required.

### Egress Gateway

An Egress Gateway provides a controlled exit point for outbound mesh traffic.

Use cases:

- Centralized external traffic monitoring.
- External traffic policies.
- Controlled outbound TLS configuration.

---

## 11. Istio Security

Istio provides workload-level security using authentication, encryption and authorization.

### 11.1 Mutual TLS (mTLS)

Mutual TLS encrypts communication and authenticates both the client and server.

Normal TLS:

Client verifies Server Identity.

Mutual TLS:

Client verifies Server Identity + Server verifies Client Identity.

### Benefits

- Encrypted service-to-service communication.
- Workload identity verification.
- Protection against unauthorized impersonation.
- Supports zero-trust architecture.

### PeerAuthentication

Defines workload-level mTLS requirements.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-demo
spec:
  mtls:
    mode: STRICT
```

### mTLS modes

| Mode | Description |
|---|---|
| STRICT | Requires mutual TLS |
| PERMISSIVE | Accepts mutual TLS and plaintext |
| DISABLE | Disables mTLS for the applicable scope |
| UNSET | Inherits the applicable parent policy |

Apply:

```bash
kubectl apply -f peer-authentication.yml
```

Use STRICT only after verifying that required clients participate in the mesh or have compatible communication paths.

### 11.2 AuthorizationPolicy

AuthorizationPolicy controls which requests are allowed to reach workloads.

Example: Allow GET requests from a specific ServiceAccount.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: web-access
  namespace: istio-demo
spec:
  selector:
    matchLabels:
      app: web
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/istio-demo/sa/frontend-sa
      to:
        - operation:
            methods:
              - GET
```

This assumes the frontend-sa ServiceAccount exists and the source workload uses it.

The default trust domain is assumed to be cluster.local.

### Authorization actions

- ALLOW
- DENY
- AUDIT
- CUSTOM

A workload with applicable ALLOW policies rejects requests that do not match an allowed rule.

### 11.3 RequestAuthentication

RequestAuthentication validates JSON Web Tokens (JWTs).

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: istio-demo
spec:
  selector:
    matchLabels:
      app: web
  jwtRules:
    - issuer: "https://auth.example.com"
      jwksUri: "https://auth.example.com/.well-known/jwks.json"
```

Replace the issuer and JWKS URI with actual identity provider details.

RequestAuthentication validates tokens when supplied. To require authentication, combine it with AuthorizationPolicy.

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Who is making the request? | Is the request allowed? |
| Verifies identity | Checks permissions |
| mTLS and JWT | AuthorizationPolicy |

### Kubernetes RBAC vs Istio Authorization

- Kubernetes RBAC controls access to the Kubernetes API.
- Istio AuthorizationPolicy controls application network requests within the mesh.

---

## 12. Istio Observability

Observability helps understand the internal behavior of distributed applications using metrics, logs and traces.

### Three pillars of observability

| Pillar | Purpose |
|---|---|
| Metrics | Numerical measurements of system behavior |
| Logs | Detailed event and request information |
| Traces | Request flow across multiple services |

### Golden signals

- Latency: Time required to process requests.
- Traffic: Number of incoming requests.
- Errors: Failed requests.
- Saturation: Resource utilization and capacity pressure.

### Istio telemetry tools

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and querying |
| Grafana | Metrics visualization |
| Kiali | Service mesh visualization and configuration analysis |
| Jaeger | Distributed tracing |
| Zipkin | Distributed tracing |

Istio generates proxy-level telemetry. Complete distributed traces may require applications to propagate trace headers and an appropriate tracing backend.

### Telemetry resource

Used to configure metrics, access logging and tracing behavior.

Example enabling Envoy access logging:

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: access-logging
  namespace: istio-demo
spec:
  accessLogging:
    - providers:
        - name: envoy
```

### Useful Prometheus queries

Total request rate:

```promql
sum(rate(istio_requests_total[5m]))
```

Request rate grouped by destination:

```promql
sum by (destination_service) (
  rate(istio_requests_total{
    reporter="destination"
  }[5m])
)
```

HTTP 5xx error rate:

```promql
sum(rate(istio_requests_total{
  reporter="destination",
  response_code=~"5.."
}[5m]))
```

95th percentile request latency:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(istio_request_duration_milliseconds_bucket{
      reporter="destination"
    }[5m])
  )
)
```

These queries require Prometheus to collect the relevant Istio metrics.

---

## 13. Kiali Dashboard

Kiali is a management and observability console for Istio service mesh.

It provides a graphical view of communication between microservices and helps analyze mesh configuration, traffic, application health and security.

### Why Kiali?

- Visualizes service-to-service communication.
- Displays traffic distribution.
- Identifies unhealthy services.
- Displays request rates and errors.
- Shows application latency.
- Validates Istio configuration.
- Helps analyze mTLS status.
- Helps troubleshoot service mesh issues.

### Kiali architecture

```text
Kubernetes API --------\
Istio Configuration ----> Kiali Server ---> Kiali Dashboard
Prometheus Metrics -----/
Tracing Backend -------- Optional Integration
```

### 13.1 Install Prometheus

From the extracted Istio release directory:

```bash
kubectl apply -f samples/addons/prometheus.yaml
```

### 13.2 Install Kiali

```bash
kubectl apply -f samples/addons/kiali.yaml
```

These sample addons are intended for demonstration and learning.

For production, use an appropriately configured Kiali installation with authentication, authorization and persistent monitoring infrastructure.

### 13.3 Verify installation

```bash
kubectl get pods -n istio-system

kubectl get svc -n istio-system

kubectl rollout status deployment/kiali -n istio-system

kubectl rollout status deployment/prometheus -n istio-system
```

### 13.4 Access Kiali Dashboard

Using istioctl:

```bash
istioctl dashboard kiali
```

Using kubectl port forwarding:

```bash
kubectl port-forward svc/kiali 20001:20001 -n istio-system
```

Open:

```text
http://localhost:20001/kiali
```

### Access Kiali from an EC2 instance

Recommended: use an SSH tunnel instead of publicly exposing the dashboard.

On EC2:

```bash
kubectl port-forward svc/kiali 20001:20001 -n istio-system
```

On your local computer:

```bash
ssh -i k8s.pem \
  -L 20001:127.0.0.1:20001 \
  ubuntu@<EC2-PUBLIC-IP>
```

Then open on your local computer:

```text
http://localhost:20001/kiali
```

Avoid publicly exposing a demonstration Kiali dashboard because it may not have suitable authentication.

### 13.5 Important Kiali features

#### Overview

Displays namespace-level mesh health and configuration.

#### Traffic Graph

Displays:

- Applications.
- Workloads.
- Services.
- Request flows.
- Traffic rates.
- Failed requests.
- Traffic distribution between versions.

#### Applications

Displays application health and associated workloads.

#### Workloads

Displays Deployments, Pods, proxy status and related metrics.

#### Services

Displays Kubernetes Services and communication metrics.

#### Istio Config

Displays and validates:

- VirtualServices.
- DestinationRules.
- Gateways.
- ServiceEntries.
- PeerAuthentications.
- AuthorizationPolicies.

#### Metrics

Displays:

- Request throughput.
- Error rate.
- Response latency.
- TCP traffic metrics.

#### Distributed Tracing

Allows analysis of request traces when a compatible tracing backend is configured.

### 13.6 Kiali graph types

- App graph.
- Versioned app graph.
- Workload graph.
- Service graph.

### 13.7 Generate traffic for Kiali

Create a test client inside the mesh:

```bash
kubectl run traffic-generator \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  -n istio-demo \
  --command -- sh -c \
  'while true; do curl -s http://web-service/ > /dev/null; sleep 1; done'
```

Open Kiali and select the istio-demo namespace.

Expected graph:

```text
traffic-generator
        |
    web-service
      /     \
  nginx-v1  nginx-v2
     80%       20%
```

The graph may take time to appear while Prometheus collects metrics.

Actual observed traffic percentages may differ from configured weights over short intervals.

Stop traffic generation:

```bash
kubectl delete pod traffic-generator -n istio-demo
```

### Kiali vs Grafana vs Prometheus

| Kiali | Grafana | Prometheus |
|---|---|---|
| Service mesh visualization | Dashboard visualization | Metrics collection |
| Service dependency graph | Time-series charts | Time-series database |
| Istio configuration validation | Resource and application monitoring | PromQL queries |
| Mesh troubleshooting | Historical metric analysis | Alert rule evaluation |

---

## 14. Istio Debugging and Troubleshooting

### Check Istio installation

```bash
istioctl version

kubectl get pods -n istio-system

kubectl get svc -n istio-system

kubectl get crd | grep istio
```

### Analyze Istio configuration

```bash
istioctl analyze -A

istioctl analyze -n istio-demo
```

### Check proxy synchronization

```bash
istioctl proxy-status
```

This shows whether proxies are synchronized with the Istio control plane.

### Inspect proxy configuration

```bash
istioctl proxy-config listeners <pod-name> -n istio-demo

istioctl proxy-config routes <pod-name> -n istio-demo

istioctl proxy-config clusters <pod-name> -n istio-demo

istioctl proxy-config endpoints <pod-name> -n istio-demo

istioctl proxy-config secret <pod-name> -n istio-demo
```

### Check Envoy logs

```bash
kubectl logs <pod-name> \
  -c istio-proxy -n istio-demo
```

### Check Istiod logs

```bash
kubectl logs deployment/istiod -n istio-system
```

### Common Istio problems

#### Sidecar not injected

Possible reasons:

- Namespace injection label missing.
- Pod created before injection was enabled.
- Conflicting revision labels.
- Injection webhook unavailable.

```bash
kubectl get namespace istio-demo --show-labels

kubectl describe pod <pod-name> -n istio-demo

kubectl get mutatingwebhookconfigurations
```

#### HTTP 503 Service Unavailable

Possible reasons:

- No healthy destination endpoints.
- Incorrect DestinationRule subset.
- Application unavailable.
- mTLS configuration mismatch.
- Connection pool restrictions.

```bash
kubectl get endpointslices -n istio-demo

kubectl get destinationrules -n istio-demo

istioctl analyze -n istio-demo
```

#### HTTP 404

Possible reasons:

- Incorrect Gateway host.
- VirtualService routing mismatch.
- Incorrect URL path.
- Application-level 404 response.

#### HTTP 403 Forbidden

Possible reasons:

- AuthorizationPolicy denied the request.
- Source workload identity does not match.
- Required JWT claims are missing.

#### Kiali graph is empty

Possible reasons:

- No application traffic.
- Prometheus not running.
- Metrics not collected.
- Incorrect namespace selection.
- Sidecar injection missing.
- Incorrect time range.

### Check Istio resources

```bash
kubectl get virtualservices -A

kubectl get destinationrules -A

kubectl get gateways -A

kubectl get serviceentries -A

kubectl get peerauthentications -A

kubectl get authorizationpolicies -A

kubectl get requestauthentications -A

kubectl get telemetry -A
```

---

## 15. Important Interview Questions

**Q1. What is CRD in Kubernetes?**

CRD extends the Kubernetes API by defining custom resource types.

**Q2. What is the difference between CRD and Custom Resource?**

CRD defines a resource type. A Custom Resource is an instance of that type.

**Q3. Does creating a CRD automatically create a controller?**

No. A controller must be separately implemented or installed.

**Q4. What is a Kubernetes Operator?**

An Operator automates application management using Kubernetes controllers and domain-specific operational knowledge.

**Q5. What is CrashLoopBackOff?**

A condition where Kubernetes delays restarting a repeatedly failing container.

**Q6. What is OOMKilled?**

A condition where a container is terminated due to an out-of-memory condition.

**Q7. What is the difference between kubectl exec and kubectl debug?**

exec runs commands inside an existing container. debug can create debugging containers or Pods for troubleshooting.

**Q8. What is Helm?**

Helm is a Kubernetes package manager used to install, configure, upgrade and manage applications.

**Q9. What is the difference between a Helm Chart and Release?**

A Chart is a package of templates and configuration. A Release is an installed instance of that chart.

**Q10. What is values.yaml?**

It contains default configuration values used by Helm templates.

**Q11. What is helm template?**

It renders Helm templates into Kubernetes YAML without installing the release.

**Q12. What is Helm rollback?**

It restores a previous Helm release revision.

**Q13. What are Helm hooks?**

Hooks execute resources at specific stages of the Helm release lifecycle.

**Q14. What is an Init Container?**

A container that performs initialization before normal application containers start.

**Q15. What is a Sidecar Container?**

A supporting container that runs alongside the main application within the same Pod.

**Q16. Can containers inside a Pod communicate using localhost?**

Yes. Containers inside the same Pod share a network namespace.

**Q17. What is a Service Mesh?**

An infrastructure layer that manages, secures and observes communication between services.

**Q18. What is Istio?**

An open-source service mesh that provides traffic management, security and observability.

**Q19. What is Envoy?**

A network proxy used by Istio to handle traffic and enforce mesh policies.

**Q20. What is Istiod?**

Istio's control-plane component responsible for service discovery, proxy configuration and certificate management.

**Q21. What is VirtualService?**

An Istio resource that defines traffic routing rules.

**Q22. What is DestinationRule?**

An Istio resource that defines destination subsets and traffic policies.

**Q23. What is an Istio Gateway?**

A resource that configures network listeners for ingress or egress traffic.

**Q24. What is a ServiceEntry?**

A resource that adds services to Istio's service registry.

**Q25. What is mTLS?**

Mutual TLS encrypts communication and verifies both client and server identities.

**Q26. What is PeerAuthentication?**

An Istio resource that configures workload mTLS requirements.

**Q27. What is AuthorizationPolicy?**

An Istio resource that controls which requests are permitted to access workloads.

**Q28. What is Canary Deployment?**

Gradually shifting a portion of traffic to a new application version.

**Q29. What is Blue-Green Deployment?**

Maintaining two application environments and switching traffic between them.

**Q30. What is Circuit Breaking?**

A mechanism that protects services from excessive load and repeated failures.

**Q31. What is fault injection?**

Intentionally introducing delays or errors to test application resilience.

**Q32. What is traffic mirroring?**

Sending copies of requests to another service version without using the mirrored responses.

**Q33. What is Kiali?**

A visualization and management console for Istio service mesh.

**Q34. What is the difference between Kiali and Prometheus?**

Kiali visualizes and analyzes the service mesh. Prometheus collects and stores metrics.

**Q35. What is Istio ambient mode?**

A sidecarless mesh architecture using ztunnel and optional waypoint proxies.

**Q36. What is the difference between control plane and data plane?**

The control plane manages configuration and policies. The data plane handles actual network traffic.

---

## 16. Day 5 Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| CRD | Define custom Kubernetes resource types |
| Custom Resource | Instance of a CRD |
| Controller | Reconcile desired state |
| Operator | Automate application operations |
| kubectl describe | Resource details and events |
| kubectl logs | Application logs |
| kubectl exec | Execute commands inside containers |
| kubectl debug | Attach debugging environments |
| kubectl top | CPU and memory usage |
| Helm | Kubernetes package manager |
| Chart | Application package |
| Release | Installed chart instance |
| values.yaml | Configuration values |
| helm lint | Validate chart |
| helm template | Render Kubernetes YAML |
| helm upgrade | Update release |
| helm rollback | Restore previous revision |
| Init Container | Initialization before application startup |
| Sidecar | Supporting container |
| Service Mesh | Manage service communication |
| Istio | Service mesh implementation |
| Istiod | Istio control plane |
| Envoy | Data-plane proxy |
| VirtualService | Traffic routing |
| DestinationRule | Destination policies and subsets |
| Gateway | Ingress and egress listeners |
| ServiceEntry | Register additional services |
| PeerAuthentication | mTLS configuration |
| RequestAuthentication | JWT validation |
| AuthorizationPolicy | Application access control |
| Telemetry | Observability configuration |
| Kiali | Service mesh dashboard |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| Jaeger | Distributed tracing |

---

## 17. Complete Day 5 Architecture

```text
Developer
    |
    v
Helm Chart
    |
    v
Kubernetes API Server
    |
    +------ Built-in Resources
    |
    +------ CRDs and Custom Resources
    |
    v
Application Deployment
    |
    v
Application Pod
    |
    +------ Init Container
    |
    +------ Main Application
    |
    +------ Istio Envoy Sidecar
                  |
                  v
             Service Mesh
                  |
       -------------------------
       |           |           |
    Routing     Security   Observability
       |           |           |
 VirtualService   mTLS     Prometheus
 DestinationRule  Authz        |
 Gateway                       v
                         Kiali Dashboard
```

---

## Day 5 Summary

Today I studied advanced Kubernetes concepts including Custom Resource Definitions, Kubernetes debugging and troubleshooting, resource usage analysis, Helm package management, Init Containers, Sidecar Containers, Service Mesh, Istio and Kiali Dashboard.

I learned how Kubernetes can be extended using CRDs, how to troubleshoot application and infrastructure failures, and how Helm simplifies application deployment and lifecycle management.

I also studied service mesh architecture, advanced traffic management, canary deployments, mutual TLS, service-to-service authorization and microservices observability using Istio and Kiali.

These concepts are important for DevOps Engineers, Cloud Engineers, Platform Engineers, Site Reliability Engineers and developers working with distributed microservices architectures.

### Practice Notes

- Examples use the existing nginx namespace and a separate istio-demo namespace.
- Metrics Server is required for kubectl top.
- Istio installation must be compatible with the Kubernetes version.
- The Istio examples use sidecar mode.
- Traffic routing and security configurations are individual exercises. Review and combine them carefully.
- Helm chart versions, container image versions and installation dependencies should be verified before use.
- Istio demo profiles and sample monitoring addons are intended for learning.
- These configurations are reference examples and have not been executed against the running cluster.
- On a small EC2 instance, installing Istio, Prometheus, Kiali and multiple workloads together may cause resource shortages.

