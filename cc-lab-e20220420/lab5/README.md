# Cloud Lab 5 Submission — Social Posts Microservice with AWS Databases

- **Student name** — OUN Rithi
- **Student ID** — e20220420
- **Region** — US East (N. Virginia), `us-east-1`

## Objectives

Run FastAPI and Vite on EC2. Connect the API to Aurora MySQL, RDS MySQL, DynamoDB, and S3. Test account and post operations and trace a post across the three storage services that hold its data.

## Lab evidence

![EC2 security group and SSH rule](images/01-security-group.png)

![Running EC2 instance](images/02-ec2-running.png)

![Private S3 media bucket](images/03-s3-bucket.png)

![RDS MySQL instance and private endpoint](images/04-rds-sql.png)

![Available Aurora writer and reader endpoints](images/05-aurora-cluster.png)

![Active DynamoDB posts table and String partition key](images/06-dynamodb-table.png)

![FastAPI and Vite startup in two terminal panes](images/07-app-start.png)

![Published post with its image in Vite](images/08-app-browser.png)

The browser capture shows the working app through the SSH tunnel at `127.0.0.1:5173`. The course portal asks for the EC2 public IP. The security group and S3 screenshots show the restricted SSH rule and private bucket used in this run. FastAPI and Vite were started separately.

![Final infrastructure collage assembled from the original AWS Console captures](images/09-final-infrastructure.png)

The feed capture above shows the sample post. A separate signup or login screenshot was not saved before the lab was cleaned up.

![Supplemental evidence: matching DynamoDB post item](images/09-post-item.png)

## AWS configuration

- The EC2 security group `aws-database-options-security-group` uses the default VPC and allows inbound SSH on TCP 22 from one IPv4 address.
- The `aws-database-options-lab-instance` host is a `t2.micro` with Ubuntu Server 24.04 LTS x86-64 and an 8 GiB gp3 root volume. SSH verified the operating system and established a loopback-only tunnel on local port 5173.
- The `clab-imagestore-e20220420-7d4c2a` S3 bucket has Block all public access and default SSE-S3 encryption enabled.
- RDS `aws-dbo-sql` reached **Available** as a Single-AZ `db.t3.small` with MySQL 8.0.46 Extended Support, 20 GiB gp3, and database `educative_db`. AWS confirmed its connection to the Lab 5 EC2 host. Its private endpoint is `aws-dbo-sql.cjga2koisko9.us-east-1.rds.amazonaws.com` on port 3306.

- Aurora MySQL `aws-dbo-aurora` used Aurora Standard with one private `db.t3.medium` writer and no replica. I verified TLS with hostname validation on both Aurora endpoints and on RDS. I verified the `users` and `user_post` schemas.
- DynamoDB `posts` used on-demand capacity with String partition key `post_id` and no sort key.
- FastAPI and Vite listened on the EC2 loopback interface on ports 8000 and 5173. I accessed Vite through the SSH tunnel.

## Trace one post

| Where | What I found |
|---|---|
| RDS `user_post` | ID `748ffec542674df3b911fd241b912fff`, author `Rithi Lab 5`. |
| DynamoDB `posts` | Same `post_id`, title **Lab 5 AWS database test - verified**, and the same S3 object key. |
| S3 | Private PNG at `posts/748ffec542674df3b911fd241b912fff.png`, 2,645 bytes, SSE-S3 encrypted. |

Signup through Vite returned HTTP 201. Login, publishing, and loading the feed returned HTTP 200. The feed displayed the title, author, text, and image. I verified that Aurora stored a hash for the fictional demo account. The first publish attempt reached DynamoDB and S3 before RDS rejected the application login. After restarting FastAPI with the correct RDS password, I published again and verified the same ID in all three services.

1. Signup creates the account on the Aurora writer endpoint. Login checks the account on the reader endpoint. With a single instance, both endpoints lead to the writer.
2. The create-post route stores the post ID and author in RDS, and the post ID, title, content, and optional media key in DynamoDB. The feed reads the IDs from RDS and uses them to retrieve the matching DynamoDB items.
3. The API generates a short-lived signed URL for the S3 object. The browser uses that URL to show the image while the bucket keeps public access blocked.

## Cleanup

- [x] Stopped FastAPI and Vite before deleting AWS resources.
- [x] Verified deletion of RDS MySQL `aws-dbo-sql`, Aurora writer `aws-dbo-aurora-instance-1`, and cluster `aws-dbo-aurora`. I skipped final snapshots and verified that there were no retained Lab 5 automated backups.
- [x] Verified deletion of DynamoDB table `posts`.
- [x] Emptied the private S3 media bucket, including the object from the first post attempt, and verified deletion of the bucket.
- [x] Verified termination of EC2 instance `i-0f2c3239cb9d8f88f` and deletion of its gp3 root volume.
- [x] Verified deletion of all five Lab 5 security groups and the Lab 5 RDS subnet group.
