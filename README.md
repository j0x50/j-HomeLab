# j-HomeLab

My take on self-hosting, with detailed documentation of the services, architecture, reliability considerations, and challenges encountered along the way.

## Motivation / Goals

The modern technology ecosystem is increasingly built around centralized architectures, where end users generate and entrust large amounts of data to external service providers. While this centralization can provide a high level of convenience and quality of service, it also means that users have less direct control over where their data is stored and how it is managed.

Self-hosting provides an alternative by allowing the user to retain greater control over their own data and infrastructure.

This idea had been interesting to me for a long time, particularly because of my interest in information security, digital privacy, and cybersecurity in general. A few months ago, we also started running out of local storage on several household devices. This provided the practical motivation to build a home server capable of running the services I rely on on a daily basis, while simultaneously using the project as an opportunity to learn how Linux servers and infrastructure are configured from the ground up.

The main objectives were:

- **Reliability:** The server should be able to operate for most of the day without interruptions while maintaining an acceptable quality of service.
- **Lightweight operation:** The system should use resources efficiently and avoid unnecessary services or overhead.
- **Backups & data integrity:** Data stored on the server should be protected against accidental deletion, corruption, and hardware failure through reliable backup mechanisms.

With these objectives in mind, this is my take on self-hosting.

## Hardware

| Component | Specification |
|---|---|
| **Motherboard** | Asrock A320M DGS |
| **CPU** | AMD Ryzen 5 2600 |
| **GPU** | None |
| **RAM** | HyperX 8GB DDR4 2400MHz |
| **Storage** | WD 3TB HDD |

> **Note:** Most of these components were reused from older hardware that I previously had available from my main PC.

## Configuration

### Why Debian?

For the operating system, I chose the latest stable Debian 13 (Trixie) netinst release available at the time of installation.

Debian was a natural choice for this project because it is generally low-maintenance and provides a relatively minimal base system. The netinst image also makes it possible to install only the components and services required for the server, which helps keep the system lightweight.

Additionally, both my main PC and laptop already run Debian, so I am familiar with the ecosystem and its administration tools.

### Basic Setup

The server was installed using a minimal Debian configuration. Networking was configured with `systemd-networkd`, and OpenSSH was enabled because the server is headless and SSH is my primary method of administration.

The following tools, technologies, and subsystems are used throughout the architecture:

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

The network is designed around a simple principle:

> **The VM infrastructure should remain isolated from the main household LAN, while selected services should remain accessible when required.**

The ISP-provided router (`Sercomm H-500s`) does not provide the subnetting and VLAN capabilities I wanted for this project. Instead of relying on the router to provide segmentation, the homelab uses a dedicated virtual machine called **`VPN-gateway`** as the central connectivity point between the physical LAN, the WireGuard network, and the private VM network.

The three networks are:

- **`192.168.0.0/24` — Main LAN:** The network managed by the ISP router. Consumer devices such as PCs, phones, laptops, consoles, and other household devices receive addresses here.
- **`10.0.0.0/24` — WireGuard network:** The private network used by WireGuard clients for both remote access to the network and local administration through the encrypted tunnel.
- **`10.0.100.0/26` — VM network:** A private network dedicated to the hypervisor and virtual machines. This network is not directly exposed to the ISP router or the main LAN.

### The VPN Gateway

The central component is the **`VPN-gateway`** VM. It has an interface on each of the three networks:

| Network | Gateway IP | Purpose |
|---|---:|---|
| Main LAN | `192.168.0.200/24` | Entry point from the physical LAN facing services |
| WireGuard | `10.0.0.1/24` | Entry point for remote VPN clients and local administration |
| VM network | `10.0.100.1/26` | Connectivity to the virtual machines |

This makes `VPN-gateway` the only component that is directly connected to all three networks.

Importantly, the gateway is **not used as an IP router between these networks**. IP forwarding is not required for the architecture. Instead, access to the private VM network is either performed directly from the gateway itself, for management purposes, or through explicitly configured application-level proxies such as `socat`.

For example, my workstation currently has the address `192.168.0.100`. From that machine, attempting to directly access a VM such as `10.0.100.3` does not work because the workstation has no route to the `10.0.100.0/26` network. The ISP router is also unaware of this network and therefore cannot route traffic to it.

This provides a degree of isolation even without relying exclusively on firewall rules: **LAN devices cannot directly initiate connections to the VM network because there is no route to it.**

However, routing-based isolation and firewall-based access control serve different purposes. The lack of a route prevents traffic from reaching the VM network through normal IP routing, while firewall rules explicitly control which connections the `VPN-gateway` itself will accept. The latter is particularly important because the gateway is directly connected to all three networks.

### Management Access

WireGuard is used for management access even when the client is connected to the home LAN. Management access is intentionally centralized through the `VPN-gateway`. Regardless of whether I am connected to the home network or accessing the homelab remotely, I use the gateway's WireGuard address, `10.0.0.1`, as the entry point for administration.

