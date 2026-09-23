🚀 Kubernetes + EKS + Argo CD Real-World Hands-on Lab
Lab Architecture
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
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
  Deployment      StatefulSet     DaemonSet
       │              │              │
       ▼              ▼              ▼
     Pods            PVCs        One per Node
       │
       ▼
    Service
       │
       ▼
    ALB/NLB
0. One-Time Lab Setup
Create namespace
kubectl create namespace k8s-lab
Verify:

kubectl get ns
Set it as your default namespace:

kubectl config set-context --current --namespace=k8s-lab
Verify:

kubectl config view --minify --output 'jsonpath={..namespace}'
Expected:

k8s-lab
LAB 1 — Basic Deployment
Goal
Create an Nginx application using YAML.

Create:

deployment.yaml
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
Apply:

kubectl apply -f deployment.yaml
Verify:

kubectl get deployment
kubectl get pods
The uploaded practice also uses Deployments with multiple replicas and recommends checking both Deployments and Pods.

LAB 2 — ERROR: ImagePullBackOff
Now intentionally break the application.

Change:

image: nginx:1.27
to:

image: nginx:this-image-does-not-exist
Apply:

kubectl apply -f deployment.yaml
Check:

kubectl get pods
You should eventually see:

ImagePullBackOff
Troubleshoot
kubectl describe pod <pod-name>
Check:

Events
Also:

kubectl get events --sort-by=.metadata.creationTimestamp
The uploaded practice uses exactly this approach: deliberately deploying a nonexistent image and then inspecting describe and Events.

Resolution
Change back:

image: nginx:1.27
Then:

kubectl apply -f deployment.yaml
Verify:

kubectl get pods
Expected:

Running
LAB 3 — ERROR: CrashLoopBackOff
Create:

crashloop.yaml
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
Apply:

kubectl apply -f crashloop.yaml
Check:

kubectl get pod crash-pod
You should see:

CrashLoopBackOff
Troubleshoot
kubectl logs crash-pod
Then:

kubectl describe pod crash-pod
For previous container logs:

kubectl logs crash-pod --previous
The uploaded lab uses a continuously failing BusyBox command for this exact troubleshooting exercise.

Resolution
Remove:

command:
  - sh
  - -c
  - "exit 1"
Replace with:

command:
  - sh
  - -c
  - "sleep 3600"
Apply again.

LAB 4 — ERROR: Pod Pending
Create:

pending.yaml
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
Apply:

kubectl apply -f pending.yaml
Check:

kubectl get pod pending-pod
Expected:

Pending
Troubleshoot
kubectl describe pod pending-pod
Look at:

Events
You should see a scheduling/resource-related reason.

The uploaded practice deliberately requests unrealistic CPU and memory to produce a Pending Pod and then investigates the Events section.

Resolution
Change to something realistic:

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
Apply:

kubectl apply -f pending.yaml
LAB 5 — Service With Wrong Selector
Now practice one of the most common real-world Kubernetes problems.

Deployment labels:

labels:
  app: web
Create:

service.yaml
with the WRONG selector:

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
Apply:

kubectl apply -f service.yaml
Check:

kubectl get svc
kubectl get endpoints web-service
Expected:

<none>
Troubleshooting
Check Service:

kubectl describe svc web-service
Check Pod labels:

kubectl get pods --show-labels
The uploaded practice specifically identifies a Service with <none> endpoints as a selector/Pod-label troubleshooting scenario.

Resolution
Change:

selector:
  app: wrong-app
to:

selector:
  app: web
Apply:

kubectl apply -f service.yaml
Verify:

kubectl get endpoints web-service
Now you should see Pod IPs.

LAB 6 — Wrong targetPort
Deployment:

containerPort: 80
Intentionally create:

ports:
  - port: 80
    targetPort: 8080
Apply:

kubectl apply -f service.yaml
Test:

kubectl get endpoints web-service
Then test connectivity.

Troubleshooting
Check:

kubectl describe svc web-service
Check Pod:

kubectl describe pod <pod>
Resolution
Change:

targetPort: 8080
to:

targetPort: 80
LAB 7 — ConfigMap
Create:

configmap.yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  ENV: production
  LOG_LEVEL: INFO
Apply:

kubectl apply -f configmap.yaml
Verify:

kubectl get configmap
kubectl describe configmap app-config
The uploaded practice also demonstrates creating a ConfigMap and mounting it into a Pod.

