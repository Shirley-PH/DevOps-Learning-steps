# Amazon Elastic Block Store

This section documents my learning journey with Amazon Elastic Block Store
(Amazon EBS). Amazon EBS provides persistent block storage for Amazon EC2
instances.

EBS volumes provide storage for operating systems, databases, application
files, and other data. Each volume is created in a specific Availability Zone
(AZ) and is automatically replicated within that zone to protect against
component failure.

> An EBS volume must be in the same Availability Zone as the EC2 instance that
> uses it.

## EBS volume types

Amazon EBS offers several volume types for different workloads:

| Volume type | Typical use |
| --- | --- |
| General Purpose SSD (`gp3`, `gp2`) | Balanced price and performance for most workloads |
| Provisioned IOPS SSD (`io2`, `io1`) | Applications that require predictable, high IOPS |
| Throughput Optimized HDD (`st1`) | Big data, data warehouses, and streaming workloads |
| Cold HDD (`sc1`) | Large, less frequently accessed datasets |
| Magnetic (`standard`) | Legacy workloads and infrequently accessed data |

An EBS snapshot is a point-in-time backup of a volume. Snapshots are stored in
Amazon S3 and can be used to create new volumes.

## Prerequisites

Before creating and attaching an EBS volume, make sure you have:

- An active AWS account
- An existing EC2 instance
- An IAM identity with permission to manage EC2 and EBS resources
- An EC2 instance and volume in the same Availability Zone
- Permission to use the EC2 terminal or AWS Systems Manager Session Manager

## Inspecting the disks

Use `fdisk -l` to list the disks and partitions attached to a Linux instance:

```bash
sudo fdisk -l
```

An example response can include:

```text
Disk /dev/nvme0n1: 8 GiB, 8589934592 bytes, 16777216 sectors
Disk model: Amazon Elastic Block Store
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
```

The example above shows:

- `/dev/nvme0n1` is the 8 GiB block device.
- The disk uses GPT partition table entries.
- `/dev/nvme0n1p1` is a partition on the disk.
- `/dev/nvme0n1p128` is a small EFI system partition.

Use `df -h` to view mounted filesystems and available disk space:

```bash
df -h
```

Example:

```text
Filesystem        Size  Used Avail Use% Mounted on
/dev/nvme0n1p1    8.0G  1.7G  6.3G  22% /
/dev/nvme0n1p128   10M  1.3M  8.7M  13% /boot/efi
```

## Creating a new EBS volume

1. Open the **EC2** dashboard.
2. In the left navigation pane, select **Volumes**.
3. Choose **Create volume**.
4. Select a volume type. This example uses **General Purpose SSD (`gp3`)**.
5. Enter a size, such as `5 GiB`.
6. Select the Availability Zone of the target EC2 instance.
7. Enable encryption if required by your security policy.
8. Add tags to identify the volume, for example `Name: Learning-Volume`.
9. Choose **Create volume**.

> **Important:** The volume and EC2 instance must use the same Availability
> Zone. An EBS volume cannot be attached to an instance in a different zone.

## Attaching the volume

1. Open **Elastic Block Store** and then **Volumes**.
2. Select the new volume.
3. Choose **Actions**.
4. Select **Attach volume**.
5. Select the EC2 instance.
6. Enter or select a device name.
7. Choose **Attach volume**.

After attachment, connect to the instance and verify that the operating system
recognizes the new block device:

```bash
sudo fdisk -l
```

For example, the new 5 GiB volume might appear as `/dev/nvme1n1`:

```text
Disk /dev/nvme1n1: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Amazon Elastic Block Store
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```

The new disk has no partition table. It must be partitioned before a filesystem
can be created.

## Creating a partition

Start the disk utility:

```bash
sudo fdisk /dev/nvme1n1
```

At the `fdisk` prompt:

1. Enter `n` to create a new partition.
2. Enter `p` to select a primary partition.
3. Press **Enter** to accept the default partition number.
4. Press **Enter** twice to use the full disk.
5. Enter `w` to write the changes and exit.

Example commands and response:

```text
Command (m for help): n
Select (default p): p
Created a new partition 1 of type 'Linux' and of size 5 GiB.
```

Verify the partition:

```bash
sudo fdisk -l /dev/nvme1n1
```

The response should contain a partition similar to:

```text
Device         Boot Start      End  Sectors Size Id Type
/dev/nvme1n1p1       2048 10485759 10483712   5G 83 Linux
```

## Creating a filesystem

At this point, the partition is empty. Formatting creates a filesystem that
allows the operating system to store files on it.

To use the popular ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/nvme1n1p1
```

You can use `mkfs` and press **Tab** twice to view the filesystem formats
available on the instance:

```bash
mkfs
```

> **Warning:** Formatting removes existing data from the partition. Only format
> a new or intentionally replaced volume.

After formatting, the partition can be mounted. For example:

```bash
sudo mkdir -p /mnt/ebs
sudo mount /dev/nvme1n1p1 /mnt/ebs
df -h
```

## Summary

In this exercise, you created an EBS volume, attached it to an EC2 instance,
created a partition, formatted it with a filesystem, and prepared it for use.
The data remains separate from the instance root volume and can be managed
independently.

## Additional resources

- [Amazon EBS documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Create and attach an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html)
