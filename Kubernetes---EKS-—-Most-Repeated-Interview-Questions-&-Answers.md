<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Kubernetes / EKS — Most Repeated Interview Questions &amp; Answers</h1><h2>1. Kubernetes Troubleshooting</h2><h3>1. How would you troubleshoot a Kubernetes/EKS application that is failing?</h3><p>I follow a layered approach:</p><ol><li><p>Check Pod status:</p></li></ol><pre><code class="language-bash">kubectl get pods -n &lt;namespace&gt;
</code></pre><ol start="2"><li><p>Check Pod details/events:</p></li></ol><pre><code class="language-bash">kubectl describe pod &lt;pod&gt; -n &lt;namespace&gt;
</code></pre><ol start="3"><li><p>Check logs:</p></li></ol><pre><code class="language-bash">kubectl logs &lt;pod&gt; -n &lt;namespace&gt;
</code></pre><ol start="4"><li><p>Check Service and Endpoints:</p></li></ol><pre><code class="language-bash">kubectl get svc
kubectl get endpoints
</code></pre><ol start="5"><li><p>Check Ingress/ALB:</p></li></ol><pre><code class="language-bash">kubectl describe ingress &lt;ingress&gt;
</code></pre><ol start="6"><li><p>Check node health:</p></li></ol><pre><code class="language-bash">kubectl get nodes
</code></pre><ol start="7"><li><p>Check application, Kubernetes, and AWS monitoring such as CloudWatch/Splunk/AppDynamics.</p></li></ol><p><strong>Interview line:</strong></p><blockquote><p>"I troubleshoot layer by layer: Pod → Service → Ingress/ALB → Node → AWS infrastructure."</p></blockquote><hr><h3>2. How would you troubleshoot a Pod in <code inline="">CrashLoopBackOff</code>?</h3><ul><li><p>Check status:</p></li></ul><pre><code class="language-bash">kubectl get pod &lt;pod&gt;
</code></pre><ul><li><p>Check logs:</p></li></ul><pre><code class="language-bash">kubectl logs &lt;pod&gt;
</code></pre><ul><li><p>Check previous container logs:</p></li></ul><pre><code class="language-bash">kubectl logs &lt;pod&gt; --previous
</code></pre><ul><li><p>Check events:</p></li></ul><pre><code class="language-bash">kubectl describe pod &lt;pod&gt;
</code></pre><ul><li><p>Check:</p><ul><li><p>Application crash</p></li><li><p>Wrong environment variables</p></li><li><p>Missing ConfigMap/Secret</p></li><li><p>Incorrect command/arguments</p></li><li><p>OOMKilled</p></li><li><p>Failed liveness probe</p></li></ul></li></ul><p><strong>Key point:</strong> <code inline="">CrashLoopBackOff</code> means the container starts, crashes, and Kubernetes repeatedly restarts it.</p><hr><h3>3. How would you troubleshoot HTTP 503 through an ALB?</h3><p>I check the request path:</p><p><strong>Client → Route 53 → ALB → Target Group → Service → Pod</strong></p><p>Then:</p><pre><code class="language-bash">kubectl get ingress
kubectl get svc
kubectl get endpoints
kubectl get pods
</code></pre><p>Check:</p><ul><li><p>ALB target health</p></li><li><p>Target group health</p></li><li><p>Security groups</p></li><li><p>Service selector</p></li><li><p>Endpoints</p></li><li><p>Pod readiness</p></li><li><p>Network Policy</p></li><li><p>Application listening port</p></li><li><p>ALB/Ingress configuration</p></li></ul><p><strong>Common issue:</strong> Service has no healthy endpoints because Pods are not Ready.</p><hr><h3>4. How would you troubleshoot a Pod that is not receiving traffic?</h3><p>Check:</p><pre><code class="language-bash">kubectl get pod --show-labels
kubectl get svc
kubectl describe svc &lt;service&gt;
kubectl get endpoints &lt;service&gt;
</code></pre><p>Verify:</p><ul><li><p>Service selector matches Pod labels.</p></li><li><p>Pod is <code inline="">Ready</code>.</p></li><li><p>Service <code inline="">targetPort</code> matches application port.</p></li><li><p>NetworkPolicy isn't blocking traffic.</p></li><li><p>Ingress/ALB configuration is correct.</p></li></ul><p><strong>Important:</strong> If the Service has <strong>no endpoints</strong>, traffic cannot reach the Pod.</p><hr><h3>5. How would you troubleshoot an application running but experiencing high latency?</h3><p>I check:</p><ul><li><p>CPU and memory:</p></li></ul><pre><code class="language-bash">kubectl top pods
kubectl top nodes
</code></pre><ul><li><p>Application logs</p></li><li><p>Pod resource limits/requests</p></li><li><p>Database latency</p></li><li><p>Network latency</p></li><li><p>External API calls</p></li><li><p>HPA status</p></li><li><p>Node utilization</p></li><li><p>ALB metrics</p></li><li><p>AppDynamics/Splunk/CloudWatch metrics</p></li></ul><p>Then identify whether the bottleneck is <strong>application, database, network, Pod, or infrastructure</strong>.</p><hr><h3>6. How would you troubleshoot a Pod stuck in <code inline="">Pending</code>?</h3><p>Run:</p><pre><code class="language-bash">kubectl describe pod &lt;pod&gt;
</code></pre><p>Look at the <strong>Events</strong> section.</p><p>Common causes:</p><ul><li><p>Insufficient CPU/memory</p></li><li><p>Node selector mismatch</p></li><li><p>Node affinity mismatch</p></li><li><p>Taints without tolerations</p></li><li><p>PVC not available</p></li><li><p>No suitable worker node</p></li></ul><p>Check:</p><pre><code class="language-bash">kubectl get nodes
kubectl describe nodes
</code></pre><hr><h3>7. How would you troubleshoot <code inline="">ImagePullBackOff</code>?</h3><p>Check:</p><pre><code class="language-bash">kubectl describe pod &lt;pod&gt;
</code></pre><p>Common causes:</p><ul><li><p>Wrong image name/tag</p></li><li><p>Image doesn't exist</p></li><li><p>Private registry authentication failure</p></li><li><p>ECR permissions issue</p></li><li><p>Network/DNS issue</p></li><li><p>Incorrect <code inline="">imagePullSecrets</code></p></li></ul><p>For ECR, verify the node/Pod IAM permissions and image availability.</p><hr><h3>8. What commands do you use to troubleshoot Kubernetes issues?</h3><p>Most commonly:</p><pre><code class="language-bash">kubectl get pods
kubectl describe pod &lt;pod&gt;
kubectl logs &lt;pod&gt;
kubectl logs &lt;pod&gt; --previous
kubectl get svc
kubectl get endpoints
kubectl get ingress
kubectl get nodes
kubectl describe node &lt;node&gt;
kubectl get events
kubectl top pods
kubectl top nodes
</code></pre><p><strong>Memory trick:</strong></p><blockquote><p><code inline="">get</code> = What is happening?<br><code inline="">describe</code> = Why is it happening?<br><code inline="">logs</code> = What did the application say?</p></blockquote><hr><h3>9. How do you check Pod logs?</h3><pre><code class="language-bash">kubectl logs &lt;pod&gt;
</code></pre><p>For a specific container:</p><pre><code class="language-bash">kubectl logs &lt;pod&gt; -c &lt;container&gt;
</code></pre><p>Previous crashed container:</p><pre><code class="language-bash">kubectl logs &lt;pod&gt; --previous
</code></pre><p>Follow logs:</p><pre><code class="language-bash">kubectl logs -f &lt;pod&gt;
</code></pre><hr><h3>10. What information does <code inline="">kubectl describe pod</code> provide?</h3><p>It provides:</p><ul><li><p>Pod status</p></li><li><p>Node assignment</p></li><li><p>Container information</p></li><li><p>Image</p></li><li><p>Ports</p></li><li><p>Environment variables</p></li><li><p>Volumes</p></li><li><p>Resource requests/limits</p></li><li><p>Probe configuration</p></li><li><p>Conditions</p></li><li><p>Mounts</p></li><li><p><strong>Events</strong></p></li></ul><p><strong>Most useful section during troubleshooting:</strong> <code inline="">Events</code>.</p><hr><h1>2. Kubernetes Probes</h1><h3>11. What are liveness, readiness, and startup probes?</h3><p><strong>Liveness</strong></p><ul><li><p>Checks whether the application is alive.</p></li><li><p>Failure → container is restarted.</p></li></ul><p><strong>Readiness</strong></p><ul><li><p>Checks whether the application can receive traffic.</p></li><li><p>Failure → Pod is removed from Service endpoints.</p></li></ul><p><strong>Startup</strong></p><ul><li><p>Gives slow-starting applications time to start.</p></li><li><p>Prevents liveness/readiness checks from killing the application too early.</p></li></ul><hr><h3>12. Difference between liveness and readiness?</h3>
Liveness | Readiness
-- | --
Is application alive? | Can application receive traffic?
Failure restarts container | Failure removes Pod from Service endpoints
Detects stuck/dead application | Detects temporarily unavailable application

