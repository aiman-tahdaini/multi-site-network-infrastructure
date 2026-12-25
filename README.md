# Multi-Site Enterprise Network Infrastructure

A multi-site enterprise network designed and simulated using **Cisco Packet Tracer**, connecting three locations: Agadir (Headquarters), Casablanca, and Marrakech.

## Project Overview

This project demonstrates the design, configuration, and testing of a secure and scalable enterprise network infrastructure.

The network follows a **Hub-and-Spoke WAN topology**, with Agadir acting as the central site and Casablanca and Marrakech as remote branches.

## Network Topology

![Network Topology](01-Topology.png)

### Network Devices

- 3 Cisco 2911 Routers
- 3 Cisco 2960 Switches
- 9 End-user PCs
- 1 Central Server
- 1 Network Printer

## Technologies Implemented

| Technology | Description |
|---|---|
| VLANs | Network segmentation by department |
| 802.1Q Trunking | VLAN communication between switches and routers |
| Router-on-a-Stick | Inter-VLAN routing |
| DHCP | Automatic IP address assignment |
| OSPF | Dynamic routing between the three sites |
| ACL | Traffic filtering and access control |
| SSH v2 | Secure remote router administration |
| Port Security | Switch port protection using sticky MAC addresses |
| DNS | Local domain name resolution |
| HTTP | Internal web server |
| SNMP | Network monitoring |

## IP Addressing Plan

### Agadir — Headquarters

| VLAN | Department | Network |
|---|---|---|
| 10 | Administration / Finance | 192.168.10.0/24 |
| 20 | Human Resources | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | Servers | 192.168.40.0/24 |

### Casablanca — Branch

| VLAN | Department | Network |
|---|---|---|
| 110 | Administration | 192.168.110.0/24 |
| 120 | Sales | 192.168.120.0/24 |
| 130 | IT | 192.168.130.0/24 |

### Marrakech — Branch

| VLAN | Department | Network |
|---|---|---|
| 210 | Administration | 192.168.210.0/24 |
| 220 | Sales | 192.168.220.0/24 |
| 230 | IT | 192.168.230.0/24 |

### WAN Connections

- Agadir ↔ Casablanca: `10.0.0.0/30`
- Agadir ↔ Marrakech: `10.0.0.4/30`

## Security Implementation

- Extended ACL restricting communication from the HR VLAN to the IT VLAN at Agadir.
- SSH version 2 for secure remote administration.
- Port Security with sticky MAC address learning and shutdown violation mode.
- SNMP read-only community for network monitoring.

## Server Services

The central server at `192.168.40.10` provides:

- DNS: `www.atlastech.local`
- HTTP: Internal web service.

The network printer uses the static IP address `192.168.40.20`.

## Testing and Verification

The following tests were performed:

- Inter-VLAN connectivity.
- DHCP address assignment.
- Inter-site connectivity.
- OSPF neighbor establishment and routing table verification.
- ACL traffic filtering.
- SSH remote access.
- Port Security verification.
- DNS resolution and HTTP access.
- SNMP GET requests (`sysName` and `ifNumber`).

## Project Screenshots

### 1. Complete Network Topology
![Topology](01-Topology.png)

### 2. OSPF Routing
![OSPF Routing](02-OSPF-Routing.png)

### 3. DHCP Configuration
![DHCP](03-DHCP-Configuration.png)

### 4. ACL Security Test
![ACL](04-ACL-Security-Test.png)

### 5. SSH Secure Access
![SSH](05-SSH-Secure-Access.png)

### 6. SNMP Monitoring
![SNMP](06-SNMP-Monitoring.png)

## Project Files

- `projet1.pkt` — Cisco Packet Tracer project file.
- `Documentation_Reseau_Multi_Sites_Final.pdf` — Technical documentation.
- PNG files — Configuration and testing screenshots.

## How to Use

1. Download the `.pkt` file.
2. Open it using Cisco Packet Tracer.
3. Explore the network topology and device configurations.
4. Review the technical documentation for implementation details.

## Author

**Aiman Tahdaini**

Computer Engineering Student — Cybersecurity

GitHub: https://github.com/aiman-tahdaini

---

*Educational networking project developed and simulated using Cisco Packet Tracer.*
