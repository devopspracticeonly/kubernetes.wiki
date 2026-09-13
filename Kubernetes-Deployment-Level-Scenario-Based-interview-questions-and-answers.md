Absolutely. For a **4–5 year DevOps profile**, interviewers usually focus less on definitions and more on **real production deployment scenarios**: failed deployments, rollback, zero downtime, scaling, networking, EKS nodes, IAM, ingress, secrets, and troubleshooting.

Below is a **deployment-level K8s + EKS scenario-based interview set**, with answers you can give directly in an interview.

---

# Kubernetes & EKS — Scenario-Based Interview Questions

## 1. Deployment is successful, but application is returning 503. What will you check?

**Answer:**

I would troubleshoot layer by layer:

1. Check pods:

```bash
kubectl get pods -n <namespace>
```

2. Check pod logs:

```bash
kubectl logs <pod> -n <namespace>
```

3. Check pod details/events:

```bash
kubectl describe pod <pod> -n <namespace>
```

4. Check service:

```bash
kubectl get svc -n <namespace>
kubectl describe svc <service> -n <namespace>
```

5. Check endpoints:

```bash
kubectl get endpoints <service> -n <namespace>
```

If the service has **no endpoints**, I would verify whether the Service selector matches the pod labels.

Then I would check Ingress/ALB and target health.

**Interview line:**

> "I would trace the request path from Ingress → Service → Endpoints → Pod → Application to identify where the 503 is being generated."

---

# 2. New deployment is causing errors. How will you rollback?

**Answer:**

First I check rollout status:

```bash
kubectl rollout status deployment/myapp
```

Check rollout history:

```bash
kubectl rollout history deployment/myapp
```

Then rollback:

```bash
kubectl rollout undo deployment/myapp
```

Or rollback to a specific revision:

```bash
kubectl rollout undo deployment/myapp --to-revision=2
```

Then verify:

```bash
kubectl rollout status deployment/myapp
kubectl get pods
```

**Interview line:**

> "If the new version is impacting production, I immediately rollback to the last known stable revision and then investigate the failed release separately."

---

# 3. How do you achieve zero-downtime deployment in Kubernetes?

**Answer:**

I use a Deployment with multiple replicas and an appropriate rolling-update strategy.

Example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

I also configure:

* Readiness probe
* Liveness probe
* Multiple replicas
* PodDisruptionBudget where required
* Proper termination handling

The **readiness probe** is especially important because Kubernetes should send traffic only to healthy/newly ready pods.

---

# 4. A new pod starts successfully but users receive errors. Why?

**Answer:**

A pod being `Running` doesn't necessarily mean the application is ready to receive traffic.

I would check:

```bash
kubectl get pods
kubectl describe pod <pod>
```

Then verify the readiness probe.

For example:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
```

If readiness fails, the pod stays out of Service endpoints.

**Key difference:**

* **Liveness** → Is the application alive?
* **Readiness** → Can the application receive traffic?
* **Startup** → Has the application finished starting?

---

# 5. Deployment is stuck during rollout. What will you check?

**Answer:**

I would run:

```bash
kubectl rollout status deployment/myapp
```

Then:

```bash
kubectl get pods
kubectl describe deployment myapp
kubectl describe pod <pod>
kubectl get events --sort-by=.lastTimestamp
```

I would check for:

* ImagePullBackOff
* CrashLoopBackOff
* Insufficient CPU/memory
* Failed readiness probe
* Scheduling problems
* ResourceQuota
* Node capacity
* Configuration/Secret issues

---

# 6. Pod is in `CrashLoopBackOff`. How will you troubleshoot?

**Answer:**

First:

```bash
kubectl get pods
```

Then:

```bash
kubectl logs <pod>
```

If the container restarted, I check the previous container:

```bash
kubectl logs <pod> --previous
```

Then:

```bash
kubectl describe pod <pod>
```

I check:

* Application error
* Environment variables
* ConfigMap/Secret
* Incorrect command/arguments
* Missing dependency
* OOMKilled
* Liveness probe failure

**Very important interview point:**

> "`CrashLoopBackOff` is not the actual root cause. It means Kubernetes is repeatedly restarting a container that is failing."

---

# 7. Pod is `Pending`. What could be the reason?

**Answer:**

I would run:

```bash
kubectl describe pod <pod>
```

and check the Events section.

Common reasons:

* Insufficient CPU/memory
* No suitable node
* NodeSelector mismatch
* Taints/tolerations issue
* Affinity/anti-affinity rules
* PVC not available
* ResourceQuota
* Cluster Autoscaler unable to scale

For EKS, I would additionally check whether the node group has enough capacity and whether the required instance type is available.

---

# 8. Pods are running but Kubernetes Service cannot reach them. What could be wrong?

**Answer:**

The first thing I check is the Service selector.

For example, Service:

```yaml
selector:
  app: payment
