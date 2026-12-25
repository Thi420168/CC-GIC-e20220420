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

*Not completed yet. I will add the AWS screenshots and results after finishing Part 2.*

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** Not available yet (Part 2 not completed).
- **Tested by:** Not tested on AWS yet.

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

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

   On my computer, the `LoadBalancer` Service made the application available at `http://localhost:8080` through Docker Desktop. On AWS EKS, the same Service is expected to create an AWS load balancer with a public address. I have not tested the AWS part yet.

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

*Cleanup is not marked complete because the local application is still running and Part 2 has not been done.*
