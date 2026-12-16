# Building My Home Cybersecurity Lab

## Overview
I created an isolated "practice environment" on my Mac computer using virtual machines.
This lets me practice cybersecurity tools and network testing safely.

## What Makes Up the Lab
- **Host Computer (macOS):** My main laptop (2021 MacBook Pro with an Apple M1 Pro chip) running Oracle VirtualBox, which enables me to run virtual computers inside windows on my screen.
- **Testing Computer (Kali Linux):** A virtual computer loaded with security scanning and network auditing tools (`192.168.10.20`).
- **Practice Target (Windows 11):** A separate virtual Windows computer that acts as a safe target for testing firewall rules and security settings (`192.168.10.10`).
- **Private Virtual Network (`labnet`):** A virtual network switch connecting only my Kali Linux and Windows 11 virtual computers together.

## Step by Step Setup

### 1. Installing VirtualBox & Provisioning the Virtual Machines
1. **Downloaded and Verified VirtualBox:**
   - Opened the [Oracle VirtualBox Downloads page (https://www.virtualbox.org/wiki/Downloads) and downloaded the **VirtualBox 7.2.24** platform package for **macOS / Apple Silicon hosts**.
   - Before installing, I verified the file's SHA-256 checksum in the Mac Terminal to confirm the package had not been tampered with:

<img width="860" alt="VirtualBox Install" src="images/01-virtual-box-install.png" />

-  While installing, I wanted to compare the checksum of the downloaded package to verify that the package was not tampered with
```bash
erik_lee@Eriks-MacBook-Pro downloads % shasum -a 256 ~/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg      
f3561eaeca926c4b06796c3b24b4dd30dac35f9b7488d4cd4e8744e22ccff755  /Users/erik_lee/Downloads/VirtualBox-7.2.24-175303-macOSArm64.dmg
```
<img width="860" alt="SHA256 Checksum" src="images/02-sha256-checksum.png" />

- This matched up with the SHA256 checksum posted in VirtualBox.
- Next, I an operating system for my virtual machine. I went with windows 11 for compatability to my macbook pro.

<img width="860" alt="Windows 11 Install" src="images/03-windows11-install.png" />

- I adjusted the setup so that i would create an iso image file with the recommended defaulted settings before letting it download.
- Once downloaded, I can now create a Windows 11 virtual machine. Configured the virtual machine with windows 11 and set specifications to base memory of 8096 and 4 cpu processors.
- Adjusting the base memory and cpu processors was necessary for Windows 11 tsince have significantly higher hardware requirements than older 32-bit or lightweight OSs.
- Windows 11 is a heavy program. The default settings (4 GB RAM and 2 CPU cores) gave it just enough memory to turn on, but not enough room to open the full installation menu. Giving it 8 GB of RAM and 4 CPU cores gave Windows enough breathing room to launch properly.
- Improper configuration will result in boot failure
- I also installed Kali linux to act as the attacking/sandbox machine.

<img width="860" alt="Kali Linux Install" src="images/04-kali-linux-install.png" />

- Since the prebuilt Kali linux machine images were strictly built for x86/64 processors. I had to install another ARM 64 iso image for Apple Silicon.
- After installing, I again had to configure the Base memory to 4096 MB and 3 core processors to make sure Kali Linux will run properly.

### 2. Creating a Sandbox Environment
- Just because I created virtual machines does not mean they are in a safe sandbox environment. It still requires proper configuration to safely play
  around without infecting the machine with malware.
- When I do play around with sandbox environment, its important to snapshots which create a moment in time backup to revert any unwanted executions.
- So in order to reduce risk of infecting the host machine, I had to re-network the virtual machines in a safe manner.
- Virtual Box offers several networking options. The one I configured the machines to is an internal network where each virtual machine are in their own network, but not connected
  to the internet/LAN.
- Next step was to create a connected network to the devices so that they can talk to each other:
- Once connected, the home lab is now set to begin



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
