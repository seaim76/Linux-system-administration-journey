# Module 2: Virtualization and Linux Installation

This repository documents my learning journey through **Module 2**, focusing on Virtualization using Oracle VM VirtualBox and Linux installation using Red Hat Enterprise Linux (RHEL).

The objective is to understand virtual machines, virtual hardware, networking, Linux installation, system configuration and basic administration.

## 📚 Course Materials

- Oracle VM VirtualBox User Manual (Version 5.2.6)
- Red Hat Enterprise Linux 7.4 Installation Guide

## 1. Virtualization Fundamentals

Virtualization allows multiple operating systems to run on a single physical computer using virtual machines.

### Key Concepts

- **Host OS:** The operating system installed on the physical computer.
- **Guest OS:** The operating system running inside a virtual machine.
- **Virtual Machine (VM):** A software-based computer that uses virtual hardware.
- **Virtual Disk:** A file that VirtualBox presents as a hard drive to the guest OS.

### Creating a Virtual Machine

1. Open Oracle VirtualBox Manager.
2. Click New to create a virtual machine.
3. Enter a meaningful VM name.
4. Select the operating system type and version.
5. Allocate RAM.
6. Create a virtual hard disk.
7. Attach the operating system ISO file.
8. Start the VM and begin installation.

## 2. VirtualBox Configuration

VirtualBox provides several settings to configure virtual hardware.

### Important Configuration Areas

- General Settings
- System Settings
- Processor Configuration
- Display Settings
- Storage Configuration
- Network Settings
- USB Configuration
- Shared Folders

### Virtual Disk Types

| Disk Type | Description |
|---|---|
| Dynamically Allocated | Uses physical storage as data is added. |
| Fixed Size | Allocates the full configured disk size immediately. |

### VM Management

- Starting and stopping virtual machines.
- Saving virtual machine states.
- Creating and restoring snapshots.
- Cloning virtual machines.
- Importing and exporting virtual machines.
- Managing virtual storage.

## 3. VirtualBox Networking

VirtualBox supports different networking modes depending on communication requirements.

| Network Mode | Purpose |
|---|---|
| NAT | Allows the guest VM to access external networks. |
| Bridged Adapter | Connects the VM to the same physical network as the host. |
| Internal Network | Allows communication between selected virtual machines. |
| Host-only Adapter | Allows communication between the host and virtual machines. |
| NAT Network | Provides internet access and communication between connected VMs. |

### Important Networking Concepts

- NAT networking
- Port forwarding
- DHCP configuration
- Network adapters
- Virtual network interfaces
- Host-to-guest communication

## 4. Guest Additions

VirtualBox Guest Additions are additional software components installed inside the guest operating system.

### Main Benefits

- Better mouse integration.
- Shared clipboard.
- Drag-and-drop functionality.
- Shared folders.
- Improved display integration.

### Shared Clipboard

VirtualBox provides three clipboard modes:

- Host to Guest
- Guest to Host
- Bidirectional

Bidirectional mode allows copying and pasting in both directions.

**Note:** Clipboard sharing and drag-and-drop require Guest Additions to be installed and working.

## 5. Red Hat Enterprise Linux (RHEL) Installation

Red Hat Enterprise Linux is a Linux-based operating system used in enterprise environments.

### What is Anaconda?

Anaconda is the installation program used by RHEL to install and configure the operating system.

### Installation Process

1. Download or prepare the RHEL installation ISO.
2. Create a virtual machine in VirtualBox.
3. Attach the installation ISO.
4. Start the virtual machine.
5. Select the installation option.
6. Choose the installation language.
7. Review the Installation Summary.
8. Configure date and time.
9. Configure keyboard and language settings.
10. Configure the installation source.
11. Configure network and hostname.
12. Select the software environment.
13. Select the installation destination.
14. Configure disk partitioning.
15. Set the root password.
16. Create a regular user account.
17. Begin installation.
18. Reboot the virtual machine after installation.

## 6. Linux User Management

Linux supports different types of user accounts.

### Root User

The root user is the superuser account with administrative privileges.

It can:

- Install software.
- Modify system configurations.
- Manage users and groups.
- Perform system administration.
- Manage system files and permissions.

### Regular User

A regular user is intended for everyday system access.

### Important Commands

| Command | Purpose |
|---|---|
| `whoami` | Displays the current username. |
| `who` | Displays logged-in users. |
| `id` | Displays user and group information. |
| `su -` | Switches to the root login environment when authorized. |
| `sudo` | Executes commands with authorized administrative privileges. |
| `passwd` | Changes a user's password. |
| `useradd` | Creates a new user. |
| `usermod` | Modifies an existing user. |

## 7. Linux Storage and Partitioning

Storage configuration is an important part of Linux installation.

### Important Concepts

- Physical and virtual disks.
- Disk partitions.
- Filesystems.
- Mount points.
- Logical Volume Manager (LVM).
- EXT4 filesystem.
- XFS filesystem.

The RHEL installation guide explains how to select installation disks and configure automatic or manual partitioning.

## 8. Installation Troubleshooting

Anaconda generates log files that help identify installation problems.

| Log File | Purpose |
|---|---|
| `/tmp/anaconda.log` | General installation messages. |
| `/tmp/program.log` | External programs executed during installation. |
| `/tmp/storage.log` | Storage-related information. |
| `/tmp/packaging.log` | Package installation information. |
| `/tmp/syslog` | Hardware-related system messages. |

After successful installation, logs are normally available in:

```bash
/var/log/anaconda/
```

## 9. Kickstart Installation

Kickstart is a method of automating Red Hat Enterprise Linux installations.

It uses a configuration file to define installation settings and allows multiple installations to be performed with minimal manual interaction.

### Main Benefits

- Automated installation.
- Consistent system configuration.
- Reduced manual work.
- Repeatable installation processes.

## 10. Practical Learning Checklist

- [ ] Understand virtualization fundamentals.
- [ ] Create a virtual machine using VirtualBox.
- [ ] Configure RAM and processors.
- [ ] Create and configure a virtual hard disk.
- [ ] Attach an operating system ISO.
- [ ] Understand different virtual disk types.
- [ ] Understand NAT networking.
- [ ] Understand Bridged networking.
- [ ] Understand Internal networking.
- [ ] Understand Host-only networking.
- [ ] Install VirtualBox Guest Additions.
- [ ] Configure shared clipboard.
- [ ] Configure shared folders.
- [ ] Understand the RHEL installation process.
- [ ] Explore the Anaconda installer.
- [ ] Configure the root password.
- [ ] Create a regular Linux user.
- [ ] Understand Linux storage and partitioning.
- [ ] Explore Linux installation logs.
- [ ] Understand Kickstart automation.

## 11. Key Takeaways

Through this module, I am learning:

- How virtualization works.
- How to create and manage virtual machines.
- How to configure virtual hardware.
- How different virtual networking modes work.
- How to integrate a guest OS with the host using Guest Additions.
- How to install Red Hat Enterprise Linux.
- How to configure Linux users and administrative privileges.
- How to understand Linux storage and partitioning.
- How to troubleshoot installation problems.
- How to automate Linux installations using Kickstart.

## References

1. Oracle VM VirtualBox User Manual — Version 5.2.6.
2. Red Hat Enterprise Linux 7 Installation Guide — Version 7.4.

---

**Module:** 02  
**Topics:** Virtualization, VirtualBox and Linux Installation  
**Documentation:** Learning Notes and Practical Checklist

*This repository is intended for educational purposes and documents concepts from the supplied course materials.*
