# CKA Certified Kubernetes Administrator — Exam-Ready One-Shot Guide


> **Unofficial community study guide.** This guide is not affiliated with or endorsed by the exam vendor. Exam objectives, versions, prices, and policies can change. Always verify the official exam page before booking.  
> **Last reviewed:** 2026-06-15

**Target exam:** Certified Kubernetes Administrator (CKA)  
**Audience:** Cloud Engineer / DevOps / Kubernetes administrator candidate  
**Goal:** Teach you the practical knowledge and command patterns needed to pass CKA and operate Kubernetes clusters.

> Important truth: CKA is not a memorization exam. It is a live, hands-on, command-line exam. You pass by being fast with `kubectl`, YAML, troubleshooting, cluster components, networking, storage, scheduling, and kubeadm-level administration.

---

## 0. Current CKA exam facts

The CKA is created by the Linux Foundation and CNCF. It is an online, proctored, performance-based exam where you solve tasks from the command line in real Kubernetes clusters.

As of the latest public Linux Foundation/CNCF information checked for this document:

| Item | Detail |
|---|---|
| Exam name | Certified Kubernetes Administrator |
| Short name | CKA |
| Format | Hands-on, command-line, performance-based |
| Duration | 2 hours |
| Passing score | 66% or above |
| Current environment | Check the official Linux Foundation CKA page before booking. At last review: Kubernetes v1.34; the exam environment aligns with recent Kubernetes minor versions after the release window. |
| Validity | 2 years |
| Prerequisites | None |
| Main domains | Cluster Architecture/Installation/Configuration, Workloads/Scheduling, Services/Networking, Storage, Troubleshooting |

Official references:
- Linux Foundation CKA page: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- Linux Foundation CKA/CKAD/CKS FAQ: https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks
- CNCF curriculum repo: https://github.com/cncf/curriculum

---

# PART 1 — Kubernetes mental model

## 1. What Kubernetes is

Kubernetes is a container orchestration platform.

It manages:
- Running containers
- Scaling apps
- Restarting failed apps
- Networking between apps
- Service discovery
- Config and secrets
- Storage attachment
- Rolling updates
- Cluster scheduling
- Health checks

Simple mental model:

```text
You declare desired state.
Kubernetes constantly tries to make actual state match desired state.
```

Example:

You say:

```text
I want 3 replicas of nginx.
```

Kubernetes ensures 3 nginx Pods are running. If one dies, Kubernetes creates another.

---

## 2. Control plane vs worker nodes

A Kubernetes cluster has:

```text
Control plane = brain
Worker nodes = where applications run
```

### Control plane components

| Component | Purpose |
|---|---|
| kube-apiserver | Front door of Kubernetes API |
| etcd | Cluster database |
| kube-scheduler | Chooses nodes for Pods |
| kube-controller-manager | Runs controllers that reconcile desired state |
| cloud-controller-manager | Integrates with cloud provider APIs |

### Worker node components

| Component | Purpose |
|---|---|
| kubelet | Node agent; talks to API server and runs Pods |
| kube-proxy | Service networking rules |
| container runtime | Runs containers, usually containerd |
| CNI plugin | Pod networking |
| CSI plugin | Storage integration |

Exam memory:

- API server down → cluster management broken.
- etcd down/corrupt → cluster state problem.
- scheduler down → existing Pods run, new unscheduled Pods remain Pending.
- kubelet down → node becomes NotReady, Pod management breaks.
- kube-proxy/CNI broken → networking/service problems.

---

## 3. Kubernetes objects you must master

| Object | Purpose |
|---|---|
| Pod | Smallest deployable unit |
| ReplicaSet | Maintains identical Pod replicas |
| Deployment | Manages ReplicaSets and rolling updates |
| StatefulSet | Stable identity/storage for stateful apps |
| DaemonSet | One Pod per node or selected node |
| Job | Run task to completion |
| CronJob | Scheduled Job |
| Service | Stable network endpoint for Pods |
| Ingress | HTTP/HTTPS routing into cluster |
| Gateway API | Modern traffic routing API |
| ConfigMap | Non-sensitive config |
| Secret | Sensitive config, base64 encoded and optionally encrypted |
| PersistentVolume | Cluster storage resource |
| PersistentVolumeClaim | User request for storage |
| StorageClass | Dynamic storage provisioning |
| Namespace | Logical separation |
| ServiceAccount | Identity for Pods |
| Role/ClusterRole | RBAC permissions |
| RoleBinding/ClusterRoleBinding | Attach permissions to subjects |
| NetworkPolicy | Pod-level network firewall |
| Node | Worker machine |
| CRD | Custom Resource Definition |
| Operator | Controller that manages custom resources |

---

# PART 2 — Exam survival setup

## 4. You must be fast with kubectl

CKA is timed. Do not write every YAML from scratch.

Use these patterns:

```bash
kubectl run nginx --image=nginx
kubectl create deployment web --image=nginx --replicas=3
kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP
kubectl create service clusterip web --tcp=80:80
kubectl create configmap app-config --from-literal=MODE=prod
kubectl create secret generic app-secret --from-literal=password='mypassword'
```

Generate YAML without creating:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP --dry-run=client -o yaml > svc.yaml
```

Apply YAML:

```bash
kubectl apply -f file.yaml
```

Delete:

```bash
kubectl delete -f file.yaml
kubectl delete pod nginx
```

Edit live object:

```bash
kubectl edit deployment web
```

Explain fields:

```bash
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
kubectl explain networkpolicy.spec
```

---

## 5. Aliases and shell speed

In the exam, create these immediately if allowed in your shell:

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"
```

Then:

```bash
k get pods
k run nginx --image=nginx $do > pod.yaml
k delete pod badpod $now
```

Set default namespace for current context:

```bash
kubectl config set-context --current --namespace=dev
```

Show current context:

```bash
kubectl config current-context
```

Switch context:

```bash
kubectl config use-context <context-name>
```

**Exam warning:** Many CKA tasks use different clusters/contexts. Always read the task and switch context if instructed.

---

## 6. Must-know kubectl commands

### Get resources

