# Submission — Kubernetes and Amazon EKS

Copy this template to `cc-lab-YOUR_ID/kubernetes/README.md` in your own repository. Follow [the instructions](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/kubernetes/kubernetes-instruction.md). Put your screenshots in `kubernetes/images/`, your application files in `kubernetes/app/` and your YAML files in `kubernetes/k8s/`.

- **Student name:** OUN RITHI
- **Student ID:** e20220420
- **Learner Lab user name:** OUN RITHI
- **Date completed:** 12/25/2026 (Part 1)

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

`tickets-eks` reached **Active** in US East (N. Virginia), `us-east-1`, on Kubernetes 1.37 with Standard support. I disabled EKS Auto Mode and used the default VPC with subnets in `us-east-1a` and `us-east-1b`.

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

I built the Linux AMD64 image from `app/` in AWS CloudShell and pushed it to the private ECR repository `tickets-web` in `us-east-1`. ECR returned tag `v2` and digest `sha256:a0bd751d6dcf99bc36325551ba1c98908a03cb2b55bf1a28e68aec8287546f92`.

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

The managed group `tickets-nodes` was **Active** with two On-Demand `t3.medium` workers. Minimum, desired, and maximum size were all two. Kubernetes reported both workers **Ready**, one in each Availability Zone.

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address used for testing:** <http://a7b490e962dc44adb8d4b68706f9aa59-419154710.us-east-1.elb.amazonaws.com:8080>
- **Tested by:** OUN RITHI's lab session on December 25, 2026. Chrome showed **Campus Tickets v2**, student ID **e20220420**, and a pod running on an EKS worker. CloudShell also got a successful response from `/whoami` with `v2` and `e20220420`.

For EKS I replaced `tickets-web:v2` with `399156894977.dkr.ecr.us-east-1.amazonaws.com/tickets-web:v2` when applying `k8s/deployment.yaml` from CloudShell. The pre-provisioned node IAM role had permission to pull the private image. I applied `k8s/service.yaml` as written. Its `LoadBalancer` Service provisioned an internet-facing AWS Classic Load Balancer on TCP port 8080 and forwarded traffic to port 80 in the pods. The checked-in files still support the Docker Desktop deployment from Part 1.

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

Before the drain, one app pod ran on `ip-172-31-24-77.ec2.internal` and two ran on `ip-172-31-33-67.ec2.internal`. I drained the first worker with `kubectl drain --ignore-daemonsets --delete-emptydir-data`. The Deployment replaced the evicted pod, and all three app pods were Ready on the second worker. The public `/whoami` endpoint returned 38 successful responses and zero failures in the test window, including 26 successful responses during the drain and recovery. I uncordoned the drained worker and verified both workers were Ready again.

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. **You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?**

   The ReplicaSet, managed by the Deployment, created a new pod. The Deployment needed 3 pods. After I deleted one pod, only 2 were left. Kubernetes compared the desired number with the actual number and created another pod. I checked with `kubectl get pods` and saw a new pod running.

2. **You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?**

   The file `k8s/deployment.yaml` has `replicas: 3`. I also scaled back to 3 pods before updating to version 2. To keep 5 pods when applying the YAML file, I need to change `replicas: 3` to `replicas: 5` and apply the file again.

3. **The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.**

   The `readinessProbe` checks `/whoami` on port 80. Kubernetes sends requests to a new pod only after the check succeeds. During the rolling update, ready pods can continue serving the website while new pods start. This helps the website stay available.

4. **`service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?**

   On my computer, Docker Desktop exposed the `LoadBalancer` Service at `http://localhost:8080`. On EKS, the same Service provisioned an internet-facing AWS Classic Load Balancer. I verified the application at its public DNS name on port 8080.

5. **Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.**

   In EKS with worker nodes, I need to manage the node group and the pods running on it. With ECS on Fargate, AWS manages the servers for me. One advantage of Kubernetes is that I can use similar Deployment and Service files locally and on AWS.

## Problems and how I solved them (optional)

At first, Docker Desktop could not start Kubernetes because it was stuck downloading images. Some downloads failed with a TLS handshake timeout. I changed the Docker Desktop proxy settings to **No proxy** and downloaded the required Kubernetes images. After that, the cluster started and the node showed **Ready**.

I deployed `tickets-web:v1` with 3 pods, tested self-healing and scaling, updated to v2, rolled back to v1, and restored v2. Finally, I checked that all 3 pods were running and `/whoami` returned v2.

## AI note (optional)

An AI tool suggested checking the Docker Desktop proxy settings when Kubernetes images could not download. I checked the result by downloading the images, running `kubectl get nodes`, and confirming that the node was **Ready**.

## Clean up

- [ ] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [ ] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [ ] ECR repository `tickets-web` deleted.
- [ ] No EC2 instance is running.
- [ ] Local application deleted and the Docker Desktop cluster stopped.

## Live Game Results

- Team: 5
- Room: 20
- Application: Campus Tickets v2
- Live tests: 7/7 passed (100%)
- AWS console screenshots: 4/4 completed

All tests passed successfully, including load balancing, self-healing, scaling, rolling updates, node draining, and cleanup.

## AWS Cleanup

All Kubernetes AWS resources were successfully deleted:

- Kubernetes Deployment and Service
- AWS Load Balancer
- EKS Node Group
- EKS Cluster
- ECR Repository

The existing bootstrap EC2 instance was also stopped. No EC2 instances were running in us-east-1 after verification.
