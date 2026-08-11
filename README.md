# Enterprise Network Hardening & Traffic Control Infrastructure

<p align="center">
  <strong>A secure, segmented multi-zone enterprise network built in Cisco Packet Tracer.</strong><br />
  Designed to demonstrate resilient routing, least-privilege traffic control, and hardened network administration.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-1ba0d7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer" />
  <img src="https://img.shields.io/badge/Routing-Multi--Area%20OSPF-7c3aed?style=for-the-badge" alt="Multi-Area OSPF" />
  <img src="https://img.shields.io/badge/Segmentation-VLAN%20%2B%20DHCP-059669?style=for-the-badge" alt="VLAN and DHCP" />
  <img src="https://img.shields.io/badge/Security-Extended%20ACLs-dc2626?style=for-the-badge" alt="Extended ACLs" />
</p>

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#security-architecture">Security Architecture</a> ·
  <a href="#technical-deliverables">Deliverables</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

---

## Project Overview

This project models an enterprise network designed around **segmentation, controlled routing, and defensive access policy**. It was built in Cisco Packet Tracer as part of an ITI cybersecurity internship portfolio and focuses on protecting critical infrastructure while maintaining reliable communication between approved network zones.

The design applies defense-in-depth at Layers 2 and 3: VLAN boundaries isolate departments, DHCP supports scalable address assignment, multi-area OSPF provides efficient internal routing, and extended ACLs enforce which flows are allowed to reach sensitive resources. The complete topology and its configuration are available in the included Cisco Packet Tracer file.

<p align="center">
  <img src="assets/enterprise-network-topology.png" alt="Cisco Packet Tracer enterprise topology with segmented wired and wireless VLAN zones, routers, switches, servers, and OSPF routing" width="100%" />
</p>

<p align="center"><em>Packet Tracer topology: segmented wired and wireless zones, core routing, access switching, and protected server infrastructure.</em></p>

## Security Architecture

```text
                         ┌───────────────────────────┐
                         │  Core / Routing Layer      │
                         │  Multi-area OSPF           │
                         └───────┬───────────┬───────┘
                                 │           │
                ┌────────────────┘           └────────────────┐
                │                                               │
     ┌──────────▼──────────┐                         ┌──────────▼──────────┐
     │ Department VLANs    │                         │ Critical Services   │
     │ • Isolated zones    │──── Extended ACLs ────▶ │ • Restricted access │
     │ • DHCP allocation   │                         │ • Protected servers │
     └──────────┬──────────┘                         └─────────────────────┘
                │
     ┌──────────▼──────────┐
     │ Management Network  │
     │ • SSH-only access   │
     │ • Authorized hosts  │
     └─────────────────────┘
```

## Technical Deliverables

| Area | Implementation |
| --- | --- |
| **Layer 2/3 segmentation** | Multi-VLAN topology separates corporate departments and creates clear traffic boundaries. |
| **Dynamic IP addressing** | DHCP pools support scalable endpoint onboarding within the appropriate VLANs. |
| **Enterprise routing** | Multi-area OSPF is configured to provide reliable, low-latency inter-network communication. |
| **Traffic control** | Extended ACLs enforce a granular allow/deny policy for traffic approaching critical zones. |
| **Secure management plane** | VTY lines are hardened for encrypted SSH administration and restricted to approved management hosts. |
| **Defensive validation** | Ping, SSH, and HTTP simulations verify both permitted paths and denied paths. |

## Key Security Controls

### Network segmentation

- Separates departmental traffic using VLANs.
- Limits unnecessary east-west communication between zones.
- Uses DHCP to assign hosts addresses in the correct logical network.

### Routing resilience

- Uses multi-area OSPF to structure enterprise routing domains.
- Supports efficient route propagation between approved network segments.
- Maintains the network paths required for legitimate business services.

### ACL policy enforcement

- Permits approved wired management traffic where required.
- Restricts unauthorized wireless VLAN traffic from reaching critical server zones.
- Applies explicit traffic policy to reduce the available attack surface.

### Device and management hardening

- Uses encrypted SSH for administrative access rather than insecure remote-management methods.
- Restricts VTY access to designated administrative hosts.
- Protects the management plane from unauthorized access attempts.

## Validation

The infrastructure was audited through traffic-filtering simulations to validate the intended policy outcome:

| Test | Expected result | Security objective |
| --- | --- | --- |
| Ping between approved zones | Allowed | Confirm required reachability. |
| SSH from an approved management host | Allowed | Confirm secure device administration. |
| HTTP to approved services | Allowed where policy permits | Confirm business-service availability. |
| Wireless VLAN traffic toward critical servers | Denied | Confirm ACL enforcement and server-zone isolation. |
| Unauthorized management-plane access | Denied | Confirm VTY and SSH restrictions. |

## Skills Demonstrated

`Cisco Packet Tracer` · `VLAN Segmentation` · `DHCP` · `Multi-Area OSPF` · `Extended ACLs` · `SSH Hardening` · `Network Security` · `Traffic Analysis`

## Getting Started

1. Install a current version of [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer).
2. Clone this repository:

   ```bash
   git clone https://github.com/0xsabry/enterprise-network-hardening-traffic-control.git
   ```

3. Open [`enterprise-network-hardening.pkt`](enterprise-network-hardening.pkt) in Cisco Packet Tracer.
4. Review the topology, VLAN segmentation, OSPF areas, ACL placement, and secure management configuration.
5. Use Packet Tracer simulation mode to repeat the validation tests described above.

## Repository Structure

```text
.
├── enterprise-network-hardening.pkt      # Cisco Packet Tracer topology and configuration
├── assets/
│   └── enterprise-network-topology.png   # Packet Tracer topology preview
├── README.md                             # Project documentation
├── .gitattributes                        # Binary asset handling
└── .gitignore                            # Local workspace exclusions
```

## Scope & Responsible Use

This repository is an educational network-security portfolio project. The configuration and validation techniques are intended for authorized lab environments and systems you own or are explicitly permitted to administer.

## Author

**Mohamed Sabry** · Network Security · Cybersecurity<br>
GitHub: [@0xsabry](https://github.com/0xsabry)

---

<p align="center">Built with Cisco Packet Tracer · ITI Cybersecurity Internship Portfolio · July 2026</p>
