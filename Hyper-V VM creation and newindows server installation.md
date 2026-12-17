## 1. Hyper-V Virtual Machine Creation and Windows Server Installation

### 1.1 Windows Server 2025 ISO Download
- Downloaded the Windows Server 2025 evaluation ISO from the official Microsoft Evaluation Center.
- Used the ISO image as the installation media for the virtual machine.

**Download Source:** [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/)

### 1.2 Virtual Machine Creation Using Hyper-V Manager
- Opened Hyper-V Manager on Windows 10 Pro.
- Used the New Virtual Machine Wizard to create a virtual machine.
- Configured the virtual machine name and storage location.
- Selected the appropriate VM generation.
- Allocated virtual memory and processor resources.
- Configured the virtual hard disk.
- Connected the VM to the appropriate virtual switch.
- Selected the downloaded Windows Server 2025 ISO as the boot installation media.

### 1.3 Windows Server 2025 Installation
- Started the virtual machine through Hyper-V Manager.
- Booted the VM using the attached ISO image.
- Followed the Windows Server installation wizard.
- Selected the appropriate Windows Server edition.
- Completed the operating system installation.
- Configured the initial administrator password and logged in.

### 1.4 Hyper-V Virtual Switch Configuration

Used Hyper-V Virtual Switch Manager to create and configure virtual switches for virtual machine network connectivity.

**1. External Virtual Switch**
- Created an External Virtual Switch using the physical network adapter.
- Enabled virtual machines to communicate with the external network.
- Allowed virtual machines to access the internet through the host's physical network connection.

**2. Private Virtual Switch**
- Created a Private Virtual Switch for isolated communication between virtual machines.
- Enabled communication between virtual machines connected to the same private switch.
- No direct communication with the physical host or external network.

**Purpose:**
To understand different Hyper-V networking configurations and how virtual machines communicate with each other, the host system, and external networks.

### 1.5 Virtual Network Adapter Configuration and Network Switching

Configured the virtual network adapter through Hyper-V VM Settings to establish network connectivity.

**1. Connecting to External Virtual Switch**
- Opened the virtual machine Settings in Hyper-V Manager.
- Selected Network Adapter.
- Attached the previously created External Virtual Switch.
- Started the virtual machine and verified internet connectivity.
- Used the external network connection for online Windows activation, where applicable.

**2. Switching to Private Virtual Network**
- Shut down the virtual machine.
- Opened VM Settings and selected Network Adapter.
- Changed the connected virtual switch from External to Private.
- Started the virtual machine.
- Configured the network settings for the isolated lab environment.

**Purpose:**
To understand virtual network adapter configuration, external network connectivity, and isolated communication between virtual machines using Hyper-V virtual switches.

**After completing Windows activation, changed the network switch of the VM (DC-VM) from External to Private to establish an isolated lab network.**

### 1.6 Static IP Address Configuration

Configured a static IPv4 address on the Domain Controller VM (DC-VM) using Server Manager and Network Adapter settings.

**Network Configuration:**

| Parameter | Configuration |
|---|---|
| IP Address | 192.168.1.100 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Not configured |
| Preferred DNS | 127.0.0.1 (loop back address) |

**Implementation Steps:**
- Opened Server Manager and selected Local Server.
- Accessed the network adapter settings.
- Opened Internet Protocol Version 4 (TCP/IPv4) properties.
- Selected manual IP address configuration.
- Assigned the static IP address 192.168.1.100.
- Configured the subnet mask and preferred DNS address.
- Verified the configuration using `ipconfig /all` or `get-netipaddress`.

**Purpose:**

To assign a fixed IP address to the Domain Controller, ensuring consistent network communication and DNS availability for domain-connected systems.
