# Proxmox VE 9.1 Installation Guide – Walking Through the GUI Installer  

> Follow these steps after you’ve booted from USB and the installer is running.

---

## 1️⃣ Welcome Screen
| What to do | How |
|------------|-----|
| **Select “Install Proxmox VE (Graphical)”** | Click the first option on the welcome screen. |
| **Agree to the license** | The next page shows the terms – just click **“Agree.”** |

---

## 2️⃣ Selecting the Hard Disk  
The installer will ask where you want to install Proxmox.

### Single drive
- Pick your disk from the drop‑down menu.

### Multiple drives (ZFS or RAID)
1. Choose **FileSystem → ZFS / RAID**.
2. Specify the RAID level you want to use.  
   *⚠️ Note:* ZFS on top of a hardware RAID array is **not supported** and can lead to data loss.  
3. For advanced ZFS options see:  
   <https://pve.proxmox.com/pve-docs/chapter-pve-installation.html#advanced_zfs_options>

### Partial disk usage
- Choose **Options → “Use part of the disk”** and enter the size (in GB) you wish to allocate.

### File system choice
- Still in **Options**, set the file system to either `ext4` or `xfs`.  
  *Proxmox uses LVM, so only these two are supported.*

After configuring, click **Next**.

---

## 3️⃣ Selecting the Time Zone  
You’ll be prompted for:

- **Country**
- **Time zone**
- **Keyboard layout**

Use your mouse/keyboard to pick the correct options and press **Next**.

---

## 4️⃣ Administrator Password & E‑Mail Address  
- Create a strong root password – you’ll need it later.  
- Enter an e‑mail address; Proxmox will send notifications here (no personal data is stored).

Press **Next** when done.

---

## 5️⃣ Management Network Configuration  

| Item | Purpose | Recommendation |
|------|---------|----------------|
| **Management Interface** | Select the NIC that will host the web console. <br>*A green dot means the interface is active.* | Pick an online adapter; you can change it later if needed. |
| **Hostname (FQDN)** | DNS name used to reach the node. | • Stand‑alone: `myproxmoxmachine.local` <br>• In an existing domain: `myproxmoxmachine.mydomain.com` <br>• Multiple nodes: use a consistent pattern like `pve01.mydomain.com` or 'pve-01-windows.mydomain.com'. |
| **IP Address** | Static IP that Proxmox will use for serving the management web page. | • If you are uncertain what to create this as, log into your router and figure out what your 'Gateway IP' typically this defaults to '192.168.0.1'. <br>• After this figure out what the 'subnet range' is for your router, this is typically '192.168.0.0/24' or '192.168.0.2-254'<br>• Set the IP address within the 'subnet range' such as '192.168.0.2'  <br>• Proxmox supports either IPv4 or IPv6, not both simultaneously for all remaining options. |
| **Gateway** | This is the 'Gateway IP' previously mentioned, lookup your routers guide to find this. | • This value comes directly from your network you will have to look it up. <br>• However most home networks default to '192.168.0.1'  |
| **DNS Server** | Name server for hostname resolution. | • You can specify any DNS server, I have several listed and their pros/cons <br>• Cloudflare: `1.1.1.1` fast, private, secure <br>• Google: `8.8.8.8` fastest, sells data <br>• Quad9: `9.9.9.9` blocks known malicious domains (secure but could cause issues)  <br>• Or your local DNS if you have one. |

*Tip:* If unsure, log into your router to find the subnet mask and gateway; pick an IP that’s free in that range. <br><br>
Here is an example of my network configuration for this guide, as you can see my gateway IP is 192.168.20.1 because I have the network segmented to the 'dot 20' network. I also have an IP Range of 192.168.20.1-192.168.20.254, this is determined by my 'Subnet Mask'. The subnet mask will determine how many devices can be within my network, the most common and *typically* default subnet mask is '255.255.255.0' or sometimes known by it's CIDR notation of '/24' which allows a maximum of 254 'hosts' or network devices to be connected at a time.<br><br>The 'Gateway IP' is 192.168.20.1 and is reserved as an address in which to route all network traffic. As you can see I have a 'DHCP Range' as well which specifies the IP range DHCP can assign devices to. I did this to ensure I could easily tell which devices joined automatically (using DHCP) versus which devices I have specified manually. *Typically* this range will span the entirety of the subnet mask. Devices under the 192.168.20.100 range were put there by myself manually, while devices that are above this range have been given an IP address automatically by DHCP or 'Dynamic Host Configuration Protocol'. This is how phones or devices automatically join a network when connecting to WiFi or being plugged into an ethernet port.

<img width="374" height="976" alt="image" src="https://github.com/user-attachments/assets/e0c6a545-96a6-4b32-a052-5e25a4774016" />


After filling these details, click **Next** to finish the installation.

---

### 🎉 You’re done!  
The installer will now write Proxmox to disk and reboot. Once back up, you can access the web console at:

```
https://<YOUR_IP_OR_FQDN>:8006
```

Log in with `root` and the password you set earlier. Happy virtualizing!