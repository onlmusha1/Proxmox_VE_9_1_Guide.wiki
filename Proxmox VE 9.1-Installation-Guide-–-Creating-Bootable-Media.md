# Proxmox VE 9.1 Installation Guide - Creating Bootable Media

> A concise, bullet‑pointed walk‑through to get you from download to boot in no time.

---

## 1️⃣ Download the ISO  
- Visit the **official Proxmox download page**: <https://www.proxmox.com/en/downloads/proxmox-virtual-environment>  
- Grab **Proxmox VE 9.1** directly: <https://enterprise.proxmox.com/iso/proxmox-ve_9.1-1.iso>

---

## 2️⃣ Verify the Checksum  
```bash
sha256sum proxmox-ve_9.1-1.iso
```
- The expected SHA‑256 value is listed on the same download page mentioned above.

---

## 3️⃣ Create a Bootable USB Stick  

- **Tool**: This guide uses *Rufus* (most reliable).  
- Note: Proxmox VE ISO is **not compatible with UNetbootin**.  
- Download Rufus from its official page: <https://rufus.ie/en/#download>  
- Direct Windows 64‑bit installer: <https://github.com/pbatard/rufus/releases/download/v4.11/rufus-4.11.exe>  

1. Plug in a USB stick (≥ 8 GB).  
2. In Rufus, click **SELECT** and choose `proxmox-ve_9.1-1.iso`.  
3. If an “ISOHybrid” popup appears, press **OK** to continue.  
<img width="468" height="169" alt="image" src="https://github.com/user-attachments/assets/3b38ddcb-f62c-4d01-a6e5-313ae8b99d62" />

4. Verify the correct device is selected in Rufus.  
5. Click **START** and wait for completion.
<img width="479" height="620" alt="image" src="https://github.com/user-attachments/assets/947086ec-b91f-4cac-ba8a-7bccb0b2709a" />

6. Safely eject the USB drive   

---

## 4️⃣ Boot from USB & Enter BIOS/UEFI  

- Plug the USB device directly into the machine you are installing Proxmox on, there have been issues when using KVM devices.
- Power on the target machine and press the key that opens BIOS/UEFI (`Del`, `F2`, `Esc`, or `F12` – check your motherboard manual).  
- Set boot priority: put the USB first, or enable “Boot from USB” in the UEFI menu.  
- Save changes and reboot; the Proxmox installer should launch automatically.

---