For local administration, I first establish a connection with my WireGuard VPN tunnel and ssh into the gateway:

```
ssh 10.0.0.1
```

Once connected to the `VPN-gateway`, I can directly access the VM network through its `10.0.100.1` interface:

```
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

```
10.0.0.1
```

From there, I can connect to the `VPN-gateway` and use it as the management point for the private VM network.

This means that the physical server does not need an address on the main LAN. Its management interface is instead located on the private VM network at:

```
10.0.100.62/26
```

As a result, SSH management follows a deliberate path:

```
Local:

10.0.0.10
Local PC wg0
      │
      ▼
10.0.0.1
 VPN-gateway
      │
      ▼
10.0.100.0/26
Any IP on VMnet


Remote:

10.0.0.11
Remote Laptop wg0
      │
      ▼
10.0.0.1
 VPN-gateway
      │
      ▼
10.0.100.0/26
Any IP on VMnet
```

### Service Access

Management access is not the only requirement. Some services running inside the isolated VM network need to be accessible from devices on the main LAN or from remote WireGuard clients.

For example, the NAS is hosted at:

```
10.0.100.3
```

and its web interface is listening on:

```
10.0.100.3:8080
```

Because ordinary LAN devices cannot directly route to `10.0.100.3`, I expose only the required service through the `VPN-gateway`.

In this case, `socat` listens on port `80` on the gateway and relays connections to the NAS:

```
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

```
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

This approach allows the VM network to remain isolated while selectively exposing individual services through the `VPN-gateway`.

Importantly, the VM itself is not placed directly on the main LAN. Instead, **the gateway acts as the controlled entry point for services that need to be accessible.**

This results in two distinct access mechanisms:

1. **Management access:** SSH into `VPN-gateway`, then access the private VM network from the gateway itself.
2. **Service access:** Explicitly expose individual services through the gateway using application-level relays, without making the underlying VM network directly reachable from the LAN.

![Architecture Diagram](./images/Homelab_Network.jpg)

### Firewall Policy

The firewall follows a **default-deny policy**. The VM network (`10.0.100.0/26`) is treated as a protected network, and neither the main LAN nor WireGuard clients are given general access to it.

Clients on the LAN or WireGuard network access services hosted in the VM network through `socat` processes running on the `VPN-gateway`. Each `socat` instance exposes a specific service port on the gateway and relays connections to the corresponding service in the VM network.

This means that clients are granted access to **individual services rather than to the VM network itself**.

The `VPN-gateway` is the only component connected to all three networks:

- `192.168.0.0/24` — Main LAN
- `10.0.0.0/24` — WireGuard
- `10.0.100.0/26` — VM network

#### Network Policy

IP forwarding is not used. The following table describes the **input policy of the VPN gateway**:

| Source | Gateway destination | Policy |
|---|---|---|
| LAN | LAN `192.168.0.200` | ACCEPT — permitted services (socat) |
| LAN | WireGuard `10.0.0.1` | DROP |
| LAN | VMnet `10.0.100.1` | DROP |
| VMnet | LAN `192.168.0.200` | DROP |
| VMnet | WireGuard `10.0.0.1` | DROP |
| VMnet | VMnet `10.0.100.1` | DROP |
| WireGuard | LAN `192.168.0.200` | DROP |
| WireGuard | WireGuard `10.0.0.1` | ACCEPT — permitted services |
| WireGuard | VMnet `10.0.100.1` | DROP |

The purpose of these rules is to control access to services running **on the gateway itself**. They do not represent forwarding rules between the three networks.

#### Service Exposure

Services hosted on the VM network are exposed through the `VPN-gateway` rather than by making the VM network directly reachable.

For example, if a NAS is hosted at `10.0.100.3:8080`, a `socat` listener can be configured on the VPN gateway to expose that service on a specific gateway address and port:

```
LAN client
    │
    │ 192.168.0.200:80
    ▼
VPN-gateway
    │
    │ socat
    ▼
10.0.100.3:8080
```

The same service can be exposed on `10.0.0.1:<port>` for WireGuard clients when required.

This keeps the firewall policy focused on connections to the gateway while `socat` determines which individual services are actually exposed.

## Running Services

At the moment, there are two virtual machines running on the hypervisor, excluding the `VPN-gateway` VM itself. The following describes their current purpose as well as some potential future additions.

### Currently Running

- **vm2 (`jVM`):** This VM is dedicated to running pipelines that automate some of my daily tasks. For example, I recently implemented a system that scrapes data from different sources and combines it into a unified calendar, since I previously had to check multiple websites to gather this information. This machine also helps synchronize the resulting data across my devices. Similar automation pipelines can be hosted here as they are developed.

- **vm3 (`NAS-vm`):** This VM is dedicated to the NAS ecosystem. One requirement was to provide a web UI so that family members could use the system without requiring terminal knowledge. Initially, I developed my own PHP + JavaScript web application for this purpose. While it worked well for a period of time, it was not completely reliable across all devices, so I eventually switched to a more established open-source solution, Nextcloud. This provides a web interface for non-technical users while still allowing me to efficiently manage and transfer data through the terminal. This VM is also where most of the current backup efforts are concentrated.

### Future Candidates

- **Self-Hosted DNS:** A self-hosted DNS service would allow me to implement private DNS for the homelab and potentially provide network-wide DNS-over-HTTPS (DoH) configuration within the private network. It would also allow local names such as `home-nas.local`, removing the need to access services through URLs such as `http://{VPN-gateway_IP}:{service_port}`.

