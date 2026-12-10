# Task 06 — Node.js Application Deployment with Kubernetes ClusterIP Service

## Project Overview

This hands-on Kubernetes project demonstrates the deployment of a containerized Node.js application backed by MySQL on a multi-node Kind cluster. It covers declarative workload management, internal service discovery, configuration and secret injection, static persistent storage, scheduling constraints, and systematic troubleshooting of a real cluster networking issue.

A key outcome was identifying overlapping Pod IP addresses across two nodes, isolating a CoreDNS resolution failure, and restoring service-name resolution without rebuilding the cluster or deleting existing database workloads.

## Architecture

```mermaid
flowchart TD
    Client[Internal client] --> SVC[Node.js ClusterIP Service :80]
    SVC --> P1[Node.js Pod 1 :3000]
    SVC --> P2[Node.js Pod 2 :3000]
    CM[ConfigMap] -. Environment variables .-> P1
    CM -. Environment variables .-> P2
    SEC[Secret] -. Credentials .-> P1
    SEC -. Credentials .-> P2
    P1 --> MS[MySQL ClusterIP Service :3306]
    P2 --> MS
    MS --> DB[MySQL Pod]
    CM -. Database name .-> DB
    SEC -. Root password .-> DB
    P1 --> PVC[Shared PVC]
    P2 --> PVC
    PVC --> PV[Static PersistentVolume]
    PV --> HP[Worker hostPath]
```

The Node.js application uses the DNS name `mysql` to discover the database service. Both application replicas mount the same PVC on the worker node. For local browser testing, `kubectl port-forward` selects a single backing Pod; it does not exercise ClusterIP load balancing.

## Technology Stack

| Technology | Purpose |
|---|---|
| Kubernetes | Workload orchestration and service discovery |
| Kind | Local Kubernetes cluster running nodes as Docker containers |
| Docker / Docker Hub | Application image packaging and distribution |
| Node.js | Application runtime |
| MySQL 8.0 | Relational database |
| CoreDNS | Kubernetes DNS resolution |
| kindnet / CNI | Pod networking and IP allocation |
| kubectl / crictl | Kubernetes and container runtime diagnostics |
| YAML | Declarative resource configuration |
| Linux (Ubuntu VM) | Lab environment |

## Repository Structure

```text
Task-06-Node.js-App-Deployment-with-ClusterIP-service/
├── configmap.yml
├── secret.yml                 # Local only; do not commit credentials
├── nodejs-deployment.yml
├── nodejs-service.yml
├── nodejs-storage.yml
├── mysql-service.yml
├── mysql-deployment.yml
└── README.md
```

## Kubernetes Resources

| Resource | Name | Configuration |
|---|---|---|
| Namespace | ivolve-task06 | Workload isolation |
| ConfigMap | nodejs-config | DB_HOST=mysql, DB_NAME=ivolve |
| Secret | nodejs-secret | Database credentials |
| Deployment | nodejs-app | 2 replicas; abdu1rhman/ivolve-app:1.0 |
| Service | nodejs-service | ClusterIP; 80 → 3000 |
| Deployment | mysql | 1 replica; mysql:8.0 |
| Service | mysql | ClusterIP; 3306 → 3306 |
| PersistentVolume | task06-nodejs-pv | 1Gi; RWO; Retain; hostPath |
| PersistentVolumeClaim | nodejs-pvc | 1Gi; statically bound to the named PV |

### Configuration and Secrets

The ConfigMap stores non-sensitive database settings. The Secret stores database credentials. Node.js imports both resources using `envFrom`, while MySQL maps individual keys using `valueFrom` to `MYSQL_ROOT_PASSWORD` and `MYSQL_DATABASE`.

The database image initializes these settings when its data directory is empty. Changing environment variables does not automatically change credentials in an already initialized database.

### Scheduling

The lab uses an existing Kind cluster with one control-plane node and one worker node. The worker has the taint `node=worker:NoSchedule`. Both Deployments include a matching toleration:

```yaml
tolerations:
  - key: node
    operator: Equal
    value: worker
    effect: NoSchedule
```

