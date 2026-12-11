# Amazon Elastic File System (Amazon EFS)

## What it is

Amazon Elastic File System (Amazon EFS) is a fully managed, elastic network
file system (NFS) service. It allows multiple EC2 instances, containers
(Amazon ECS or Amazon EKS), and AWS Lambda functions to access the same file
system at the same time.

EFS automatically scales storage up or down as files are added or removed,
so you do not need to provision storage capacity in advance. It provides
shared file storage using the NFS protocol with POSIX permissions.

![EFS-concept](EFS-excalibti-concept.png)

## Practical use cases

EFS is useful when multiple compute nodes need to read and write the same
files with the semantics of a traditional file system.

- Containers and Kubernetes (Amazon EKS or Amazon ECS)
- Scalable web applications when multiple EC2 instances behind a load
  balancer serve users and share uploaded files, media, and common directories
- CI/CD and shared development environments that share caches, artifacts, or
  working directories between build agents and development or test environments
- Data loading, AI/ML, and migrations for storing datasets and training
  checkpoints, or receiving files from on-premises servers through VPN,
  AWS Direct Connect, or AWS DataSync

## Visual example

If an instance in **AZ-1** writes a file to `/data`, nodes in **AZ-2** can
read it immediately through their local mount target. When the number of
instances or containers increases or decreases, the storage remains available
as a centralized, elastic file system.

```text
[ Users / Load Balancer ]
                                   │
                 ┌─────────────────┴─────────────────┐
                 ▼                                   ▼
         ┌───────────────┐                   ┌───────────────┐
         │     AZ-1      │                   │     AZ-2      │
         │  ┌─────────┐  │                   │  ┌─────────┐  │
         │  │ EC2 /   │  │                   │  │ EC2 /   │  │
         │  │ Container│  │                   │  │ Container│  │
         │  └────┬────┘  │                   │  └────┬────┘  │
         │       │       │                   │       │       │
         │  ┌────▼────┐  │                   │  ┌────▼────┐  │
         │  │Mount    │  │                   │  │Mount    │  │
         │  │Target 1 │  │                   │  │Target 2 │  │
         │  └────┬────┘  │                   │  └────┬────┘  │
         └───────┼───────┘                   └───────┼───────┘
                 └─────────────────┬─────────────────┘
                                   ▼
                 ┌───────────────────────────────────┐
                 │      Amazon EFS (Shared NFS)      │
                 │  /data  ──▶  files, assets...      │
                 │  Automatic scaling + Encryption   │
                 └───────────────────────────────────┘
```