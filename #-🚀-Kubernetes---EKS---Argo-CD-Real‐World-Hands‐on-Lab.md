Absolutely. Below is the **clean, properly structured output text** based on your uploaded Kubernetes + EKS + Argo CD lab. 

# 🚀 Kubernetes + EKS + Argo CD — Real-World Hands-On Lab

## 📌 Lab Architecture

```text
                         GitHub
                            │
                            │ YAML / Helm
                            ▼
                         Argo CD
                            │
                            │ Sync
                            ▼
                           EKS
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
         Deployment     StatefulSet    DaemonSet
              │             │             │
              ▼             ▼             ▼
            Pods          PVCs       One Pod per Node
              │
              ▼
           Service
              │
              ▼
           ALB / NLB
```

---

# 0. One-Time Lab Setup

## Create Namespace

```bash
kubectl create namespace k8s-lab
```

Verify:

```bash
kubectl get ns
```

Set `k8s-lab` as the default namespace:

```bash
kubectl config set-context --current --namespace=k8s-lab
```

Verify:

```bash
kubectl config view --minify --output 'jsonpath={..namespace}'
```

Expected:

```text
k8s-lab
```

---

# LAB 1 — Basic Deployment

## 🎯 Goal

Create an Nginx application using a Kubernetes Deployment.

Create:

```text
deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployment
kubectl get pods
```

Expected:

```text
Deployment → 3 replicas
Pods       → 3 Running
```

---

# LAB 2 — ImagePullBackOff

## 🎯 Goal

Intentionally configure an invalid container image.

Change:

```yaml
image: nginx:1.27
```

to:

```yaml
image: nginx:this-image-does-not-exist
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check:

```bash
kubectl get pods
```

Expected:

```text
ImagePullBackOff
```

## 🔍 Troubleshooting

```bash
kubectl describe pod <pod-name>
```

Check the **Events** section.

Also:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## ✅ Resolution

Change the image back:

```yaml
image: nginx:1.27
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get pods
```

Expected:

```text
Running
```

---

# LAB 3 — CrashLoopBackOff

## 🎯 Goal

Create a Pod that continuously fails.

Create:

```text
crashloop.yaml
```

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: crash-pod

spec:
  containers:
    - name: app
      image: busybox
      command:
        - sh
        - -c
        - "exit 1"
```

Apply:

```bash
kubectl apply -f crashloop.yaml
```

Check:

```bash
kubectl get pod crash-pod
```

Expected:

```text
CrashLoopBackOff
```

## 🔍 Troubleshooting

Check logs:

```bash
kubectl logs crash-pod
```

Check Pod details:

```bash
kubectl describe pod crash-pod
```

Check previous container logs:

```bash
kubectl logs crash-pod --previous
```

## ✅ Resolution

Replace:

```yaml
command:
  - sh
  - -c
  - "exit 1"
```

with:

```yaml
command:
  - sh
  - -c
  - "sleep 3600"
```

Apply again:

```bash
kubectl apply -f crashloop.yaml
```

---

# LAB 4 — Pod Pending

## 🎯 Goal

Create a Pod that cannot be scheduled because of unrealistic resource requests.

Create:

```text
pending.yaml
```

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: pending-pod

spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "100"
          memory: "500Gi"
```

Apply:

```bash
kubectl apply -f pending.yaml
```

Check:

```bash
kubectl get pod pending-pod
```

Expected:

```text
Pending
```

## 🔍 Troubleshooting

```bash
kubectl describe pod pending-pod
```

Look at:

```text
Events
```

The events should show a scheduling/resource-related reason.

## ✅ Resolution

Use realistic resource requests:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

Apply:

```bash
kubectl apply -f pending.yaml
```

---

# LAB 5 — Service With Wrong Selector

## 🎯 Goal

Troubleshoot a Service that has no endpoints.

Deployment Pod label:

```yaml
labels:
  app: web
```

Create:

```text
service.yaml
```

with an incorrect selector:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service

spec:
  selector:
    app: wrong-app

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f service.yaml
```

Check:

```bash
kubectl get svc
kubectl get endpoints web-service
```

Expected:

```text
<none>
```

## 🔍 Troubleshooting

Check Service:

```bash
kubectl describe svc web-service
```

Check Pod labels:

```bash
kubectl get pods --show-labels
```

Compare:

```text
Service Selector
       ↓
app: wrong-app

Pod Label
       ↓
app: web
```

## ✅ Resolution

Change:

```yaml
selector:
  app: wrong-app
```

to:

```yaml
selector:
  app: web
```

Apply:

```bash
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get endpoints web-service
```

