# Building a Home Cybersecurity Lab

## Overview
This project documents the setup of a virtualized cybersecurity lab using Oracle VirtualBox on my MacBook Pro (Apple M1 Pro).

The lab consists of two virtual machines: Kali Linux for security testing and Windows 11 as the target environment. Both machines are connected through an isolated VirtualBox Internal Network.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Machine | MacBook Pro (Apple M1 Pro) |
| Virtualization | Oracle VirtualBox 7.2.24 |
| Testing Machine | Kali Linux ARM64 |
| Target Machine | Windows 11 ARM64 |
| Network | VirtualBox Internal Network |
| Subnet | `192.168.10.0/24` |

## Completed Setup
- Installed and verified Oracle VirtualBox.
- Created Kali Linux and Windows 11 virtual machines.
- Configured an isolated Internal Network.
- Assigned static IP addresses to both machines.
- Verified connectivity using `ping`.

## Setup Documentation
See the [VM Setup Guide](vm-setup-guide/Lab-Setup-Guide.md) for installation steps, network configuration, commands, and screenshots.
