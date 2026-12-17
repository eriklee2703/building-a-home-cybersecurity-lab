# Building My Home Cybersecurity Lab

## Overview
I created an isolated sandbox environment on my Mac computer using VirtualBox, with Kali Linux serving as the testing machine and Windows 11 serving as the target machine.
This environment allows me to practice networking, firewall testing, and traffic analysis without affecting my personal network

## What Makes Up the Lab
- **Host Computer (macOS):** My main laptop (2021 MacBook Pro with an Apple M1 Pro chip) running Oracle VirtualBox
- **Testing Machine:** Kali Linux ARM64
- **Practice Target:** Windows 11 ARM64
- **Private Virtual Network (`mytest`):** A virtual network switch connecting only my Kali Linux and Windows 11 virtual computers together (VirtualBox Internal Network).

## Step by Step Setup

### Installing VirtualBox & Provisioning the Virtual Machines

1. **Downloaded and Verified VirtualBox:**
   - I opened the [Oracle VirtualBox Downloads page (https://www.virtualbox.org/wiki/Downloads) and downloaded the **VirtualBox 7.2.24** platform package for **macOS / Apple Silicon hosts**.

<img width="860" alt="VirtualBox Install" src="images/01-virtual-box-install.png" />

   - Before installing, I verified the file's SHA-256 checksum in the Mac Terminal to confirm the package had not been tampered with:

```bash
erik_lee@Eriks-MacBook-Pro downloads % shasum -a 256 ~/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg      
f3561eaeca926c4b06796c3b24b4dd30dac35f9b7488d4cd4e8744e22ccff755  /Users/erik_lee/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg
```
<img width="860" alt="SHA256 Checksum" src="images/02-sha256-checksum.png" />

2. **Built the Windows 11 ARM64 Target VM:**
   - Because my MacBook Pro uses an Apple Silicon (`ARM64`) chip, standard `x86_64` Windows 10 installers are incompatible. I downloaded a **Windows 11 ARM64 ISO** image instead.
  
<img width="860" alt="Windows 11 Install" src="images/03-windows11-install.png" />

   - I configured the VM with **8096 MB of Base Memory** and **4 CPU processors**. Windows 11 is resource-heavy—the default 4 GB RAM and 2 CPU cores gave it just enough memory to power on, but not enough headroom to reliably run the full installer without freezing or failing to boot.

3. **Built the Kali Linux ARM64 Testing VM:**
   - Because prebuilt VirtualBox images for Kali are built for `x86_64` processors, I downloaded the **Kali Linux ARM64 ISO** installer for Apple Silicon.
  
<img width="860" alt="Kali Linux Install" src="images/04-kali-linux-install.png" />

   - Allocated **4096 MB (4 GB) of Base Memory** and **3 CPU processors** so security tools and scans run smoothly.


### Creating a Sandbox Environment
Simply creating virtual machines does not automatically isolate them from my home network. To prevent lab traffic or malware tests from reaching my Mac host or home WiFi, I configured an air-gapped virtual switch:

1. **Connected Both VMs to `mytest`:**
   - On both Kali Linux and Windows 11, I opened **Settings > Network (Adapter 1)**, changed **Attached to:** from **NAT** to **Internal Network**, and named the network **`mytest`**.
   - Do not leave **Bridged Adapter** active during normal lab work, as Bridged connects the VM directly to the home LAN.
   - Under **Advanced**, keep **Promiscuous Mode** set to **Deny** for standard point-to-point `ping` and direct `nmap` tests, or set it to **Allow VMs** when capturing/sniffing traffic across `mytest` (such as with Wireshark or `tcpdump`, or when monitoring traffic beyond packets addressed directly to Kali).

2. **Assigned Static IP Addresses (No Gateway):**
   - Because an Internal Network has no router or DHCP server to assign IP addresses automatically, I manually configured static IPs on the `192.168.10.0/24` subnet and left the **Default Gateway** blank so neither VM can route traffic out to the internet:
     - **Kali Linux (`192.168.10.20`):** Configured `eth0` via NetworkManager (`nmcli`) with IP `192.168.10.20/24` and verified with `ip -br a` and `ip route`.
     - **Windows 11 (`192.168.10.10`):** Opened Network Connections (`ncpa.cpl`) > **IPv4 Properties**, set IP address `192.168.10.10` and subnet mask `255.255.255.0`, and verified with `ipconfig`.

3. **Verified Connectivity & Saved Clean Snapshots:**
   - Verified communication between the two machines using `ping` (`192.168.10.10` and `192.168.10.20`).
   - Performed a full cold shutdown on both VMs (`sudo poweroff` on Kali and **Shut down** on Windows 11) and saved a snapshot called **`Clean Baseline - mytest Configured`**. This gives me a clean restore point to revert to after running tests.


### Troubleshooting and Lessons Learned
Problem #1: After logging into Windows 11, my window screen was not able to resize and was stuck as an unfilled window.

Solution: 
1. Insert Guest Additions CD Image:
Top Mac Menu
Move your cursor to the top of your Mac screen so the VirtualBox menu bar appears. Click Devices > Insert Guest Additions CD image...
Verification: VirtualBox mounts the driver disc into your Windows virtual machine.
2. Open File Explorer:
Inside Windows
Click the yellow folder icon on the Windows taskbar at the bottom of the VM screen.
Verification: The File Explorer window opens inside Windows.
3. Navigate to This PC:
Left Navigation Menu.
In the left sidebar of File Explorer, click This PC.
Verification: Under Devices and drives, you will see a CD Drive labeled VirtualBox Guest Additions.
4. Run the ARM64 Guest Additions Installer:
CD Drive (D:).Double-click the VirtualBox Guest Additions CD Drive to open it. Locate and double-click VBoxWindowsAdditions-arm64.exe (since you are on an M1 Mac).
Verification: The VirtualBox Guest Additions Setup wizard pops up on screen.
5. Complete Installation and Reboot:
Setup Wizard.Click Next through the setup prompts, click Install when asked, and select Reboot Now once finished.
Verification: Windows restarts and loads back up to the desktop.

What This Does: Installing VirtualBox Guest Additions acts as a special driver package that connects the virtual machine's
software to the Mac's physical hardware. This gives the VM core capabilities such as dynamic screen rescaling, shared clipboard, and other features.

Problem #2: The output of `ipconfig` was completely blank. This is because Windows 11 does not have network driver support for the virtual network interface card in VirtualBox. 
Without the VirtIO driver installed, Windows cannot recognize the network adapter or assign an IP address.
Solution: 1. Why the Two VMs Couldn't See Each Other at First
Default NAT Isolation: When you first created the Kali Linux and Windows 11 VMs in VirtualBox, both network adapters defaulted to NAT. In NAT mode, each virtual machine sits behind its own separate virtual router, which prevents Kali and Windows 11 from seeing or talking to each other directly.

Hidden VirtualBox Network Fields: When you opened Settings > Network, the Name box (labnet) wasn't visible at first because the dropdown was still on NAT, and Promiscuous Mode was tucked inside the collapsed Advanced arrow.

2. Putting Both VMs on the labnet Virtual Switch
You powered off both virtual machines completely (cold shutdowns) so VirtualBox would unlock their network settings.

On both Kali Linux and Windows 11, you went into Settings > Network (Adapter 1):

Switched Attached to: from NAT to Internal Network (which revealed the network Name box).

Named the internal network labnet on both machines so they shared the same isolated virtual switch.

Expanded the Advanced menu and changed Promiscuous Mode from Deny to Allow VMs so Kali could inspect packets moving between the two VMs.

3. Setting Static IPs (Since labnet Has No Router/DHCP)
Because an Internal Network in VirtualBox is completely air-gapped and has no router to hand out automatic IP addresses, both VMs initially had no valid lab IP address to talk over. You fixed this by assigning manual static IPs on the same 192.168.10.0/24 subnet with no default gateway:

Kali Linux (192.168.10.20):

Configured the wired interface (eth0) using NetworkManager (nmcli) with manual IP 192.168.10.20/24, leaving the gateway blank so traffic stayed strictly inside labnet.

Verified the interface and routing table using ip -br a and ip route.

Windows 11 (192.168.10.10):

Opened Network Connections (ncpa.cpl) > Ethernet Properties > IPv4 Properties.

Set IP address to 192.168.10.10, Subnet mask to 255.255.255.0, and left Default gateway blank.

Verified the address in Command Prompt using ipconfig.

4. Testing the Connection & Handling Windows Firewall
Testing connectivity: You tested communication between the two machines using ping (ping 192.168.10.10 from Kali and ping 192.168.10.20 from Windows).

Windows Firewall behavior: Because Windows Defender Firewall blocks incoming ping (ICMP) requests by default on a new network profile, Windows could reach Kali immediately, while Kali's pings to Windows were blocked until Windows Firewall allowed ICMP echo requests (or you verified ports/services directly).

5. Saving the "Cold-Boot" Baseline Snapshots
Once both VMs were confirmed on labnet with 192.168.10.20 and 192.168.10.10 working cleanly:

You ran a full shutdown on both machines (sudo poweroff on Kali and Shut down on Windows 11).

You saved a snapshot on each VM called Clean Baseline - Labnet Configured, giving you a clean restore point to return to after temporarily switching Kali to Bridged Adapter for your home router security audit (192.168.88.1).