A toleration permits scheduling on a tainted node; it does not force placement. The PV node affinity additionally constrains the application Pods to the worker hosting the storage.

### Persistent Storage

The static PV uses `/mnt/task06-nodejs` inside the Kind worker node and is mounted at `/data` in the Node.js containers. The PVC explicitly references the PV using `volumeName`. Both resources specify an empty `storageClassName` to avoid default dynamic provisioning.

`ReadWriteOnce` allows read/write mounting from one node, including multiple Pods on that same node. `Retain` preserves the underlying data when the claim is released. The declared 1Gi capacity is not an enforced filesystem quota for hostPath. Actual application writes to `/data` have not been verified. MySQL has no dedicated PVC in this lab.

## Deployment Guide

### Prerequisites

- Docker, Kind and kubectl installed and configured.
- A running Kind cluster with a worker named `statefulset-lab-worker`, or updated PV node affinity matching your worker.
- Access to the application image `abdu1rhman/ivolve-app:1.0` and `mysql:8.0`.
- Sufficient CPU, memory and disk resources.

Check the active context before applying manifests to avoid modifying another cluster:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl describe node statefulset-lab-worker
```

The original lab used `kind-statefulset-lab`. The worker taint already existed. For a dedicated equivalent lab only, it can be configured with:

```bash
kubectl taint nodes statefulset-lab-worker node=worker:NoSchedule
```

### Create the Namespace and Secret

```bash
kubectl create namespace ivolve-task06 --dry-run=client -o yaml | kubectl apply -f -
```

Create `secret.yml` locally with a unique lab password, replacing the placeholder before applying:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nodejs-secret
  namespace: ivolve-task06
type: Opaque
stringData:
  DB_USER: root
  DB_PASSWORD: "REPLACE_WITH_YOUR_LAB_PASSWORD"
```

```bash
chmod 600 secret.yml
```

Ensure `secret.yml` is excluded by `.gitignore`. Kubernetes Secret values encoded in Base64 are not encrypted by that encoding. Never publish real credentials. If a credential has been exposed, rotate it and update the database and application consistently.

### Apply the Manifests

```bash
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
kubectl apply -f nodejs-storage.yml
kubectl apply -f mysql-service.yml
kubectl apply -f mysql-deployment.yml
kubectl apply -f nodejs-deployment.yml
kubectl apply -f nodejs-service.yml
```

### Verify the Resources

```bash
kubectl get deployments,pods,svc,pvc -n ivolve-task06
kubectl get pv task06-nodejs-pv
kubectl get pods -n ivolve-task06 -o wide
kubectl get endpointslices -n ivolve-task06
kubectl logs -n ivolve-task06 -l app=nodejs-app --prefix=true --tail=20
```

Expected infrastructure state: two Node.js Pods, one MySQL Pod, two ClusterIP Services and a bound PVC. Running Pods alone do not establish application health.

### Access the Application

In one terminal:

```bash
kubectl port-forward -n ivolve-task06 svc/nodejs-service 8081:80
```

In a second terminal on the same machine:

```bash
curl -i http://127.0.0.1:8081/
```

Alternatively, open `http://localhost:8081` inside the Ubuntu VM. Keep the port-forward terminal running. The expected result is an HTTP response from the application; final HTTP success was not captured in the available lab evidence.

### Verify Internal Service Connectivity

The following is a recommended follow-up test, not a recorded successful result. The temporary Pod includes the worker toleration to avoid the scheduling issue suspected in the original curl-test Pod.

```bash
kubectl run curl-verify -n ivolve-task06 --rm -it --restart=Never \
  --image=curlimages/curl \
  --overrides='{"spec":{"tolerations":[{"key":"node","operator":"Equal","value":"worker","effect":"NoSchedule"}]}}' \
  -- sh -c 'for i in 1 2 3 4 5 6; do curl -fsS http://nodejs-service/; echo; done'
```

To establish that both replicas actually receive traffic, correlate requests with per-Pod access logs or expose a diagnostic instance identifier. Identical HTTP responses alone cannot prove distribution.

## Troubleshooting and Incident Investigation

