# Amazon Elastic File System (Amazon EFS)

This section documents my practical learning journey with Amazon Elastic File
System (Amazon EFS). The goal of this exercise is to understand how a managed
file system can be shared between compute resources and used by a web
application.

## What Amazon EFS is

Amazon Elastic File System is a fully managed, elastic network file system.
It allows multiple EC2 instances, containers running in Amazon ECS or Amazon
EKS, and AWS Lambda functions to access the same files at the same time.

EFS uses the Network File System (NFS) protocol and supports POSIX file
permissions. It can automatically grow or shrink as files are added or
removed, so you do not need to calculate and provision storage capacity before
deployment.

Although EFS is a regional service, it creates mount targets inside specific
Availability Zones. Compute resources connect to the mount target in their
Availability Zone to access the shared file system.

![Amazon EFS concept](EFS-excalibti-concept.png)

## Why use Amazon EFS

EFS is useful when several compute nodes need to read and write the same data
at the same time.

Common use cases include:

- Sharing data between containers or Kubernetes pods
- Serving uploaded files or media from several EC2 instances behind a load
  balancer
- Sharing caches, build artifacts, or working directories in CI/CD pipelines
- Providing shared storage for development and test environments
- Storing datasets or training checkpoints for AI and machine learning
  workloads
- Migrating or exchanging files with on-premises environments by using AWS
  Direct Connect, a VPN, or AWS DataSync

EFS is a shared file system, not a database or a block storage volume. Amazon
Elastic Block Store (Amazon EBS) is typically attached to a single EC2
instance, while Amazon EFS can be mounted by many resources.

## Example architecture

In the following example, an EC2 instance in `AZ-1` writes a file to
`/data`. An EC2 instance in `AZ-2` can read that file immediately through
its local EFS mount target.

```text
                     [Users / Load Balancer]
                              |
             +----------------+----------------+
             |                                 |
             v                                 v
       +-----------+                     +-----------+
       |   AZ-1    |                     |   AZ-2    |
       |  EC2 or   |                     |  EC2 or   |
       | container |                     | container |
       |     |     |                     |     |     |
       | Mount     |                     | Mount     |
       | Target 1  |                     | Target 2  |
       +-----|-----+                     +-----|-----+
             |                                 |
             +----------------+----------------+
                              |
                              v
              +-------------------------------+
              |        Amazon EFS             |
              | /data -> shared files/assets  |
              | elastic storage + encryption  |
              +-------------------------------+
```

The mount targets and compute resources can scale independently. If an
instance or container is stopped or replaced, the files in EFS remain
available.

## Practice overview

In this exercise, I:

1. Create an EC2 security group that allows NFS traffic.
2. Create an Amazon EFS file system.
3. Create an EFS access point.
4. Mount EFS on an EC2 instance.
5. Store the website images in EFS.
6. Verify that Apache can serve the shared images.

### Prerequisites

- An AWS account with permissions to create EC2, security group, EFS, and
  EFS access point resources
- A running Linux EC2 instance
- A security group attached to the EC2 instance
- SSH access to the EC2 instance

## Step 1: Create a security group for EFS

The security group controls the network traffic that can reach the EFS mount
targets.

1. Open the Amazon EC2 console.
2. Under **Network & Security**, select **Security Groups**.
3. Choose **Create security group**.
4. Enter a name and a description.
5. Under **Inbound rules**, choose **Add rule**.
6. Select **NFS** as the type.
7. Set the source to the security group that is attached to the EC2 instances
   that need access to EFS.

Creating an inbound rule based on a security group is more precise than
allowing traffic from every source IP address. The EC2 instances should also
have an outbound rule that allows traffic to the mount targets. The default
outbound rule normally allows all outbound traffic.

## Step 2: Create the EFS file system

1. Open the Amazon EFS console.
2. Choose **Create file system**.
3. Enter a name for the file system, if required.
4. Select the AWS Region.
5. Create the file system using the console defaults or a configuration that
   matches the environment.
6. On the **Network access** page, verify that a mount target exists in each
   required Availability Zone.
7. Select the EFS security group created in Step 1 for the mount targets.
8. Complete the remaining settings and create the file system.

Wait until the file system and its mount targets change to the
**Available** state before trying to mount it.

## Step 3: Create an access point

An EFS access point is a named entry point for an EFS file system. Access
points can define a POSIX user and group, a root directory, and the permissions
that applications use to access shared files.

The access point used in this practice provides one controlled path into EFS
for the EC2 instance.

1. Open the Amazon EFS console.
2. Select the file system.
3. Open the **Access points** tab.
4. Choose **Create access point**.
5. Select the file system and enter the access point settings.
6. Create the access point.