```

Pod:

```yaml
labels:
  app: payments
```

Here the labels don't match.

I check:

```bash
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
```

If endpoints are empty, I check the selector and pod labels.

---

# 9. You deployed version 2, but some users are still getting version 1. Why?

**Answer:**

During a rolling deployment, old and new pods can temporarily run simultaneously.

I would check:

```bash
kubectl get pods -o wide
kubectl rollout status deployment/myapp
```

I would verify:

* Deployment strategy
* Number of replicas
* `maxSurge`
* `maxUnavailable`
* Service selector
* Multiple Deployments accidentally serving the same application

If the rollout is complete but old traffic continues, I would also investigate caching, Ingress/ALB behavior, or external routing.

---

# 10. How would you deploy a critical application without downtime?

**Answer:**

My approach would be:

1. Run multiple replicas.
2. Configure RollingUpdate.
3. Set `maxUnavailable: 0`.
4. Configure readiness probes.
5. Use graceful termination.
6. Configure PodDisruptionBudget.
7. Deploy gradually.
8. Monitor application metrics/logs.
9. Have rollback ready.

For a higher-risk deployment, I would consider **blue-green or canary deployment**.

---

# 11. How do you perform a canary deployment in Kubernetes?

**Answer:**

I deploy the new version alongside the stable version.

For example:

```text
Users
  |
Load Balancer
  |
  +---- 90% ---> v1
  |
  +---- 10% ---> v2
```

I monitor:

* Error rate
* Latency
* CPU/memory
* Application metrics
* HTTP 4xx/5xx

If healthy, gradually increase traffic to v2.

If errors increase, route traffic back to v1.

Tools such as **Argo Rollouts**, service meshes, or ingress-based routing can be used for advanced canary deployments.

---

# 12. In EKS, deployment works in one environment but fails in another. How do you troubleshoot?

**Answer:**

I compare the environments systematically.

I check:

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

Then compare:

* Kubernetes version
* Node groups
* IAM roles
* Service accounts
* ConfigMaps
* Secrets
* VPC/subnets
* Security groups
* ECR permissions
* Load balancer configuration
* Environment variables
* Resource limits

A common EKS issue is **IAM permission differences**, especially when pods access AWS services.

---

# 13. Pod needs to access S3. Would you give the node IAM role S3 permissions?

**Answer:**

I would avoid giving broad S3 permissions to the entire node role.

For EKS, I prefer **IAM Roles for Service Accounts (IRSA)** or the newer EKS Pod Identity approach, depending on the cluster setup.

The application gets an IAM role through its Kubernetes ServiceAccount.

This follows least privilege.

Example:

```text
Pod
 |
ServiceAccount
 |
IAM Role
 |
S3
```

---

# 14. EKS pod cannot pull an image from ECR. What will you check?

**Answer:**

First:

```bash
kubectl describe pod <pod>
```

If I see `ImagePullBackOff` or `ErrImagePull`, I check:

1. Image name/tag
2. ECR repository
3. Node IAM permissions
4. Network connectivity
5. ECR authentication
6. Region configuration

For example, the node role needs appropriate ECR permissions such as pulling images.

I would also verify:

```bash
aws ecr describe-images --repository-name <repo>
```

---

# 15. EKS pods cannot access the internet. What would you check?

**Answer:**

I would check the networking path.

For private subnets:

```text
Pod
 ↓
Node
 ↓
Private Subnet
 ↓
NAT Gateway
 ↓
Internet Gateway
 ↓
Internet
```

I would verify:

* Route table
* NAT Gateway
* Internet Gateway
* Security Groups
* Network ACL
* Subnet configuration
* DNS resolution

If the pod is expected to access AWS services privately, I would also check whether appropriate VPC endpoints are configured.

---

# 16. EKS LoadBalancer Service is not creating an AWS Load Balancer. What will you check?

**Answer:**

I would check:

```bash
kubectl get svc
kubectl describe svc <service>
kubectl get events
```

Then verify:

* AWS Load Balancer Controller, if applicable
* IAM permissions
* Subnet tagging
* Security groups
* Service annotations
* Controller logs

For ALB-based Ingress, I would also check the AWS Load Balancer Controller.

---

# 17. What is the difference between Kubernetes Service and Ingress?

**Answer:**

**Service** provides stable networking to pods.

Common types:

```text
ClusterIP
NodePort
LoadBalancer
```

**Ingress** manages HTTP/HTTPS routing to services.

Example:

```text
api.example.com/users
        |
      Ingress
        |
   user-service
        |
      Pods
