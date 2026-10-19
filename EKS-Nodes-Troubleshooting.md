### AWS EKS Node-Level Troubleshooting: Scenario-Based Interview Q&A

These are practical DevOps interview scenarios focused on EKS worker nodes, node groups, kubelet, EC2, networking, and pod scheduling. The answers are in simple English so you can speak them directly in an interview.

### 1\. Node is in `NotReady` state

Q1. Suppose your EKS worker node is showing `NotReady`. How will you troubleshoot it?

Answer:

* First, I will check the node status using `kubectl get nodes`.

* Then, I will check the node details using `kubectl describe node <node-name>`.

* I will verify kubelet, container runtime, disk space, and memory on the EC2 instance.

* I will also check node-to-control-plane connectivity and relevant security group rules.

* After fixing the root cause, I will verify that the node becomes `Ready`.

### 2\. Pods are stuck in `Pending`

Q2. Your EKS cluster has healthy nodes, but pods are stuck in `Pending`. What will you do?

Answer:

* I will run `kubectl describe pod <pod-name>` to check scheduling events.

* I will check whether the nodes have enough CPU and memory.

* I will verify node selectors, taints, tolerations, and affinity rules.

* I will also check available IP addresses and pod networking capacity.

* After resolving the scheduling issue, I will confirm that the pod is running.

### 3\. Node has high CPU utilization

Q3. One EKS worker node is showing 95% CPU utilization. How will you troubleshoot it?

Answer:

* I will check node resource usage using `kubectl top nodes`.

* Then, I will identify high-CPU pods using `kubectl top pods -A --sort-by=cpu`.

* I will inspect application metrics and logs to identify the cause.

* If required, I will optimize resource requests and limits or scale the workload and node group.

* Finally, I will monitor CPU utilization to confirm the issue is resolved.

### 4\. Node has high memory utilization

Q4. What will you do if an EKS node is running out of memory?

Answer:

* I will check memory usage using `kubectl top nodes` and `kubectl top pods -A`.

* I will identify pods consuming excessive memory.

* I will check for `OOMKilled` containers and memory-related events.

* I will optimize memory requests and limits or scale the node group if necessary.

* I will verify that the node is stable and pods are running properly.

### 5\. Node is running, but pods cannot start

Q5. Your EC2 worker node is running, but new pods are not starting. What will you check?

Answer:

* I will check `kubectl describe pod <pod-name>` for scheduling or startup errors.

* I will verify kubelet and container runtime status on the node.

* I will check disk space, memory, image-pull errors, and pod events.

* I will inspect node conditions and the kubelet logs.

* After fixing the issue, I will verify that new pods start successfully.

### 6\. Node has `DiskPressure`

Q6. An EKS node is showing `DiskPressure`. How will you resolve it?

Answer:

* I will check node conditions using `kubectl describe node <node-name>`.

* I will inspect disk usage on the EC2 instance using `df -h`.

* I will identify large container logs, unused images, and temporary files.

* I will safely clean up unnecessary data and check ephemeral storage usage.

* If the disk remains insufficient, I will increase capacity or replace the node with a properly sized instance.

### 7\. Node is not joining the EKS cluster

Q7. You created a new EC2 instance through an EKS managed node group, but it is not joining the cluster. What will you do?

Answer:

* I will check the node group's health and status in the AWS console.

* I will verify the node IAM role and required EKS worker-node permissions.

* I will check subnet routing, security groups, DNS resolution, and connectivity to the EKS API endpoint.

* I will inspect bootstrap configuration and kubelet logs on the instance.

* After fixing the configuration, I will verify the node using `kubectl get nodes`.

### 8\. Pods keep restarting on one node

Q8. Pods on one particular EKS node keep restarting, while pods on other nodes work fine. How will you troubleshoot it?

Answer:

* I will check the affected pods using `kubectl get pods -A -o wide`.

* I will inspect pod events and previous container logs using `kubectl logs <pod-name> --previous`.

* I will check whether the node has memory pressure, disk pressure, or networking issues.

* If the node is unhealthy, I will cordon it and safely drain it after checking workload availability.

* I will investigate and repair or replace the node, then verify the workloads on healthy nodes.

### 9\. Node is healthy, but pods cannot access the internet

Q9. Your EKS node is `Ready`, but pods cannot access external websites. What will you check?

Answer:

