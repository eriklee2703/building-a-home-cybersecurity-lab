# Building My Home Cybersecurity Lab

## Overview
I created an isolated sandbox environment on my Mac computer using VirtualBox, with Kali Linux serving as the testing machine and Windows 11 serving as the target machine.
This environment allows me to practice networking, firewall testing, and traffic analysis without affecting my personal network.

## What Makes Up the Lab
- **Host Computer (macOS):** My main laptop (2021 MacBook Pro with an Apple M1 Pro chip) running Oracle VirtualBox
- **Testing Machine:** Kali Linux ARM64
- **Practice Target:** Windows 11 ARM64
- **Private Virtual Network (`mytest`):** A virtual network switch connecting only my Kali Linux and Windows 11 virtual computers together (VirtualBox Internal Network).

## Step by Step Setup

### Installing VirtualBox & Provisioning the Virtual Machines

1. **Downloaded and Verified VirtualBox:**
   - I opened the [Oracle VirtualBox Downloads page] (https://www.virtualbox.org/wiki/Downloads) and downloaded the **VirtualBox 7.2.24** platform package for **macOS / Apple Silicon hosts**.

<img width="860" alt="VirtualBox Install" src="images/01-virtual-box-install.png" />

   - Before installing, I verified the file's SHA-256 checksum in the Mac Terminal to confirm the package had not been tampered with:

```bash
erik_lee@Eriks-MacBook-Pro downloads % shasum -a 256 ~/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg      
f3561eaeca926c4b06796c3b24b4dd30dac35f9b7488d4cd4e8744e22ccff755  /Users/erik_lee/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg
```
<img width="860" alt="SHA256 Checksum" src="images/02-sha256-checksum.png" />

2. **Built the Windows 11 ARM64 Target VM:**
   - Because my MacBook Pro uses an Apple Silicon (`ARM64`) chip, standard `x86_64` Windows 10 installers were incompatible. I downloaded a **Windows 11 ARM64 ISO** image instead.
  
<img width="860" alt="Windows 11 Install" src="images/03-windows11-install.png" />

   - I configured the VM with **8096 MB of Base Memory** and **4 CPU processors**. Windows 11 is resource-heavy—the default 4 GB RAM and 2 CPU cores gave it just enough memory to power on, but not enough headroom to reliably run the full installer without freezing or failing to boot.

3. **Built the Kali Linux ARM64 Testing VM:**
   - Because prebuilt VirtualBox images for Kali are built for `x86_64` processors, I downloaded the **Kali Linux ARM64 ISO** installer for Apple Silicon.
  
<img width="860" alt="Kali Linux Install" src="images/04-kali-linux-install.png" />

   - Allocated **4096 MB (4 GB) of Base Memory** and **3 CPU processors** so security tools and scans run smoothly.


### Configuring the Virtual Network and Connecting the Virtual Machines
4. **Configured the Virtual Network:**
  - I configured both virtual machines to use a VirtualBox Internal Network named `mytest`.
  - An Internal network acts like a private virtual network switch, allowing connected virtual machines to communicate with one another without directly connecting them to my Mac's external network.
  - I enabled Adapter 1 on both VMs. This provides each virtual machine with a virtual network interface.
  - I kept the virtual network configuration consistent between both machines so they could communicate over the same network.

5. **Assigned Static IP Addresses:**
    - Since the VirtualBox Internal Network does not automatically assign IP addresses by default, I manually configured static IPs on the `192.168.10.0/24` subnet and left the **Default Gateway** blank so neither VM can route traffic out to the internet.
    - I assigned the following addresses:


   | Virtual Machine | IP Address      | Subnet Mask     |
   | --------------- | --------------- | --------------- |
   | Kali Linux      | `192.168.10.20` | `255.255.255.0` |
   | Windows 11      | `192.168.10.10` | `255.255.255.0` |

   - On Kali Linux, I used the following terminal commands to assign the IP address to its network interface (`eth0`) and bring the interface up:
   
<img width="860" alt="Kali Linux IP Address Setup" src="images/05-kali-ip-address-setup.png" />

   
- To make the IP configuration persistent across reboots, I also used `nmcli` to modify Kali's saved NetworkManager connection profile:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.10.20/24 ipv4.method manual
```

   - On Windows 11, I configured the IPv4 settings through the Ethernet adapter properties, manually entering its IP address and subnet mask.
   - I left the default gateway and DNS fields blank since I was only trying to establish a connection between the two virtual machines.
  
<img width="860" alt="Kali Linux IP Configuration" src="images/07-kali-ip-configuration.png" />
    
7. **Verified Network Connectivity & Saved Clean Snapshots:**
   - After assigning the static IP addresses, I verified the network configuration on both virtual machines.
   - On Kali Linux, I used `ip -br a` to check the network interface status and confirm that `192.168.10.20/24` was assigned to eth0.

<img width="860" alt="Windows 11 IP Address Setup" src="images/06-windows11-ip-address-setup.png" />
  
   - On Windows 11, I used `ipconfig` to confirm that `192.168.10.10` was assigned to the Ethernet adapter with a subnet mask of `255.255.255.0`.

<img width="860" alt="Windows 11 IP Configuration" src="images/08-windows11-configuration.png" />
   
   - I then tested connectivity by sending ICMP echo requests using `ping` (`192.168.10.10` and `192.168.10.20`).

<img width="860" alt="Kali Linux Ping Test" src="images/09-kali-ping.png" />

   - The test from Kali to the Windows 11 machine returned 4 packets transmitted, 4 received, and 0% packet loss, confirming successful communication.

<img width="860" alt="Windows PowerShell Ping Test" src="images/10-powershell-ping.png" />
   - The test from Windows 11 to Kali returned 4 packets transmitted, 4 received, and 0% packet loss, confirming successful communication the other direction.

   - After verifying connectivity, I performed a full cold shutdown on both VMs (`sudo poweroff` on Kali and **Shut down** on Windows 11) and saved a snapshot called **`Clean Baseline - mytest Configured`**. This gives me a clean restore point to revert to after running tests.

