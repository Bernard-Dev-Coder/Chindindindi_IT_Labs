# Lab 01: Windows Server 2022 Installation and Configuration

## 1. Introduction

This practical lab documents the installation and initial configuration of Windows Server 2022 Standard Evaluation using Oracle VirtualBox.

The purpose of this exercise was to establish a virtual server environment that will be used for learning Windows Server administration, Active Directory, networking and other system administration concepts.

Rather than relying on automated installation, I performed the installation manually to gain practical experience and understand the different stages involved in setting up a server operating system.

## 2. Objectives

The objectives of this lab were to:

- Understand virtualization and its role in IT environments.
- Create and configure a virtual machine using Oracle VirtualBox.
- Install Windows Server 2022 Standard Evaluation.
- Understand the manual operating system installation process.
- Configure the Administrator account password.
- Access and explore Server Manager.
- Install VirtualBox Guest Additions.
- Improve the virtual machine's display resolution.

## 3. Hardware and Software Requirements

### Host Machine

| Component | Specification |
|---|---|
| Computer | Dell Latitude 3480 |
| Processor | Intel Core i5-6200U |
| RAM | 8 GB |
| Host Operating System | Windows 11 Pro |
| Available Storage at setup | Approximately 114 GB |

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Virtualization Software | Oracle VirtualBox |
| Virtual Machine Name | Windows Server 2022 |
| Guest Operating System | Windows Server 2022 |
| Edition | Standard Evaluation |
| Installation Type | Desktop Experience |
| Allocated RAM | 3072 MB (3 GB) |
| Virtual CPUs | 2 |
| Virtual Hard Disk | 50 GB |
| Network Adapter | NAT |
| EFI | Disabled |
| Installation Media | Windows Server 2022 Evaluation ISO |

## 4. Why I Disabled Unattended Installation

During the creation of the virtual machine, VirtualBox provided an option called **Unattended Installation**.

I deliberately unchecked this option.

The reason was to experience the complete Windows Server installation process manually.

An unattended installation allows virtualization software to automate several installation steps using predefined settings.

By disabling it, I was able to:

- Interact with the Windows Server installation wizard.
- Select the operating system edition manually.
- Accept the licence agreement.
- Choose the installation type.
- Select the virtual hard disk.
- Observe the installation process.
- Configure the Administrator password myself.

This approach provided a better understanding of how an operating system is installed in a real-world environment.

## 5. Installation Procedure

### Step 1: Downloading the ISO

Downloaded the Windows Server 2022 Evaluation ISO from Microsoft's evaluation download page.

The ISO file used was:

`SERVER_EVAL_x64FRE_en-us.iso`

### Step 2: Creating the Virtual Machine

Opened Oracle VirtualBox and created a new virtual machine.

Configured the following:

- Name: Windows Server 2022.
- Selected Microsoft Windows as the operating system.
- Selected Windows Server 2022 (64-bit).
- Attached the downloaded ISO.
- Disabled Unattended Installation.
- Allocated 3 GB RAM.
- Assigned 2 virtual CPUs.
- Created a 50 GB virtual hard disk.

### Step 3: Booting from the Installation Media

Started the virtual machine.

The installation required pressing a key when the following message appeared:

`Press any key to boot from CD or DVD...`

I initially missed this prompt because it only appeared briefly.

I restarted the virtual machine and pressed a key immediately when the prompt appeared.

This allowed the virtual machine to boot from the Windows Server installation ISO.

### Step 4: Windows Setup

Once Windows Setup appeared, I selected:

- Language: English (United States).
- Time and currency format: English (United States).
- Keyboard input: US.

### Step 5: Selecting the Windows Server Edition

Selected:

**Windows Server 2022 Standard Evaluation (Desktop Experience).**

I selected Desktop Experience because it provides a graphical user interface, making it easier to learn Windows Server administration as a beginner.

### Step 6: Accepting the Licence Agreement

Read and accepted the Microsoft software licence terms.

