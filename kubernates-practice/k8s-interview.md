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