```bash
kubectl get pods
kubectl get pods -A
kubectl get pods -o wide
kubectl get deploy,rs,pods,svc
kubectl get all -n default
kubectl get nodes
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Describe resources

```bash
kubectl describe pod <pod>
kubectl describe node <node>
kubectl describe deployment <deploy>
kubectl describe svc <service>
kubectl describe pvc <pvc>
```

### Logs

```bash
kubectl logs <pod>
kubectl logs <pod> -c <container>
kubectl logs -f <pod>
kubectl logs --previous <pod>
```

`--previous` is important for CrashLoopBackOff.

### Exec

```bash
kubectl exec -it <pod> -- sh
kubectl exec <pod> -- env
kubectl exec <pod> -- cat /etc/resolv.conf
```

### Scale

```bash
kubectl scale deployment web --replicas=5
```

### Rollout

```bash
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl set image deployment/web nginx=nginx:1.25
```

### Labels

```bash
kubectl label pod nginx app=web
kubectl label node worker1 disk=ssd
kubectl get pods -l app=web
kubectl get pods --show-labels
```

### Annotations

```bash
kubectl annotate pod nginx description="test pod"
```

### JSONPath

```bash
kubectl get pod nginx -o jsonpath='{.status.podIP}'
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'
```

---

# PART 3 — Cluster architecture, installation, and configuration

This is a major CKA domain.

## 7. kubeadm cluster basics

`kubeadm` is used to bootstrap Kubernetes clusters.

### Initialize control plane

```bash
kubeadm init
```

Common options:

```bash
kubeadm init --pod-network-cidr=10.244.0.0/16
```

After init:

```bash
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

Install CNI plugin after init, otherwise nodes may stay NotReady.

### Join worker node

The control plane gives a command like:

```bash
kubeadm join <control-plane-ip>:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

Generate new token:

```bash
kubeadm token create --print-join-command
```

### Check kubeadm

```bash
kubeadm version
kubeadm token list
kubeadm upgrade plan
```

---


## 7.5 Highly available control plane

CKA expects you to understand what makes a control plane highly available, even if the task environment is often a small lab cluster.

A highly available control plane usually has:

| Component | HA design |
|---|---|
| kube-apiserver | Multiple API server instances behind a load balancer |
| etcd | Odd-numbered etcd members, usually 3 or 5 |
| kube-scheduler | Multiple instances with leader election |
| kube-controller-manager | Multiple instances with leader election |
| Control plane endpoint | Stable DNS name or load balancer endpoint used by kubeadm and kubeconfigs |

kubeadm-style idea:

```bash
kubeadm init \
  --control-plane-endpoint "k8s-api.example.com:6443" \
  --upload-certs
```

Join another control plane node:

```bash
kubeadm join k8s-api.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <certificate-key>
```

Exam memory:

```text
HA control plane = stable API endpoint + multiple control plane nodes + healthy etcd quorum.
```

Troubleshooting clues:

- If etcd quorum is lost, the cluster cannot reliably store or read state.
- If the API endpoint/load balancer is wrong, `kubectl` and node joins fail.
- If one scheduler/controller-manager instance fails, another should take leadership.

---

## 8. Static Pods

Static Pods are managed directly by kubelet, not by the API server.

Default manifest path:

```text
/etc/kubernetes/manifests/
```

Common static Pods on kubeadm control plane:

```text
/etc/kubernetes/manifests/kube-apiserver.yaml
/etc/kubernetes/manifests/kube-controller-manager.yaml
/etc/kubernetes/manifests/kube-scheduler.yaml
/etc/kubernetes/manifests/etcd.yaml
```

If you edit a static Pod manifest, kubelet restarts it automatically.

Troubleshooting:

```bash
ls /etc/kubernetes/manifests/
crictl ps
crictl logs <container-id>
journalctl -u kubelet
```

Exam pattern:

- Control plane component broken → inspect `/etc/kubernetes/manifests`.
- API server not starting → check `kube-apiserver.yaml`, cert paths, flags, logs.
- etcd problem → check `etcd.yaml`, certs, data dir, logs.

---

## 9. etcd backup and restore

etcd stores the cluster state. Backup/restore is very important for CKA.

### Find etcd details

For kubeadm clusters:

```bash
cat /etc/kubernetes/manifests/etcd.yaml
```

Look for:
- `--cert-file`
- `--key-file`
- `--trusted-ca-file`
- `--advertise-client-urls`
- `--data-dir`

### Backup etcd

Example:

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Check snapshot:

```bash
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db --write-out=table
```

### Restore etcd

```bash
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-restore
```

Then edit:

```bash
/etc/kubernetes/manifests/etcd.yaml
```

Change:

```text
--data-dir=/var/lib/etcd-restore
```

And update hostPath volume path if needed.

Kubelet restarts etcd from the static Pod manifest.

Exam memory:

```text
Backup = etcdctl snapshot save
Restore = etcdctl snapshot restore + point etcd manifest to restored data dir
```

---

## 10. Certificates

Kubernetes uses certificates heavily.

Useful paths:

```text
/etc/kubernetes/pki/
```

Check certificates:

```bash
kubeadm certs check-expiration
```

Renew certificates:

```bash
kubeadm certs renew all
```

Common cert files:

```text
ca.crt
apiserver.crt
apiserver.key
etcd/ca.crt
etcd/server.crt
etcd/server.key
```

Troubleshooting certificate errors:

```bash
journalctl -u kubelet
crictl logs <container-id>
kubectl get --raw='/readyz?verbose'
```

Exam pattern:

- `x509` errors → wrong/expired cert, SAN mismatch, wrong CA.

---

## 11. Upgrade a cluster

CKA may ask to upgrade Kubernetes using kubeadm.

General order:

```text
1. Upgrade kubeadm on control plane
2. kubeadm upgrade plan
3. kubeadm upgrade apply
4. Upgrade kubelet and kubectl
5. Restart kubelet
6. Drain and upgrade worker nodes one by one
```

### Control plane example

```bash
apt update
apt-cache madison kubeadm
apt-mark unhold kubeadm
apt-get install -y kubeadm=<version>
apt-mark hold kubeadm

kubeadm upgrade plan
kubeadm upgrade apply <target-version>
```

Upgrade kubelet/kubectl:

```bash
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=<version> kubectl=<version>
apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
```

### Worker node upgrade

From control plane:

```bash
kubectl drain worker1 --ignore-daemonsets
```

On worker:

```bash
apt-mark unhold kubeadm
apt-get install -y kubeadm=<version>
apt-mark hold kubeadm

