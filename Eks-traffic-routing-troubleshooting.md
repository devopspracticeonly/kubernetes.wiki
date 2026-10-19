### AWS EKS: 6 Real-Time Request Failure Scenarios

Let's assume you are working as a DevOps Engineer. A user opens your application, but the request is not reaching the application pod. Your job is to identify which layer is failing, how to prove it, and how to fix it.

Our example traffic flow is:

```text
User
  |
  v
Route 53 (DNS)
  |
  v
AWS ALB
  |
  v
Ingress Controller / Ingress Rules
  |
  v
Kubernetes Service
  |
  v
Worker Node / Network
  |
  v
Application Pod
```

Important before troubleshooting: This is a conceptual flow. With an AWS ALB configured using IP targets, traffic can go directly to pod IPs; with instance targets, it generally goes through a worker node's NodePort. The exact troubleshooting steps depend on your architecture.

We'll troubleshoot six scenarios independently, as you would in a real production incident.

### Scenario 1: AWS ALB is failing

Situation: The user opens `https://app.example.com`, but the application is unavailable because the load balancer is not forwarding requests correctly.

### Step 1: Check the ALB in AWS Console

Go to:

`AWS Console → EC2 → Load Balancers`

Check:

* Does the ALB exist and have an `Active` state?

* Is it internet-facing or internal as intended?

* Are the correct listeners configured, such as HTTP port 80 or HTTPS port 443?

* Is the correct target group attached to the listener rules?

### Step 2: Check target health

Run:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

Possible results:

* `healthy` — the target is passing its health checks.

* `unhealthy` — investigate the reported reason.

* `initial` — health checks are still being established.

* `unused` — the target may not be registered or used by the active listener configuration.

If the target is unhealthy, check the health-check path, port, protocol, and network access to the target.

### Step 3: Test the ALB endpoint

```bash
curl -v https://<alb-dns-name>
```

If the ALB DNS name works but your application domain does not, the issue may be DNS rather than the ALB itself.

### Step 4: Check security groups

Verify that:

* The ALB security group permits inbound traffic on the required port.

* The target security group permits traffic from the ALB on the target port.

* Network ACLs and routes permit the required traffic and return traffic.

### Step 5: Fix and verify

Correct the listener, target registration, health-check configuration, or security rules as appropriate. Then retry the request and confirm that target health and application responses recover.

Interview answer: “I check ALB state, listeners, target group health, health-check configuration, and security groups. Then I test the ALB endpoint with curl and fix the specific issue reported by AWS.”

### Scenario 2: DNS is failing

Situation: The ALB is healthy, but the user cannot open `app.example.com`. The domain is resolving to the wrong address or is not resolving at all.

### Step 1: Test DNS resolution

Run this from your laptop or a machine that experiences the issue:

```bash
nslookup app.example.com
```

Or:

```bash
dig app.example.com
```

Check whether the response contains the expected ALB DNS target or the correct alias resolution.

Possible problems:

* `NXDOMAIN` — the requested DNS name does not exist in the DNS response.

* Wrong address or target — the record may point to an old or incorrect destination.

* DNS timeout — the resolver may be unreachable or having a problem.

* Correct ALB target — DNS is probably working; continue checking the network path.

### Step 2: Check Route 53

Open:

`AWS Console → Route 53 → Hosted Zones → example.com`

Check the record for `app.example.com`.

Verify:

* The record name is correct.

* The A/AAAA Alias or CNAME points to the intended destination.

* The record is in the correct hosted zone.

* If using a public domain, the authoritative name servers and domain delegation are correct.

### Step 3: Compare the domain with the ALB DNS name

Run:

```bash
curl -v https://app.example.com
```

Then test the ALB directly:

```bash
curl -v https://<alb-dns-name>
```

If the ALB has HTTPS listener rules that require the original hostname, test it while preserving the hostname and TLS SNI:

```bash
curl -v --connect-to \
  app.example.com:443:<alb-dns-name>:443 \
  https://app.example.com/
```

This helps separate a DNS problem from an ALB or application problem.

### Step 4: Fix and verify

Correct the Route 53 record or domain delegation, if incorrect. Allow for DNS caching and TTL, then repeat `dig` and `curl`.

Interview answer: “I verify DNS using `nslookup` or `dig`, check the Route 53 record and hosted zone, compare the result with the ALB DNS name, and test the domain again after correcting the record.”

### Scenario 3: Ingress routing is failing

Situation: DNS works, the ALB is reachable, but requests are not routed to the expected application.

First, identify which architecture you use:

* AWS Load Balancer Controller with ALB: Kubernetes Ingress resources configure ALB listeners, rules, and target groups. A separate NGINX Ingress Controller may not exist in the request path.