### Incident 1 — Local Port Already in Use

**Symptom:** Port forwarding on local port 8080 failed with `bind: address already in use`.

**Action:** Switched to local port 8081 rather than stopping an existing process.

```bash
kubectl port-forward -n ivolve-task06 svc/nodejs-service 8081:80
```

**Result:** The local listener started successfully. The process occupying 8080 was not identified; the port change avoided interfering with existing services.

### Incident 2 — Application Connection Refused

The port-forward listener started, but forwarding a request failed:

```text
failed to connect to localhost:3000 inside namespace
connect: connection refused
error: lost connection to pod
```

A subsequent curl request to local port 8081 failed because the forwarding process had exited.

Initial inspection showed both Node.js replicas and MySQL in `1/1 Running` state:

```bash
kubectl get pods -n ivolve-task06 -o wide
kubectl logs -n ivolve-task06 -l app=nodejs-app --all-containers=true --prefix=true --tail=50
```

Both Node.js replicas repeatedly reported:

```text
Attempting to connect to MySQL...
Connection error: getaddrinfo EAI_AGAIN mysql
Retrying in 5 seconds...
```

This isolated a name-resolution failure before database authentication. The application was not accepting connections on the expected port at the time of the forwarding attempt. Without a readiness probe, the reported Running/Ready state did not establish that the HTTP application was operational.

### Incident 3 — DNS Failure and Duplicate Pod IP Addresses

#### Step 1: Verify the Database Service

```bash
kubectl get svc mysql -n ivolve-task06
```

Observed result:

```text
NAME    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)
mysql   ClusterIP   10.96.158.65   <none>        3306/TCP
```

The Service existed in the correct namespace. Its absence was ruled out as the immediate explanation.

#### Step 2: Inspect CoreDNS and Cluster-wide Pod Addresses

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get pods -A -o wide
```

Both CoreDNS replicas reported Running, but cluster-wide inspection revealed duplicate Pod IPs across nodes:

| Control-plane workload | Worker workload | Duplicate IP |
|---|---|---|
| CoreDNS | Node.js | 10.244.1.4 |
| CoreDNS | Existing MySQL StatefulSet | 10.244.1.3 |
| local-path-provisioner | Lab MySQL | 10.244.1.2 |

Unlike ordinary Pod IPs, shared node IPs for host-networked system components are expected and were not treated as this fault.

#### Step 3: Verify Node PodCIDR Allocation

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODCIDR:.spec.podCIDR'
```

| Node | Allocated PodCIDR |
|---|---|
| statefulset-lab-control-plane | 10.244.0.0/24 |
| statefulset-lab-worker | 10.244.1.0/24 |

The allocated ranges did not overlap. However, the affected control-plane Pods had addresses from the worker's range.

#### Step 4: Inspect the CNI Configuration

Kind nodes run as Docker containers, allowing inspection of their local networking configuration:

```bash
docker exec statefulset-lab-control-plane sh -c 'ls -l /etc/cni/net.d/; grep -R -n -E "subnet|ranges|type" /etc/cni/net.d/'
```

The current `10-kindnet.conflist` contained the `ptp` plugin, `host-local` IPAM and the correct subnet `10.244.0.0/24`. No CNI configuration change was made.

#### Step 5: Confirm Runtime-level Pod Addresses

```bash
docker exec statefulset-lab-control-plane crictl pods --name coredns
docker exec statefulset-lab-control-plane crictl inspectp 4e163607ae37c | grep -A 6 '"network"'
docker exec statefulset-lab-control-plane crictl inspectp d4822fce6bd28 | grep -A 6 '"network"'
```

The active sandboxes reported `10.244.1.3` and `10.244.1.4`, confirming that the runtime also recorded the conflicting addresses. Sandbox IDs are specific to the original incident; obtain current IDs before repeating this diagnostic.

**Identified fault:** Incorrect and conflicting Pod IP assignments affected CoreDNS reachability despite correct current PodCIDR and CNI configuration. The original event that caused these assignments was not conclusively established.

#### Step 6: Perform a Controlled Recovery