kubeadm upgrade node

apt-mark unhold kubelet kubectl
apt-get install -y kubelet=<version> kubectl=<version>
apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
```

Back on control plane:

```bash
kubectl uncordon worker1
```

Exam memory:

```text
drain → upgrade → restart kubelet → uncordon
```

---

## 12. Node maintenance

### Cordon

Prevents new Pods from scheduling on node:

```bash
kubectl cordon worker1
```

### Drain

Evicts Pods safely:

```bash
kubectl drain worker1 --ignore-daemonsets
```

Sometimes needed:

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
```

### Uncordon

Allow scheduling again:

```bash
kubectl uncordon worker1
```

### Taints

Taint nodes to repel Pods:

```bash
kubectl taint nodes worker1 key=value:NoSchedule
```

Remove taint:

```bash
kubectl taint nodes worker1 key=value:NoSchedule-
```

---

## 13. Helm and Kustomize

CKA includes Helm and Kustomize basics.

### Helm

Helm is a package manager for Kubernetes.

Commands:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm install my-nginx bitnami/nginx
helm list
helm upgrade my-nginx bitnami/nginx
helm uninstall my-nginx
```

Render YAML without installing:

```bash
helm template my-nginx bitnami/nginx
```

Install with values:

```bash
helm install app ./chart -f values.yaml
```

### Kustomize

Kustomize modifies YAML without templates.

`kustomization.yaml` example:

```yaml
resources:
- deployment.yaml
- service.yaml

commonLabels:
  app: web

images:
- name: nginx
  newTag: "1.25"
```

Apply:

```bash
kubectl apply -k .
```

Build output:

```bash
kubectl kustomize .
```

---

## 14. CRDs and Operators

A CRD extends Kubernetes API.

Example:

```bash
kubectl get crd
kubectl describe crd <name>
```

An operator is a controller that manages custom resources.

Exam-level understanding:

```text
CRD = new API object type
Operator = controller that watches custom resources and performs actions
```

Example:

- `Certificate` resource managed by cert-manager.
- `Prometheus` resource managed by Prometheus Operator.

---

# PART 4 — Workloads and scheduling

## 15. Pod

A Pod runs one or more containers.

Basic Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: web
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

Create:

```bash
kubectl apply -f pod.yaml
```

Check:

```bash
kubectl get pod nginx -o wide
kubectl describe pod nginx
```

---

## 16. Multi-container Pod patterns

Common patterns:

| Pattern | Meaning |
|---|---|
| Sidecar | Helper container, e.g. log shipper |
| Ambassador | Proxy to external service |
| Adapter | Transform output/interface |

Example sidecar:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "while true; do echo hello >> /var/log/app.log; sleep 5; done"]
    volumeMounts:
    - name: logs
      mountPath: /var/log
  - name: sidecar
    image: busybox
    command: ["sh", "-c", "tail -f /var/log/app.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log
  volumes:
  - name: logs
    emptyDir: {}
```

---

## 17. Init containers

Init containers run before app containers.

Use for:
- Wait for dependency
- Prepare files
- Run setup scripts

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: init
    image: busybox
    command: ["sh", "-c", "echo ready > /work/status"]
    volumeMounts:
    - name: work
      mountPath: /work
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "cat /work/status && sleep 3600"]
    volumeMounts:
    - name: work
      mountPath: /work
  volumes:
  - name: work
    emptyDir: {}
```

---

## 18. Deployment

Deployment manages Pods and rolling updates.

Create:

```bash
kubectl create deployment web --image=nginx --replicas=3
```

YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

Update image:

```bash
kubectl set image deployment/web nginx=nginx:1.26
```

Rollout status:

```bash
kubectl rollout status deployment/web
```

Undo:

```bash
kubectl rollout undo deployment/web
```

History:

```bash
kubectl rollout history deployment/web
```

---

## 19. ReplicaSet

ReplicaSet maintains Pod count.

Usually you do not create ReplicaSets directly. Deployments create them.

Check:

```bash
kubectl get rs
```

Exam idea:

```text
Deployment → ReplicaSet → Pods
```

If Pods are duplicated unexpectedly, check selectors and labels.

---

## 20. DaemonSet

DaemonSet runs one Pod on every node or matching nodes.

Use for:
- Log agent
- Monitoring agent
- Network plugin
- Storage daemon

Example:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
      - name: agent
        image: busybox
        command: ["sh", "-c", "sleep 3600"]
```

Check:

```bash
kubectl get ds
kubectl describe ds log-agent
```

---

## 21. StatefulSet

StatefulSet is for stateful apps needing stable identity.

Provides:
- Stable Pod names: `mysql-0`, `mysql-1`
- Stable network identity
- Stable PVCs
- Ordered startup/shutdown

Use for:
- Databases
- Distributed systems
- Apps needing stable identity

Example headless service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
```

StatefulSet example:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 2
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
        image: mysql:8
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

---

## 22. Job and CronJob

### Job

Run task until completion.

```bash
kubectl create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(2000)'
```

YAML:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello
spec:
  completions: 1
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: hello
        image: busybox
        command: ["sh", "-c", "echo hello"]
```

### CronJob

Scheduled job:

```bash
kubectl create cronjob hello --image=busybox --schedule="*/5 * * * *" -- echo hello
```

YAML:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: hello
            image: busybox
            command: ["sh", "-c", "date; echo hello"]
```

---

## 23. ConfigMap

ConfigMaps store non-sensitive config.

Create:

```bash
kubectl create configmap app-config --from-literal=APP_MODE=prod
kubectl create configmap app-config-file --from-file=config.properties
```

Use as env:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "env && sleep 3600"]
    env:
    - name: APP_MODE
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_MODE
```

Use as volume:

```yaml
volumes:
- name: config
  configMap:
    name: app-config
```

---

## 24. Secret

Secrets store sensitive data.

Create:

```bash
kubectl create secret generic db-secret --from-literal=password='mypassword'
```

View:

```bash
kubectl get secret db-secret -o yaml
```

Decode:

```bash
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

Use as env:

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
```

Important:

```text
Kubernetes Secrets are base64 encoded, not automatically strongly encrypted unless encryption at rest is enabled for the cluster.
```

---

## 25. Resource requests and limits

Requests affect scheduling. Limits constrain runtime usage.

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

Meaning:

| Field | Purpose |
|---|---|
| CPU request | Scheduler reserves CPU |
| Memory request | Scheduler reserves memory |
| CPU limit | Max CPU usage; throttling |
| Memory limit | Max memory; exceeding may kill container |

Exam pattern:

- Pod Pending because insufficient CPU/memory → check requests and node capacity.
- Pod OOMKilled → memory limit too low or app memory issue.

---

## 26. Probes

Kubernetes uses probes to check container health.

| Probe | Purpose |
|---|---|
| livenessProbe | Restart container if unhealthy |
| readinessProbe | Remove Pod from Service endpoints if not ready |
| startupProbe | Give slow app time to start |

HTTP probe:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

TCP probe:

```yaml
readinessProbe:
  tcpSocket:
    port: 3306
  initialDelaySeconds: 5
```

Command probe:

```yaml
livenessProbe:
  exec:
    command: ["cat", "/tmp/healthy"]
```

Exam memory:

```text
Liveness = restart
Readiness = receive traffic or not
Startup = protect slow startup from liveness killing it too early
```

---

## 27. Scheduling

### Node selector

Simple node scheduling:

```bash
kubectl label node worker1 disk=ssd
```

Pod:

```yaml
spec:
  nodeSelector:
    disk: ssd
```

### Node affinity

More expressive scheduling:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: disk
          operator: In
          values:
          - ssd
```

Soft preference:

```yaml
preferredDuringSchedulingIgnoredDuringExecution:
- weight: 1
  preference:
    matchExpressions:
    - key: zone
      operator: In
      values:
      - zone-a
```

### Pod affinity / anti-affinity

Schedule Pods near or away from other Pods.

Anti-affinity example idea:

```text
Do not put all replicas on same node.
```

### Taints and tolerations

Taint node:

```bash
kubectl taint nodes worker1 dedicated=gpu:NoSchedule
```

Pod toleration:

```yaml
tolerations:
- key: "dedicated"
  operator: "Equal"
  value: "gpu"
  effect: "NoSchedule"
```

Taint effects:

| Effect | Meaning |
|---|---|
| NoSchedule | New Pods without toleration cannot schedule |
| PreferNoSchedule | Avoid if possible |
| NoExecute | Evict existing Pods without toleration |

### Manual scheduling

Set `nodeName`:

```yaml
spec:
  nodeName: worker1
```

This bypasses scheduler.

---

## 28. PriorityClass and preemption

PriorityClass gives Pods priority.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
description: "High priority pods"
```

Use:

```yaml
spec:
  priorityClassName: high-priority
```

Higher priority Pods can preempt lower priority Pods if needed.

---


## 28.5 HorizontalPodAutoscaler and workload autoscaling

HorizontalPodAutoscaler, or HPA, changes the replica count of a workload based on metrics such as CPU or memory.

Create an HPA imperatively:

```bash
kubectl autoscale deployment web --cpu-percent=60 --min=2 --max=10
```

Check HPA:

```bash
kubectl get hpa
kubectl describe hpa web
```

Example manifest:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
```

Important requirements:

- The workload should have resource requests, especially CPU requests.
- A metrics source such as Metrics Server must be available.
- HPA changes replicas; it does not change node count by itself.

Exam patterns:

| Symptom | Check |
|---|---|
| HPA shows unknown metrics | Metrics Server / metrics API |
| HPA does not scale as expected | CPU requests and current utilization |
| Pods cannot schedule after scale-out | Node capacity, taints, affinity, resource requests |

---

# PART 5 — Services and networking

## 29. Kubernetes networking model

Kubernetes expects:

```text
Every Pod can talk to every other Pod without NAT.
Every node can talk to every Pod.
Pods get their own IPs.
Services provide stable virtual IP/DNS.
```

CNI plugin implements Pod networking.

Examples:
- Calico
- Flannel
- Cilium
- Weave Net

---

## 30. Service types

A Service gives stable access to Pods selected by labels.

### ClusterIP

Default internal-only service.

```bash
kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP
```

YAML:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

### NodePort

Exposes service on each node IP at high port.

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### LoadBalancer

Creates cloud load balancer if cloud supports it.

```yaml
spec:
  type: LoadBalancer
```

### ExternalName

Maps service to external DNS name.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
```

---

## 31. Service troubleshooting

Check service:

```bash
kubectl get svc
kubectl describe svc web
kubectl get endpoints web
kubectl get endpointslices
```

If service has no endpoints:
- Selector does not match Pod labels.
- Pods are not Ready.
- Wrong namespace.
- Pods do not exist.

Check selector:

```bash
kubectl get svc web -o yaml
kubectl get pods --show-labels
```

Test from inside cluster:

```bash
kubectl run test --image=busybox --rm -it -- sh
wget -qO- http://web
nslookup web
```

Exam memory:

```text
Service selector must match Pod labels.
Readiness controls Service endpoint inclusion.
```

---

## 32. DNS and CoreDNS

Kubernetes DNS format:

```text
service.namespace.svc.cluster.local
```

Examples:

```text
web.default.svc.cluster.local
db.prod.svc.cluster.local
```

Test:

```bash
kubectl run dns-test --image=busybox --rm -it -- nslookup kubernetes.default
```

CoreDNS runs in `kube-system`:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get configmap coredns -n kube-system -o yaml
```

If DNS broken:
- Check CoreDNS Pods.
- Check CoreDNS ConfigMap.
- Check kube-dns service.
- Check Pod `/etc/resolv.conf`.
- Check CNI/networking.

---

## 33. Ingress

Ingress routes HTTP/HTTPS traffic to Services.

Requires an Ingress controller.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

Exam memory:

```text
Ingress resource alone is not enough. You need an Ingress controller.
```

Check:

```bash
kubectl get ingress
kubectl describe ingress web
kubectl get pods -n ingress-nginx
```

---

## 34. Gateway API

Gateway API is a newer, more expressive way to manage ingress and traffic routing.

Important objects:

| Object | Purpose |
|---|---|
| GatewayClass | Type of gateway/controller |
| Gateway | Actual gateway/listener |
| HTTPRoute | HTTP routing rules |
| TCPRoute/UDPRoute | TCP/UDP routing |
| ReferenceGrant | Cross-namespace reference permission |

Basic concept:

```text
GatewayClass → Gateway → Route → Service
```

Example HTTPRoute idea:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
  - name: web-gateway
  rules:
  - backendRefs:
    - name: web
      port: 80
```