* NGINX Ingress Controller: Traffic commonly reaches the NGINX controller, which applies Kubernetes Ingress rules and forwards requests to Services.

The checks below cover the Ingress configuration and, where applicable, the controller itself.

### Step 1: List the Ingress resources

```bash
kubectl get ingress -A
```

Then inspect the relevant Ingress:

```bash
kubectl describe ingress <ingress-name> \
  -n <namespace>
```

Check:

* Hostname: `app.example.com`

* Path: `/`, `/api`, or the intended path

* Backend Service name

* Backend Service port

* Events indicating configuration or reconciliation failures

A wrong hostname or path can cause the request to reach the load balancer but route to the wrong backend.

### Step 2: Check the Ingress Controller

If you use NGINX Ingress:

```bash
kubectl get pods -A | grep ingress
```

Identify the correct controller namespace and pod, then inspect its logs:

```bash
kubectl logs <controller-pod> \
  -n <controller-namespace> --since=10m
```

Look for backend errors, rejected configurations, missing Services, and upstream connection failures.

For AWS ALB Ingress, check the AWS Load Balancer Controller:

```bash
kubectl logs -n kube-system \
  -l app.kubernetes.io/name=aws-load-balancer-controller \
  --since=10m
```

If that label does not match your installation, discover the actual label with `kubectl get pods -n kube-system --show-labels`.

### Step 3: Test the expected host and path

```bash
curl -v https://app.example.com/api/health
```

If the hostname or path is routed incorrectly, compare the request with the rules shown by `kubectl describe ingress`.

### Step 4: Fix and verify

Correct the Ingress host, path, backend Service or port, and controller configuration as required. For AWS ALB, confirm the controller reconciles the configuration and the expected listener rules are present.

Interview answer: “I inspect the Ingress rules and events, validate the hostname, path, Service and port, then check the appropriate controller logs. I correct the routing configuration and test the same URL again.”

### Scenario 4: Kubernetes Service is failing

Situation: The load balancer and routing configuration look correct, but the application Service is not forwarding traffic to the pods.

### Step 1: Inspect the Service

```bash
kubectl get svc -n <namespace>
```

Then:

```bash
kubectl describe svc <service-name> \
  -n <namespace>
```

Check:

* Service type (`ClusterIP`, `NodePort`, or `LoadBalancer`)

* Service port

* `targetPort`

* Pod label selectors

For example, the Service might expose port `80` but forward to container port `8080`. If the application listens on `8080`, the Service's `targetPort` must match it.

### Step 2: Check endpoints

```bash
kubectl get endpoints <service-name> \
  -n <namespace>
```

Also check EndpointSlices:

```bash
kubectl get endpointslices \
  -n <namespace>
```

If endpoints are empty: Check whether the Service selector matches the pod labels and whether the pods are ready.

For example:

```bash
kubectl get pods -n <namespace> --show-labels
```

Compare those labels with the Service selector shown by `kubectl describe svc`.

### Step 3: Test the Service from inside the cluster

Start a temporary test pod:

```bash
kubectl run curl-test \
  -n <namespace> \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm -- sh
```

Inside the shell:

```bash
curl -v http://<service-name>:<service-port>/health
```

If this fails, test the pod IP directly:

```bash
curl -v http://<pod-ip>:<container-port>/health
```

Interpretation:

* Pod IP works but Service fails: investigate Service selectors, ports, EndpointSlices, and service networking.

* Both fail: investigate the pod, application port, readiness, or network restrictions.

### Step 4: Fix and verify

Correct the selector, port mapping, or readiness issue. Repeat the Service request and verify that it returns the expected response.

Interview answer: “I check the Service port, targetPort, selectors, and EndpointSlices. If endpoints are empty, I investigate pod labels and readiness. Then I test the Service from inside the cluster and verify the response.”

### Scenario 5: Worker node or networking is failing

Situation: The pod is running on an EKS worker node, but requests are not reaching it. The node might be unhealthy, networking might be broken, or the node might not be able to forward traffic correctly.

### Step 1: Check node status

```bash
kubectl get nodes -o wide
```

If the node is `NotReady`, inspect it:

```bash
kubectl describe node <node-name>
```

Look for:

* `Ready=False` or `Ready=Unknown`

* `MemoryPressure` or `DiskPressure`

* `NetworkUnavailable`

* Kubelet or node connectivity problems

* Events showing failures

If the node is `Ready`, do not assume its networking is completely healthy. Continue with the next checks.

### Step 2: Identify which node hosts the pod

```bash
kubectl get pods -n <namespace> -o wide
```

Note the pod IP and the node name.