Rather than rebuilding the cluster or restarting all workloads, one CoreDNS Pod was deleted and recreated by its Deployment:

```bash
kubectl delete pod -n kube-system coredns-559f6c778d-nfqxr
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide -w
```

The replacement became `1/1 Running` with the correct IP `10.244.0.2`. A normal DNS lookup initially still failed while the second conflicting CoreDNS replica remained active.

A direct query from Node.js to the replacement DNS server isolated its functionality:

```bash
kubectl exec -n ivolve-task06 deploy/nodejs-app -- node -e 'const r = new (require("dns").Resolver)(); r.setServers(["10.244.0.2"]); r.resolve4("mysql.ivolve-task06.svc.cluster.local", (e, a) => console.log(e ? e.code : a))'
```

Observed result:

```text
[ '10.96.158.65' ]
```

After confirming the replacement could resolve the database service from the worker, the remaining conflicting CoreDNS Pod was deleted:

```bash
kubectl delete pod -n kube-system coredns-559f6c778d-4dtrl
```

These are historical Pod names, not reusable identifiers. CoreDNS replacement can temporarily affect cluster-wide DNS; inspect current replicas and perform changes sequentially.

#### Step 7: Validate Normal DNS Resolution

```bash
kubectl exec -n ivolve-task06 deploy/nodejs-app -- node -e 'require("dns").lookup("mysql", (e, a) => console.log(e ? e.code : a))'
```

Observed result:

```text
10.96.158.65
```

**Confirmed recovery:** Normal service-name resolution succeeded from the tested Node.js Pod. No database workload was deleted as part of the DNS recovery.

### Additional Observation — Pending Diagnostic Pod

The original `curl-test` Pod remained Pending. A likely explanation is missing tolerations on a cluster with tainted nodes, but its scheduling events were not captured to confirm this.

Recommended diagnostic:

```bash
kubectl describe pod curl-test -n ivolve-task06
```

## Validation Summary

| Check | Evidence / Status |
|---|---|
| Two Node.js replicas scheduled | Confirmed Running on worker |
| MySQL workload scheduled | Confirmed Running |
| MySQL ClusterIP Service | Confirmed: 10.96.158.65:3306 |
| Duplicate Pod IPs | Confirmed through kubectl and runtime inspection |
| Replacement CoreDNS correct subnet | Confirmed: 10.244.0.2 |
| Direct DNS query to replacement | Successful |
| Normal DNS lookup from Node.js | Successful |
| Database authentication and HTTP response | Final verification not recorded |
| Load distribution across both replicas | Follow-up verification required |
| PVC binding and application data persistence | Follow-up verification required |
| Remaining local-path-provisioner IP conflict | Follow-up inspection required |

## Production Considerations

This project is a learning lab, not a production-ready deployment. Future improvements include:

- Readiness, liveness and startup probes based on actual application behavior.
- CPU and memory requests and limits based on measured workloads.
- Durable MySQL storage, backups and tested recovery procedures.
- Multiple workers, workload spreading and storage suitable for cross-node availability.
- Least-privilege database credentials, secure secret management and network policies.
- Ingress or Gateway API with TLS where external access is required.
- Monitoring, centralized logging, alerting and automated delivery pipelines.
- Autoscaling where workload demand and metrics justify it.

## Key Learning Outcomes

- Deploy and manage containerized applications declaratively with Kubernetes.
- Connect application and database workloads through ClusterIP Services and DNS.
- Separate configuration from credentials and inject both into containers.
- Configure static PV/PVC binding and node-aware scheduling.
- Distinguish container lifecycle status from actual application readiness.
- Investigate failures across application logs, Services, DNS, PodCIDRs, CNI and the container runtime.
- Apply a limited recovery, validate its effect, and avoid unnecessary disruption to unrelated workloads.

## Author

**Abdulrhman Mohammed** — Cloud & DevOps Engineer

- GitHub: [abdu1rhman1](https://github.com/abdu1rhman1)
- LinkedIn: [Abdulrhman Mohammed](https://www.linkedin.com/in/abdulrhman-mohammed-b22609389/)

