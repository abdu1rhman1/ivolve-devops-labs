# Kubernetes-Based Node.js & MySQL Deployment with Nginx Reverse Proxy

## Project Overview

A hands-on Kubernetes lab deploying a containerized Node.js application with MySQL on a two-node Kind cluster. The original ClusterIP deployment was extended with automated database initialization, separate application credentials, persistent MySQL storage, tested backup and recovery, and external access through an Nginx reverse proxy.

## Architecture

```mermaid
flowchart TD
    C[Browser or HTTP client] --> N[Nginx Docker container - VM port 9090]
    N --> S[Node.js NodePort 30080 - service port 80]
    S --> A[Node.js Pod 1 - port 3000]
    S --> B[Node.js Pod 2 - port 3000]
    A --> M[MySQL ClusterIP - port 3306]
    B --> M
    I[Init container in each application Pod] --> M
    M --> D[MySQL 8.0 Pod]
    CM[ConfigMap] -.-> I
    CM -.-> A
    CM -.-> B
    CM -.-> D
    R[Root Secret] -.-> I
    R -.-> D
    U[Application Secret] -.-> I
    U -.-> A
    U -.-> B
    D --> MP[MySQL PVC and PV]
    MP --> MH[Worker storage /mnt/task06-mysql]
    A --> AP[Node.js PVC and PV]
    B --> AP
    AP --> AH[Worker storage /mnt/task06-nodejs]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Kubernetes / Kind | Container orchestration on a local multi-node cluster |
| Docker / Docker Hub | Container runtime environment and image distribution |
| Node.js / Express | Application runtime and HTTP server |
| MySQL 8.0 | Relational database and initialization client |
| Nginx | External reverse proxy |
| CoreDNS / kindnet | Service discovery and Pod networking |
| kubectl / crictl | Cluster and runtime diagnostics |
| Ubuntu / VMware | Lab environment |
| YAML / Git | Declarative configuration and version control |

## Repository Structure

```text
Task-06-Node.js-App-Deployment-with-ClusterIP-service/
├── .gitignore
├── configmap.yml
├── secret.example.yml
├── app-secret.example.yml
├── nodejs-deployment.yml
├── nodejs-service.yml
├── nodejs-storage.yml
├── mysql-deployment.yml
├── mysql-service.yml
├── mysql-storage.yml
├── nginx.conf
└── README.md
```

The real `secret.yml` and `app-secret.yml` are local-only files. Database backups are stored outside the repository.

## Kubernetes Resources

| Resource | Name | Configuration |
|---|---|---|
| Namespace | ivolve-task06 | Workload isolation |
| ConfigMap | nodejs-config | DB_HOST=mysql; DB_NAME=ivolve |
| Secret | nodejs-secret | MySQL root credentials |
| Secret | nodejs-app-secret | Application credentials |
| Deployment | nodejs-app | 2 replicas; abdu1rhman/ivolve-app:1.0 |
| Init container | db-init | mysql:8.0 client |
| Service | nodejs-service | NodePort 30080; port 80; targetPort 3000 |
| Deployment | mysql | 1 replica; mysql:8.0; Recreate strategy |
| Service | mysql | ClusterIP; port 3306 |
| PV / PVC | task06-nodejs-pv / nodejs-pvc | 1Gi; RWO; Retain |
| PV / PVC | task06-mysql-pv / mysql-pvc | 2Gi; RWO; Retain |

## Init Container: Pre-Deployment Database Setup

Each new Node.js Pod runs `db-init` before starting its main container. The init container imports database settings and application credentials through `envFrom` and obtains the root password through `secretKeyRef`.

It waits for a successful authenticated MySQL query, creates the `ivolve` database if necessary, creates `app_user` if absent, and grants access to `ivolve.*`. The main application uses `app_user`, not root.

The original task requirements were verified manually: the database and user existed, the expected grants were present, both init containers completed with exit code 0, and the application user could access `ivolve` but was denied access to the `mysql` system database. The main container did not expose a `DB_ROOT_PASSWORD` environment variable.

The script is repeatable for existing users with unchanged credentials; `CREATE USER IF NOT EXISTS` does not rotate passwords. The lab SQL interpolation assumes passwords without SQL-sensitive quote or backslash characters. The retry loop has no overall timeout. Initialization runs per new Pod, not every main-container restart.

## Persistent Storage and Scheduling

Both workloads tolerate the existing worker taint `node=worker:NoSchedule`. A toleration permits scheduling; it does not force placement. PV node affinity constrains consumers to `statefulset-lab-worker`.

| Workload | Worker hostPath | Container mount | Capacity |
|---|---|---|---|
| Node.js | /mnt/task06-nodejs | /data | 1Gi |
| MySQL | /mnt/task06-mysql | /var/lib/mysql | 2Gi |

Both PVs are statically provisioned with an empty `storageClassName`, explicit PVC `volumeName`, ReadWriteOnce access and Retain reclaim policy. RWO permits multiple Pods on one node. The declared capacities are not enforced hostPath quotas. MySQL uses Recreate to avoid overlapping instances during Deployment updates. Actual Node.js writes to `/data` were not verified.

## Deployment Guide

### Prerequisites

Docker, Kind, kubectl, sufficient resources, and access to the specified images. The original context was `kind-statefulset-lab`. The manifests and proxy configuration assume the worker name `statefulset-lab-worker`; adapt them for other clusters. Review the application image and its provenance before use; its contents have not been fully audited for embedded credentials.

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl create namespace ivolve-task06 --dry-run=client -o yaml | kubectl apply -f -
```

