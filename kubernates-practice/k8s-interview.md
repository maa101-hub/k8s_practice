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