LAB 8 — ConfigMap Error
Create a Pod referencing a nonexistent ConfigMap:

envFrom:
  - configMapRef:
      name: wrong-config
Apply.

Check:

kubectl get pods
kubectl describe pod <pod>
Look at Events.

Resolution
Change:

name: wrong-config
to:

name: app-config
Apply again.

LAB 9 — Secret
Create:

apiVersion: v1
kind: Secret

metadata:
  name: db-secret

type: Opaque

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: password123
Apply:

kubectl apply -f secret.yaml
Verify:

kubectl get secrets
kubectl describe secret db-secret
The uploaded practice covers creating Secrets and injecting a Secret value into a Pod as an environment variable.

LAB 10 — Secret Reference Error
Intentionally reference:

secretKeyRef:
  name: wrong-secret
  key: DB_PASSWORD
Apply.

Check:

kubectl describe pod <pod>
You should find that the referenced Secret does not exist.

Resolution
Change:

name: wrong-secret
to:

name: db-secret
LAB 11 — Resource Requests and Limits
Create:

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "512Mi"
Verify:

kubectl describe pod <pod>
The uploaded practice covers both resource requests and limits and uses kubectl describe to verify them.

LAB 12 — OOMKilled
Create a Pod with:

resources:
  limits:
    memory: "50Mi"
and deliberately run a memory-heavy process.

Example:

apiVersion: v1
kind: Pod

metadata:
  name: oom-pod

spec:
  containers:
    - name: memory-test
      image: polinux/stress

      resources:
        limits:
          memory: "50Mi"

      command:
        - stress

      args:
        - "--vm"
        - "1"
        - "--vm-bytes"
        - "100M"
        - "--vm-hang"
        - "1"
Apply:

kubectl apply -f oom.yaml
Check:

kubectl describe pod oom-pod
Look for:

Reason: OOMKilled
This is also included in your uploaded practice.

Resolution
Increase the memory limit or reduce application memory usage.

Example:

limits:
  memory: "256Mi"
LAB 13 — Readiness Probe Failure
Create:

readinessProbe:
  httpGet:
    path: /wrong-path
    port: 80

  initialDelaySeconds: 5
  periodSeconds: 5
Apply.

Check:

kubectl get pods
You may see:

0/1 Running
The container is running but not Ready.

Troubleshoot
kubectl describe pod <pod>
Look at:

Readiness probe failed
Resolution
Change:

path: /wrong-path
to:

path: /
LAB 14 — Liveness Probe Failure
Create:

livenessProbe:
  httpGet:
    path: /wrong-path
    port: 80

  initialDelaySeconds: 5
  periodSeconds: 5
Check:

kubectl get pods
You should see container restarts increasing.

Check:

kubectl describe pod <pod>
and:

kubectl get pod <pod>
Resolution
Correct:

path: /
LAB 15 — Startup Probe
Practice a slow-starting application.

startupProbe:
  httpGet:
    path: /
    port: 80

  failureThreshold: 30
  periodSeconds: 10
Understand:

Startup Probe
      ↓
Application starts
      ↓
Startup succeeds
      ↓
Liveness / Readiness become active
LAB 16 — PVC / Persistent Storage
Step 1 — Create PVC
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: app-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi

  storageClassName: gp3
Apply:

kubectl apply -f pvc.yaml
Check:

kubectl get pvc
LAB 17 — PVC ERROR
Intentionally use:

storageClassName: wrong-storage-class
Apply:

kubectl apply -f pvc.yaml
Check:

kubectl get pvc
It may remain:

Pending
Troubleshoot:

kubectl describe pvc app-pvc
Check StorageClasses:

kubectl get storageclass
Resolution
Use the StorageClass that actually exists in your EKS cluster.

For example:

kubectl get storageclass
Then update:

storageClassName: <actual-storage-class>
EKS note: dynamic EBS provisioning requires the appropriate AWS EBS CSI setup.

LAB 18 — Mount PVC Into Pod
apiVersion: v1
kind: Pod

metadata:
  name: storage-pod

spec:
  containers:
    - name: nginx
      image: nginx

      volumeMounts:
        - name: storage
          mountPath: /data

  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: app-pvc
Apply:

kubectl apply -f storage-pod.yaml
Test:

kubectl exec -it storage-pod -- sh
Inside:

echo "hello kubernetes" > /data/test.txt
Delete the Pod:

kubectl delete pod storage-pod
Create it again and check:

kubectl exec storage-pod -- cat /data/test.txt
Expected:

hello kubernetes
This demonstrates why persistent storage differs from container-local storage.

LAB 19 — DaemonSet
Create:

apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: node-agent

spec:
  selector:
    matchLabels:
      app: node-agent

  template:
    metadata:
      labels:
        app: node-agent

    spec:
      containers:
        - name: agent
          image: fluent/fluentd:v1.16-debian-1
Apply:

kubectl apply -f daemonset.yaml
Check:

kubectl get daemonset
kubectl get pods -o wide
You should normally have one Pod per eligible node.

Your uploaded practice demonstrates this same DaemonSet concept.

LAB 20 — DaemonSet Scheduling Error
Add a node selector that doesn't exist:

nodeSelector:
  environment: nonexistent
Apply.

Check:

kubectl get pods
The DaemonSet Pods won't schedule on nodes that don't have the required label.

Troubleshoot:

kubectl describe daemonset node-agent
kubectl get nodes --show-labels
Resolution
Either remove the selector or add the correct node label:

kubectl label node <node-name> environment=production
LAB 21 — StatefulSet
Create:

apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: web-stateful

spec:
  serviceName: web-stateful
  replicas: 3

  selector:
    matchLabels:
      app: stateful

  template:
    metadata:
      labels:
        app: stateful

    spec:
      containers:
        - name: nginx
          image: nginx
Apply:

kubectl apply -f statefulset.yaml
Check:

kubectl get pods
Expected naming:

web-stateful-0
web-stateful-1
web-stateful-2
Your uploaded practice specifically uses the predictable StatefulSet naming pattern such as mysql-0, mysql-1, and mysql-2.

LAB 22 — ReplicaSet
Create:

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
Apply:

kubectl apply -f replicaset.yaml
Then delete one Pod:

kubectl delete pod <pod-name>
Watch:

kubectl get pods -w
A replacement Pod should appear.

LAB 23 — Rolling Update
Create:

image: nginx:1.25
replicas: 3
Deploy.

Then change:

image: nginx:1.27
Apply:

kubectl apply -f deployment.yaml
Watch:

kubectl rollout status deployment/web-app
History:

kubectl rollout history deployment/web-app
Rollback:

kubectl rollout undo deployment/web-app
The uploaded practice covers the same nginx version update → rollout → history → rollback workflow.

LAB 24 — Rollout Failure
Change the image to:

image: nginx:invalid-version
Apply:

kubectl apply -f deployment.yaml
Check:

kubectl rollout status deployment/web-app
Then:

kubectl get pods
You should see the new Pods failing to start.

Troubleshoot:

kubectl describe pod <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
Resolution
Either fix the image:

image: nginx:1.27
or rollback:

kubectl rollout undo deployment/web-app
LAB 25 — Cordon Node
Check:

kubectl get nodes
Cordon:

kubectl cordon <node-name>
Verify:

kubectl get nodes
You should see:

SchedulingDisabled
The uploaded practice uses this exact node-management sequence.

LAB 26 — Drain Node
kubectl drain <node-name> --ignore-daemonsets
Check:

kubectl get pods -o wide
Workloads should move to other eligible nodes.

Then:

kubectl uncordon <node-name>
Verify:

kubectl get nodes
LAB 27 — Argo CD Deployment
Now bring everything together.

Your Git repository:

k8s-app/
│
├── namespace.yaml
├── deployment.yaml
├── service.yaml
├── configmap.yaml
└── secret.yaml
Argo CD:

GitHub
   ↓
Argo CD
   ↓
EKS
Create an Argo CD Application:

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
Apply:

kubectl apply -f application.yaml
Check:

kubectl get applications -n argocd
LAB 28 — Argo CD Out-of-Sync
Git says:

replicas: 3
But manually change the live cluster:

kubectl scale deployment web-app --replicas=1
Check Argo CD.

You should see a difference between:

Desired State = Git
Live State    = EKS
With self-healing enabled, Argo CD should reconcile the application back toward the Git state.

Check:

kubectl get deployment web-app
LAB 29 — Argo CD Sync Error
Break the YAML in Git intentionally.

Example:

replicas: abc
Push to GitHub.

Argo CD should show a synchronization/manifest error.

Check:

kubectl get applications -n argocd
Then inspect the application in the Argo CD UI.

Resolution
Fix the YAML:

replicas: 3
Commit and push again.

Argo CD should become:

Synced
Healthy
LAB 30 — Complete Production-Style Troubleshooting Scenario
This is your final interview simulation.

Deploy:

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
Then intentionally introduce one problem at a time.

Scenario A
Application returns:

503
Investigate:

kubectl get ingress
kubectl get svc
kubectl get endpoints
kubectl get pods
Scenario B
Pod:

CrashLoopBackOff
Investigate:

kubectl logs <pod>
kubectl logs <pod> --previous
kubectl describe pod <pod>
Scenario C
Pod:

ImagePullBackOff
Investigate:

kubectl describe pod <pod>
Check:

Events
Scenario D
Pod:

Pending
Investigate:

kubectl describe pod <pod>
Check:

CPU
Memory
Taints
Tolerations
NodeSelector
NodeAffinity
PVC
Scenario E
Service has:

Endpoints: <none>
Investigate:

kubectl get svc
kubectl get endpoints
kubectl get pods --show-labels
kubectl describe svc <service>
Compare:

Service selector
       VS
Pod labels
Scenario F
Pod is:

Running
but:

0/1 Ready
Investigate:

kubectl describe pod <pod>
Look for:

Readiness probe failed
Scenario G
PVC:

Pending
Investigate:

kubectl get pvc
kubectl describe pvc <pvc>
kubectl get storageclass
Scenario H
Argo CD:

OutOfSync
Investigate:

Git desired state
        VS
EKS live state
Then determine whether the difference was caused by:

Manual Kubernetes change
Git change
Failed synchronization
Invalid manifest
Missing resource
Permission issue
🧠 Your Troubleshooting Decision Tree
Memorize this:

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
Events   Probe    Service
         issue       │
                     ▼
                 Endpoints?
                 │       │
                NO      YES
                │        │
                ▼        ▼
             Selector   Ingress
             /labels      │
                         ▼
                        ALB
                         │
                         ▼
                    Target Health
                         │
                         ▼
                    Application
⭐ Commands You Must Memorize
kubectl get pods
kubectl get pods -o wide
kubectl get pods --show-labels

kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous

kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp

kubectl get deployment
kubectl describe deployment <deployment>

kubectl rollout status deployment/<deployment>
kubectl rollout history deployment/<deployment>
kubectl rollout undo deployment/<deployment>

kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>

kubectl get nodes
kubectl describe node <node>

kubectl top pods
kubectl top nodes

kubectl get pvc
kubectl describe pvc <pvc>

kubectl get ds
kubectl get sts
kubectl get rs

kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets
kubectl uncordon <node>
Your uploaded practice specifically emphasizes this troubleshooting command pattern: get, describe, logs, events, resource usage, Services/endpoints, rollouts, and node operations.

🎯 Recommended Practice Order
Don't do all 30 labs randomly.

Follow this order:

DAY 1
Pod
 ↓
Deployment
 ↓
ReplicaSet
 ↓
Namespace

DAY 2
Service
 ↓
Selectors
 ↓
Endpoints
 ↓
NodePort
 ↓
LoadBalancer

DAY 3
ConfigMap
 ↓
Secret
 ↓
Environment variables
 ↓
Volume mounts

DAY 4
Requests/Limits
 ↓
Pending
 ↓
OOMKilled
 ↓
kubectl top

DAY 5
ImagePullBackOff
 ↓
CrashLoopBackOff
 ↓
Readiness
 ↓
Liveness
 ↓
Startup Probe

DAY 6
PVC
 ↓
StorageClass
 ↓
Persistent storage
 ↓
StatefulSet

DAY 7
DaemonSet
 ↓
NodeSelector
 ↓
Taints/Tolerations
 ↓
Cordon
 ↓
Drain
 ↓
Uncordon

DAY 8
Rolling Update
 ↓
Failed Deployment
 ↓
Rollback
 ↓
Zero Downtime

DAY 9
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

DAY 10
FULL SRE INCIDENT
 ↓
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
AWS networking
 ↓
Root Cause
 ↓
Fix
 ↓
Verify
🔥 The rule for every lab
Don't immediately fix the problem.

Always practice:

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
That will make the exercises much closer to real SRE/DevOps production troubleshooting than simply memorizing kubectl commands.

