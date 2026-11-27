# Cloud Lab 2 — Load Balancing and Auto Scaling

**Student name:** OUN Rithi  
**Student ID:** e20220420  
**Learner Lab username:** voclabs/user5623072=OUN_RITHI  
**AWS Region:** US East (N. Virginia) — us-east-1  
**Date completed:** 30 October 2026

---

## 1. Introduction

In this lab, I learned how to use an Application Load Balancer and an Auto Scaling Group in AWS.

I created two EC2 web servers and configured a load balancer to distribute HTTP requests between them.

I also tested how Auto Scaling replaces an EC2 instance after it is terminated.

---

## 2. Create Security Groups

I created two security groups for this lab.

### LoadBalancerSecurityGroup

This security group allows HTTP traffic on port 80.

![Load Balancer Security Group](images/01-sg-load-balancer.png)

### LaunchTemplateSecurityGroup

This security group allows HTTP traffic on port 80 and SSH traffic on port 22.

![Launch Template Security Group](images/02-sg-launch-template.png)

---

## 3. Create Target Group

I created a target group named `LoadBalancerTargetGroup`.

Configuration:

- Target type: Instances
- Protocol: HTTP
- Port: 80
- VPC: Default VPC
- IP address type: IPv4

![Target Group](images/03-target-group.png)

### Health Checks

I configured health checks to monitor the EC2 instances.

Settings:

- Protocol: HTTP
- Path: /
- Interval: 30 seconds
- Healthy threshold: 2
- Unhealthy threshold: 2
- Timeout: 5 seconds
- Success code: 200

![Health Checks](images/04-health-checks.png)

---

## 4. Create Application Load Balancer

I created an Application Load Balancer named `MyLoadBalancer`.

Configuration:

- Type: Application
- Scheme: Internet-facing
- IP address type: IPv4
- VPC: Default VPC
- Availability Zones: 6
- Security group: LoadBalancerSecurityGroup
- Listener: HTTP port 80
- Target group: LoadBalancerTargetGroup

After creating the load balancer, its status changed to Active.

![Load Balancer List](images/05-load-balancer-list.png)

![Load Balancer Details](images/06-load-balancer-details.png)

---

## 5. Create Launch Template

I created a launch template named `AutoScalingLaunchTemplate`.

Configuration:

- Operating system: Amazon Linux 2023
- Architecture: 64-bit (x86)
- Instance type: t2.micro
- Security group: LaunchTemplateSecurityGroup
- Root storage: 8 GiB
- User data: Apache installation script

![Launch Template](images/07-launch-template.png)

### User Data Script

I used the following script to install Apache and create a simple web page automatically.

```bash
#!/bin/bash
# Enabling admin rights
sudo su

# Updating system and installing httpd
yum update -y
yum install -y httpd.x86_64

# Starting Apache
systemctl start httpd.service
systemctl enable httpd.service

# Creating the web page
echo "Hello World from ($(hostname))" > /var/www/html/index.html
```

This script runs when the EC2 instance starts for the first time.

![User Data Script](extra-evidence/07b-launch-template-user-data-script.png)

---

## 6. Create Auto Scaling Group

I created an Auto Scaling Group named `MyAutoScalingGroup`.

Configuration:

- Launch template: AutoScalingLaunchTemplate
- Desired capacity: 2
- Minimum capacity: 2
- Maximum capacity: 3
- Target group: LoadBalancerTargetGroup
- ELB health checks: Enabled
- Health check grace period: 300 seconds

![Auto Scaling Group](images/08-asg-list.png)

![Auto Scaling Details](images/09-asg-details.png)

AWS automatically launched two EC2 instances.

![Running EC2 Instances](extra-evidence/09c-auto-scaling-instances-before-failure.png)

The instances were registered in the target group and passed their health checks.

![Healthy Targets](extra-evidence/09d-healthy-targets-before-failure.png)

---

## 7. Test Load Balancing

I tested the Application Load Balancer using its DNS name.

I opened the website with HTTP in my browser.