You should now see Pod IP addresses.

---

# LAB 6 — Wrong targetPort

## 🎯 Goal

Troubleshoot a Service where the `targetPort` does not match the application port.

Check:

```bash
kubectl get svc
kubectl describe svc <service-name>
kubectl get pods
kubectl describe pod <pod-name>
```

Verify:

```text
Service port
       ↓
targetPort
       ↓
Container port
```

---

# LAB 7 — ConfigMap

## 🎯 Goal

Create and use a ConfigMap.

Example:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_ENV: production
  APP_NAME: k8s-lab
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Verify:

```bash
kubectl get configmap
kubectl describe configmap app-config
```

---

# LAB 8 — ConfigMap Reference Error

Intentionally reference a ConfigMap that does not exist.

Check:

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

Look at the **Events** section.

Identify the missing ConfigMap and correct the YAML.

---

# LAB 9 — Secret

Create a Kubernetes Secret and reference it from a Pod.

Verify:

```bash
kubectl get secrets
kubectl describe secret <secret-name>
```

---

# LAB 10 — Secret Reference Error

Intentionally reference a Secret that does not exist.

Troubleshoot:

```bash
kubectl describe pod <pod-name>
```

Check:

```text
Events
```

Correct the Secret name and redeploy.

---

# LAB 11 — Resource Requests and Limits

Practice:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

Check resource usage:

```bash
kubectl top pods
kubectl top nodes
```

---

# LAB 12 — OOMKilled

## 🎯 Goal

Understand memory-related container failures.

Check:

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

Look for:

```text
OOMKilled
```

Check resource configuration:

```bash
kubectl describe pod <pod-name>
```

Review:

```text
Requests
Limits
Container memory usage
```

---

# LAB 13 — Readiness Probe

## 🎯 Goal

Understand when a Pod is running but not ready to receive traffic.

Check:

```bash
kubectl get pods
```

Possible state:

```text
Running
0/1 Ready
```

Troubleshoot:

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Readiness probe failed
```

---

# LAB 14 — Liveness Probe

Configure a liveness probe and intentionally make it fail.

Check:

```bash
kubectl describe pod <pod-name>
```

Observe container restarts.

---

# LAB 15 — Startup Probe

Configure a startup probe for a slow-starting application.

Understand the difference:

```text
Startup Probe
      ↓
Application started?

Liveness Probe
      ↓
Application still healthy?

Readiness Probe
      ↓
Can application receive traffic?
```

---

# LAB 16 — PersistentVolumeClaim

Create a PVC and verify:

```bash
kubectl get pvc
```

Check:

```bash
kubectl describe pvc <pvc-name>
```

---

# LAB 17 — PVC Error

Create an invalid or unsatisfied PVC.

Check:

```bash
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get storageclass
```

Investigate why the PVC remains:

```text
Pending
```

---

# LAB 18 — Mount PVC Into Pod

Create a Pod that mounts the PVC.

Verify:

```bash
kubectl get pod
kubectl describe pod <pod-name>
```

Check the mounted volume inside the container.

---

# LAB 19 — DaemonSet

## 🎯 Goal

Run one Pod on each eligible node.

Check:

```bash
kubectl get ds
kubectl get pods -o wide
```

Understand:

```text
DaemonSet
    ↓
One Pod per eligible Node
```

---

# LAB 20 — DaemonSet Scheduling Error

Intentionally introduce a scheduling constraint that prevents the DaemonSet Pod from running on some nodes.

Troubleshoot:

```bash
kubectl describe pod <pod-name>
kubectl describe node <node-name>
kubectl get nodes --show-labels
```

Check:

```text
NodeSelector
Taints
Tolerations
Affinity
```

---

# LAB 21 — StatefulSet

Create a StatefulSet and observe stable Pod identities.

Example:

```text
app-0
app-1
app-2
```

Check:

```bash
kubectl get sts
kubectl get pods
```

---

# LAB 22 — ReplicaSet

Create:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: nginx-rs

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx-rs

  template:
    metadata:
      labels:
        app: nginx-rs

    spec:
      containers:
        - name: nginx
          image: nginx
```

Apply:

```bash
kubectl apply -f replicaset.yaml
```

Delete one Pod:

```bash
kubectl delete pod <pod-name>
```

Watch:

```bash
kubectl get pods -w
```

A replacement Pod should be created.

---

# LAB 23 — Rolling Update

Initial configuration:

```yaml
image: nginx:1.25
replicas: 3
```

Deploy it.

Then change:

```yaml
image: nginx:1.27
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check rollout:

```bash
kubectl rollout status deployment/web-app
```

Check history:

```bash
kubectl rollout history deployment/web-app
```

Rollback:

```bash
kubectl rollout undo deployment/web-app
```

---

# LAB 24 — Rollout Failure

Change the image to:

```yaml
image: nginx:invalid-version
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check:

```bash
kubectl rollout status deployment/web-app
```

Then:

```bash
kubectl get pods
```

Troubleshoot:

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Resolution

Fix the image:

```yaml
image: nginx:1.27
```

Or rollback:

```bash
kubectl rollout undo deployment/web-app
```

---

# LAB 25 — Cordon Node

Check nodes:

```bash
kubectl get nodes
```

Cordon a node:

```bash
kubectl cordon <node-name>
```

Verify:

```bash
kubectl get nodes
```

Expected:

```text
SchedulingDisabled
```

---

# LAB 26 — Drain Node

Drain:

```bash
kubectl drain <node-name> --ignore-daemonsets
```

Check Pods:

```bash
kubectl get pods -o wide
```

Workloads should move to other eligible nodes.

Then:

```bash
kubectl uncordon <node-name>
```

Verify:

```bash
kubectl get nodes
```

---

# LAB 27 — Argo CD Deployment

## Git Repository Structure

```text
k8s-app/
│
├── namespace.yaml
├── deployment.yaml
├── service.yaml
├── configmap.yaml
└── secret.yaml
```

Architecture:

```text
GitHub
   ↓
Argo CD
   ↓
EKS
```

Create an Argo CD Application:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: k8s-lab-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/<username>/k8s-app.git
    targetRevision: main
    path: .

  destination:
    server: https://kubernetes.default.svc
    namespace: k8s-lab

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

Apply:

```bash
kubectl apply -f application.yaml
```

Check:

```bash
kubectl get applications -n argocd
```

---

# LAB 28 — Argo CD OutOfSync

Git contains:

```yaml
replicas: 3
```

Manually change the live cluster:

```bash
kubectl scale deployment web-app --replicas=1
```

Argo CD should detect the difference.

```text
Desired State = Git
Live State    = EKS
```

With self-healing enabled, Argo CD should reconcile the application toward the Git state.

Verify:

```bash
kubectl get deployment web-app
```

---

# LAB 29 — Argo CD Sync Error

Intentionally break the YAML in Git.

Example:

```yaml
replicas: abc
```

Push the change to GitHub.

Argo CD should show a synchronization or manifest error.

Check:

```bash
kubectl get applications -n argocd
```

Inspect the application in the Argo CD UI.

## Resolution

Fix:

```yaml
replicas: 3
```

Commit and push again.

Expected Argo CD state:

```text
Synced
Healthy
```

---

# LAB 30 — Production-Style Troubleshooting Scenario

## Application Architecture

```text
Route 53
   ↓
ALB
   ↓
Ingress
   ↓
Service
   ↓
Deployment
   ↓
Pods
   ↓
ConfigMap
   ↓
Secret
   ↓
PVC
```

Introduce one problem at a time and troubleshoot it.

---

## Scenario A — HTTP 503

Application returns:

```text
503
```

Investigate:

```bash
kubectl get ingress
kubectl get svc
kubectl get endpoints
kubectl get pods
```

Trace the request flow:

```text
Route 53
   ↓
ALB
   ↓
Ingress
   ↓
Service
   ↓
Endpoints
   ↓
Pods
```

---

## Scenario B — CrashLoopBackOff

Pod status:

```text
CrashLoopBackOff
```

Investigate:

```bash
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl describe pod <pod>
```

---

## Scenario C — ImagePullBackOff

Pod status:

```text
ImagePullBackOff
```

Investigate:

```bash
kubectl describe pod <pod>
```

Check:

```text
Events
Image name
Image tag
Registry access
ImagePullSecrets
```

---

## Scenario D — Pod Pending

Pod status:

```text
Pending
```

Investigate:

```bash
kubectl describe pod <pod>
```

Check:

* CPU
* Memory
* Taints
* Tolerations
* NodeSelector
* NodeAffinity
* PVC

---

## Scenario E — Service Has No Endpoints

Service shows:

```text
Endpoints: <none>
```

Investigate:

```bash
kubectl get svc
kubectl get endpoints
kubectl get pods --show-labels
kubectl describe svc <service>
```

Compare:

```text
Service Selector
       VS
Pod Labels
```

---

## Scenario F — Pod Running but Not Ready

Pod status:

```text
Running
0/1 Ready
```

Investigate:

```bash
kubectl describe pod <pod>
```

Look for:

```text
Readiness probe failed
```

---