<hr><h3>41. How would you roll back a Kubernetes deployment?</h3><p>Check rollout:</p><pre><code class="language-bash">kubectl rollout status deployment/&lt;deployment&gt;
</code></pre><p>View history:</p><pre><code class="language-bash">kubectl rollout history deployment/&lt;deployment&gt;
</code></pre><p>Rollback:</p><pre><code class="language-bash">kubectl rollout undo deployment/&lt;deployment&gt;
</code></pre><p>Verify:</p><pre><code class="language-bash">kubectl rollout status deployment/&lt;deployment&gt;
</code></pre><hr><h3>42. How does Kubernetes maintain zero downtime during Rolling Update?</h3><p>Main mechanisms:</p><ul><li><p>Multiple replicas</p></li><li><p>Readiness probes</p></li><li><p>RollingUpdate strategy</p></li><li><p><code inline="">maxUnavailable</code></p></li><li><p><code inline="">maxSurge</code></p></li></ul><p>Kubernetes waits for new Pods to become <strong>Ready</strong> before routing traffic to them and removes old Pods gradually.</p><hr><h1>7. Amazon EKS</h1><h3>43. What is Amazon EKS and why use it?</h3><p><strong>Amazon EKS = Elastic Kubernetes Service.</strong></p><p>It is AWS's managed Kubernetes service.</p><p>AWS manages the Kubernetes control plane, while we manage/configure worker capacity and workloads depending on the architecture.</p><p>Benefits:</p><ul><li><p>Managed control plane</p></li><li><p>AWS integration</p></li><li><p>IAM integration</p></li><li><p>VPC networking</p></li><li><p>Load Balancers</p></li><li><p>CloudWatch integration</p></li><li><p>ECR integration</p></li><li><p>Managed node groups</p></li></ul><hr><h3>44. How do you deploy applications to EKS?</h3><p>Typical flow:</p><pre><code class="language-text">Developer
   ↓