### Step 7: Selecting the Installation Type

Selected:

**Custom: Install Microsoft Server Operating System only (advanced).**

### Step 8: Selecting the Installation Disk

Selected the available 50 GB unallocated virtual disk.

Allowed Windows Setup to handle the required partitioning automatically.

### Step 9: Installing Windows Server

Waited for the installation process to complete.

Windows Setup performed several operations, including:

- Copying Windows files.
- Getting files ready for installation.
- Installing features.
- Installing updates.
- Finishing the installation.

The virtual machine restarted during the process.

### Step 10: Administrator Password

After installation, Windows Server requested the Administrator account password.

Created an Administrator password and proceeded to log in.

Successfully accessed the Windows Server environment.

## 6. Initial Server Environment

After logging in, I accessed **Server Manager**.

Server Manager is the central management interface used to configure and administer Windows Server.

The initial dashboard displayed sections including:

- Dashboard.
- Local Server.
- All Servers.
- File and Storage Services.

This confirmed that the Windows Server Desktop Experience environment was accessible.

## 7. Installing VirtualBox Guest Additions

### Problem Encountered

The initial virtual machine display was relatively small and uncomfortable to work with.

### Solution

Installed VirtualBox Guest Additions.

Procedure:

1. Started the Windows Server virtual machine.
2. Opened the VirtualBox VM menu.
3. Selected Devices.
4. Selected Insert Guest Additions CD Image.
5. Opened File Explorer inside Windows Server.
6. Navigated to This PC.
7. Opened the VirtualBox Guest Additions CD drive.
8. Executed `VBoxWindowsAdditions.exe`.
9. Followed the installation wizard.
10. Restarted the virtual machine.

### Results

Guest Additions improved the integration between the host computer and the virtual machine.

The display became larger and more usable, with support for automatic display resizing.

## 8. Challenges and Troubleshooting

### Challenge 1: Missing the Boot Prompt

Initially missed the message requesting a key press to boot from the installation DVD.

**Solution:** Restarted the virtual machine and pressed a key immediately when the prompt appeared.

### Challenge 2: Black Screen During Startup

Encountered a black screen during the initial startup and troubleshooting process.

Used the Windows security screen accessed through:

`Ctrl + Alt + Delete`

This provided access to Windows security options and Task Manager while investigating the problem.

The installation process was subsequently completed successfully.

### Challenge 3: Small Virtual Machine Display

The initial display resolution made it difficult to work comfortably.

**Solution:** Installed VirtualBox Guest Additions and improved the display settings.

## 9. What I Learned

Through this practical exercise, I gained experience in:

1. Creating and configuring virtual machines.
2. Understanding the purpose of ISO installation media.
3. Understanding the difference between unattended and manual installation.
4. Installing a server operating system.
5. Selecting appropriate operating system editions.
6. Allocating hardware resources to virtual machines.
7. Configuring an Administrator account.
8. Navigating Server Manager.
9. Installing VirtualBox Guest Additions.
10. Troubleshooting basic virtual machine startup and display issues.

## 10. Conclusion

Successfully installed Windows Server 2022 Standard Evaluation using Oracle VirtualBox.

The exercise provided practical exposure to virtualization, operating system installation, initial server configuration and troubleshooting.

Disabling Unattended Installation made it possible to experience the installation process manually and understand the individual configuration stages.

The virtual machine is now ready for further Windows Server administration exercises.

## 11. Next Practical Exercises

The next stage of this learning journey will cover:

- Understanding Windows Server administration.
- Exploring Server Manager.
- Understanding server roles and features.
- Configuring network settings.
- Installing Active Directory Domain Services (AD DS).
- Promoting the server to a Domain Controller.
- Creating and managing users and groups.
- Configuring Organizational Units.
- Exploring Group Policy.

---

**Lab Status:** Completed

**Environment:** Windows Server 2022 Standard Evaluation – Desktop Experience

**Virtualization Platform:** Oracle VirtualBox