### Configure credentials

```bash
cp secret.example.yml secret.yml
cp app-secret.example.yml app-secret.yml
chmod 600 secret.yml app-secret.yml
```

Edit both local files and replace placeholders with distinct strong lab passwords compatible with the current init script. Never apply the example files unchanged. Confirm Git ignores both local files:

```bash
git check-ignore secret.yml app-secret.yml
```

Base64 encoding is not encryption. Changing a Secret does not automatically rotate credentials in an initialized MySQL data directory.

### Deploy workloads

```bash
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
kubectl apply -f app-secret.yml
kubectl apply -f nodejs-storage.yml
kubectl apply -f mysql-storage.yml
kubectl apply -f mysql-service.yml
kubectl apply -f mysql-deployment.yml
kubectl apply -f nodejs-deployment.yml
kubectl apply -f nodejs-service.yml
kubectl get deployments,pods,svc,pvc -n ivolve-task06
kubectl get pv task06-nodejs-pv task06-mysql-pv
```

Do not use `kubectl apply -f .` because the directory contains Secret templates.

### External access

Kind nodes are Docker containers, so NodePort does not automatically publish the port on the Ubuntu VM. Nginx runs outside Kubernetes on the Docker `kind` network and forwards VM port 9090 to the worker's NodePort 30080. The configuration uses Docker DNS (`127.0.0.11`) and variable-based upstream resolution to avoid hardcoding a worker IP.

```bash
docker run -d --name nginx-proxy --network kind -p 9090:80 \
  -v "$(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro" \
  --restart unless-stopped nginx:alpine
curl -I http://localhost:9090
```

Run the container creation command once; reuse an existing proxy if present. Keep the bind-mounted configuration file in place. From another machine with network access to the VM, browse to `http://<VM-IP>:9090`. This lab port is published on all interfaces and has no TLS or authentication.

### Verification

```bash
kubectl get pods -n ivolve-task06 -o wide
kubectl get endpointslices -n ivolve-task06
kubectl logs -n ivolve-task06 deployment/nodejs-app -c db-init
kubectl logs -n ivolve-task06 deployment/nodejs-app -c nodejs
kubectl exec -it -n ivolve-task06 deployment/mysql -- mysql -u root -p
```

```sql
SHOW DATABASES;
SELECT User, Host FROM mysql.user;
SHOW GRANTS FOR 'app_user'@'%';
```

## Database Migration and Recovery

The original MySQL deployment lacked a dedicated PVC. The migration was performed with planned application downtime:

1. Created an initial logical backup of `ivolve` using mysqldump.
2. Created and verified the new MySQL PV/PVC binding.
3. Scaled Node.js to zero and captured a final backup outside the repository.
4. Verified backup exit code 0 and restricted permissions to 600.
5. Restored the backup in an isolated temporary MySQL Docker container and compared the database with the original. Both contained no tables.
6. Removed the temporary container and attached the PVC to MySQL using the Recreate strategy.
7. Verified the `/var/lib/mysql` mount and restored the final backup with exit code 0.
8. Created a test table containing ID 1, deleted the MySQL Pod, and verified the row survived in its replacement.
9. Scaled Node.js back to two replicas; the init containers recreated application credentials as needed. HTTP access returned 200 OK.

Example backup command (run from the VM):

```bash
umask 077
kubectl exec -n ivolve-task06 deployment/mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -u root --single-transaction --databases ivolve' > ~/ivolve-final-backup.sql
```

Example restore command (only against the intended target, after reviewing the backup):

```bash
kubectl exec -i -n ivolve-task06 deployment/mysql -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -u root' < ~/ivolve-final-backup.sql
```

The logical backup did not include MySQL system users or grants. The restore test validated an empty database schema; the separate persistence test validated survival of a real test row across Pod replacement. It did not establish disaster recovery from worker or cluster loss.

## Troubleshooting and Incident Investigation

### 1. Port conflict and connection refused

Port-forwarding on 8080 failed because the address was already in use. Switching to 8081 avoided the conflict. A subsequent connection refused error occurred because the Node.js server had not started listening while database DNS resolution was failing (`getaddrinfo EAI_AGAIN mysql`). Running Pods alone did not prove application readiness.

### 2. Duplicate Pod IP addresses and CoreDNS failure

