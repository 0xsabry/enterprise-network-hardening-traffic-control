# Designing a Secure Multi-Zone Enterprise Network: Segmentation, OSPF, and Extended ACLs in Cisco Packet Tracer

> **Author:** Mohamed Sabry  
> **Platform:** Cisco Packet Tracer (`.pkt`)  
> **Focus:** Network Security Architecture, Multi-Area OSPF, Extended ACLs, SSH Hardening  
> **Repository:** [https://github.com/0xsabry/enterprise-network-hardening-traffic-control](https://github.com/0xsabry/enterprise-network-hardening-traffic-control)  
> **Live Web Report:** [https://0xsabry.github.io/enterprise-network-hardening-traffic-control/](https://0xsabry.github.io/enterprise-network-hardening-traffic-control/)

---

![Enterprise Network Topology](https://raw.githubusercontent.com/0xsabry/enterprise-network-hardening-traffic-control/main/assets/enterprise-network-topology.png)

## Introduction

Modern enterprise networks face a dual challenge: they must provide seamless, low-latency communication across distributed departments while rigorously enforcing **zero-trust boundaries** to prevent lateral threat movement. 

As part of my ITI Cybersecurity Internship portfolio, I designed and implemented an **Enterprise Network Hardening & Traffic Control Infrastructure** in Cisco Packet Tracer. This project models a resilient, multi-zone network architecture applying defense-in-depth across Layers 2, 3, and 7.

In this writeup, I’ll walk through how I structured departmental **VLAN segmentation**, deployed **Multi-Area OSPF dynamic routing**, enforced least-privilege traffic filtering using **Extended ACLs**, and hardened the **Cisco device management plane**.

---

## 1. Security Architecture & Network Design

The network is divided into distinct security zones to isolate departmental broadcast domains and prevent unauthenticated lateral traversal:

```text
                         ┌───────────────────────────┐
                         │   Core Backbone (OSPF 0)  │
                         │   10.0.0.0/30 Transit     │
                         └───────┬───────────┬───────┘
                                 │           │
                 ┌───────────────┘           └───────────────┐
                 │                                           │
      ┌──────────▼──────────┐                     ┌──────────▼──────────┐
      │ Department VLANs    │                     │ Critical Server DMZ │
      │ • VLAN 10 (MGT)     │── Extended ACLs ──▶ │ • Web / DNS / DB    │
      │ • VLAN 20 (Staff)   │                     │ • VLAN 40 (Servers) │
      │ • VLAN 30 (Guest)   │                     └─────────────────────┘
      └─────────────────────┘
```

### VLAN & IP Subnet Allocation Table

| VLAN ID | Network Zone / Department | Subnet Range | Gateway | Dynamic Allocation |
| --- | --- | --- | --- | --- |
| **VLAN 10** | Corporate Management | `192.168.10.0/24` | `192.168.10.1` | Cisco IOS DHCP Pool |
| **VLAN 20** | Wired Staff (HR / Finance) | `192.168.20.0/24` | `192.168.20.1` | Cisco IOS DHCP Pool |
| **VLAN 30** | Wireless / Guest Network | `192.168.30.0/24` | `192.168.30.1` | Cisco IOS DHCP Pool |
| **VLAN 40** | Critical Server DMZ | `10.0.40.0/24` | `10.0.40.1` | Static Server IPs |

---

## 2. Dynamic Routing with Multi-Area OSPF

To maintain fast convergence and scalable route propagation between remote branches, the core network utilizes **Multi-Area OSPF (Open Shortest Path First)**:

- **Area 0 (Backbone Area):** Connects core routers and high-bandwidth server farm transit links (`10.0.0.0/30` and `10.0.40.0/24`).
- **Area 1 (Branch / Access Area):** Aggregates departmental user subnets (`192.168.0.0/16`), isolating Link-State Advertisements (LSAs) to reduce CPU overhead.

### Cisco IOS OSPF Router Configuration
```cisco
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 auto-cost reference-bandwidth 1000
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.40.0 0.0.0.255 area 0
 network 192.168.0.0 0.0.255.255 area 1
```

---

## 3. Traffic Filtering with Extended ACLs

Segmentation without access control is ineffective. To enforce strict least-privilege traffic flow, I deployed **Extended Access Control Lists (ACLs)** close to source access interfaces:

### Defensive Traffic Filtering Rules

1. **Management Privilege (VLAN 10):** Permitted SSH (`TCP/22`) and HTTPS (`TCP/443`) access to all infrastructure routers and critical servers.
2. **Staff Privilege (VLAN 20):** Permitted Web (`TCP/80`, `TCP/443`) and DNS (`UDP/53`) access to the server farm; management access is denied.
3. **Guest Isolation (VLAN 30):** Denied all IP traffic destined for internal corporate servers (`10.0.40.0/24`) and management VTY lines.

```cisco
ip access-list extended SECURE_SERVER_POLICY
 remark === Permit Authorized Management Access ===
 permit tcp 192.168.10.0 0.0.0.255 10.0.40.0 0.0.0.255 eq 22
 remark === Permit Staff Web Services ===
 permit tcp 192.168.20.0 0.0.0.255 10.0.40.0 0.0.0.255 eq 80
 remark === Explicitly Block Wireless Guest Access to Server DMZ ===
 deny ip 192.168.30.0 0.0.0.255 10.0.40.0 0.0.0.255
 remark === Permit Internet Transit ===
 permit ip any any
!
interface GigabitEthernet0/0
 ip access-group SECURE_SERVER_POLICY in
```

---

## 4. Cisco Device & Management Plane Hardening

Protecting the control plane is essential to prevent unauthorized router reconfiguration and credential eavesdropping. The following hardening controls were enforced on all network devices:

- **SSH v2 Management:** Unencrypted Telnet administration was completely disabled using `transport input ssh` on all VTY lines.
- **RSA 2048-bit Encryption:** Generated high-modulus RSA keys for secure session key exchange.
- **Privileged Secret Hashing:** Enforced `service password-encryption` and type 5/7 secret hashing for local user accounts.
- **Brute-Force Protection:** Configured VTY session timeouts (`exec-timeout 5 0`) and login lockout thresholds (`login block-for 120 attempts 3 within 60`).

```cisco
hostname Core-Router-01
ip domain-name enterprise.local
crypto key generate rsa general-keys modulus 2048
!
service password-encryption
enable secret 5 $1$m9Cr$7xL9...
!
username admin privilege 15 secret 5 $1$b7Yu$8kP2...
!
line vty 0 4
 transport input ssh
 exec-timeout 5 0
 login local
```

---

## 5. Packet Tracer Audit & Verification Matrix

The completed architecture was audited in Packet Tracer Simulation Mode to verify both permitted and denied traffic paths:

| Test Scenario | Source Endpoint | Destination Target | Protocol | Expected Result | Status |
| --- | --- | --- | --- | --- | --- |
| **Management Reachability** | Admin PC (VLAN 10) | Core Router (`10.0.0.1`) | ICMP / Ping | Successful Ping | **PASSED** |
| **Encrypted SSH Session** | Admin PC (VLAN 10) | Switch VTY (`192.168.10.2`) | TCP / 22 | Authenticated SSH | **PASSED** |
| **Staff Web Service** | Staff PC (VLAN 20) | Web Server (`10.0.40.10`) | TCP / 80 | HTTP 200 OK | **PASSED** |
| **Guest DMZ Isolation** | Guest Laptop (VLAN 30) | Database (`10.0.40.20`) | IP Any | Destination Unreachable (ACL) | **BLOCKED (PASSED)** |
| **Unauthorized VTY Access** | Staff PC (VLAN 20) | Core Router VTY | TCP / 22 | Connection Refused (ACL) | **BLOCKED (PASSED)** |

---

## Conclusion & Project Assets

This project demonstrates how combining **VLAN departmental isolation, Multi-Area OSPF routing, Extended ACL filtering, and SSH device hardening** builds an enterprise network baseline resilient against internal lateral threats and unauthorized management access.

You can download the full Packet Tracer model or explore the interactive web report below:

- 🌐 **Live Interactive Web Report:** [https://0xsabry.github.io/enterprise-network-hardening-traffic-control/](https://0xsabry.github.io/enterprise-network-hardening-traffic-control/)
- 🐙 **GitHub Repository & `.pkt` File:** [https://github.com/0xsabry/enterprise-network-hardening-traffic-control](https://github.com/0xsabry/enterprise-network-hardening-traffic-control)

---
*Thank you for reading! If you enjoyed this writeup or want to connect regarding network engineering and cybersecurity, find me on [LinkedIn](https://www.linkedin.com/) or explore my repositories on [GitHub](https://github.com/0xsabry).*