For CKA, understand how to inspect and relate Gateway API resources if present:

```bash
kubectl get gatewayclass
kubectl get gateway
kubectl get httproute
kubectl describe httproute <name>
```

---

## 35. NetworkPolicy

NetworkPolicy controls Pod-to-Pod and Pod-to-external traffic.

Requires a CNI that supports NetworkPolicy, like Calico or Cilium.

Default behavior:

```text
If no NetworkPolicy selects a Pod, all traffic is allowed.
Once a NetworkPolicy selects a Pod for ingress/egress, only allowed traffic is allowed for that direction.
```

Deny all ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

Allow ingress to app=web from app=client:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-to-web
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: client
    ports:
    - protocol: TCP
      port: 80
```

Allow DNS egress:

```yaml
egress:
- to:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: kube-system
  ports:
  - protocol: UDP
    port: 53
```

Exam pattern:

- “Only allow frontend to talk to backend” → NetworkPolicy.
- “Deny all ingress by default” → NetworkPolicy with empty `podSelector`.
- “Policy not working” → CNI might not support NetworkPolicy.

---

# PART 6 — Storage

## 36. Kubernetes storage concepts

| Object | Purpose |
|---|---|
| Volume | Storage attached to Pod |
| emptyDir | Temporary Pod-local storage |
| hostPath | Node filesystem path |
| PersistentVolume | Cluster storage resource |
| PersistentVolumeClaim | Request for storage |
| StorageClass | Dynamic provisioning |
| CSI | Container Storage Interface |

---

## 37. emptyDir

Temporary storage created with Pod.

```yaml
volumes:
- name: cache
  emptyDir: {}
```

Data exists while Pod exists. If Pod is deleted, data is lost.

---

## 38. hostPath

Mounts path from node.

```yaml
volumes:
- name: host
  hostPath:
    path: /data
    type: DirectoryOrCreate
```

Use carefully. It binds Pod to node-specific data.

---

## 39. PersistentVolume and PersistentVolumeClaim

PV = actual storage.  
PVC = request for storage.

PV:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv1
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /data/pv1
```

PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: claim1
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

Pod using PVC:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo hello > /data/file; sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: claim1
```

---

## 40. Access modes

| Mode | Meaning |
|---|---|
| ReadWriteOnce | Mounted read-write by one node |
| ReadOnlyMany | Mounted read-only by many nodes |
| ReadWriteMany | Mounted read-write by many nodes |
| ReadWriteOncePod | Mounted read-write by one Pod |

Exam note:

Access mode support depends on storage provider.

---

## 41. Reclaim policy

| Policy | Meaning |
|---|---|
| Retain | Keep PV/data after PVC deletion |
| Delete | Delete storage after PVC deletion |
| Recycle | Deprecated/rare |

Exam pattern:

- Need keep data after PVC deletion → `Retain`.
- Dynamic cloud disk cleanup → often `Delete`.

---

## 42. StorageClass

StorageClass defines dynamic provisioning.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

PVC using StorageClass:

```yaml
spec:
  storageClassName: fast
```

Check:

```bash
kubectl get storageclass
kubectl describe storageclass <name>
```

Set default StorageClass:

```bash
kubectl patch storageclass fast -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

---


### Dynamic volume provisioning

Dynamic provisioning means Kubernetes creates a PV automatically when a PVC requests a StorageClass.

Flow:

```text
PVC references StorageClass → provisioner creates PV → PVC binds to PV → Pod mounts PVC
```

Typical PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast
  resources:
    requests:
      storage: 5Gi
```

Useful checks:

```bash
kubectl get storageclass
kubectl get pvc
kubectl describe pvc app-data
kubectl get pv
```

Exam patterns:

| Symptom | Likely issue |
|---|---|
| PVC stuck Pending | Missing/default StorageClass, bad provisioner, no matching PV, delayed binding |
| Pod stuck Pending because PVC Pending | Fix storage before troubleshooting the container |
| Storage waits for Pod scheduling | `volumeBindingMode: WaitForFirstConsumer` |

---

## 43. Storage troubleshooting

PVC Pending?

Check:

```bash
kubectl describe pvc <pvc>
kubectl get pv
kubectl get storageclass
```

Common causes:
- No matching PV.
- No default StorageClass.
- Requested size too big.
- Access mode mismatch.
- StorageClass/provisioner problem.
- `WaitForFirstConsumer` waits until Pod is scheduled.

Pod cannot mount volume?

Check:

```bash
kubectl describe pod <pod>
kubectl describe pv <pv>
kubectl describe pvc <pvc>
```

---

# PART 7 — Security and RBAC

## 44. Kubernetes API access flow

Request to API server goes through:

```text
Authentication → Authorization → Admission Control
```

Authentication: Who are you?  
Authorization: Are you allowed?  
Admission: Should the request be modified/denied by policies/controllers?

---

## 45. ServiceAccount

Pods use ServiceAccounts to call Kubernetes API.

Create:

```bash
kubectl create serviceaccount app-sa
```

Use in Pod:

```yaml
spec:
  serviceAccountName: app-sa
```

Check:

```bash
kubectl get sa
kubectl describe sa app-sa
```

---

## 46. RBAC

RBAC controls permissions.

Objects:

| Object | Scope | Purpose |
|---|---|---|
| Role | Namespace | Permissions in one namespace |
| ClusterRole | Cluster-wide | Permissions cluster-wide or reusable |
| RoleBinding | Namespace | Bind Role/ClusterRole to subject in namespace |
| ClusterRoleBinding | Cluster-wide | Bind ClusterRole cluster-wide |

Subjects:
- User
- Group
- ServiceAccount

### Role example

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: dev
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Imperative RBAC commands

Create Role:

```bash
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
```

Create RoleBinding:

```bash
kubectl create rolebinding read-pods \
  --role=pod-reader \
  --serviceaccount=dev:app-sa \
  -n dev
