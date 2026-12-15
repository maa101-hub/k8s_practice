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
