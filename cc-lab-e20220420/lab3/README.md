# Cloud Lab 3 Submission — AWS Storage Options

- **Student name** — OUN Rithi
- **Student ID** — e20220420
- **Learner Lab user name** — voclabs/user5623072=OUN_RITHI
- **Date** — 2026-12-08
- **Region** — us-east-1

## Part 2.1 — Amazon S3

### Bucket list

I created `static-web-bucket-e20220420-399156894977` in N. Virginia.

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

The bucket contained `index.html` and `error.html`.

![Objects in the bucket](images/02-s3-objects.png)

### Static website

The website returned HTTP 403 before I added the bucket policy. After I allowed public reads for the sample website objects, the endpoint returned HTTP 200 and displayed the page.

![Static website in the browser](images/03-s3-website.png)

## Part 2.2 — Amazon EBS

### Volumes page

The 8 GiB gp3 **Backup Volume** was attached to `instance-1` in `us-east-1a`.

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume

Ubuntu showed the volume as `/dev/nvme1n1`. I checked its serial number to identify it before formatting it as ext4.

![lsblk output](images/05-ebs-lsblk.png)

### File read on instance-2

After I unmounted the volume on `instance-1`, I moved it to `instance-2` and mounted the existing ext4 file system. The command `cat testfile.txt` returned `This is a test file`.

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

## Part 2.3 — Amazon EFS

### File system and mount targets

The encrypted Regional EFS file system `clab-efs` had available mount targets in `us-east-1a` and `us-east-1b`.

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

I built and installed amazon-efs-utils 3.4.0-1 on both instances. From instance-1, I mounted clab-efs and wrote file_from_1.txt to the shared folder.

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

On instance-3, I mounted the same file system and confirmed the file contained the text Creating a sample file from instance 1.

![Reading the file on instance-3](images/09-efs-read.png)

## Questions

1. The website endpoint returned 403 because requests from a browser were anonymous and the objects had no public read permission. The bucket policy allowed `s3:GetObject` for the website objects, so the endpoint could serve them.
2. The lab configured the root volume to be deleted when `instance-1` terminated. A file stored only on that root volume would be lost. Backup Volume persisted independently.
3. I used `mkfs` once to make an ext4 file system on the new volume. On `instance-2` I mounted the existing file system. Running `mkfs` again would erase the stored file.
4. EFS is shared file storage over NFS. Each instance connects to a mount target in its Availability Zone, which provides a network endpoint to the same file system. In this lab the gp3 EBS volume was a block disk attached to one instance at a time.
5. **Website images — S3**, because images are individual objects that web clients can fetch. **Database disk — EBS**, because it provides block storage for the database server. **Shared web server folder — EFS**, because multiple servers can mount the same file system.

## Clean up

- [x] Instances `instance-1`, `instance-2`, and `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] Lab 3 S3 bucket emptied and deleted.