```

In EKS, Ingress can be implemented using the **AWS Load Balancer Controller**, which can provision an Application Load Balancer.

---

# 18. Application is receiving high traffic. How will you scale it?

**Answer:**

First, I would use multiple pod replicas.

Manual scaling:

```bash
kubectl scale deployment myapp --replicas=10
```

For automatic scaling, I use HPA.

Example:

```bash
kubectl autoscale deployment myapp \
  --cpu-percent=70 \
  --min=3 \
  --max=15
```

For EKS, if pods cannot be scheduled because nodes don't have enough capacity, I also need **Cluster Autoscaler or Karpenter** to scale the underlying compute capacity.

So:

```text
High traffic
     ↓
HPA
     ↓
More Pods
     ↓
Insufficient Nodes?
     ↓
Karpenter / Cluster Autoscaler
     ↓
More Nodes
```

---

# 19. HPA wants to create more pods but pods remain Pending. Why?

**Answer:**

HPA only increases the number of pods. It doesn't necessarily create enough compute capacity.

For example:

```text
HPA
 ↓
10 → 20 Pods
 ↓
No node capacity
 ↓
Pods Pending
```

I would check:

```bash
kubectl describe pod <pending-pod>
kubectl get nodes
```

Then check Cluster Autoscaler/Karpenter.

---

# 20. One node goes down in EKS. What happens?

**Answer:**

If the application has multiple replicas distributed across nodes, Kubernetes will detect the node failure and reschedule affected pods onto healthy nodes, provided sufficient capacity exists.

I would check:

```bash
kubectl get nodes
kubectl get pods -o wide
```

For production workloads, I would use:

* Multiple replicas
* Multiple AZs
* Pod anti-affinity/topology spread
* PodDisruptionBudget
* Autoscaling

---

# 21. How do you deploy an application across multiple Availability Zones?

**Answer:**

I ensure the EKS node groups span multiple AZs.

For example:

```text
              EKS Cluster
                  |
       +----------+----------+
       |          |          |
      AZ-A       AZ-B       AZ-C
       |          |          |
     Nodes      Nodes      Nodes
       |          |          |
     Pods       Pods       Pods
```

I also use topology spread constraints or pod anti-affinity to distribute replicas.

This prevents a single AZ failure from taking down the complete application.

---

# 22. Production pod was OOMKilled. What will you do?

**Answer:**

I check:

```bash
kubectl describe pod <pod>
kubectl get pod <pod> -o yaml
```

I look for:

```text
Reason: OOMKilled
```

Then I check memory usage and resource configuration.

For example:

```yaml
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"
```

If the application genuinely requires more memory, I increase the limit after analyzing usage.

But I wouldn't blindly increase memory—I would also investigate memory leaks or abnormal application behavior.

---

# 23. What happens if you set CPU/memory requests too high?

**Answer:**

Kubernetes scheduler uses **resource requests** to determine where a pod can be scheduled.

If requests are too high:

```text
Node capacity = 4 CPU
Pod request = 5 CPU
```

The pod cannot be scheduled on that node.

It may remain:

```text
Pending
```

Therefore, requests should be based on realistic application requirements.

---

# 24. Deployment works but the new application version is not receiving traffic.

**Answer:**

I would check:

```bash
kubectl get pods
kubectl get svc
kubectl get endpoints
```

Then verify:

1. Pod is Ready.
2. Readiness probe is passing.
3. Pod labels match Service selectors.
4. Service has endpoints.
5. Ingress points to the correct Service.
6. ALB target group is healthy.

The important troubleshooting chain is:

```text
Ingress
 ↓
Service
 ↓
Endpoints
 ↓
Pod
 ↓
Container
 ↓