Cluster-wide inspection revealed conflicting addresses: CoreDNS and worker workloads shared 10.244.1.3 and 10.244.1.4; local-path-provisioner and lab MySQL shared 10.244.1.2. Node PodCIDRs were correctly allocated (control plane 10.244.0.0/24, worker 10.244.1.0/24). The current CNI configuration also specified the correct control-plane subnet. Runtime inspection confirmed incorrect sandbox IPs.

```bash
kubectl get pods -A -o wide
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODCIDR:.spec.podCIDR'
docker exec statefulset-lab-control-plane sh -c 'ls -l /etc/cni/net.d/; grep -R -n -E "subnet|ranges|type" /etc/cni/net.d/'
docker exec statefulset-lab-control-plane crictl pods --name coredns
```

CoreDNS Pods were recreated sequentially rather than rebuilding the cluster. Replacement addresses were 10.244.0.2 and 10.244.0.3. Direct DNS queries and normal application DNS lookup resolved `mysql` to 10.96.158.65. The original cause of the incorrect sandbox assignments was not conclusively established.

### 3. Recurrent DNS failure and incorrect kindnet routes

After a restart, Pod IPs were correct but cross-node DNS traffic timed out. Node routing tables lacked the correct remote PodCIDR routes. Runtime inspection showed stale HOST_IP and POD_IP environment values in the worker kindnet container, consistent with its incorrect node identification. Docker node IP changes were suspected, but the underlying trigger was not conclusively proven.

```bash
docker exec statefulset-lab-worker ip route
docker exec statefulset-lab-control-plane ip route
kubectl get pods -n kube-system -o wide
```

Sequential recreation of the affected kindnet Pods restored remote PodCIDR routes. DNS resolution and application connectivity recovered without recreating application Pods. Stale self-routes were observed; permanent prevention was not established. System Pod recreation can disrupt cluster networking and should not be performed blindly.

### 4. Ubuntu host DNS failure

Package installation failed with a temporary name-resolution error while direct IP connectivity worked. `/etc/resolv.conf` referenced the systemd-resolved stub, but the resolver service was unavailable. A temporary resolver configuration restored DNS, followed by installation/configuration of systemd-resolved. The service became active and hostname resolution succeeded. A reboot occurred during package installation; its cause was not established.

### 5. Persistent external access

NodePort worked from the VM using a Kind node IP, but was not published on VM localhost. An Nginx container on the Kind network provided a stable VM-side port without ongoing port-forwarding. Following one VM reboot, the proxy initially returned 502 and subsequently recovered without manual intervention. Backend startup timing is a plausible explanation, not a confirmed diagnosis.

### 6. Pending diagnostic Pod

An old curl-test Pod remained Pending and was removed during cleanup. Missing tolerations were suspected but not confirmed by scheduling events.

## Validation Summary

| Check | Observed result |
|---|---|
| Init containers | Both Completed; exit code 0 |
| Database and application user | Manually verified |
| Database privileges | Access to ivolve; system database access denied |
| DNS recovery | Successful service-name lookup |
| MySQL PV/PVC | Bound; mounted read/write at /var/lib/mysql |
| Backup and restore | Exit code 0; isolated restore successful |
| Data persistence | Test row ID 1 survived MySQL Pod replacement |
| Final workload state | Two Node.js Pods and one MySQL Pod Running; zero restarts at observation |
| Final external HTTP response | HTTP/1.1 200 OK through Nginx and Express |
| VM reboot recovery | Observed once after a transient 502 |
| Local Secret files | Ignored, untracked, no matching path history in locally available refs |
| Load distribution across replicas | Not independently verified |
| Metrics API | Not available |

## Production Considerations

This is a learning lab, not a production-ready or highly available system. Remaining improvements include:

- Application-specific startup, readiness and liveness probes.
- Measured CPU and memory requests and limits; monitoring and alerting.
- Durable CSI-backed storage, off-node backups and tested disaster recovery.
- Multiple workers, workload spreading and database high availability.
- Stronger least-privilege grants, network policies, secure credential rotation and external secret management.
- TLS, authenticated access where needed, and an Ingress or Gateway architecture.
- Image audit, immutable version pinning and secure CI/CD. Local Secret path checks do not prove that credentials never appeared elsewhere in repository history or image layers.
- Permanent resolution of the observed Kind networking recurrence.

## Key Learning Outcomes

Declarative workload management, service discovery, container initialization, database privilege separation, static storage provisioning, backup and recovery, external reverse proxy configuration, and evidence-driven troubleshooting across application, DNS, CNI and runtime layers.

## Author

**Abdulrhman Mohammed — Cloud & DevOps Engineer**

- GitHub: [abdu1rhman1](https://github.com/abdu1rhman1)
- LinkedIn: [Abdulrhman Mohammed](https://www.linkedin.com/in/abdulrhman-mohammed-b22609389/)
