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

## Network Architecture

The network is designed around a simple principle: **the VM infrastructure should remain isolated from the main household LAN, while selected services should still be accessible when needed.**

The ISP-provided router (`Sercomm H-500s`) does not provide native support for the subnetting and VLAN configuration I wanted. Instead, I use a dedicated virtual machine called **`VPN-gateway`** as the routing point between the physical LAN, the WireGuard network, and the private VM network.

The three networks are:

* **`192.168.0.0/24` — Main LAN:** The network managed by the ISP router. Consumer devices such as PCs, phones, laptops, consoles, and other household devices receive addresses here.
* **`10.0.0.0/24` — WireGuard network:** The private network used by WireGuard clients for remote access to the homelab and home network.
* **`10.0.100.0/26` — VM network:** A private network dedicated to the hypervisor and virtual machines. This network is not directly exposed to the ISP router or the main LAN.

### The VPN Gateway

The central component is the **`VPN-gateway`** VM. It has connectivity to all three networks:

| Network    |         Gateway IP | Purpose                            |
| ---------- | -----------------: | ---------------------------------- |
| Main LAN   | `192.168.0.200/24` | Entry point from the physical LAN  |
| WireGuard  |      `10.0.0.1/24` | Entry point for remote VPN clients |
| VM network |    `10.0.100.1/26` | Gateway for the virtual machines   |

This makes `VPN-gateway` the only component that directly connects the three networks.

For example, my workstation currently has the address `192.168.0.100`. From that machine, attempting to directly access a VM such as `10.0.100.3` does not work because the workstation has no route to the `10.0.100.0/26` network. The ISP router is also unaware of this network and therefore cannot route traffic to it.

This provides a degree of isolation even without an explicit firewall policy: **LAN devices cannot directly initiate connections to the VM network because there is no route to it.**

A dedicated firewall policy would still be a valuable addition, however, because routing-based isolation and firewall-based access control serve different purposes. Routing determines where traffic can go, while firewall rules can explicitly define which traffic is permitted between networks.

### Management Access

Management traffic is intentionally performed through the `VPN-gateway`.

For local administration, I first connect to:

```text
192.168.0.200
```

using SSH. Once connected to the `VPN-gateway`, I can access the VM network through its `10.0.100.1` interface:

```text
VPN-gateway
    │
    ├── 10.0.100.1
    │      ├── VM 10.0.100.2
    │      ├── NAS VM 10.0.100.3
    │      └── Physical server 10.0.100.62
    │
    └── ...
```

The same principle applies when I am outside the home network. I first connect to the WireGuard network, where the gateway is reachable at:

```text
10.0.0.1
```

From there, the gateway provides access to the VM network.

This means that the physical server does not need an address on the main LAN. Its management interface is instead located on the private VM network at:

```text
10.0.100.62/26
```

As a result, SSH management follows a deliberate path:

```text
Local:

192.168.0.100
      │
      ▼
192.168.0.200
 VPN-gateway
      │
      ▼
10.0.100.62
Physical server


Remote:

WireGuard client
      │
      ▼
10.0.0.1
 VPN-gateway
      │
      ▼
10.0.100.62
Physical server
```

### Service Access

Management access is not the only requirement. Some services running inside the isolated VM network need to be usable by devices on the main LAN or by remote WireGuard clients.

For example, the NAS is hosted on:

```text
10.0.100.3
```

and its web interface is listening on:

```text
10.0.100.3:8080
```

Because ordinary LAN devices cannot directly route to `10.0.100.3`, I expose only the required service through the `VPN-gateway`.

In this case, `socat` listens on port `80` on the gateway and forwards connections to the NAS:

```text
192.168.0.100
      │
      │ HTTP :80
      ▼
192.168.0.200:80
      │
      │ socat
      ▼
10.0.100.3:8080
      │
      ▼
     NAS
```

The same gateway can also expose the service to the WireGuard network:

```text
10.0.0.x
   │
   │ HTTP :80
   ▼
10.0.0.1:80
   │
   │ socat
   ▼
10.0.100.3:8080
   │
   ▼
  NAS
```

This approach allows me to keep the VM network isolated while selectively exposing individual services through the `VPN-gateway`.

Importantly, the VM itself is not placed directly on the main LAN. Instead, **the gateway acts as the controlled entry point for services that need to be accessible.**

This gives the network two distinct access mechanisms:

1. **Management access:** SSH into `VPN-gateway`, then access the private VM network from there.
2. **Service access:** Explicitly expose individual services through the gateway, without making the underlying VM network directly reachable from the LAN.

![Architecture Diagram](./images/Homelab_Network.jpg)

### Firewall Policy

The firewall is designed around a **default-deny policy**. The VM network (`10.0.100.0/26`) is treated as a protected network, and neither the main LAN nor WireGuard clients are given general access to it.

The `VPN-gateway` is the only component connecting the three networks:

- `192.168.0.0/24` — Main LAN
- `10.0.0.0/24` — WireGuard
- `10.0.100.0/26` — VM network

Access to services hosted on the VM network is provided through explicitly configured service ports on the `VPN-gateway`. Therefore, clients are granted access to **individual services rather than to the VM network itself**.

#### Network Policy