The access point details include the file system ID and access point ID. Both
values are needed in the EC2 mount configuration.

![EFS access point details](%7BF9410F80-E703-4ED0-A2FF-4E3D58107C14%7D.png)

## Step 4: Mount EFS on an EC2 instance

I previously created an HTML template based on the **Inner Peace** project
from Tooplate. The template contains its own web files and an image directory.
The purpose of this practice is to move those images from the EC2 instance
to shared Amazon EFS storage.

![Linux file system contents](%7BFA999259-AC1D-4AFD-B59F-E1720D715021%7D.png)

The test environment uses Apache and stores the website under
`/var/www/html`. I want Apache to read images from
`/var/www/html/images`, while that directory is backed by EFS.

### Connect to the EC2 instance

Connect to the EC2 instance using SSH:

```bash
ssh -i "my-key.pem" ec2-user@<PUBLIC_IP>
```

### Install the Amazon EFS client

Install the `amazon-efs-utils` package. Amazon Linux 2023 uses `dnf`, while
some earlier Amazon Linux versions use `yum`.

```bash
sudo dnf install -y amazon-efs-utils
```

The package includes tools that can mount EFS with Amazon VPC networking and
use TLS encryption.

### Configure the mount point

Open `/etc/fstab`:

```bash
sudo vim /etc/fstab
```

Add an entry that uses the file system ID, mount point, access point ID, and
EFS mount options:

```text
file-system-id:/ mount-point efs _netdev,noresvport,tls,accesspoint=access-point-id 0 0
```

For example:

```text
fs-06d733f6b59d515a2:/ /var/www/html/images efs _netdev,noresvport,tls,accesspoint=fsap-0ae308d1462102db6 0 0
```

Replace both example IDs with the values from the created EFS file system and
access point.

Create the local mount directory before mounting EFS:

```bash
sudo mkdir -p /var/www/html/images
```

The `/etc/fstab` entry keeps the mount configuration available after the EC2
instance restarts:

![Editing `/etc/fstab`](%7B28D0C15A-4203-4913-A9BC-FCEC02E804B9%7D.png)

## Step 5: Mount and verify EFS

Before mounting, the EC2 instance can show its current file system usage:

![Current disk usage](%7B8203E4AD-7271-483E-945D-2E1253B3CC29%7D.png)

Mount all file systems configured in `/etc/fstab`:

```bash
sudo mount -a
```

Verify that EFS is mounted:

```bash
df -hT
mount | grep /var/www/html/images
```

If the mount is successful, the website image directory is backed by the EFS
file system.

![EFS mounted as an image directory](%7B72C13B74-83F8-4ACD-99AE-D21F1018D58B%7D.png)

## Step 6: Move the website images to EFS

Before moving the images, the website may display a layout without its
image assets:

![Inner Peace website without images](%7B6C9F29A5-08CC-40E3-B487-F98508F24EE7%7D.png)

Move the existing template images into the EFS-mounted directory:

```bash
sudo mv /tmp/images/* /var/www/html/images/
sudo systemctl restart httpd
```

The Apache web server reads the images from `/var/www/html/images`, which now
uses shared EFS storage. Refresh the website to verify that the images are
displayed correctly.

![Inner Peace website with EFS images](%7B048252FD-3894-49AE-8B45-740FA9608868%7D.png)

## Troubleshooting

### The mount fails

- Confirm that the file system ID and access point ID are correct.
- Confirm that the EC2 instance and EFS mount target are in the same Region.
- Confirm that the security group allows inbound TCP port `2049` for NFS from
  the EC2 instance security group.
- Confirm that the mount target is in the **Available** state.
- Run `sudo mount -a -v` to display a more detailed mount error.

### Apache cannot read or write the files

- Confirm that the mount point has the expected POSIX permissions.
- Confirm that Apache or the application runs with a user that can read the
  files.
- Review the access point POSIX user, group, and root directory settings.
- Check Apache logs for permission errors.

## Summary

Amazon EFS provides scalable, shared file storage that multiple compute
resources can access simultaneously. In this practice, an EC2 instance mounts
the file system through an access point and uses EFS to store the image files
for an Apache website.

The key configuration pieces are:

- A security group that allows NFS traffic on port `2049`
- An EFS file system with available mount targets
- An EFS access point
- An `amazon-efs-utils` installation
- A mount entry in `/etc/fstab`
- A mount verification with `df`, `mount`, or `mountpoint`

## Additional resources

- [Amazon EFS documentation](https://docs.aws.amazon.com/efs/)
- [Mounting EFS file systems](https://docs.aws.amazon.com/efs/latest/ug/mount-fs-auto-mount-update-fstab.html)
- [Working with EFS access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)