Check whether other pods on the same node are affected. If several applications on one node fail while applications on other nodes work, a node-specific networking or resource issue becomes more likely.

### Step 3: Check the AWS VPC CNI

The VPC CNI allocates VPC networking resources and pod IP addresses.

```bash
kubectl get pods -n kube-system
```

Find the `aws-node` pods and inspect the one running on the affected node:

```bash
kubectl logs <aws-node-pod> \
  -n kube-system --since=10m
```

Check for IP allocation failures, ENI issues, or other CNI errors.

Also inspect:

* Available subnet IP addresses

* Node and pod security groups

* Network ACLs and route tables where relevant

* NetworkPolicies, if configured

* The node's kubelet and container runtime health

If you have SSH or Session Manager access to the node, you can also run:

```bash
df -h
free -m
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
```

### Step 4: Fix and verify

Resolve the specific CNI, routing, security, or node-health issue. If the node cannot be recovered, cordon and drain it safely before replacing it, after checking workload availability and disruption constraints.

Then verify:

```bash
kubectl get nodes
kubectl get pods -n <namespace> -o wide
```

Finally, repeat the application request.

Important: With ALB IP targets, traffic may go directly to the pod IP rather than through the worker node's NodePort. In that architecture, investigate the node's pod networking and health instead of assuming that every request traverses a NodePort.

Interview answer: “I identify the affected node, inspect its conditions and events, check the VPC CNI and pod IP allocation, and validate network rules. I fix the underlying issue or safely replace the node, then test the application again.”

### Scenario 6: Application pod is failing

Situation: DNS, load balancer routing, and the Service appear correct, but the application still does not respond. The issue may be inside the pod.

### Step 1: Check pod status

```bash
kubectl get pods -n <namespace> -o wide
```

Possible statuses include:

* `CrashLoopBackOff` — the container repeatedly exits.

* `ImagePullBackOff` — Kubernetes cannot pull the container image.

* `Pending` — the pod has not been scheduled or started.

* `Running` — the pod is running, but the application may still be unhealthy.

Inspect the pod:

```bash
kubectl describe pod <pod-name> \
  -n <namespace>
```

Look at the Events section and the readiness and liveness probe results.

### Step 2: Check application logs

```bash
kubectl logs <pod-name> \
  -n <namespace> --since=10m
```

If the container has restarted:

```bash
kubectl logs <pod-name> \
  -n <namespace> --previous
```

Look for application crashes, port-binding errors, missing environment variables, dependency failures, or database connection errors.

### Step 3: Check whether the application is listening on the correct port

For example, suppose your Service sends traffic to port `8080`, but your application listens on port `3000`. Requests may fail even though the pod is running.

Check the container port configuration:

```bash
kubectl get deployment <deployment-name> \
  -n <namespace> -o yaml
```

Confirm that the Service `targetPort` and the actual application listening port match.

If the image has suitable diagnostic tools, inspect the listening sockets inside the container:

```bash
kubectl exec -it <pod-name> \
  -n <namespace> -- sh
```

Then, where supported:

```bash
ss -lntp
```

A container image may not include `ss`; use an appropriate debugging container if necessary.

### Step 4: Test the application directly

From a test pod in the same namespace:

```bash
curl -v http://<pod-ip>:<container-port>/health
```

If direct pod access fails, investigate the application, its listening address and port, readiness, and network restrictions.

If the application responds directly but external requests fail, return to the Service and load-balancer layers.

### Step 5: Fix and verify

Fix the application configuration, container port, dependencies, or health probes as appropriate. Then verify that the pod becomes ready and the application returns the expected HTTP response.

Interview answer: “I check the pod status, describe events, application logs, health probes, and listening port. I test the pod directly, fix the root cause, and confirm that the pod is ready and the application responds correctly.”

### Final revision: Which tool do you check at each layer?

| Failure layer      | First command or tool                          |
| ------------------ | ---------------------------------------------- |
| 1. ALB             | aws elbv2 describe-target-health               |
| 2. DNS             | dig app.example.com                            |
| 3. Ingress         | kubectl describe ingress <name> -n <namespace> |
| 4. Service         | kubectl get endpointslices -n <namespace>      |
| 5. Worker node     | kubectl describe node <node-name>              |
| 6. Application pod | kubectl describe pod <pod-name> -n <namespace> |

### How to approach this in a real interview

The most important thing is not to run every command randomly. Start with the observed failure, identify the last layer where the request is known to work, and investigate the next layer.

For example, if the ALB receives requests but the application logs show nothing, check target health and target registration first. If the Service works from inside the cluster but the public URL fails, focus on the external routing path. If direct pod access fails, investigate the pod and its networking.

Always follow this pattern: Check → Identify the failure → Fix the root cause → Test again.
