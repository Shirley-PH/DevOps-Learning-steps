# Amazon EBS Snapshots

This section documents my learning journey with Amazon Elastic Block Store
(Amazon EBS) snapshots. A snapshot is a point-in-time copy of an EBS volume.
It can be used to back up data or create a new volume from the saved state.

In this exercise, MariaDB stores its database files on a separate EBS volume.
The goal is to simulate data loss, create a new volume from an EBS snapshot,
and verify that the MariaDB files can be recovered.

## Prerequisites

Before getting started, make sure you have:

- An active AWS account
- An existing EC2 instance running Amazon Linux
- IAM permission to manage EC2, EBS volumes, and snapshots
- The EC2 instance and EBS volume in the same Availability Zone
- Permission to run commands on the instance

## Creating the database volume

Create a `5 GiB` general-purpose EBS volume named `db01-mysql-vol` and attach
it to the EC2 instance.

The instance and volume must use the same Availability Zone.

After attaching it, connect to the instance and inspect the available disks:

```bash
sudo fdisk -l
```

In this example, the attached disk is `/dev/nvme1n1`, while the root disk is
`/dev/nvme0n1`.

## Creating a partition

Create a partition on the new disk:

```bash
sudo fdisk /dev/nvme1n1
```

At the `fdisk` prompt:

1. Enter `n` to create a new partition.
2. Enter `p` to select a primary partition.
3. Press **Enter** to accept the default partition number.
4. Press **Enter** twice to use the full disk.
5. Enter `w` to write the changes and exit.

Verify the partition:

```bash
sudo fdisk -l
```

The result should include a partition similar to:

```text
Device         Boot Start      End  Sectors Size Id Type
/dev/nvme1n1p1       2048 10485759 10483712   5G 83 Linux
```

## Creating and mounting the filesystem

Format the partition with the XFS filesystem:

```bash
sudo mkfs.xfs /dev/nvme1n1p1
```

Create the MariaDB data directory and mount the new partition:

```bash
sudo mkdir -p /var/lib/mysql
sudo mount /dev/nvme1n1p1 /var/lib/mysql
```

Verify that the partition is mounted:

```bash
df -h
```

The output should include an entry similar to:

```text
/dev/nvme1n1p1    5.0G  192M  4.8G   4% /var/lib/mysql
```

## Installing MariaDB

Install MariaDB on Amazon Linux and start the service:

```bash
sudo dnf install mariadb105-server -y
sudo systemctl start mariadb
```

Verify the database directory:

```bash
sudo ls /var/lib/mysql
```

Example files include:

```text
aria_log.00000001  ib_buffer_pool  ibdata1
ib_logfile0        ibtmp1          mysql
mysql.sock         performance_schema
```

Because `/var/lib/mysql` is mounted on `/dev/nvme1n1p1`, the MariaDB data is
stored on the separate EBS volume.

## Creating an EBS snapshot

1. Open the **EC2** dashboard.
2. In the left navigation pane, select **Volumes**.
3. Select `db01-mysql-vol`.
4. Choose **Actions**.
5. Select **Create snapshot**.
6. Enter a description and add tags if required.
7. Choose **Create snapshot**.

Open **Snapshots** in the left navigation pane and wait until the snapshot
state changes to `Completed`.

> Do not delete or modify the snapshot after creation until the snapshot
> lifecycle is complete and the data is no longer needed.

## Simulating data loss

Stop MariaDB and unmount the database volume:

```bash
sudo systemctl stop mariadb
sudo umount /var/lib/mysql
df -h
```

The MariaDB volume should no longer appear in the `df -h` output. Files in
`/var/lib/mysql` can no longer be used until the volume is mounted again.

To test service behavior, an instance or data disk would need to be corrupted
or unavailable. Do not remove database files from a working system as a routine
test.

## Restoring the snapshot

### 1. Create a volume from the snapshot

1. Open **Snapshots**.
2. Select the snapshot created for `db01-mysql-vol`.
3. Choose **Actions**.
4. Select **Create volume from snapshot**.
5. Select the original Availability Zone.
6. Choose a volume type and size.
7. Enable encryption if required.
8. Choose **Create volume**.

The new volume is a separate copy of the data captured in the snapshot.

### 2. Attach the restored volume

1. Open **Volumes**.
2. Select the volume created from the snapshot.
3. Choose **Actions**.
4. Select **Attach volume**.
5. Select the EC2 instance.
6. Enter or select the device name.
7. Choose **Attach volume**.

> The restored volume must be in the same Availability Zone as the EC2
> instance.

### 3. Mount the restored volume

Connect to the instance and verify the restored disk:

```bash
sudo fdisk -l
```

The restored disk should contain a partition similar to:

```text
/dev/nvme1n1p1       2048 10485759 10483712   5G 83 Linux
```

Stop MariaDB if necessary, mount the restored partition, and verify it:

```bash
sudo mkdir -p /var/lib/mysql
sudo mount /dev/nvme1n1p1 /var/lib/mysql
df -h
```

Verify that the MariaDB data was recovered:

```bash
sudo ls /var/lib/mysql
```

The original database files should appear again.

Start MariaDB:

```bash
sudo systemctl start mariadb
sudo systemctl status mariadb
```

## Summary

This exercise demonstrated how an EBS volume can be separated from the EC2
instance root disk, backed up with a snapshot, and restored by creating a new
volume. Snapshots help preserve data so it can be recovered after deletion,
corruption, or other data-loss events.

## Additional resources

- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Create Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html)
- [Restore an Amazon EBS volume from a snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-restoring-volume.html)
- [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