| Source | Destination | Policy | Purpose |
|---|---|---|---|
| LAN | WireGuard | **DROP** | LAN devices have no reason to access the VPN subnet |
| LAN | VM network | **DROP** | Prevent direct access to virtual machines |
| LAN | Gateway service ports | **ALLOW selectively** | Expose only explicitly required services |
| WireGuard | LAN | **DROP** | Prevent VPN clients from accessing the household LAN |
| WireGuard | VM network | **DROP** | Prevent general access to virtual machines |
| WireGuard | Gateway service ports | **ALLOW selectively** | Allow remote clients to access explicitly exposed services |
| VM network | LAN | **DROP** | Prevent VMs from reaching the household LAN |
| VM network | WireGuard | **DROP** | Prevent VMs from initiating connections into the VPN network |
| VM network | Internet | **DROP / unavailable** | VMs have no Internet path |
| Established/Related traffic | Corresponding connection | **ALLOW** | Permit responses to explicitly established connections |

#### Service Exposure

Services hosted on the VM network are exposed through the `VPN-gateway` rather than by making the VM network directly reachable.

For example, if the NAS is hosted at:

text
10.0.100.3:8080


## Running Services:

As of now there are only two virtual machines running on the hypervisor (without counting the VPN-gateway vm itself). Here's an explanation of the services that will run
on them and potential future additions:

### Currently Running:

· vm2 (jVM): This VM is dedicated to running pipelines that help on some daily tasks. For example, I recently implemented a system that scrapes data from different sources
to make a unified calendar system, since I needed to check multiple different sites to gather this information. This machines also helps synchronize all my devices to access this
data more efficiently. Any similar pipelines that automate my daily tasks run on this pipeline.

· vm3 (NAS-vm): This VM is dedicated to running my NAS ecosystem. There was the constraint of a necessary webUI so my family could use it without terminal knowledge. At first I made
my own PHP + js custom webapp, which worked really well for a while but was not 100% reliable on all devices, so I decided to switch to a proven open source solution called "NextCloud".
With this service, non-technical users can lean on the webUI to manage their storage while I can efficiently use the terminal to swiftly transfer data. This VM is also where the backup 
efforts are mainly concentrated.

### Future Candidates:

· Self-Hosted DNS: A self hosted DNS is a good addition since it would allow for both "network-wide" (in terms of my private network, not the default LAN) setup of DoH (DNS over HTTPS) and
local domains like "home-nas.local" to remove the need to access services via http://{VPN-gateway_IP}:{service_port}.

· Monitoring system: Even a basic monitoring system would be a pretty decent addition to the project. Right now there are plenty of resources available since the hardware for the project is
quite decent and the threat model is quite small, but in the future resource & security monitoring would likely prove useful, specially as notifications to realize potential issues soon.

· Honey Pot Labs: Establishing a whole different subnet with a very strong firewall policy and VLANing (Layer 2 segmentation) would be interesting.

## Backup Strategy
At the moment, backups are focused on the NAS, as it contains the only data in my homelab that would be particularly costly to lose. A broader backup strategy would be preferable in the future, but I chose to start with the system where data loss would have the greatest impact.

The backup strategy is split into two parts: application metadata and user files. This separation allows each type of data to be backed up according to its recovery requirements.

### NAS MySQL Database Backup
The NAS runs my own Dockerized web UI, with a MySQL database acting as a central component of the application. The database contains user and file metadata, allowing the application to associate files with their owners and reconstruct the filesystem structure presented by the frontend.

Losing the database would not necessarily mean losing the underlying files, but it would make recovery significantly more difficult. Reconstructing the NAS application's state manually would require rebuilding relationships between users, files, and metadata. For this reason, the database is treated as critical application state and is backed up separately. The MySQL database backup pipeline is structured as follows:

![SQL backups diagram](./images/SQL_backups_diagram.jpg)

### NAS Files Backup
The actual NAS files are backed up using BorgBackup. Rather than maintaining independent full copies for every backup point, Borg stores data incrementally using content-defined chunking and deduplication.

This is particularly useful for the NAS because the dataset is currently around 30 GB, and retaining multiple historical versions as complete copies would scale linearly with the retention period. With Borg, unchanged data is reused between backup versions, while only new or modified chunks need to consume additional storage.

The result is a progressive backup history rather than a single snapshot. I can retain multiple points in time and restore the NAS files to a previous state when necessary. This provides protection not only against hardware failure, but also against accidental deletion or unwanted modifications.

The approach is therefore based on two complementary goals:

· Recoverability: maintain historical versions so that files can be restored to a known-good state.

· Storage efficiency: use deduplication and incremental storage to make retaining multiple versions practical.

This is currently a single-system backup strategy rather than a complete disaster-recovery solution. In particular, extending the backups to additional physical or off-site storage would improve resilience against failure of the NAS and its local backup destination. The NAS data backup pipeline is structured as follows:

![SQL backups diagram](./images/NAS_data_backups_diagram.jpg)

## Threat Model:

| Threat | Mitigation | Residual risk |
|---|---|---|
| Internet scanning | No direct VM exposure, WireGuard | Gateway/router still exposed |
| Compromised LAN device | VM network has no direct LAN route | Gateway compromise could bridge networks |
| Compromised VM | Network segmentation + firewall | Gateway remains a potential pivot |
| Accidental deletion | Backups/snapshots | Deletion may propagate to poorly designed backups |
| Hardware failure | Backup strategy | Single-server architecture remains a SPOF |
| Credential compromise | SSH keys / VPN keys | Compromised credentials can bypass |

From this brief analysis we can observer that the main point of failure of this architecture in terms of unauthorized entry and exfiltration of data is the VPN-gateway VM.
To address this, a strictly designed firewall policy is essential, restricting how data can flow between the different parts of the network.

Apart from that, another crucial requirement was to establish an efficient backup system to protect against accidental deletions and hardware failure.


