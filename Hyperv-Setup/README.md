# 01 – Hyper-V Setup

## What I Did

- Enabled Hyper-V role on Windows 11 Pro
- Enabled SVM (AMD Virtualization) in BIOS
- Created LAB-External switch (internet access for VMs)
- Created LAB-Internal switch (isolated internal network)
- Installed Windows Server 2022 VM (LAB-DC01)
- Configured static IP address: 192.168.10.10
- Set server hostname: LAB-DC01

## What I Learned

Hyper-V is a Type 1 hypervisor – it runs directly
on the hardware, which makes it faster and more
efficient than Type 2 hypervisors like VirtualBox.

The two virtual switches serve different purposes:

- External switch = VMs can reach the internet
- Internal switch = isolated lab network,
  VMs can talk to each other but not the internet

## Challenges

The SVM option was disabled by default in BIOS.
Without enabling it, Hyper-V would not start.
This taught me to always check virtualization
settings before deploying any VM environment.

## Screenshots

See the screenshots/ folder for:

- Hyper-V Manager overview
- LAB-External switch configuration
- LAB-Internal switch configuration
- LAB-DC01 VM settings
- Static IP configuration (192.168.10.10)

## Related A+ Topics

- 4.1 Virtualization Concepts
- 4.1 Virtualization Services (Type 1 vs Type 2)
