# Proxmox VE 9.1 Installation Guide ‐ Post‑Installation Steps
*(Everything you need to get your first VM up and running.)*

---

## Signing into the Web UI  

In a web browser navigate to the FQDN\IP Address of the Proxmox instance created in [Step 3) Walking Through the GUI Installer.](<https://github.com/onlmusha1/Proxmox_VE_9_1_Guide/wiki/3)-Proxmox-VE-9.1-Installation-Guide-%E2%80%90-Walking-Through-the-GUI-Installer#4%EF%B8%8F%E2%83%A3-administrator-password--email-address>) If you are following the guide directly this should be https://192.168.0.2:8006

Sign in using the default username root, and the password you created during the installation.

If you wish to change the password at anytime click on the profile icon in the top right and then click 'Password' in the drop down menu.

---

### Configuring ISO Repositories  

During install Proxmox creates a node called **proxmox** with two storage entities:

| Storage | Purpose |
|---------|---------|
| local | Holds backups, VM ISOs, and CT templates. |
| local-lvm | Stores LXC/VM disk images (LVM). |

And lastly it should create a network entity named localnetwork(proxmox) for handling all network traffic for all LXC's and VM's

<img width="1869" height="743" alt="image" src="https://github.com/user-attachments/assets/0d72ef61-dd18-4371-b2a4-92ac16d8a974" />

Before creating our first virtual machine we first need to give Proxmox an ISO image to create a our VM, and there are several ways to get ISO's into Proxmox.

> *Note:* For this guide I will be initially setting up a TrueNAS Scale Community Edition VM as this is a very common VM for home-labs and a good entry point into virtualization with PCIe Pass-through.
> You can find the community-edition TrueNAS ISO for free on their [official website](https://www.truenas.com/truenas-community-edition/) and we can use this [direct ISO download link](https://download.sys.truenas.net/TrueNAS-SCALE-Goldeye/25.10.0.1/TrueNAS-SCALE-25.10.0.1.iso) to get it into Proxmox.

1. The first method is to provide proxmox a URL and have it automatically download and verify the checksum of the ISO image. This is considered the best and safest way to upload an ISO into proxmox
- Click on the 'local' storage entity in the default 'proxmox' node and then select ISO Images
- Select 'Download from URL' in the top bar and paste the ISO download URL into the URL field. Proxmox has a function to 'Query URL' to automatically determine filename and size.
<img width="1866" height="283" alt="image" src="https://github.com/user-attachments/assets/1af6b3d3-37cc-474a-828a-6c1fa81ac1ab" />

> *Optional:* If you wish to verify the checksum get the value from the download page previously mentioned and check the 'Advanced' checkbox, here you can select the checksum hash algorithium and paste the value into the Checksum text box.
<img width="602" height="296" alt="image" src="https://github.com/user-attachments/assets/49bdaa8c-3891-4651-8f2c-be9bb45a2b93" />

- Once you have validated the URL simply click 'Download' and it will show the status of the ISO download, you can safely exit this pop-up anytime. Once the download is complete we can create our first VM!

2. The second option is to manually upload the ISO from the web management console. This is an easy way to upload existing ISO's to Proxmox.
> *Note:* For this guide I will be initially setting up a TrueNAS Scale Community Edition VM as this is a very common VM for home-labs and a good entry point into virtualization with PCIe Pass-through.
> You can find the community-edition TrueNAS ISO for free on their [official website](https://www.truenas.com/truenas-community-edition/) and we can use this [direct ISO download link](https://download.sys.truenas.net/TrueNAS-SCALE-Goldeye/25.10.0.1/TrueNAS-SCALE-25.10.0.1.iso) to get it into Proxmox.

- Once you have the ISO you wish to upload to Proxmox downloaded to the machine you are using the web interface on simply press the 'Upload' button and a popup will appear.
- Press 'Select File' and select the ISO image from your local file explorer.
- Lastly select 'Upload' and wait for the ISO image to upload to the Proxmox node.
<img width="414" height="320" alt="image" src="https://github.com/user-attachments/assets/4816be4b-ad9c-4bf7-b889-e5b00592efe4" />

---

## Creating a New Virtual Machine (VM)

Once we have the ISO in the Proxmox storage entity we can now begin creating a VM. There are several options that may affect performance and some can only be selected during creation.
To begin we will right click the 'proxmox' node in the 'Server View' panel on the left, then select 'Create VM'

### General Tab

The first page of the popup will show the General tab of the 'Create: Virtual Machine' interface

| Field | Explanation |
|-------|-------------|
| Node | This setting allows you to specify which nodes to separate VMs when setup with different resource pools. |
| Resource Pool | This is a group of resources for VM and container images, for the scope of this guide we will not be using a resource pool. |
| VM ID | This is simply an identifier for this VM, this may become more important if you were to have multiple virtual machines, however we will default this to 100 for this guide. |
| Name | This is the machine name for the virtual machine you want to create, this could have impacts with finding the machine on the network depending on the operating system you choose. |
| Add to HA | This flag will allow you to add a VM to a 'High Availability' cluster, these clusters are out of the scope of this guide. If you want to learn more look at the [official Proxmox documentation](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#pvecm_create_cluster) |
| Start at boot | This flag will force the VM to start upon reboot or power loss events. |
| Start/Shutdown order | This value defaults to any, however changing this could be important if there are servers that are dependent on other VMs such as a domain controller. |
| Startup delay | This value is denoted in seconds and will delay the startup of the VM after the host node is online.
| Shutdown timeout | This value denoted in seconds is how long the VM will wait after sending a graceful shutdown signal before forcefully stopping the guest. |
| Tags | These values are used for monitoring and reporting, however for the purposes of this guide I will leave these blank. |

> For this guide we are installing TrueNAS and will use the name 'LocalNAS' as the machine name. Feel free to name this whatever you like. Likewise I will check the box for 'Start at boot' as I want my NAS to always be online.
<img width="726" height="539" alt="image" src="https://github.com/user-attachments/assets/169b27fb-a959-42ac-9138-b581444b0482" />

### OS Tab

There are several ways to select an operating system (OS) in proxmox, if you are following this guide you will most likely be using the first option 'Use CD/DVD disc image file (ISO)' <br>
If your machine has a CD/DVD drive hardware you can also use it to install an OS, but for the purposes of this guide it is out of scope. <br>
> *Note:* You can create a VM without an OS to try the virtual BIOS/UEFI console within proxmox, but for the purposes of this guide it is out of scope.
- There are several options for Guest OS that are entirely dependent on VM you are wanting to create, this tells the hypervisor how to optimize low-level settings like clock synchronization for better performance and compatibility. This cannot be changed after the VM is created.

| Guest OS Type | Explanation |
|-----------------|-------------|
| Linux | This should obviously be used by Linux based OS's, it is important to verify the kernel version for compatibility. |
| Microsoft Windows | This type should be used for both windows server and desktop installations, you can optionally select an additional drive to add hard drive space for VirtIO drivers as these are required for Windows based operating systems. |
| Solaris Kernel | This type should only be used for Solaris OS's based off Unix systems. |
| Other | This type should be used for all non-standard BSD-based systems like pfSense and OPNsense when a specific OS isn't listed |

<img width="726" height="537" alt="image" src="https://github.com/user-attachments/assets/d4b8519e-836e-4e52-90de-c305536a1ff2" />


### System Tab

The system tab defines system level resources such as GPU, CPU type, BIOs, SCSI controller and other hardware level configurations.

- It's important to note that some options are not available after creating the VM such as adding TPM, QEMU Agent or changing the BIOs version.

| System Option | Secondary Option | Explanation |
|---------------|------------------|-------------|
| Graphics Card | | This value will pass through IO devices using PCIe pass through, for the scope of this guide we will not be using one, however the practical guide demonstrates this when hosting a jellyfin instance using an LXC. |
| Machine | | This value determines the chipset used for virtualization |
| | Q35 | This option is used with most modern OS's (typically Windows 8+) and supports PCIe pass through. |
| | i440fx | This option is used for compatibility with older OS's (typically XP/Windows 2000) and only supports PCI pass through. |
| BIOS | | Proxmox supports two options by default for the virtualization host chipset, the major difference is PCIe pass through support. |
| | SeaBIOS | This option is similar to using legacy BIOs on hardware and supports PCI pass through. |
| | OVMF (UEFI) | This option simulates UEFI support and supports PCIe pass through for IO devices |
| SCSI Controller | | this will determine how the virtualization host will control storage devices |
| | VirtIO SCSI Single | This allows I/O threading which offloads disk operations to a separate dedicated thread for better CPU utilization. This provides full SCSI command support and scales better with multiple drives using software RAID or ZFS configurations |
| | VirtIO SCSI (Shared) | This still allows for full SCSI command support, but doesn't utilize a dedicated thread for I/O rather it utilizes a shared thread amongst all other VMs, so this is a better option for a single disk VM that focuses more towards utilizing CPU/RAM resources more than storage. |
| | *LSI Logical SAS or Similar* | This explanation lumps all of the LSI and SAS controllers together, this should really only be used for compatibility reasons as the emulation overhead is much slower than VirtIO, but can be recognized by most OS's without drivers. |
| | IDE/SATA | This is an extremely slow option with a lot of emulated hardware overhead, only use this option for compatibility with extremely old operating systems, this will provide the worst performance by far. |
| QEMU Agent | | This checkbox is very similar to VMWare tools options and enables enhanced mangement and functionality. |
| | | Checking this box will use some more CPU overhead, but could be important depending on your requirements. For this sake of this guide we will be checking this as it allows for more consistent VM backups. |
| | | Checking this box will also allow for graceful shutdown and reboot and allows proxmox to send this command directly to the guest OS. |
| Add TPM | | This option may be required for newer OS's (Windows 10/11) and will enable TPM or 'Trusted Platform Module' storage which stores cryptographic keys. |
| | | Make sure to check the OS documentation to determine if you need TPM or not, if you are unsure check this box anyway as TPM does use some CPU resources, but should not affect overall performance much. |
| | TPM Storage | This is where proxmox will house the cryptography keys stored in the virtualized TPM. |
| | Version | This option will allow you to select older or newer versions of TPM for backwards-compatibility, although the newest version is typically default and the best option. | 

> For the purposes of this guide we will be using q35 for the fastest emulation, OVMF (UEFI) for advanced VM interrupts, pre-enrolling keys to enable secure boot options, adding a Qemu Agent for advanced VM monitoring and backups, and dedicating a VirtIO SCSI thread for maximum performance using TrueNAS with a ZFS RAID array.

<img width="718" height="541" alt="image" src="https://github.com/user-attachments/assets/3b26af21-ac0c-4cd2-99fd-f902a3994f8d" />

### Disks Tab

The disks tab creates virtual hard drives for the guest OS to use, please note that these do not affect external drives, and is only used by Proxmox for managing the core VM files.
- It's important to note that some items cannot be changed after the VM is created such as Bus/Device type, caching type, adding an IO thread, enabling discard, changing SSD emulation, making a disk read-only, and Async IO types.
- **It's very important to denote if you are using an SSD or HDD as this could prematurely wear hardware causing data loss.**

| System Option | Secondary Option | Explanation |
|---------------|------------------|-------------|
| Bus/Device | | It is recommended that you select the same or similar Bus/Device as your SCSI Controller, for this guide I will be keeping it as SCSI and only adding one device with an index of 0. |
| Storage | | This is where the OS storage will actually be within the proxmox cluster, if you are following this guide it should default to 'local-lvm' |
| Disk Size | | This denotes how large the OS storage will actually be, think of this as the C:\ on a windows machine. You may select any size you wish. |
| Cache | | There are several options for caching and these all depend on the use of the VM. For most scenarios use No-Cache for safety and performance. |
| | Default (No Cache) | This provides a good balance between read and write performance with high safety as in the event of unexpected shutdown only asynchronous writes will be lost. |
| | Direct Sync | This is the highest 'safety' cache which forces all write operations to be synchrnous meaning during unexpected power outages there will be no data lost. However this significantly slows write speed. |
| | Write through | This a balance of high safety and high read speed, the read operations are cached and asynchronous, however all write operations are synchronous ensuring high integrity, but slow write performance. |
| | Write back | This is a high read, normal write performance with minimal data loss, the cache will help boost read performance but may have minimal data loss for asynchronous write operations. |
| | Write back (unsafe) | This is a high read, high write performance cache that does not force synchronous writes, this can improve performance significantly but is very unsafe for data integrity. |
| Discard | | This option will allow any 'underlying' storage devices like a PCIe LSI card or SAS device to pass the discard/trim commands to actual storage devices. |
| IO Thread | | This option specifies that a CPU thread should be used outside of the Qemu agent to help facilitate read/write operations this significantly improves I/O performance and is recommended with SCSI single setups. |
| SSD emulation | | This is a flag that tells the guest OS that is running on an SSD, this is important for wear leveling on physical SSDs |
| | *Note* | The device this depends on is where your 'local-lvm' storage is located. |
| | **Warning** | If this flag is checked when using an HDD the guest OS will send excess TRIM/Discard commands to underlying storage devices regardless of physical type causing unnecessary wear and tear. |
| Read Only | | This flag will prevent the guest OS from writing any data to the disk image, this can be useful when creating a template disk for multiple VMs or protecting static data for forensic testing. |
| Backup | | This will determine if the specific storage device in 'local-lvm' should be used for VM backups, if this contains only the guest OS I would recommend enabling this. |
| Skip Replication | | This checkbox is used for High availability clusters with ZFS storage replication and will tell the host to ignore the specific disk during replication tasks. |
| Async IO | | There are several options here, however for most scenarios the default value of io_uring is just fine. |
| | io_uring | this pattern is similar to native, however it is guaranteed not to block AI/O, but due to virtualization can cause slightly more CPU overhead during high load. This is a good middle ground. |
| | native | this pattern uses the native Linux AI/O model and is a good choice raw block devices, but if used with caching could cause AI/O blocking. |
| | threads | This pattern was built specifically for VMs and offers the best AI/O performance at the cost of more CPU overhead than all other interfaces. |
> for the purposes of this guide we will be using a 75 GiB disk size using threads caching method, on an SSD, since I do not have a HA cluster I will skip replication and enable backups. Likewise I am using an LSI card for my ZFS array so I will enable Discard to improve performance and indexing within TrueNAS.

<img width="713" height="535" alt="image" src="https://github.com/user-attachments/assets/12cb343d-e08a-4a10-99a8-a8931aaf94f6" />

### CPU Tab

- Depending on the physical hardware you are using these options may look different to you. For the purposes of this guide I am using the following hardware:

| Hardware | Model | Quantity |
|----------|-------|----------|
| Motherboard | SuperMicro X10DRi Dual Socket | 1 |
| CPU | Intel Xeon E5-2695v3 14C/28T 2.3Ghz | 2 |
| RAM | 8x4GB (32GB total) 2400Mhz DDR4 ECC RAM | 8 |
| GPU | GeForce 1080Ti 11Gb GPU | 1 |
| PCI-e | TP-Link 2.5GB Ethernet Card | 1 |
| HDD | 8 TB 7200 RPM HDDs | 8 |
| SSD | PNY 1TB 2.5 SATA SSD | 1 |

There are various different ways to setup CPU configuration for Promox in version 9.1, all of these require you to understand the Socket, Cores, and vCPU types. <br>

To calculate the vCPUs you can utilize use the following equation: vCPUs = Cores x Sockets <br>
Although my CPUs have hyper-threads these are irrelevant to the vCPUs within Proxmox. Using my hardware listed above I can calculate that I have a maximum of 28 vCPUs that I can utilize. I could in theory provide each VM I create a minimum of 1 vCPU meaning I could have 28 VMs on this machine. <br>

You can safely over-allocate vCPUs across all VMs within reason, the Proxmox virtualization host will handle CPU time for each VM internally without over-allocating resources. A good margin is about 20% of over-allocation for most use cases. However in high CPU intensive applications this is not recommended as dedicated resources will be needed. This is beneficial in highly 'burstable' work loads such as report generation tasks, scheduled tasks, or similar systems. <br>

- It is important to note that some items such as CPU type, and NUMA support cannot be changed after creating the VM.
- If you choose different CPU types within a high availability cluster this can cause issues when migrating or restoring backups on different hardware.
- Likewise if you choose a different CPU type within a HA cluster this can cause replication issues.
- It is also important to note that with NUMA support enabled inter-socket latency will improve if all cores and RAM are allocated to a single socket with correct RAM placement on the motherboard.

| System Option | Second Option | Explanation |
|---------------|---------------|-------------|
| Sockets | | This denotes the number of physical CPU sockets you wish to allocate. |
| | *Note* | If you wish to allocate more CPU cores than on a single socket, you must increase the number of selected sockets. |
| Cores | | This denotes the number of CPU cores you wish to allocate to the VM, you can select as many cores as the socket(s) will support. |
| Type | | This tells the guest OS the type of CPU you are using, this will depend on your hardware, however you can override this with a different type if you wish. |
| | Host | Using the 'Host' option will pass the entire CPU to the guest OS increasing performance drastically, however migrating the VM, using it in a cluster of mixed CPU types, or restoring to different hardware may cause issues. |
| | All other options | There are several CPU options that emulate 'standard' x86 processors which should be used for HA clusters, if this is a standalone instance select the specific processor family you actually use. |
| vCPU | | This will tell the host system the maximum vCPUs it can utilize at any time, the benefit here is that when another VM is not using a physical core the host system can 'swap' physical CPUs to improve performance. |
| Enable NUMA | | This flag will specify that instead of using a 'global' memory pool for all CPU cores, the memory it uses will be close to each socket and drastically improve performance. |
| | *Note* | This option is required for hot-plug CPU cores or RAM within in a VM. |
| CPU Limit | *Number of Cores* | This option restricts the maximum usage on the host, for example if I assign the VM 1 vCPU and limit it to 0.5 this will restrict the VM to only using half a core even though I assigned more vCPUs |
| CPU Affinity | *0,2,3* | This value, separated by commas, denotes which physical CPU cores to utilize preventing the host scheduler from moving them, this can boost performance for latency-sensitive apps by keeping data in L3 cache and on the same NUMA node. |

> *Note:* There are extra CPU flags but for the purposes of this guide I will not be reviewing all of them as they are hardware specific. Please see the [official documentation here](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_cpu) for more information. The remaining default values should be fine for most scenarios.
<img width="716" height="530" alt="image" src="https://github.com/user-attachments/assets/c4a2473e-a5d3-4404-92aa-de127db4c436" />

> For the purposes of this guide I have selected 6 Cores on the same socket with NUMA enabled and did not set a CPU limit. I have selected the Host type because this is a standalone instance and the extra performance will help the TrueNAS instance with indexing.

### Memory Tab

The memory is fairly straight forward, however it introduces the idea of ballooning memory and KSM or 'Kernel Samepage Merging'. <br>

Memory ballooning allows the virtualization host to re-allocate memory across multiple VM's, by default Proxmox will attempt to keep allocation to 80% usage. For more details about ballooning visit the [official documentation page.](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_memory)<br>

Enabling KSM or 'Kernel Samepage Merging' is an optional memory de-duplication feature used in Linux, basically this option will remove identical memory pages to free up RAM. However in some scenarios disabling this may be a legal requirement as this could enhance security for side-channel attacks. For standalone instances unless you are hosting commercial content this option can save a lot of memory usage. <br>

There are two main strategies for configuring RAM or memory within Proxmox, it is however best practice to be consistent within a single host node, or cluster resource group as it will improve performance overall. The main strategies are 'fixed memory allocation' and 'automatic memory allocation'.

- Fixed memory allocation is when you set the maximum and minimum memory equal to each other, this forces the virtualization host to always allocate that amount of RAM to a specified VM.

- Automatic memory allocation is when you set the minimum memory lower than the maximum memory to allow the virtualization host to dynamically allocate memory to the VM and then will target by default 80% memory usage.

- *Note:* Proxmox deliberately uses MiB instead of MBs, please make sure to factor this into your calculations!

| System Option | explanation |
|---------------|-------------|
| Memory (MiB) | This value will specify the maximum memory (RAM) that the host node will provision to the guest OS. |
| Minimum Memory (MiB) | This value specifies the minimum memory (RAM) that the host node will provision upon startup to the guest OS. |
| Shares | This value is used when multiple VMs use the Automatic Memory Allocation pattern, this is a coefficent which indicates the relative amount of free host memory that each VM should use. For more details visit [the official documentation](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_memory) |
| Ballooning Device | This flag enables or disables the ballooning device, this typically should be always enabled as even on a VM using fixed memory as it will provide useful information about how much memory is actually utilized. |
| Allow KSM | This flag is an optional memory de-duplication feature used in Linux, basically removing identical memory pages to free up RAM. For VMs hosting content disabling this could enhance security around side-channel attacks. |
<img width="721" height="552" alt="2025-12-06 00_36_27-proxmox - Proxmox Virtual Environment — Mozilla Firefox" src="https://github.com/user-attachments/assets/08a1a02d-0095-48bd-a6c6-eb2071a3549e" />

> For the purposes of this guide I have select roughly 16Gbs of RAM for the TrueNAS instance as each socket on my motherboard contains 16Gbs of RAM, when enabling NUMA in the CPU tab this will ensure that the RAM allocation is entirely within the allocated sockets memory channels improving performance. Likewise because this NAS is not hosting any content I have enabled KSM and because this NAS mostly handles backups I have set the minimum RAM to roughly 6Gbs for when the NAS is not in use. Increasing this could increase cache performance across the ZFS array however.

### Network Tab

For most instance the network tab default values are perfectly reasonably, and for the purposes of this guide I will only note the items that may be useful for you in the future.

| System Option | Explanation |
|---------------|-------------|
| No network device | This flag will remove any network connectivity to the guest OS, this could be useful for running very old OS's safely or for malware analysis. |
| Bridge | This is the device name from the Proxmox host node for your network device, we selected this during the OS install, however you can configure these at the node level. |
| Model | This is the firmware that the VM will use to virtualize the network connectivity between Proxmox and the guest OS, there are several models here but the default is the best all around option. |
| VLAN Tag | If you want to separate the network traffic between several VMs on the same host you can add the VLAN tag for the host to tag all of it's traffic with this value. |
| MAC Address | This is import if you wish to spoof the MAC address of the VM you are running and could be useful for penetration testing. |
| Firewall | This flag value will enable a separately controlled firewall at the host node level for this specific VM. |
<img width="721" height="542" alt="2025-12-06 00_44_39-proxmox - Proxmox Virtual Environment — Mozilla Firefox" src="https://github.com/user-attachments/assets/0a9bce7a-8407-4b6e-8daf-c0e6a5da3775" />

> For the purposes of this guide I am using the default values and creating a separate firewall for the TrueNAS instance as well as tagging all traffic with the 20 VLAN for my own personal network setup.

### Confirm Tab

This page simply provides a breakdown of the VM, verify all of the selections you have made and if you want you can select the checkbox in the bottom to start the VM after creation to boot into the OS immediately.

🎉 Your first VM is now created! You can monitor it from the Proxmox web console and start configuring TrueNAS inside it.

Happy virtualizing!