# Cloud Lab 1 Submission — Amazon EC2

- **Student name:** Oun RIthi
- **Student ID:** e20220420
- **Learner Lab user name:** OUN RITHI
- **Date completed:**

---

## Part 1.1 — An Amazon EC2 Walkthrough

### Security group

I created a security group named `aws-bootstrap-security-group` with two inbound rules: SSH (port 22) and HTTP (port 80).

![Security group inbound rules](images/01-security-group.png)

### Key pair

I created an RSA key pair named `aws-bootstrap-key-pair` and downloaded the `.pem` file to connect to my EC2 instance securely.

![Key pair](images/02-key-pair.png)

### Instance details

I launched an EC2 instance using Amazon Linux 2023, instance type `t2.micro`, and 8 GiB of storage.

![Instance details](images/03-instance-details.png)

### Browser test

I opened my instance's public IP address in Chrome. The web page displayed the Hello World message successfully.

![Browser test](images/04-browser-test.png)

### SSH connection

I connected to my EC2 instance using Windows PowerShell and my private key.

I ran `whoami` and `hostname` to check the Linux username and server hostname.

![SSH connection](images/05-ssh-connection.png)

**Did you connect with your own SSH client or with EC2 Instance Connect?**

I used my own SSH client through Windows PowerShell with my `.pem` private key.

---

## Part 1.2 — EC2 Web Solution (Challenge)

I launched `lab1-ec2-challenge` in `us-east-1` using Amazon Linux 2023, a `t2.micro` instance, and a 10 GiB gp3 root volume. I reused the existing Learner Lab key pair. The instance had a public IPv4 address.

![Launch configuration](images/06-challenge-launch.png)

The dedicated security group allowed SSH only from my IP address and HTTP on port 80 for the challenge page.

![Challenge security group](images/07-challenge-security-group.png)

I verified that the instance was running and recorded its public IP, `18.234.219.205`, for the browser test.

![Running challenge instance](images/08-challenge-instance.png)

I connected over SSH, installed and started Apache, and wrote the challenge message to `/var/www/html/index.html`.

![Apache installation and page setup commands](images/09-challenge-terminal.png)

The public IP loaded **Welcome to the EC2 Challenge** over HTTP.

![Challenge page loaded by public IP](images/10-challenge-browser.png)

After testing, I terminated the challenge instance and verified that its root volume and dedicated security group were deleted.

## Questions

**1. Your security group has an SSH rule and an HTTP rule. What does each one let you do? What would stop working if you deleted the HTTP rule?**

SSH (port 22) allows me to connect to my EC2 instance remotely. HTTP (port 80) allows users to open my website in a browser. If I delete the HTTP rule, people cannot access the website through port 80.

**2. In Part 1.1 you never logged in to install the web server. What installed it, and when did it run?**

The User Data script automatically installed the Apache web server when the EC2 instance started for the first time.

**3. Why does the web page open with `http://` but not with `https://`?**

Because I configured HTTP on port 80 but did not configure HTTPS on port 443 or install an SSL/TLS certificate.

\*\*4. Part