- **Monitoring system:** Even a basic monitoring system would be a useful addition to the project. The current hardware provides enough resources for additional services, and the current threat model is relatively small, but resource and security monitoring would become increasingly useful as the infrastructure grows. Notifications would also make it possible to identify potential problems earlier.

- **Honey Pot Labs:** Establishing a completely separate subnet with a strict firewall policy and VLAN-based Layer 2 segmentation would provide an interesting environment for experimenting with honeypots and network security.

## Backup Strategy

At the moment, backups are primarily focused on the NAS because it contains the data in the homelab that would be particularly costly to lose. A broader backup strategy would be preferable in the future, but I chose to begin with the system where data loss would have the greatest impact.

The backup strategy is divided into two main categories: **application metadata** and **user files**. Separating these allows each type of data to be backed up according to its recovery requirements.

### NAS MySQL Database Backup

The NAS runs my own Dockerized web UI, with a MySQL database acting as a central component of the application. The database contains user and file metadata, allowing the application to associate files with their owners and reconstruct the filesystem structure presented by the frontend.

Losing the database would not necessarily mean losing the underlying files, but it would make recovery significantly more difficult. Reconstructing the application's state manually would require rebuilding the relationships between users, files, and associated metadata.

For this reason, the database is treated as critical application state and is backed up separately.

The MySQL database backup pipeline is structured as follows:

![SQL backups diagram](./images/SQL_backups_diagram.jpg)

### NAS Files Backup

The actual NAS files are backed up using BorgBackup. Rather than maintaining an independent full copy for every backup point, Borg uses content-defined chunking and deduplication to avoid storing unchanged data repeatedly.

This is particularly useful for the NAS because the dataset is currently around 30 GB. Maintaining multiple historical versions as complete copies would cause storage requirements to grow linearly with the number of retained backups. With Borg, unchanged data can be reused between backup versions, while only new or modified chunks require additional storage.

The result is a progressive backup history rather than a collection of independent full snapshots. Multiple points in time can be retained, allowing the NAS files to be restored to a previous state when necessary.

This provides protection against hardware failure as well as accidental deletion and unwanted modifications.

The approach therefore focuses on two complementary goals:

- **Recoverability:** Maintain historical versions so that files can be restored to a known-good state.
- **Storage efficiency:** Use deduplication and incremental storage to make retaining multiple versions practical.

This is currently a single-system backup strategy rather than a complete disaster-recovery solution. In particular, extending the backups to additional physical or off-site storage would improve resilience against failure affecting the NAS and its local backup destination.

The NAS data backup pipeline is structured as follows:

![NAS data backups diagram](./images/NAS_data_backups_diagram.jpg)

## Threat Model

| Threat | Mitigation | Residual risk |
|---|---|---|
| Internet scanning | No direct VM exposure, WireGuard | Gateway/router still exposed |
| Compromised LAN device | VM network has no direct LAN route | Gateway compromise could bridge networks |
| Compromised VM | Network segmentation + firewall | Gateway remains a potential pivot |
| Accidental deletion | Backups/snapshots | Deletion may propagate to poorly designed backups |
| Hardware failure | Backup strategy | Single-server architecture remains a SPOF |
| Credential compromise | SSH keys / VPN keys | Compromised credentials can bypass |

This analysis identifies the `VPN-gateway` as a particularly important security boundary. Because it has interfaces on all three networks, a compromise of the gateway could potentially provide an attacker with access to otherwise isolated parts of the infrastructure.

For this reason, a strictly designed firewall policy is an important part of the architecture. The firewall limits which connections the gateway itself will accept, while the absence of IP forwarding prevents it from acting as a general-purpose router between the three networks.

The backup architecture addresses a different category of risk. While network segmentation helps reduce the impact of unauthorized access, it does not protect against accidental deletion or hardware failure. Reliable backups are therefore necessary to preserve the data independently of the availability of the primary system.

Together, these mechanisms form the two main security and reliability principles of the homelab:

1. **Network isolation and controlled service exposure** to limit unnecessary connectivity.
2. **Independent backup and recovery mechanisms** to reduce the impact of data loss.
