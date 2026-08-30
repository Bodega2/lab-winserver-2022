# LAB-DC01 — Memory, Storage and RAID 1 Inspection

## Overview

This lab documents a basic memory and storage inspection performed on the **LAB-DC01 Windows Server virtual machine**.

The purpose of the lab was to:

* inspect the current memory configuration,
* examine the virtual disk and partition layout,
* understand the difference between a disk, partition, and volume,
* connect Windows Server administration with CompTIA A+ hardware concepts,
* analyze a theoretical RAID 1 configuration.

---

## Lab Environment

| Component               | Configuration             |
| ----------------------- | ------------------------- |
| Host Platform           | Hyper-V                   |
| Virtual Machine         | LAB-DC01                  |
| Operating System        | Windows Server            |
| Storage Management Tool | Disk Management           |
| Memory Monitoring Tool  | Task Manager / PowerShell |

---

## 1. Memory Inspection

Memory information was first inspected using:

*Task Manager → Performance → Memory**

Additional information was checked using PowerShell and the `Win32_PhysicalMemory` CIM class.

## Observed Memory Configuration

| Parameter     | Value                              |
| ------------- | ---------------------------------- |
| Installed RAM | 4 GB                               |
| In Use        | 1.3 GB                             |
| Available     | 451 MB                             |
| Cached        | 465 MB                             |
| Memory Speed  | Not exposed by the virtual machine |
| Slots Used    | N/A                                |
| Form Factor   | Not exposed by the virtual machine |

---

## PowerShell Verification

The following commands were used to inspect additional memory information:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Speed
```

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object FormFactor
```

The VM did not expose a memory speed value.

The `FormFactor` property returned:

```text
FormFactor
----------
0
0
```

Because LAB-DC01 is a Hyper-V virtual machine, some physical memory information such as DIMM type, physical slot usage, and memory speed is not necessarily exposed to the guest operating system.

This is an important distinction between inspecting a **physical computer** and inspecting a **virtual machine**.

---

## 2. Storage Inspection

Storage was inspected using Windows Disk Management.

The management console can be opened with:

```text
diskmgmt.msc
```

## Disk Configuration

### Disk 0

| Parameter         | Value    |
| ----------------- | -------- |
| Disk Type         | Basic    |
| Total Capacity    | 79.98 GB |
| Unallocated Space | None     |

### Partition Layout

| Partition          |     Size | File System    |
| ------------------ | -------: | -------------- |
| Disk 0 Partition 1 |   100 MB | System-managed |
| C:                 | 79.37 GB | NTFS           |
| Disk 0 Partition 4 |   524 MB | System-managed |

An additional **CD-ROM 0** device was also visible in Disk Management.

The CD-ROM device is separate from Disk 0 and is not included in its 79.98 GB capacity.

---

## Disk Layout

```text
Disk 0 — Basic — 79.98 GB
│
├── Partition 1 — 100 MB
│
├── C: — 79.37 GB — NTFS
│
└── Partition 4 — 524 MB
```

There was no unallocated space on Disk 0.

---

## 3. Disk, Partition and Volume

This lab helped reinforce the distinction between several important storage concepts.

### Disk

A disk represents the complete physical or virtual storage device.

In this environment:

```text
Disk 0 = 79.98 GB
```

### Partition

A partition is a logical section created on a disk.

Disk 0 contains multiple partitions.

### Volume

A volume is a formatted storage area that can be used by the operating system.

The primary usable volume in this lab was:

```text
C: = 79.37 GB
File System = NTFS
```

Therefore:

```text
Disk 0 ≠ C:
```

The C: volume occupies most of Disk 0, but it is not the entire disk.

---

## 4. RAID 1 Scenario

A theoretical RAID 1 configuration was analyzed to connect the storage inspection with RAID concepts.

## Scenario

```text
Disk 0 = 1 TB
Disk 1 = 1 TB
RAID Level = RAID 1
```

### Raw Capacity

The total physical capacity is:

```text
1 TB + 1 TB = 2 TB
```

*Raw capacity: 2 TB**

### Usable Capacity

RAID 1 mirrors the same data between both drives.

Therefore:

*Approximate usable capacity: 1 TB**

```text
                 RAID 1
                  Mirror

             ┌────────────┐
             │    DATA    │
             └─────┬──────┘
                   │
            ┌──────┴──────┐
            ↓             ↓

         Disk 0         Disk 1
          1 TB           1 TB
          DATA        MIRRORED DATA
```

Half of the raw capacity is used to maintain the mirrored copy.

---

## 5. Drive Failure Scenario

If **Disk 0 fails**, Disk 1 still contains the mirrored data.

In a functioning RAID 1 configuration:

* one drive in the mirror can fail,
* the remaining drive still contains the data,
* the system may continue operating,
* the RAID configuration enters a degraded state,
* the failed drive should be replaced,
* the mirror can then be rebuilt.

This improves system availability during a storage device failure.

---

## 6. RAID 1 Is Not a Backup

RAID 1 provides redundancy, but it does not replace a backup.

For example, if a user accidentally deletes a file:

```text
Disk 0 → File deleted
Disk 1 → File deletion mirrored
```

The deletion is replicated to both drives.

RAID 1 also does not independently protect against every type of data loss, such as:

* accidental deletion,
* data corruption,
* malware or ransomware,
* operating system problems,
* catastrophic loss of the entire system.

Therefore:

> **RAID provides redundancy and availability. A backup provides recoverability.**

A separate backup strategy is still required.

---

## 7. CompTIA A+ Concepts Reinforced

This lab provided practical exposure to several hardware and storage concepts.

## Memory

* RAM is volatile working memory.
* Virtual machines may not expose all physical memory characteristics.
* Memory information can be inspected using Task Manager and PowerShell.

## Storage

* A disk can contain multiple partitions.
* Disk capacity and C: volume capacity are not necessarily the same.
* Windows Disk Management provides visibility into disks, partitions, volumes, and file systems.
* NTFS is used by the main Windows Server volume in this lab.

## RAID

* RAID 1 uses mirroring.
* RAID 1 requires at least two drives.
* Two 1 TB drives in RAID 1 provide approximately 1 TB of usable storage.
* RAID 1 can tolerate one drive failure in a two-drive mirror.
* RAID does not replace backup.

---

## 8. Commands Used

### Open Disk Management

```powershell
diskmgmt.msc
```

### Inspect Physical Memory

```powershell
Get-CimInstance Win32_PhysicalMemory
```

### Check Memory Speed

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Speed
```

### Check Memory Form Factor

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object FormFactor
```

---

## 9. Key Lessons Learned

During this lab I learned that virtual machines do not always expose the same hardware information as physical systems.

Although LAB-DC01 has 4 GB of assigned memory, details such as memory speed, physical slot usage, and DIMM form factor were not available from inside the VM.

I also inspected the storage layout and confirmed that the C: volume is only one part of the complete virtual disk.

The RAID 1 scenario reinforced that mirroring improves availability during a drive failure, but RAID should never be treated as a replacement for a proper backup strategy.

---

## Conclusion

This lab provided hands-on experience inspecting memory and storage resources on a Windows Server virtual machine.

By combining Task Manager, PowerShell, and Disk Management, I was able to examine the current LAB-DC01 configuration and connect practical Windows Server administration with CompTIA A+ memory, storage, partitioning, and RAID concepts.

The RAID 1 scenario also demonstrated the important distinction between **storage redundancy** and **data backup**.