```

Create ClusterRole:

```bash
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes
```

Create ClusterRoleBinding:

```bash
kubectl create clusterrolebinding read-nodes \
  --clusterrole=node-reader \
  --serviceaccount=dev:app-sa
```

Check permissions:

```bash
kubectl auth can-i list pods
kubectl auth can-i list pods --as=system:serviceaccount:dev:app-sa -n dev
kubectl auth can-i get nodes --as=system:serviceaccount:dev:app-sa
```

Exam memory:

```text
Role = namespace permissions
ClusterRole = cluster-level permissions or reusable permission set
RoleBinding = binds in namespace
ClusterRoleBinding = binds cluster-wide
```

---

## 47. Admission and security context


Admission control runs after authentication and authorization. Admission plugins can mutate a request, validate a request, or reject a request before it is stored.

Exam-level examples:

| Admission concept | Meaning |
|---|---|
| NamespaceLifecycle | Prevents writes to terminating namespaces |
| NodeRestriction | Limits what kubelets can modify |
| ResourceQuota | Enforces namespace-level resource/object limits |
| LimitRange | Applies default/min/max resource constraints |
| Pod Security Admission | Enforces Pod security levels such as privileged, baseline, or restricted |

Useful commands:

```bash
kubectl get resourcequota -A
kubectl describe resourcequota -n <namespace>
kubectl get limitrange -A
kubectl describe limitrange -n <namespace>
kubectl label namespace dev pod-security.kubernetes.io/enforce=restricted
```

Exam pattern:

- Pod rejected immediately with a policy-style error → check admission controls, quotas, limit ranges, and namespace labels.
- Pod created but not running → troubleshoot scheduling, images, probes, resources, or runtime.

### SecurityContext

SecurityContext controls Linux/container security settings.

Pod-level or container-level.

Example:

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 3000
  fsGroup: 2000
```

Container:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
    - ALL
```

Privileged container:

```yaml
securityContext:
  privileged: true
```

Exam pattern:
- Run as non-root → `runAsUser`, `runAsNonRoot`.
- Drop Linux capabilities → `capabilities.drop`.
- Prevent privilege escalation → `allowPrivilegeEscalation: false`.

---

## 48. Image security basics

Pull private image:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass> \
  --docker-email=<email>
```

Use:

```yaml
imagePullSecrets:
- name: regcred
```

Image pull policy:

| Policy | Meaning |
|---|---|
| Always | Always pull |
| IfNotPresent | Pull if not local |
| Never | Never pull |

---

# PART 8 — Troubleshooting

Troubleshooting is the biggest skill for CKA.

## 49. General troubleshooting process

Always do:

```bash
kubectl get <resource> -o wide
kubectl describe <resource>
kubectl logs <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
```

For nodes:

```bash
kubectl get nodes -o wide
kubectl describe node <node>
journalctl -u kubelet
systemctl status kubelet
```

For control plane:

```bash
ls /etc/kubernetes/manifests
crictl ps
crictl logs <container-id>
journalctl -u kubelet
```

---

## 50. Pod states and causes

| State | Meaning | Common cause |
|---|---|---|
| Pending | Not scheduled or waiting for resources | No nodes/resources/PVC/toleration |
| ContainerCreating | Container being created | Image pull, volume mount, CNI |
| Running | Pod running | Good, maybe app issue |
| CrashLoopBackOff | Container repeatedly crashes | Bad command/app/config |
| ImagePullBackOff | Cannot pull image | Wrong image/tag/registry secret |
| ErrImagePull | Image pull failed | Wrong image/registry/network |
| OOMKilled | Memory exceeded | Memory limit too low/app issue |
| Completed | Finished successfully | Normal for Jobs |
| Error | Failed | Check logs/describe |

---

## 51. Pod Pending troubleshooting

```bash
kubectl describe pod <pod>
```

Look for events:
- Insufficient cpu
- Insufficient memory
- node(s) had taint
- PVC pending
- node affinity mismatch
- no nodes available

Fix examples:

Insufficient resources:
```bash
kubectl edit deployment <deploy>
# reduce resource requests or add capacity
```

Taint issue:
```yaml
tolerations:
- key: "dedicated"
  operator: "Equal"
  value: "gpu"
  effect: "NoSchedule"
```

Node selector mismatch:
```bash
kubectl get nodes --show-labels
kubectl label node worker1 disk=ssd
```

---

## 52. CrashLoopBackOff troubleshooting

```bash
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl describe pod <pod>
```

Common causes:
- Wrong command/args
- App exits immediately
- Missing config/env
- Cannot connect to dependency
- Permission error
- Bad image

Fix command example:

```yaml
command: ["sh", "-c", "sleep 3600"]
```

---

## 53. ImagePullBackOff troubleshooting

Check:

```bash
kubectl describe pod <pod>
```

Common causes:
- Wrong image name
- Wrong tag
- Private registry missing secret
- Registry unavailable
- Network/DNS issue

Fix:

```bash
kubectl set image deployment/web nginx=nginx:1.25
```

Private registry:

```yaml
imagePullSecrets:
- name: regcred
```

---

## 54. Service not working

Check service selector and endpoints:

```bash
kubectl get svc web -o yaml
kubectl get pods --show-labels
kubectl get endpoints web
```

No endpoints means service selector does not match ready Pods.

Fix label:

```bash
kubectl label pod <pod> app=web
```

Or fix service selector.

---

## 55. DNS not working

Test:

```bash
kubectl run test --image=busybox --rm -it -- nslookup kubernetes.default
```