Application
```

---

# 25. Secret was changed, but application is still using the old value. Why?

**Answer:**

It depends on how the Secret is consumed.

If the Secret is injected as an **environment variable**, changing the Kubernetes Secret does not automatically update the environment variable inside an already-running container.

I would restart the Deployment:

```bash
kubectl rollout restart deployment/myapp
```

Then verify:

```bash
kubectl rollout status deployment/myapp
```

If the Secret is mounted as a volume, Kubernetes can update the mounted data, subject to the specific mechanism and application behavior.

---

# 26. Your deployment pipeline accidentally deployed the wrong image. What will you do?

**Answer:**

First, identify the currently deployed image:

```bash
kubectl describe deployment myapp
```

or:

```bash
kubectl get deployment myapp -o yaml
```

If the previous version is known to be stable:

```bash
kubectl rollout undo deployment/myapp
```

Then verify:

```bash
kubectl rollout status deployment/myapp
```

After stabilization, I would fix the CI/CD pipeline and add safeguards such as immutable image tags or image digests.

---

# 27. How would you troubleshoot a 504 error after Kubernetes deployment?

**Answer:**

I would identify which layer is returning the 504.

Typical path:

```text
Client
 ↓
ALB
 ↓
Ingress
 ↓
Service
 ↓
Pod
 ↓
Application
 ↓
Database/API
```

I would check:

```bash
kubectl get pods
kubectl get svc
kubectl get endpoints
kubectl logs <pod>
```

Then investigate:

* Readiness
* Application response time
* ALB target health
* Security groups
* Network connectivity
* Backend dependencies
* Database latency
* Timeout configuration

If the 504 started immediately after a deployment, I would compare the new version and consider rollback.

---

# 28. How do you make Kubernetes deployments safer in production?

**Answer:**

I use:

* Git-based manifests
* CI/CD validation
* Helm
* Argo CD
* Rolling deployments
* Readiness/liveness/startup probes
* Resource requests/limits
* HPA
* PodDisruptionBudget
* Network policies
* Secrets management
* Monitoring and logging
* Canary/blue-green deployment for critical applications
* Automated rollback where appropriate

---

# 29. How would you explain your real production deployment process?

This is a **very important interview question** for your profile.

You can answer:

> "We manage our Kubernetes deployments using Helm and Argo CD. Developers commit code to GitHub, which triggers the CI/CD pipeline. The application image is built and pushed to ECR. Kubernetes manifests or Helm values are updated through Git, and Argo CD detects the change and synchronizes it with the EKS cluster. Before traffic reaches the new pods, readiness probes validate that the application is healthy. We monitor the deployment through Kubernetes, CloudWatch/Splunk and application metrics. If the deployment causes issues, we rollback to the previous stable version."

That answer demonstrates **CI/CD + GitOps + Kubernetes + EKS + AWS + monitoring** together.

---

# 30. Most important EKS production scenario

### Interviewer:

**"Your application is deployed on EKS. Suddenly after a new deployment, users start receiving 5xx errors. Explain exactly how you would troubleshoot it."**

### Strong answer:

> "First, I would identify whether the issue is at the load balancer, Kubernetes Service, pod, or application level. I would check the deployment and pod status, rollout status, pod events and logs. Then I would verify the readiness probes and Service endpoints. If the Service has no healthy endpoints, I would investigate pod labels and readiness. If pods are healthy, I would check the Ingress or ALB target health and networking. I would also check application dependencies such as database or downstream APIs. Since the issue started after a deployment, I would compare the new version with the previous version. If the new release is confirmed as the cause and the impact is significant, I would immediately rollback using `kubectl rollout undo` or through our GitOps deployment process, then investigate the root cause."

This is the kind of answer that sounds like **actual production experience**, rather than textbook knowledge.

---

## 🔥 Commands you should memorize for interviews

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous

kubectl get deployment
kubectl describe deployment <deployment>
kubectl rollout status deployment <deployment>
kubectl rollout history deployment <deployment>
kubectl rollout undo deployment <deployment>
kubectl rollout restart deployment <deployment>

kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>

kubectl get nodes
kubectl describe node <node>

kubectl get events --sort-by=.lastTimestamp

kubectl exec -it <pod> -- /bin/sh

kubectl scale deployment <deployment> --replicas=5
```

### Quick troubleshooting memory map

**Deployment issue:**

```text
Deployment
   ↓
Pods?
   ↓
Running?
   ↓
Ready?
   ↓
Logs?
   ↓
Service?
   ↓
Endpoints?
   ↓
Ingress/ALB?
   ↓
AWS Network?
   ↓
Application/DB?
```

For your interviews, I would especially prepare **20 scenarios around EKS + Helm + Argo CD + CI/CD + ALB + IAM + ECR + HPA/Karpenter**, because those topics let you connect your Kubernetes experience to an actual DevOps production workflow.