## Scenario G — PVC Pending

PVC status:

```text
Pending
```

Investigate:

```bash
kubectl get pvc
kubectl describe pvc <pvc>
kubectl get storageclass
```

---

## Scenario H — Argo CD OutOfSync

Argo CD:

```text
OutOfSync
```

Compare:

```text
Git Desired State
        VS
EKS Live State
```

Determine whether the difference was caused by:

* Manual Kubernetes change
* Git change
* Failed synchronization
* Invalid manifest
* Missing resource
* Permission issue

---

# 🧠 Kubernetes Troubleshooting Decision Tree

```text
APPLICATION ISSUE
       │
       ▼
Is Pod Running?
       │
 ┌─────┴─────┐
 NO          YES
 │            │
 ▼            ▼
Pending?    Ready?
 │            │
 ▼        ┌───┴────┐
describe  NO       YES
 │        │         │
 ▼        ▼         ▼
Events   Probe     Service
         Issue        │
                     ▼
                 Endpoints?
                 │       │
                NO      YES
                │        │
                ▼        ▼
             Selector   Ingress
             /Labels      │
                         ▼
                        ALB
                         │
                         ▼
                    Target Health
                         │
                         ▼
                    Application
```

---

# ⭐ Commands You Must Memorize

## Pods

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get pods --show-labels

kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
```

## Events

```bash
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Deployments

```bash
kubectl get deployment
kubectl describe deployment <deployment>

kubectl rollout status deployment/<deployment>
kubectl rollout history deployment/<deployment>
kubectl rollout undo deployment/<deployment>
```

## Services

```bash
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
```

## Nodes

```bash
kubectl get nodes
kubectl describe node <node>
```

## Resource Usage

```bash
kubectl top pods
kubectl top nodes
```

## Storage

```bash
kubectl get pvc
kubectl describe pvc <pvc>
```

## Workloads

```bash
kubectl get ds
kubectl get sts
kubectl get rs
```

## Node Operations

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets
kubectl uncordon <node>
```

---

# 🎯 Recommended 10-Day Practice Plan

## DAY 1 — Kubernetes Basics

```text
Pod
 ↓
Deployment
 ↓
ReplicaSet
 ↓
Namespace
```

## DAY 2 — Networking

```text
Service
 ↓
Selectors
 ↓
Endpoints
 ↓
NodePort
 ↓
LoadBalancer
```

## DAY 3 — Configuration

```text
ConfigMap
 ↓
Secret
 ↓
Environment Variables
 ↓
Volume Mounts
```

## DAY 4 — Resources

```text
Requests / Limits
 ↓
Pending
 ↓
OOMKilled
 ↓
kubectl top
```

## DAY 5 — Pod Troubleshooting

```text
ImagePullBackOff
 ↓
CrashLoopBackOff
 ↓
Readiness
 ↓
Liveness
 ↓
Startup Probe
```

## DAY 6 — Storage

```text
PVC
 ↓
StorageClass
 ↓
Persistent Storage
 ↓
StatefulSet
```

## DAY 7 — Node Management

```text
DaemonSet
 ↓
NodeSelector
 ↓
Taints / Tolerations
 ↓
Cordon
 ↓
Drain
 ↓
Uncordon
```

## DAY 8 — Deployments

```text
Rolling Update
 ↓
Failed Deployment
 ↓
Rollback
 ↓
Zero Downtime
```

## DAY 9 — GitOps

```text
Argo CD
 ↓
Git
 ↓
Sync
 ↓
OutOfSync
 ↓
Self-Healing
 ↓
Sync Error
```

## DAY 10 — Full SRE Incident

```text
503
 ↓
Pod
 ↓
Service
 ↓
Ingress
 ↓
ALB
 ↓
AWS Networking
 ↓
Root Cause
 ↓
Fix
 ↓
Verify
```

---

# 🔥 Golden Rule for Every Lab

Do **not** immediately fix the problem.

Follow this troubleshooting process every time:

```text
CREATE
   ↓
BREAK IT
   ↓
OBSERVE
   ↓
DESCRIBE
   ↓
CHECK LOGS
   ↓
CHECK EVENTS
   ↓
IDENTIFY ROOT CAUSE
   ↓
FIX YAML
   ↓
kubectl apply
   ↓
VERIFY
   ↓
PUT YAML IN GIT
   ↓
ARGO CD SYNC
   ↓
VERIFY AGAIN
```

This is the core workflow emphasized throughout the uploaded practice material: **create the issue → observe the symptom → use `describe`, logs, and events → identify the root cause → fix → verify → reconcile through Git/Argo CD.** 
