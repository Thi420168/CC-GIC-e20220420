# Cloud Lab 4 Submission — Amazon VPC

- **Student name** — OUN Rithi
- **Student ID** — e20220420
- **Learner Lab user name** — `voclabs/user5623072=OUN_RITHI`
- **Connectivity tests completed** — November 18, 2026 (Cambodia time)
- **AWS Region** — US East (N. Virginia), `us-east-1`

## VPC and internet gateway

![VPC](images/01-vpc.png)

![Attached internet gateway](images/02-internet-gateway.png)

## Public subnet

![Public subnet](images/03-public-subnet.png)

![Public route table](images/04-public-route-table.png)

![Public EC2 instance](images/05-ec2-public.png)

![Public instance internet test](images/06-test-public.png)

## Private subnet

![Private subnet](images/07-private-subnet.png)

![NAT gateway](images/08-nat-gateway.png)

![Private route table](images/09-private-route-table.png)

![Private EC2 instance](images/10-ec2-private.png)

![Private instance internet test](images/11-test-private.png)

## Test results

- Public instance `lab4-ec2-01` ran in `lab4-public-subnet` with public IPv4 address `54.87.34.48`. Its default route used the internet gateway.
- Private instance `lab4-ec2-02` ran in `lab4-private-subnet` with private IPv4 address `10.0.0.185`. Its public IPv4 field was empty. Its default route used the public NAT gateway.
- I ran `sudo yum update -y` on each instance with the Systems Manager `AWS-RunShellScript` document and S3 output disabled. Each run showed Success for both Overall status and Detailed status, with one completed target and zero errors.

## Questions

1. The VPC's /24 block contains 256 addresses. Each /25 subnet contains 128 addresses, with 123 available for resources after AWS reserves five. The first subnet covers 10.0.0.0 to 10.0.0.127. The second covers 10.0.0.128 to 10.0.0.255. They share no addresses.
2. The public subnet's default route leads directly to the internet gateway. The private subnet's default route leads to the NAT gateway. The public instance also needs a public IPv4 address to reach the internet through the internet gateway.
3. The NAT gateway sits in the public subnet so its traffic can reach the internet gateway using its Elastic IP. It forwards replies to connections started in the private subnet.
4. Someone on the internet cannot start a connection to the private instance through the NAT gateway. The instance can download updates because it can start an outbound connection and receive the replies through the NAT gateway.
5. LabInstanceProfile gives the instance the LabRole permissions. The SSM Agent uses those permissions to register with Systems Manager and receive commands. The instances need no inbound SSH rule for this test.

## Clean up

Completed on November 19, 2026 (Cambodia time), after saving all 11 screenshots.

- [x] Both Lab 4 EC2 instances showed **Terminated**. The EBS volume list showed only the bootstrap instance's volume.
- [x] I removed the two `0.0.0.0/0` routes from the Lab 4 route tables and verified that each table still had its local route.
- [x] `lab4-nat-gateway` (`nat-0901eedace0edbb1d`) showed **Deleted**. AWS confirmed the release of its Elastic IP, `52.71.71.211` (`eipalloc-0e325924c38ecc30a`), and the Elastic IP list was empty.
- [x] AWS confirmed that `lab4-internet-gateway` (`igw-08f85ff551e9c31c2`) was detached and deleted.
- [x] AWS confirmed that `lab4-vpc` (`vpc-040ea84acb171b50b`) and five listed dependencies were deleted. The dependencies were the two subnets, the custom route table, and two security groups. The default VPC remained in the VPC list.
