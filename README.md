# Enterprise Network Hardening & Traffic Control Infrastructure

<p align="center">
  <strong>A secure, segmented multi-zone enterprise network architecture built in Cisco Packet Tracer.</strong><br />
  Designed to demonstrate resilient routing, departmental VLAN isolation, least-privilege Extended ACL traffic control, and SSH management hardening.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-1ba0d7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer" />
  <img src="https://img.shields.io/badge/Routing-Multi--Area%20OSPF-7c3aed?style=for-the-badge" alt="Multi-Area OSPF" />
  <img src="https://img.shields.io/badge/Segmentation-VLAN%20%2B%20DHCP-059669?style=for-the-badge" alt="VLAN and DHCP" />
  <img src="https://img.shields.io/badge/Security-Extended%20ACLs-dc2626?style=for-the-badge" alt="Extended ACLs" />
  <img src="https://img.shields.io/badge/Management-SSH%20v2%20Hardening-0284c7?style=for-the-badge" alt="SSH Hardening" />
</p>

<p align="center">
  <a href="https://0xsabry.github.io/enterprise-network-hardening-traffic-control/"><strong>🌐 Live Interactive Web Report</strong></a> ·
  <a href="docs/Medium_Writeup_Enterprise_Network.md"><strong>📝 Medium Technical Writeup</strong></a> ·
  <a href="enterprise-network-hardening.pkt"><strong>📦 Download Packet Tracer (.pkt)</strong></a>
</p>

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#security-architecture">Architecture</a> ·
  <a href="#vlan--addressing">VLANs</a> ·
  <a href="#ospf-routing">OSPF</a> ·
  <a href="#extended-acl-filtering">ACL Policy</a> ·
  <a href="#validation">Validation</a>
</p>

> [!NOTE]
> This infrastructure model was designed and validated in Cisco Packet Tracer as part of an ITI Cybersecurity Internship network engineering portfolio. It demonstrates enterprise-grade defense-in-depth across Layers 2, 3, and 7.

---

## Project Overview

This repository documents a complete enterprise network architecture designed around **zero-trust departmental segmentation, controlled dynamic routing, and defensive access policies**. 

Built by **Mohamed Sabry**, the architecture protects critical server infrastructure while ensuring reliable inter-departmental communication and secure administrative management.

<p align="center">
  <img src="assets/enterprise-network-topology.png" alt="Cisco Packet Tracer Enterprise Network Topology" width="100%" />
</p>

<p align="center"><em>Figure 1: Packet Tracer topology featuring core routing, departmental VLAN zones, access switches, and protected server infrastructure.</em></p>

---

## Technical Deliverables

| Architecture Layer | Implementation Details |
| --- | --- |
| **Layer 2/3 Segmentation** | Dedicated VLANs for Management (VLAN 10), Staff (VLAN 20), Guest (VLAN 30), and Servers (VLAN 40). |
| **Dynamic IP Allocation** | Cisco IOS DHCP server pools provision host IPs, subnet masks, default gateways, and DNS settings. |
| **Enterprise Routing** | Multi-Area OSPF (Area 0 Backbone & Area 1 Branch) guarantees low-latency, scalable routing convergence. |
| **Traffic Filtering** | Extended Access Control Lists (ACLs) enforce least-privilege traffic flow into sensitive server zones. |
| **Management Hardening** | Insecure Telnet disabled (`transport input ssh`); VTY lines restricted to RSA-encrypted SSH v2 with local AAA authentication. |
| **Verification & Auditing** | Comprehensive Packet Tracer simulation auditing verifying permitted vs blocked traffic paths. |

---

## VLAN & Subnet Design

| VLAN ID | Network Zone | Subnet | Gateway | DHCP Status |
| --- | --- | --- | --- | --- |
| **VLAN 10** | Corporate Management | `192.168.10.0/24` | `192.168.10.1` | Cisco IOS DHCP Pool |
| **VLAN 20** | Wired Staff (HR/Finance) | `192.168.20.0/24` | `192.168.20.1` | Cisco IOS DHCP Pool |
| **VLAN 30** | Wireless / Guest Network | `192.168.30.0/24` | `192.168.30.1` | Cisco IOS DHCP Pool |
| **VLAN 40** | Critical Server DMZ | `10.0.40.0/24` | `10.0.40.1` | Static Server IPs |

---

## Extended ACL Traffic Filtering

Extended ACLs applied close to access interfaces control inter-VLAN flows:

- **Management Access:** Permitted SSH (`TCP/22`) and HTTPS (`TCP/443`) to all routers and servers.
- **Staff Access:** Permitted Web (`TCP/80`, `TCP/443`) access to servers; management access denied.
- **Wireless / Guest Isolation:** Denied all IP traffic to internal server subnets (`10.0.40.0/24`).

```cisco
ip access-list extended SECURE_SERVER_POLICY
 permit tcp 192.168.10.0 0.0.0.255 10.0.40.0 0.0.0.255 eq 22
 permit tcp 192.168.20.0 0.0.0.255 10.0.40.0 0.0.0.255 eq 80
 deny ip 192.168.30.0 0.0.0.255 10.0.40.0 0.0.0.255
 permit ip any any
```

---

## Audit & Verification Matrix

| Test Scenario | Source Host | Target Resource | Protocol | Result | Status |
| --- | --- | --- | --- | --- | --- |
| Management ICMP Reachability | Admin PC (VLAN 10) | Core Router (`10.0.0.1`) | Ping | Allowed | **PASSED** |
| Encrypted SSH VTY Access | Admin PC (VLAN 10) | Switch (`192.168.10.2`) | TCP/22 | Allowed | **PASSED** |
| Staff Web Access | Staff PC (VLAN 20) | Web Server (`10.0.40.10`) | TCP/80 | Allowed | **PASSED** |
| Guest Server Isolation | Guest Laptop (VLAN 30) | Database (`10.0.40.20`) | All IP | Denied (ACL) | **BLOCKED (PASSED)** |
| Unauthorized VTY Access | Staff PC (VLAN 20) | Core Router VTY | TCP/22 | Denied (ACL) | **BLOCKED (PASSED)** |

---

## Getting Started

1. Download and install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer).
2. Clone this repository:
   ```bash
   git clone https://github.com/0xsabry/enterprise-network-hardening-traffic-control.git
   ```
3. Open [`enterprise-network-hardening.pkt`](enterprise-network-hardening.pkt) in Cisco Packet Tracer.
4. Review the topology, VLAN interfaces, OSPF neighbor adjacencies, and ACL placement.
5. Use Packet Tracer Simulation Mode to run the audit tests above.

---

## Author

**Mohamed Sabry** · Network Security · Cybersecurity<br>
GitHub: [@0xsabry](https://github.com/0xsabry)

---

<p align="center">Built with Cisco Packet Tracer · ITI Cybersecurity Internship Portfolio · July 2026</p>
