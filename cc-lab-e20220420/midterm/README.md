# Midterm Practical Exam — Variant 8 (One Load Balancer, Two Services)

- **Student name** — OUN Rithi
- **Student ID** — e20220420
- **Learner Lab username** — `voclabs/user5623072=OUN_RITHI`
- **Date completed** — 2026-12-04
- **AWS Region** — `us-east-1`

## 1. Custom VPC & Routing

`route-vpc` uses `10.82.0.0/16`. The public subnets are `route-pub-a` (`10.82.1.0/24`, `us-east-1a`) and `route-pub-b` (`10.82.2.0/24`, `us-east-1b`). Both are associated with `route-pub-rt`, whose default route points to `route-igw` (`igw-0d56ca8ed7e1f5539`).

![Subnets and public routing](images/01-route-vpc-subnets.png)

## 2. Security Group Chaining

`edge-sg` allows inbound HTTP on TCP port 80 from the internet. The only inbound rule on `svc-sg` allows TCP port 80 from `edge-sg`.

![Service security group inbound rule](images/02-svc-sg-inbound.png)

## 3. Target Groups & Health Checks

`site-a` and `site-b` were healthy in `site-tg`, which checks `/`. The single target `api-1` was healthy in `api-tg`, which checks `/api/health`.

![Healthy site and API targets](images/03-site-api-targets.png)

## 4. Listener Rules

The internet-facing `route-alb` listens on HTTP port 80 across both public subnets. Priority 10 forwards `/api/*` to `api-tg`. Priority 20 returns a fixed HTTP 403 for `/admin` and `/admin/*`. The default action forwards to `site-tg`.

![HTTP listener rules](images/04-listener-rules.png)

## 5. Routing Tests

ALB URL during the exam was `http://route-alb-1552675727.us-east-1.elb.amazonaws.com`.

- **Site root passed.** The page showed OUN Rithi and e20220420. Repeated requests returned both hostnames, `ip-10-82-1-105.ec2.internal` and `ip-10-82-2-178.ec2.internal`.
- **API passed.** `/api/status.json` returned HTTP 200 and valid JSON with e20220420 and the API hostname `ip-10-82-2-45.ec2.internal`.
- **Admin block passed.** `/admin` displayed “Blocked at the load balancer - e20220420” and Chrome DevTools showed HTTP 403.

![Site root in Chrome](images/05-browser-site-root.png)

![API JSON in Chrome](images/06-browser-api-json.png)

![Admin fixed response and HTTP status](images/07-browser-admin-403.png)

## 6. No Direct Access

Direct HTTP to the public IPv4 address of `site-a` (`184.72.144.32`) timed out. The instance's security group allows HTTP from the load balancer's security group only.

![Direct public IP timeout](images/08-direct-ip-blocked.png)

## 7. README Question

The health check uses `/api/health` because that path returns HTTP 200 when the API server is working. The API server has no page at `/`, so a check there could return 404 and mark a working API target unhealthy.

## Clean-Up Confirmation

- [x] After the exam bell and approval, I verified that the three EC2 instances terminated and that the load balancer, both target groups, both custom security groups, internet gateway, two subnets, custom route table, and VPC were removed.
