# DevOps Learning Journey

This repository is a practical learning notebook for DevOps, cloud computing,
Linux, automation, containers, and software delivery. It combines theoretical
notes with hands-on laboratories, command examples, troubleshooting exercises,
and step-by-step AWS configurations.

The goal is to document learning clearly, reproduce real-world tasks, and
build a reference that can be used by both beginners and experienced technical
professionals.

## Why this repository is useful

For recruiters and hiring managers, this repository demonstrates:

- Practical Linux administration skills
- AWS cloud infrastructure knowledge
- Bash scripting and automation
- Git and version control fundamentals
- Docker and container concepts
- Infrastructure management with Vagrant
- Application service management with Apache Tomcat
- Troubleshooting and infrastructure documentation

The examples focus on understanding **why** a configuration is needed, not
only which command to execute.

## Learning areas

| Area | Knowledge and practical experience |
| --- | --- |
| Linux | File systems, permissions, users, groups, SSH, `sudo`, `visudo`, `systemctl`, logs, shells, and command-line tools |
| AWS | EC2, AMIs, security groups, EBS, snapshots, EFS, Elastic Load Balancing, CloudWatch, Systems Manager, IAM, and AWS CLI |
| Automation | Bash variables, conditions, command substitution, scripts, package installation, and service startup |
| Containers | Docker images, containers, volumes, networks, Docker Compose, and container management |
| Version control | Local and remote Git repositories, commits, push and pull operations, branching, and conflict troubleshooting |
| Infrastructure | Vagrant virtual machines, shared folders, provisioning, and local environment setup |
| Application delivery | Apache Tomcat 10, Java installation, systemd services, JFrog Artifactory concepts, and web deployment |

## Repository guide

### Linux and command-line administration

| Topic | Description |
| --- | --- |
| [Linux Commands](Linux-Commands/README.md) | Essential Linux commands, prompts, navigation, file editing, pipes, filtering, `sed`, `grep`, and Vim |
| [Essential Commands](Commands/README.md) | A practical command reference for Linux and DevOps environments |
| [Changing Permissions](Changing-permissions/README.md) | Changing file permissions with the numeric permission method |
| [Linux Changing Permissions](Linux-Changing-permissions/README.md) | Practical Linux permission examples |
| [Visudo and Sudo](Visudo/README.md) | Using `visudo` securely and configuring controlled administrator access |
| [Bash Scripting](Bash-Scripting/README.md) | Variables, quotes, command substitution, input, conditions, automation, and script examples |
| [Vagrant](Vagrant/README.md) | Creating and managing local virtual machines and synchronized folders |

### Git and version control

| Topic | Description |
| --- | --- |
| [Git Commands and Concepts](Git-commands-concepts/README.md) | Local repositories, remote repositories, commits, push and pull operations, branches, and troubleshooting |

### Containers and application delivery

| Topic | Description |
| --- | --- |
| [Docker Fundamentals](Containers/README.md) | Docker images, containers, volumes, networks, commands, Dockerfiles, and Docker Compose |
| [Apache Tomcat 10](Systemctl-tomcat-10/README.md) | Installing Tomcat, starting it manually, and managing it as a systemd service |
| [JFrog Artifactory](JFroj/README.md) | Artifact repositories, the build and promotion process, and why artifact management is important |

### Amazon Web Services

| Topic | Practical skill demonstrated |
| --- | --- |
| [AWS CLI](AWS/AWS-Command-Line/README.md) | Configuring credentials, installing the CLI, verifying identity, and listing EC2 instances |
| [Amazon EC2](AWS/EC2/README.md) | Launching virtual machines, choosing AMIs, using SSH, and troubleshooting connections |
| [Amazon EBS Volumes](AWS/EBS/Volumes/README.md) | Creating volumes, attaching storage, partitioning disks, and formatting filesystems |
| [Amazon EBS Snapshots](AWS/EBS/Snapshots/README.md) | Backing up MariaDB data and restoring storage from a snapshot |
| [Amazon EFS](AWS/EFS/README.md) | Creating shared network storage and mounting it on EC2 using security groups and access points |
| [Elastic Load Balancing](AWS/ELB-Load-Balancer/README.md) | Comparing load balancer types and distributing traffic across application targets |
| [Amazon CloudWatch](AWS/Cloudwatch/README.md) | Monitoring CPU metrics, creating alarms, and sending notifications with Amazon SNS |
| [AWS Systems Manager](AWS/AWS-Systems-Manager/README.md) | Using IAM roles, Session Manager, managed nodes, and AWS CloudShell |

## Practical examples

### Shared storage with Amazon EFS

The Amazon EFS practice documents a complete storage exercise:

1. Create an EC2 security group that permits NFS traffic.
2. Create an Amazon EFS file system and mount targets.
3. Create an access point.
4. Install `amazon-efs-utils` on an EC2 instance.
5. Configure `/etc/fstab` for persistent mounting.
6. Mount and verify the shared file system.
7. Serve website images from EFS with Apache.

This exercise demonstrates shared storage, network security, Linux mounting,
POSIX permissions, and application integration.

### Infrastructure monitoring with Amazon CloudWatch

The CloudWatch practice creates an alarm that monitors EC2 CPU utilization.
It also configures an Amazon SNS notification and creates CPU load to verify
that the alarm state changes correctly.

This exercise demonstrates metrics, thresholds, alarm states, notification
subscription, and operational monitoring.

### Backup and recovery with Amazon EBS

The EBS exercises demonstrate how to create block storage, attach it to EC2,
install MariaDB on a separate volume, create a snapshot, and restore the data
from a new volume.

This exercise demonstrates persistent storage, backup procedures, recovery,
and the relationship between Availability Zones and EC2 storage.

### Linux service management

The Tomcat and system service practices demonstrate:

- Installing Java
- Running an application manually
- Creating a `systemd` service unit
- Starting and enabling services
- Verifying service status
- Troubleshooting application startup

## How to use this repository

1. Choose a topic from the repository guide.
2. Read the topic introduction to understand the purpose.
3. Review the prerequisites before running commands.
4. Follow the steps in the practical sections.
5. Compare the expected result with the documentation.
6. Use the troubleshooting section when a command or configuration does not
   work as expected.

Commands are written for learning purposes and should be reviewed before use
in a production environment.

## Recommended learning order

For readers who are new to DevOps, the repository can be followed in this
order:

1. Linux commands and permissions
2. Bash scripting
3. Git and version control
4. Vagrant and local virtual machines
5. Docker and Docker Compose
6. AWS CLI and IAM basics
7. EC2 and SSH
8. EBS, snapshots, and EFS
9. Elastic Load Balancing and CloudWatch
10. Systems Manager
11. Tomcat and JFrog concepts

## Current scope

This repository represents an active learning process. Some sections contain
complete guides, while others may continue to be expanded with new examples,
laboratories, diagrams, and troubleshooting notes.

Technical accuracy, reproducibility, and clear explanations are prioritized
over perfect or fixed documentation.

## Safety and security

When reproducing the examples:

- Never publish AWS access keys or secret keys.
- Prefer IAM roles and temporary credentials.
- Use least-privilege permissions.
- Restrict SSH and database access to approved IP addresses.
- Never expose sensitive configuration files or private keys.
- Stop or delete cloud resources that are no longer required to avoid
  unexpected costs.