* I will test connectivity from the affected pod.

* I will verify the VPC route table, NAT gateway, and subnet configuration for private nodes.

* I will check security groups, network ACLs, DNS resolution, and NetworkPolicies if configured.

* I will inspect AWS VPC CNI health and relevant logs.

* After correcting the networking issue, I will test connectivity again.

### 10\. Node is not receiving new pods

Q10. A worker node is healthy, but Kubernetes is not scheduling new pods on it. Why?

Answer:

* I will check whether the node is cordoned using `kubectl get nodes`.

* I will inspect node taints, pod tolerations, node affinity, and selectors.

* I will check available CPU, memory, and pod capacity.

* I will verify that the node is not under resource pressure.

* I will correct the scheduling constraints or resource issue and verify pod placement.

### 11\. Node group is not scaling up

Q11. Pods are pending because resources are insufficient, but the EKS node group is not scaling up. What will you do?

Answer:

* I will check the Cluster Autoscaler or Karpenter logs, depending on what the cluster uses.

* I will verify the Auto Scaling Group's minimum, maximum, and desired capacity.

* I will check subnet IP availability, EC2 quotas, and instance capacity.

* I will verify IAM permissions and node-group configuration.

* After fixing the issue, I will confirm that new nodes join the cluster and pending pods get scheduled.

### 12\. Kubelet service is failing

Q12. You can access the EC2 worker node, but kubelet is not running. How will you troubleshoot it?

Answer:

* I will check the service using `sudo systemctl status kubelet`.

* I will inspect logs using `sudo journalctl -u kubelet -n 100 --no-pager`.

* I will check the kubelet configuration, certificates, disk space, and API server connectivity.

* I will fix the root cause and restart kubelet if appropriate.

* Finally, I will verify the node status using `kubectl get nodes`.

### 13\. Node is running out of pod IP addresses

Q13. Your EKS nodes have enough CPU and memory, but new pods cannot start because of IP address exhaustion. What will you do?

Answer:

* I will check pod events for IP allocation errors.

* I will inspect the AWS VPC CNI plugin and its logs.

* I will check free IP addresses in the subnets and available ENI/IP capacity.

* I will add subnet capacity or configure suitable CNI options, such as prefix delegation, where supported.

* I will verify that new pods receive IP addresses and become ready.

### 14\. Node becomes unreachable

Q14. One worker node suddenly becomes unreachable. How will you handle it?

Answer:

* I will check node conditions and recent events using `kubectl describe node <node-name>`.

* I will verify EC2 instance status checks and instance health.

* I will investigate network connectivity, system logs, and kubelet health.

* If the node is unrecoverable, I will replace it and ensure workloads can run on healthy nodes.

* I will verify application availability and confirm that the replacement node joins the cluster.

### 15\. Node issue after an EKS upgrade

Q15. After upgrading EKS, some worker nodes are not becoming ready. What will you check?

Answer:

* I will check the EKS cluster and managed node-group health.

* I will verify Kubernetes version compatibility and the node AMI.

* I will inspect kubelet logs, bootstrap errors, and node events.

* I will check compatibility of the VPC CNI, CoreDNS, kube-proxy, and other relevant add-ons.

* I will correct the compatibility or configuration issue and verify all nodes become ready.

### Important commands to remember for interviews

| Purpose               | Command                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------ |
| Check node status     | kubectl get nodes -o wide                                                                  |
| Check node details    | kubectl describe node <node-name>                                                          |
| Check pod placement   | kubectl get pods -A -o wide                                                                |
| Check resource usage  | kubectl top nodes                                                                          |
| Check pod events      | kubectl describe pod <pod-name>                                                            |
| Check node conditions | kubectl get nodes                                                                          |
| Check kubelet status  | sudo systemctl status kubelet                                                              |
| Check kubelet logs    | sudo journalctl -u kubelet -n 100 --no-pager                                               |
| Check node group      | aws eks describe-nodegroup --cluster-name <cluster-name> --nodegroup-name <nodegroup-name> |

Interview tip: Use this simple troubleshooting flow when answering any node-level scenario:

* Identify the issue using Kubernetes events and node status.

* Investigate CPU, memory, disk, networking, kubelet, and IAM where relevant.

* Fix the root cause instead of blindly restarting or replacing the node.

* Verify that the node is `Ready`, pods are healthy, and the application is accessible.
