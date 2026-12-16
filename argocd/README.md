# ArgoCD - GitOps in Action 

ArgoCD homework from the DevOps Experts course: GitOps deployment of Helm charts, environment-specific values files, and sync hooks with sync waves.

## Environment
- Kubernetes in Docker Desktop (kind mode), `kubectl` from PowerShell
- ArgoCD installed in the `argocd` namespace from the official `stable` manifest
- ArgoCD UI via `kubectl port-forward svc/argocd-server -n argocd 8081:443` (`https://localhost:8081`, user `admin`)

## Task 1: Setting up ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
# initial admin password (PowerShell has no base64 -d)
$p = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"; [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($p))
kubectl port-forward svc/argocd-server -n argocd 8081:443
```
ArgoCD was already installed and working before this assignment, so I did not reset the cluster (other workloads were running on it).

## Task 2: Deploy a Jenkins using ArgoCD 

**Files:** [task2/task2-jenkins-app.yaml](task2/task2-jenkins-app.yaml)

An ArgoCD Application that deploys the Jenkins chart directly from `jenkinsci/helm-charts` (`charts/jenkins`) to the `jenkins` namespace, with automated sync and `CreateNamespace=true`.

```bash
kubectl port-forward svc/jenkins -n jenkins 8082:8080   # http://localhost:8082
```
**Result:** The Application is Healthy and Synced, and the Jenkins login page opens. The Service is ClusterIP, so it is reachable only through port-forward.

## Task 3: Deploy a Jenkins using ArgoCD with other values

**Files:** [task3/jenkins/](task3/jenkins/) (the chart), [task3/jenkins/values-nodeport.yaml](task3/jenkins/values-nodeport.yaml), [task3/task3-jenkins-app.yaml](task3/task3-jenkins-app.yaml)

```bash
cd /tmp
git clone https://github.com/jenkinsci/helm-charts.git
cp -r /tmp/helm-charts/charts/jenkins ~/devops-experts-course/argocd/task3/
```
`values-nodeport.yaml` overrides only the controller Service:
```yaml
controller:
  serviceType: NodePort
  nodePort: 32000
```
The Application uses both files; the last one in `valueFiles` wins:
```yaml
helm:
  valueFiles:
    - values.yaml
    - values-nodeport.yaml
```
Before creating it, I deleted the Task 2 Application, so the two would not manage the same resources in the `jenkins` namespace.

```bash
kubectl get svc -n jenkins
# jenkins         NodePort    8080:32000/TCP
# jenkins-agent   ClusterIP   50000/TCP
```
**Result:** Only the controller Service changed to NodePort; `jenkins-agent` stayed ClusterIP. Jenkins opens through port-forward (see Issues & fixes).

## Task 4: ArgoCD hooks and sync-waves

**Files:** [task4/jobs.yaml](task4/jobs.yaml), [task4/configmap.yaml](task4/configmap.yaml), [task4/task4-app.yaml](task4/task4-app.yaml)

| Job | `argocd.argoproj.io/hook` | `argocd.argoproj.io/sync-wave` |
|---|---|---|
| one | PreSync | "1" |
| two | PreSync | "2" |
| three | Sync | "1" |
| four | Sync | "2" |
| five | Sync | "3" |
| six | PostSync | "1" |

Each Job prints its name and sleeps a few seconds. `hook-delete-policy: BeforeHookCreation` keeps the Jobs until the next sync, so their order can be checked.

```bash
kubectl get jobs -n task4-hooks --sort-by=.status.startTime
# NAME    STATUS     DURATION   AGE
# one     Complete   9s         72s
# two     Complete   7s         58s
# three   Complete   7s         44s
# four    Complete   7s         32s
# five    Complete   8s         22s
# six     Complete   7s         9s
```
**Result:** The Jobs ran in the required order, each one starting after the previous one completed. (The ArgoCD tree lists them alphabetically, so the order is checked with `kubectl`.)

## Issues & fixes

**Task 4: the hooks did not run at all**
With only hook Jobs in the folder, the Application had no regular resources: ArgoCD showed it as Synced, no sync operation ran, and a manual sync asked to "Select at least one resource". Fix: added a ConfigMap (`task4-info`). The Application then had a resource to sync, and the hooks ran as part of that sync.

**Jenkins on `localhost:8080`**
Port 8080 on Windows was taken, so I forwarded Jenkins to 8082. NodePort 32000 is not reachable from Windows in Docker Desktop's kind mode; the NodePort configuration is verified with `kubectl get svc`.

## Key points
- An ArgoCD Application connects a path in Git to a namespace in the cluster; with automated sync, a change in Git is applied to the cluster.
- One Helm chart can serve several environments: `values.yaml` holds the defaults, and an extra values file overrides only what differs.
- Hooks decide in which phase a resource runs (PreSync / Sync / PostSync); sync waves decide the order inside a phase. Hooks run only during a sync operation.