Check CoreDNS:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system kube-dns
```

Check `/etc/resolv.conf` in Pod:

```bash
kubectl exec <pod> -- cat /etc/resolv.conf
```

---

## 56. Node NotReady

Check:

```bash
kubectl describe node <node>
ssh <node>
systemctl status kubelet
journalctl -u kubelet -xe
crictl ps
```

Common causes:
- kubelet down
- container runtime down
- CNI broken
- disk pressure
- memory pressure
- certificate issue
- node unreachable

Restart:

```bash
systemctl restart kubelet
systemctl restart containerd
```

Check kubelet config:

```bash
cat /var/lib/kubelet/config.yaml
```

---

## 57. Control plane troubleshooting

If `kubectl` cannot reach API server:

```bash
curl -k https://127.0.0.1:6443/healthz
systemctl status kubelet
journalctl -u kubelet
ls /etc/kubernetes/manifests/
crictl ps -a
crictl logs <apiserver-container-id>
```

Check static Pod manifests:

```bash
cat /etc/kubernetes/manifests/kube-apiserver.yaml
cat /etc/kubernetes/manifests/etcd.yaml
```

Common issues:
- Wrong manifest indentation
- Wrong cert path
- Wrong command flag
- etcd unavailable
- port conflict
- kubelet not running

---

## 58. Scheduler troubleshooting

If Pods stay Pending and no scheduling seems to happen:

```bash
kubectl get pods -n kube-system
kubectl logs -n kube-system kube-scheduler-<node>
```

For static scheduler:

```bash
cat /etc/kubernetes/manifests/kube-scheduler.yaml
crictl ps | grep scheduler
crictl logs <scheduler-container-id>
```

If kube-scheduler manifest is broken, fix it.

---

## 59. kubelet troubleshooting

Check kubelet:

```bash
systemctl status kubelet
journalctl -u kubelet -f
```

Common kubelet problems:
- Wrong config file
- Missing certs
- Container runtime down
- CNI not initialized
- Disk pressure

---

## 60. CNI troubleshooting

If Pods cannot communicate or nodes NotReady due to network:

```bash
kubectl get pods -n kube-system
kubectl describe node <node>
ls /etc/cni/net.d/
journalctl -u kubelet
```

Common message:

```text
network plugin is not ready: cni config uninitialized
```

Fix by installing/configuring CNI plugin.

---

# PART 9 — Full command cheat sheet

## 61. Create resources fast

```bash
kubectl run nginx --image=nginx
kubectl run nginx --image=nginx --port=80
kubectl run busybox --image=busybox -- sleep 3600

kubectl create deployment web --image=nginx --replicas=3
kubectl create namespace dev
kubectl create configmap cm --from-literal=key=value
kubectl create secret generic sec --from-literal=password=pass

kubectl expose deployment web --port=80 --target-port=80
kubectl expose pod nginx --port=80 --target-port=80
```

## 62. Generate YAML

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > dep.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml > svc.yaml
```

## 63. Inspect

```bash
kubectl get all
kubectl get all -A
kubectl get pod -o wide
kubectl describe pod <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs <pod>
kubectl logs <pod> --previous
```

## 64. Modify

```bash
kubectl edit deployment web
kubectl scale deployment web --replicas=5
kubectl set image deployment/web nginx=nginx:1.26
kubectl label pod nginx app=web
kubectl annotate pod nginx note=test
```

## 65. Delete

```bash
kubectl delete pod nginx
kubectl delete deployment web
kubectl delete -f file.yaml
kubectl delete pod bad --force --grace-period=0
```

## 66. Node operations

```bash
kubectl get nodes
kubectl describe node worker1
kubectl cordon worker1
kubectl drain worker1 --ignore-daemonsets
kubectl uncordon worker1
kubectl taint node worker1 dedicated=gpu:NoSchedule
kubectl taint node worker1 dedicated=gpu:NoSchedule-
```

## 67. RBAC

```bash
kubectl create sa app-sa -n dev
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
kubectl create rolebinding read-pods --role=pod-reader --serviceaccount=dev:app-sa -n dev
kubectl auth can-i list pods --as=system:serviceaccount:dev:app-sa -n dev
```

## 68. Context and namespace

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context>
kubectl config set-context --current --namespace=dev
```

---

# PART 10 — Practice tasks

Do these until you can finish them quickly.

## Task 1 — Pod creation

Create a Pod named `nginx-pod` using image `nginx:1.25` in namespace `web`.

Solution:

```bash
kubectl create ns web
kubectl run nginx-pod --image=nginx:1.25 -n web
kubectl get pod nginx-pod -n web
```

---

## Task 2 — Deployment and scale

Create deployment `web` with image `nginx`, 3 replicas. Scale to 5.

Solution:

```bash
kubectl create deployment web --image=nginx --replicas=3
kubectl scale deployment web --replicas=5
kubectl get deploy web
```

---

## Task 3 — Service

Expose deployment `web` on port 80 as ClusterIP service.

Solution:

```bash
kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP
kubectl get svc web
kubectl get endpoints web
```

---

## Task 4 — ConfigMap env

Create ConfigMap `app-config` with `MODE=prod`, use it in a Pod environment variable.

Solution:

```bash
kubectl create configmap app-config --from-literal=MODE=prod
kubectl run app --image=busybox --dry-run=client -o yaml -- sleep 3600 > app.yaml
```

Edit:

```yaml
env:
- name: MODE
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: MODE
```

Apply:

```bash
kubectl apply -f app.yaml
kubectl exec app -- env | grep MODE
```

---

## Task 5 — Secret

Create Secret `db-secret` with `password=secret123`, mount as env variable.

Solution:

```bash
kubectl create secret generic db-secret --from-literal=password=secret123
```

YAML env:

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
```

---

## Task 6 — Node selector

Label node `worker1` with `disk=ssd`. Create Pod scheduled only to that node label.

Solution:

```bash
kubectl label node worker1 disk=ssd
```

YAML:

```yaml
spec:
  nodeSelector:
    disk: ssd
```

---

## Task 7 — Taint/toleration

Taint node `worker1` with `dedicated=gpu:NoSchedule`. Create Pod that tolerates it.

Solution:

```bash
kubectl taint node worker1 dedicated=gpu:NoSchedule
```

Pod toleration:

```yaml
tolerations:
- key: "dedicated"
  operator: "Equal"
  value: "gpu"
  effect: "NoSchedule"
```

---

## Task 8 — PVC

Create PVC `data` requesting 1Gi storage.

Solution:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

---

## Task 9 — RBAC

Create ServiceAccount `viewer` in namespace `dev`. Allow it to list Pods in `dev`.

Solution:

```bash
kubectl create ns dev
kubectl create sa viewer -n dev
kubectl create role pod-viewer --verb=list,get,watch --resource=pods -n dev
kubectl create rolebinding viewer-binding --role=pod-viewer --serviceaccount=dev:viewer -n dev
kubectl auth can-i list pods --as=system:serviceaccount:dev:viewer -n dev
```

---

## Task 10 — NetworkPolicy

Allow only Pods with label `app=frontend` to access Pods with label `app=backend` on TCP 8080.

Solution:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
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

---

## Task 11 — Rollout

Update deployment `web` image to `nginx:1.26`, then roll back.

Solution:

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
kubectl rollout undo deployment/web
```

---

## Task 12 — Drain node

Drain worker node for maintenance, then return it to service.

Solution:

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon worker1
```

---

## Task 13 — etcd backup

Backup etcd snapshot to `/backup/etcd.db`.

Solution pattern:

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

---

## Task 14 — Troubleshoot ImagePullBackOff

A Pod is `ImagePullBackOff`.

Solution process:

```bash
kubectl describe pod <pod>
```

Check image name/tag. Fix:

```bash
kubectl set image deployment/<deploy> <container>=nginx:1.25
```

---

## Task 15 — Troubleshoot Service no endpoints

Service `web` has no endpoints.

Solution process:

```bash
kubectl get svc web -o yaml
kubectl get pods --show-labels
kubectl get endpoints web
```

Fix labels or selector.

---

# PART 11 — Exam decision rules

## 69. Fast service/object decisions

| Scenario | Kubernetes answer |
|---|---|
| Run one container | Pod |
| Maintain replicas and rolling updates | Deployment |
| Run one Pod per node | DaemonSet |
| Stable identity and storage | StatefulSet |
| Run task once | Job |
| Run task on schedule | CronJob |
| Internal stable endpoint | ClusterIP Service |
| Expose on node port | NodePort Service |
| Cloud external load balancer | LoadBalancer Service |
| HTTP host/path routing | Ingress or Gateway API |
| Non-sensitive config | ConfigMap |
| Sensitive config | Secret |
| Request storage | PVC |
| Dynamic storage | StorageClass |
| Pod network firewall | NetworkPolicy |
| Pod identity | ServiceAccount |
| Namespace permissions | Role + RoleBinding |
| Cluster permissions | ClusterRole + ClusterRoleBinding |
| Node scheduling constraint | nodeSelector / nodeAffinity |
| Repel Pods from node | Taint |
| Allow Pod onto tainted node | Toleration |
| App restart on unhealthy | livenessProbe |
| Remove from Service when not ready | readinessProbe |
| Slow startup protection | startupProbe |
| Cluster backup | etcd snapshot |
| Node maintenance | cordon/drain/uncordon |

---

## 70. Troubleshooting decision rules

| Symptom | First check |
|---|---|
| Pod Pending | `kubectl describe pod` events |
| CrashLoopBackOff | `kubectl logs --previous` |
| ImagePullBackOff | image name/tag/secret |
| Service no traffic | endpoints and selectors |
| DNS broken | CoreDNS Pods/logs/service |
| Node NotReady | kubelet/container runtime/CNI |
| API server down | static Pod manifests and kubelet |
| New Pods not scheduling | scheduler status/logs |
| PVC Pending | PV/StorageClass/events |
| NetworkPolicy not working | CNI support and selectors |
| RBAC denied | `kubectl auth can-i` |

---

# PART 12 — Final readiness test

You are exam-ready only when you can do these without searching random tutorials:

1. Create Pods, Deployments, Services, ConfigMaps, Secrets from command line.
2. Generate YAML with `--dry-run=client -o yaml`.
3. Use `kubectl explain` to find fields.
4. Troubleshoot Pending, CrashLoopBackOff, ImagePullBackOff.
5. Fix broken Services by checking selectors/endpoints.
6. Write a NetworkPolicy.
7. Create PVC and mount it into a Pod.
8. Create Role, RoleBinding, ServiceAccount, and test with `auth can-i`.
9. Cordon, drain, uncordon nodes.
10. Backup and restore etcd.
11. Understand static Pod manifests.
12. Upgrade cluster components using kubeadm workflow.
13. Check kubelet logs with `journalctl`.
14. Inspect control plane containers with `crictl`.
15. Switch context and namespace quickly.
16. Use official Kubernetes docs quickly during practice.
17. Finish 15–20 practical tasks in under 2 hours.

If you cannot do these yet, do not book the exam.  
If you can do these calmly, you are in a good position for CKA.

---

# PART 13 — One-day final review

Before exam day:

## Memorize commands

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"

k get pods -A
k describe pod
k logs --previous
k get events --sort-by=.metadata.creationTimestamp
k explain
k auth can-i
k rollout status
k drain --ignore-daemonsets
```

## Memorize troubleshooting

```text
Pending → describe/events/resources/taints/PVC
CrashLoopBackOff → logs --previous
ImagePullBackOff → image/secret
Service issue → selector/endpoints/readiness
DNS issue → CoreDNS
Node NotReady → kubelet/runtime/CNI
Control plane issue → static manifests + kubelet + crictl logs
```

## Memorize object choices

```text
Deployment = stateless app
StatefulSet = stable identity/storage
DaemonSet = one per node
Job = run once
CronJob = scheduled
Service = stable access
Ingress/Gateway = HTTP routing
PVC = storage request
NetworkPolicy = pod firewall
RBAC = permissions
```

---

# PART 14 — What to practice on your own machine

Use one of these:

## Option A: kind

```bash
kind create cluster
kubectl get nodes
```

## Option B: minikube

```bash
minikube start
kubectl get nodes
```

## Option C: kubeadm lab

Best for CKA cluster admin practice because you can break/fix real components.

Practice breaking:
- kubelet service
- static Pod manifest
- CoreDNS
- wrong Service selector
- bad image
- missing toleration
- Pending PVC
- expired/wrong cert path simulation
- etcd backup/restore

---

# Final message

CKA is passable if you train practically. This document gives you the knowledge, commands, YAML patterns, troubleshooting flows, and practice tasks. The final key is speed. Do not only read this file. Type the commands until your hands know them.

Your goal before the exam:

```text
Finish practical Kubernetes tasks calmly and accurately under time pressure.
```