Git
   ↓
CI/CD
   ↓
Build Docker Image
   ↓
Push Image to ECR
   ↓
kubectl/Helm/Argo CD
   ↓
EKS
   ↓
Deployment
   ↓
Pods
</code></pre><p>For example:</p><pre><code class="language-bash">kubectl apply -f deployment.yaml
</code></pre><p>or:</p><pre><code class="language-bash">helm upgrade --install myapp ./chart
</code></pre><hr><h3>45. How do you upgrade an EKS cluster?</h3><p>Typical process:</p><ol><li><p>Check Kubernetes compatibility.</p></li><li><p>Review AWS/EKS release notes.</p></li><li><p>Upgrade control plane.</p></li><li><p>Upgrade add-ons.</p></li><li><p>Upgrade node groups.</p></li><li><p>Cordon/drain nodes where required.</p></li><li><p>Validate workloads.</p></li><li><p>Monitor application health.</p></li></ol><p>Important add-ons include:</p><ul><li><p>VPC CNI</p></li><li><p>CoreDNS</p></li><li><p>kube-proxy</p></li><li><p>EBS/EFS CSI drivers where used</p></li></ul><hr><h3>46. How would you upgrade EKS with zero/minimal downtime?</h3><p>I would:</p><ul><li><p>Maintain multiple worker nodes.</p></li><li><p>Use multiple Pod replicas.</p></li><li><p>Ensure readiness probes are configured.</p></li><li><p>Upgrade nodes gradually.</p></li><li><p>Use <code inline="">cordon</code> and <code inline="">drain</code>.</p></li><li><p>Respect PodDisruptionBudgets.</p></li><li><p>Monitor application health during the upgrade.</p></li></ul><p>For managed node groups, a rolling node-group update can be used.</p><hr><h3>47. Purpose of <code inline="">cordon</code> and <code inline="">drain</code> during EKS upgrade?</h3><p><strong>Cordon:</strong></p><pre><code class="language-bash">kubectl cordon &lt;node&gt;
</code></pre><p>Prevents new Pods from being scheduled on the node.</p><p><strong>Drain:</strong></p><pre><code class="language-bash">kubectl drain &lt;node&gt; --ignore-daemonsets
</code></pre><p>Evicts eligible workload Pods so they can run elsewhere.</p><p>Memory:</p><blockquote><p><strong>Cordon = Don't put new Pods here.</strong><br><strong>Drain = Move existing workloads away.</strong></p></blockquote><hr><h3>48. How does AWS Load Balancer integrate with EKS?</h3><p>The <strong>AWS Load Balancer Controller</strong> integrates Kubernetes with AWS load balancing.</p><p>Depending on configuration:</p><ul><li><p>Kubernetes <code inline="">Ingress</code> → ALB</p></li><li><p>Kubernetes <code inline="">Service</code> of type <code inline="">LoadBalancer</code> → AWS load balancer, commonly NLB depending on configuration</p></li></ul><p>The controller watches Kubernetes resources and creates/updates AWS load-balancing resources.</p><hr><h3>49. How is an ALB created in EKS? Do you create it manually?</h3><p>Normally, no.</p><p>With the <strong>AWS Load Balancer Controller</strong>, I create a Kubernetes Ingress with the required annotations/specification.</p><p>Example:</p><pre><code class="language-yaml">apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
spec:
  ingressClassName: alb
