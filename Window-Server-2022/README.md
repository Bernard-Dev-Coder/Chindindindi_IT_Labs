# Lab 01: Windows Server 2022 Installation and Configuration

## 1. Overview

This lab covers the installation of Windows Server 2022 Standard Evaluation using Oracle VirtualBox. The purpose was to create a virtual server environment that will later be used to practise system administration and Active Directory.

## 2. Objectives

- Install Windows Server 2022 in a virtual machine.
- Understand the basic Windows Server installation process.
- Configure the Administrator account password.
- Install VirtualBox Guest Additions.
- Improve the virtual machine display resolution.

## 3. Environment and Tools

| Component | Configuration |
|---|---|
| Host operating system | Windows 11 Pro |
| Virtualisation software | Oracle VirtualBox |
| Guest operating system | Windows Server 2022 |
| Edition | Standard Evaluation |
| Installation type | Desktop Experience |
| Allocated RAM | 3 GB |
| Virtual CPUs | 2 |
| Virtual disk | 50 GB |
| Network mode | NAT |

## 4. Installation Process

1. Downloaded the Windows Server 2022 Evaluation ISO.
2. Created a new virtual machine in Oracle VirtualBox.
3. Attached the Windows Server ISO to the virtual machine.
4. Started the virtual machine and booted from the installation media.
5. Selected Windows Server 2022 Standard Evaluation (Desktop Experience).
6. Accepted the licence terms.
7. Selected Custom Installation and installed Windows Server on the virtual disk.
8. Waited for the installation to complete.
9. Set the Administrator password.
10. Logged into Windows Server and accessed Server Manager.

## 5. VirtualBox Guest Additions

After installation, the virtual machine display was too small for comfortable use.

I installed VirtualBox Guest Additions to improve the integration between the host computer and the virtual machine.

This helped with:
- Automatic display resizing.
- Improved screen resolution.
- Better mouse integration.

After installation, I restarted the virtual machine and adjusted the display.

## 6. Challenges Encountered

### Challenge 1: Missing the boot prompt

I initially missed the message:

`Press any key to boot from CD or DVD...`

As a result, the virtual machine did not boot from the installation ISO as expected.

**Solution:** I restarted the virtual machine and pressed a key immediately when the boot prompt appeared.

### Challenge 2: Black screen after installation

After installation, the virtual machine displayed a black screen.

**Troubleshooting:** I accessed the Windows security screen using Ctrl + Alt + Delete and investigated the Windows Explorer process.

### Challenge 3: Small display resolution

The Windows Server desktop initially appeared very small inside VirtualBox.

**Solution:** I installed VirtualBox Guest Additions and enabled automatic display resizing.

## 7. Outcome

Successfully installed Windows Server 2022 Standard Evaluation in Oracle VirtualBox, accessed Server Manager and improved the virtual machine display using Guest Additions.

## 8. Next Steps

- Explore Server Manager.
- Learn basic Windows Server administration.
- Configure the server's network settings.
- Install Active Directory Domain Services (AD DS).
- Promote the server to a Domain Controller.
- Create a practice domain for Chindindindi Technologies.

## 9. Screenshots

Screenshots documenting the installation and configuration process will be added to this folder.






