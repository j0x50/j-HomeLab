# j-HomeLab
My take on self-hosting, with detailed documentation of the services, architecture, reliability considerations, and challenges encountered along the way.

## Motivation / Goals:

The modern tech ecosystem is moving towards more centralized architectures, where the end user inevitably generates vasts amounts of data that is then collected and sold. This
is not inherently wrong, as it does usually result in a high QoS, but there are always alternatives. Self-hosting is a way for the end user to retain sovereignty over his own data. 

This idea had been quite attractive to me for a long time, since I am interested in the realms of infosec, digital privacy and cybersecurity in general. A few months ago,
we realized that we were running out of local space in most of our household devices. This is when I had the idea of creating a home server capable of running the services
I rely the most on on a daily basis, while also taking the opportunity to learn about how Linux servers are set up from the ground up. These were the main objectives to clear:

· Reliability: The server should be able to run most of the day without any interruptions, while preserving the QoS.
· Light Weight: The server should run as light as possible, in order to optimize the available resources.
· Backups & Data Integrity: The data stored on this server should be both securely stored and have reliable backups to prevent any losses.

With this in mind, this is my take on self-hosting.

## Hardware

| Component | Specification |
|---|---|
| **Motherboard** | Asrock A320M DGS |
| **CPU** | AMD Ryzen 5 2600 |
| **GPU** | None |
| **RAM** | HyperX 8GB DDR4 2400MHz |
| **Storage** | WD 3TB HDD |
| **Case** |  |

> **Note:** Most of these components were simply reused from older hardware I had stored from my main PC.

## Configuration:

### Why Debian ?
For the operating system, I went with the latest stable Debian 13 (trixie) netinst release available at the moment. This seemed like the best option since Debian is usually pretty low
maintenance, reliable, and with the netinst image you can install the OS in a very bare bones state, with only the minimal services needed for it to run. Additionally, my own main PC
and laptop both have Debian installed, so it is an ecosystem I am very familiar with.

### Basic Setup:
I followed the generic Debian installation with minimal services, set up networking with systemd-networkd and enabled openSSH, since the server itself is headless and SSH is my main
way to manage it. These are the tools/programs and systems I am running and have used to configure each part of the architecture:

| Domain | Technologies / Tools |
|---|---|
| **Operating System** | Debian 13 (Linux) |
| **Networking** | systemd-networkd, resolvectl, iproute2 (`ip`), tcpdump, ping |
| **Firewall** | nftables |
| **VPN Access** | WireGuard |
| **Remote Management** | OpenSSH |
| **Virtualization** | QEMU/KVM, libvirt (`libvirtd`) |
| **Linux Administration** | systemd, journalctl |
| **Storage** | NAS with custom Web UI, terminal/CLI administration |

## Network Architecture:

![Architecture Diagram](./images/Homelab_Network.jpg)