</code></pre><p>The controller reconciles the Ingress and creates/configures the required AWS resources.</p><hr><h3>50. How do you monitor an EKS cluster?</h3><p>I monitor at multiple levels.</p><p><strong>Kubernetes:</strong></p><pre><code class="language-bash">kubectl get nodes
kubectl get pods
kubectl top nodes
kubectl top pods
</code></pre><p><strong>AWS:</strong></p><ul><li><p>CloudWatch</p></li><li><p>ALB metrics</p></li><li><p>EKS metrics</p></li><li><p>EC2 metrics</p></li><li><p>Container Insights where enabled</p></li></ul><p><strong>Application:</strong></p><ul><li><p>AppDynamics</p></li><li><p>Splunk</p></li><li><p>PagerDuty</p></li><li><p>Application logs</p></li><li><p>Custom metrics/alerts</p></li></ul><p>I monitor:</p><ul><li><p>CPU</p></li><li><p>Memory</p></li><li><p>Pod restarts</p></li><li><p>Error rate</p></li><li><p>Latency</p></li><li><p>Availability</p></li><li><p>Node health</p></li><li><p>ALB 4xx/5xx</p></li><li><p>Deployment health</p></li></ul><hr><h3>51. How would you troubleshoot an application running on EKS?</h3><p>I follow the request path:</p><pre><code class="language-text">Route 53
   ↓
ALB
   ↓
Target Group
   ↓
Ingress
   ↓
Service
   ↓
Pod
   ↓
Container
   ↓
Application
</code></pre><p>Then check:</p><pre><code class="language-bash">kubectl get pods
kubectl describe pod &lt;pod&gt;
kubectl logs &lt;pod&gt;
kubectl get svc
kubectl get endpoints
kubectl get ingress
kubectl get events
</code></pre><p>Then check AWS:</p><ul><li><p>ALB target health</p></li><li><p>Security Groups</p></li><li><p>VPC/subnets</p></li><li><p>Route tables</p></li><li><p>NACLs</p></li><li><p>CloudWatch</p></li><li><p>IAM</p></li></ul><hr><h3>52. How many worker nodes/clusters do you manage and how do you manage them?</h3><p><strong>Sample interview answer:</strong></p><blockquote><p>"I have worked with EKS-based environments where workloads are distributed across multiple worker nodes. I manage workloads using Kubernetes Deployments, Services, ConfigMaps, Secrets, Helm and CI/CD pipelines. For node management, I use managed node groups, scaling, cordon/drain during maintenance, and CloudWatch/monitoring tools for health and utilization."</p></blockquote><p>If asked for an exact number, <strong>give your actual number</strong> rather than inventing one.</p><hr><h1>8. EKS Request Flow</h1><h3>53. Explain complete request flow from browser to Pod running in EKS.</h3><p>The typical flow is:</p><pre><code class="language-text">User Browser
     ↓
Route 53
     ↓
DNS resolves ALB
     ↓
Application Load Balancer
     ↓
Target Group
     ↓