### First Browser Test

The first response was:

`Hello World from (ip-172-31-39-122.ec2.internal)`

![Browser Test 1](images/10-browser-1.png)

### Second Browser Test

After refreshing the browser, I received a different response:

`Hello World from (ip-172-31-31-99.ec2.internal)`

![Browser Test 2](images/11-browser-2.png)

The different hostnames show that the load balancer distributed HTTP requests between the two EC2 web servers.

---

## 8. Test Auto Scaling Recovery

I tested Auto Scaling recovery by terminating one EC2 instance.

### Terminate One EC2 Instance

I terminated this instance:

`i-053fa6156ae1bb334`

![EC2 Instance Termination](extra-evidence/12-ec2-instance-termination.png)

### Automatic Replacement

After termination, Auto Scaling automatically launched a new EC2 instance.

New instance ID:

`i-000bf64c215292813`

![Automatic Instance Replacement](extra-evidence/13-asg-automatic-instance-replacement.png)

After the replacement, the target group had two registered and healthy instances again.



### Browser Test After Recovery

I opened the load balancer website again.

The website still displayed:

`Hello World from (ip-172-31-31-99.ec2.internal)`

![Browser After Recovery](extra-evidence/15-browser-after-replacement.png)

This test showed that Auto Scaling could replace a terminated instance and restore the desired capacity.

### Apache failure retest

I repeated the failure test on November 27, 2026 with a temporary Application Load Balancer and Auto Scaling group in two Availability Zones. Both instances were healthy before the test. I connected to instance `i-0043a00a46d2b0fd7` over SSH and ran `sudo systemctl stop httpd.service`. The service reported `inactive`.

![Apache stopped on the test instance](images/12-stop-httpd.png)

The load balancer marked that instance **Unhealthy** because its HTTP health checks failed. The other target stayed **Healthy**, and an HTTP request to the load balancer still returned the page.

![One unhealthy target after Apache stopped](images/13-target-unhealthy.png)

The failed target moved to **Draining**. Auto Scaling launched `i-0990e925285d29eef`, and the new target passed its health checks. The screenshot shows the two healthy targets while the old instance was still draining.

![Healthy replacement from the Apache failure test](images/14-target-replaced.png)

---

## 9. Problems and Solutions

### Problem 1: Insufficient EC2 Capacity

When I created the Auto Scaling Group, AWS could not launch a t2.micro instance in Availability Zone us-east-1e.

The reason was insufficient EC2 capacity in that zone.

**Solution:**

AWS successfully launched instances in other selected Availability Zones.

### Problem 2: No Registered Targets

At first, the Target Group showed zero registered targets.

**Solution:**

I refreshed the Target Group and confirmed that Auto Scaling had automatically registered two EC2 instances.

### Problem 3: HTTPS Browser Warning

When I opened the load balancer website, Chrome displayed a warning about the secure connection.

**Solution:**

I continued using HTTP because the load balancer was configured with an HTTP listener on port 80.

The website opened successfully.

---

## 10. Resource Cleanup

After completing the lab, I started cleaning up the AWS resources.

- Auto Scaling Group: Deletion initiated
- Application Load Balancer: Deleted successfully
- Remaining resources: Cleanup planned during Lab 3

![Auto Scaling Group Deletion](extra-evidence/16-asg-deletion-initiated.png)

![Load Balancer Deleted](extra-evidence/17-load-balancer-deleted.png)

For the November 27 retest, I verified that AWS removed the Auto Scaling group, its EC2 instances and tracked root volumes, the load balancer and listener, the target group, the launch template, and both temporary security groups.

---

## 11. Conclusion

In this lab, I learned how to create an Application Load Balancer and an Auto Scaling Group in AWS.

I successfully deployed two EC2 web servers and tested load balancing by refreshing the website.

I also tested Auto Scaling recovery by terminating one EC2 instance. AWS automatically launched a replacement and restored the desired capacity.

This lab helped me understand load balancing, health checks, availability, and automatic instance replacement in AWS.
