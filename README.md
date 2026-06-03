# AWS EC2 EBS Persistent Volume Mounting

## Project Overview

This project demonstrates how to create, attach, mount, and permanently configure an Amazon Elastic Block Store (EBS) volume on an Amazon EC2 Linux instance.

The objective is to ensure that the EBS volume remains mounted automatically after instance reboot, stop, and start operations using the `/etc/fstab` configuration file.

---

## Services Used

* Amazon EC2
* Amazon EBS
* Linux (Amazon Linux)
* AWS Management Console

---

## Architecture

EC2 Instance → Attached EBS Volume → Mounted Directory (/silicon) → Persistent Configuration (/etc/fstab)

---

## Implementation Steps

### Step 1: Launch EC2 Instance

* Created an EC2 Linux instance.
* Connected using EC2 Instance Connect/MobaXterm.

### Step 2: Create EBS Volume

* Created a 5 GB EBS Volume.
* Selected the same Availability Zone as the EC2 instance.

### Step 3: Attach EBS Volume

* Attached the EBS volume to the running EC2 instance.

### Step 4: Verify Attached Volume

```bash
lsblk
```

### Step 5: Format the Volume

```bash
sudo mkfs.ext4 /dev/nvme1n1
```

### Step 6: Create Mount Directory

```bash
sudo mkdir /silicon
```

### Step 7: Mount the Volume

```bash
sudo mount /dev/nvme1n1 /silicon
```

### Step 8: Verify Mount

```bash
df -h
```

### Step 9: Get UUID

```bash
sudo blkid
```

### Step 10: Configure Permanent Mount

Edit:

```bash
sudo vi /etc/fstab
```

Add:

```text
UUID=41f1ed3e-3ec4-4f2a-9fe7-781607d2f63f /silicon ext4 defaults,nofail 0 2
```

### Step 11: Verify Configuration

```bash
sudo mount -a
```

### Step 12: Reboot Validation

```bash
sudo reboot
```

After reboot:

```bash
df -h
```

The EBS volume is automatically mounted at `/silicon`.

---

## Outcome

* Successfully attached EBS volume to EC2.
* Mounted volume on `/silicon`.
* Configured automatic mounting using `/etc/fstab`.
* Verified persistence after reboot.

---

## Author

Sukhmay Giri

AWS | Linux | DevOps Enthusiast