AWS Load Balancer Controller / Kubernetes networking
     ↓
Kubernetes Service
     ↓
Pod
     ↓
Container
     ↓
Application
</code></pre><h3>Step-by-step:</h3><p><strong>1. Browser</strong></p><p>User requests:</p><pre><code class="language-text">https://app.example.com
</code></pre><p><strong>2. Route 53</strong></p><p>Route 53 resolves the domain to the ALB.</p><p><strong>3. ALB</strong></p><p>ALB receives the HTTP/HTTPS request.</p><p><strong>4. Listener</strong></p><p>The ALB listener evaluates rules such as host/path-based routing.</p><p><strong>5. Target Group</strong></p><p>Traffic is forwarded to healthy targets according to the configured EKS load-balancing mode.</p><p><strong>6. Kubernetes</strong></p><p>Traffic reaches the appropriate Service/Pod path.</p><p><strong>7. Pod</strong></p><p>The request reaches the application's container.</p><p><strong>8. Response</strong></p><p>The response travels back:</p><pre><code class="language-text">Pod
 ↓
Service / Load Balancer path
 ↓
ALB
 ↓
Route 53/DNS resolution context
 ↓
Browser
</code></pre><hr><h3>54. Explain Route 53 → ALB → Target Group → Kubernetes Service → Pod flow.</h3><p>A concise interview answer:</p><blockquote><p>"When a user accesses the application URL, Route 53 resolves the domain to the ALB. The ALB listener receives the request and evaluates its routing rules. The request is forwarded to a healthy target according to the AWS Load Balancer Controller's configuration. Kubernetes networking then delivers the request to the appropriate Service and ultimately to a healthy Pod. The Pod processes the request and the response follows the reverse path back to the client."</p></blockquote><h3>Simple architecture</h3><pre><code class="language-text">                    AWS
┌─────────────────────────────────────────────┐
│                                             │
│  User                                       │
│   │                                         │
│   ▼                                         │
│ Route 53                                    │
│   │                                         │
│   ▼                                         │
│ ALB                                         │
│   │                                         │
│   ▼                                         │
│ Target Group                                │
│   │                                         │
│   ▼                                         │
│ EKS                                         │
│   │                                         │
│   ▼                                         │
│ Kubernetes Service                          │
│   │                                         │
│   ▼                                         │
│ Pod                                         │
│   │                                         │
│   ▼                                         │
│ Container / Application                     │
│                                             │
└─────────────────────────────────────────────┘
</code></pre><h1>⭐ Quick Interview Troubleshooting Flow</h1><p>When an interviewer gives you an EKS issue, remember:</p><pre><code class="language-text">1. Pod
   ↓
2. Logs
   ↓
3. Describe / Events
   ↓
4. Service
   ↓
5. Endpoints
   ↓
6. Ingress
   ↓
7. ALB / Target Group
   ↓
8. Node
   ↓
9. AWS Networking
   ↓
10. Application / Database / External Dependency
</code></pre><h3>Most useful commands to remember</h3><pre><code class="language-bash">kubectl get pods
kubectl describe pod &lt;pod&gt;
kubectl logs &lt;pod&gt;
kubectl logs &lt;pod&gt; --previous

kubectl get svc
kubectl describe svc &lt;service&gt;

kubectl get endpoints &lt;service&gt;

kubectl get ingress
kubectl describe ingress &lt;ingress&gt;

kubectl get nodes
kubectl describe node &lt;node&gt;

kubectl get events --sort-by=.lastTimestamp

kubectl top pods
kubectl top nodes

kubectl rollout status deployment/&lt;deployment&gt;
kubectl rollout history deployment/&lt;deployment&gt;
kubectl rollout undo deployment/&lt;deployment&gt;

kubectl cordon &lt;node&gt;
kubectl drain &lt;node&gt; --ignore-daemonsets
</code></pre><h1>🧠 Easy Memory Map</h1><pre><code class="language-text">GET       → WHAT is happening?
DESCRIBE  → WHY is it happening?
LOGS      → WHAT did the application say?
EVENTS    → WHAT happened recently?
TOP       → HOW much CPU/MEMORY?
ENDPOINTS → WHERE is traffic going?
ROLLOUT   → WHAT version is deployed?
CORDON    → Don't schedule here
DRAIN     → Move workloads away
</code></pre></body></html><!--EndFragment-->
</body>
</html>