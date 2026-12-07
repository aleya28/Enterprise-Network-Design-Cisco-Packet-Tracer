# Enterprise Network Design — Cisco Packet Tracer

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Area%200-2E7D32)
![Security](https://img.shields.io/badge/Security-Standard%20%26%20Extended%20ACLs-C62828)
![Status](https://img.shields.io/badge/Status-Completed-success)

A multi-site enterprise network designed, configured, secured and tested in **Cisco Packet Tracer**.
The design connects a **Headquarters (HQ)** to **two branch offices** over a WAN, segments each department
into its own VLAN, routes between them with a Layer 3 switch and OSPF, and enforces department-level
security policies with standard and extended ACLs.

> Built as the final project for an Advanced Computer Network course (September 2025 semester).

---

## Table of Contents

- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Key Features](#key-features)
- [Security Policy (ACLs)](#security-policy-acls)
- [Testing & Verification](#testing--verification)
- [Troubleshooting Notes](#troubleshooting-notes)
- [How to Open the Project](#how-to-open-the-project)
- [Skills Demonstrated](#skills-demonstrated)
- [Possible Improvements](#possible-improvements)

---

## Project Overview

The scenario models a medium-sized organisation with an HQ site and two remote branches. Each site hosts
several departments that need their own network segment, controlled communication with other departments,
and access to shared HQ services and the internet.

**Goals**

- Segment departments with VLANs and route between them (inter-VLAN routing).
- Interconnect HQ and branches over WAN serial links.
- Use **OSPF** for scalable, automatic route distribution (after an initial static-routing setup).
- Enforce security with **standard and extended ACLs**.
- Prove the design works — and that blocked traffic is really blocked — using ping, traceroute, SSH,
  Telnet and HTTP/HTTPS tests.

## Network Topology

```
                     ┌──────────────────┐
                     │  INTERNET-SRV    │  203.0.113.10 (HTTP / HTTPS)
                     └────────┬─────────┘
                              │
   ┌──────────────────────────┴──────────────────────────┐
   │                      HQ SITE                        │
   │   HQ-RTR ── HQ-L3-SW (SVIs = VLAN gateways)         │
   │              VLAN 10  Management (192.168.10.10)    │
   │              VLAN 20  Finance                       │
   │              VLAN 30  HR                            │
   │              VLAN 40  Guest                         │
   └─────────┬───────────────────────────────┬───────────┘
        WAN serial                      WAN serial
       (OSPF Area 0)                   (OSPF Area 0)
   ┌─────────┴───────────┐        ┌──────────┴──────────┐
   │      BRANCH 1       │        │      BRANCH 2       │
   │  B1-RTR ── B1-SW    │        │  B2-RTR ── B2-SW    │
   │  router-on-a-stick  │        │  router-on-a-stick  │
   │  e.g. VLAN 50 Sales │        │  e.g. VLAN 70 R&D   │
   └─────────────────────┘        └─────────────────────┘
```

| Device | Role |
|---|---|
| **HQ-RTR** | HQ edge/WAN router, OSPF hub to both branches |
| **HQ-L3-SW** | Layer 3 switch; SVIs act as default gateways for HQ VLANs (inter-VLAN routing) |
| **B1-RTR / B2-RTR** | Branch routers: WAN links to HQ, VLAN sub-interfaces, branch ACLs |
| **B1-SW / B2-SW** | Branch Layer 2 access switches with 802.1Q trunks |
| **INTERNET-SRV** | Simulated public web server (HTTP/HTTPS) at `203.0.113.10` |
| **Management host** | VLAN 10 administration server at `192.168.10.10` |

## Key Features

| Feature | Implementation |
|---|---|
| **VLANs** | Department VLANs (Management, Finance, HR, Guest, Sales, R&D) across HQ and branches; verified with `show vlan brief` |
| **Trunking** | 802.1Q trunks between switches and routers; verified with `show interfaces trunk` |
| **Inter-VLAN routing** | SVIs on the HQ Layer 3 switch; router-on-a-stick sub-interfaces at the branches |
| **WAN connectivity** | Serial point-to-point links HQ ↔ Branch 1 and HQ ↔ Branch 2 |
| **Dynamic routing** | OSPF single area (Area 0); `FULL` adjacencies and `O` routes confirmed with `show ip ospf neighbor` / `show ip route` |
| **Standard ACLs** | Source-based filtering placed close to the destination (e.g. block HR → Finance) |
| **Extended ACLs** | Source/destination/protocol/port filtering placed close to the source (Finance, Guest, Sales, R&D policies) |
| **SSH** | Secure remote management allowed from R&D; Telnet explicitly rejected |
| **HTTP/HTTPS** | Web services on INTERNET-SRV used to test Guest internet-only access |
| **Verification** | Ping, traceroute, SSH, Telnet and browser tests; ACL hit counters and `log` entries |

## Security Policy (ACLs)

| Source | Rule | Type | Result |
|---|---|---|---|
| HR (VLAN 30) | No access to Finance (VLAN 20) | Standard | ❌ Blocked |
| Finance (VLAN 20) | Only reach the management server `192.168.10.10` | Extended (`VLAN20_IN`) | ✅ Server / ❌ other internal hosts |
| Guest (VLAN 40) | Internet web only (HTTP/HTTPS to `203.0.113.10`), no internal access | Extended (`GUEST_IN`) | ✅ Web / ❌ Internal |
| Sales (VLAN 50) | No access to HR (VLAN 30) | Extended | ❌ Blocked |
| R&D (VLAN 70) | SSH-only to HQ servers | Extended | ✅ SSH / ❌ Telnet |

ACL entries use the `log` keyword so matches and hit counts can be audited with `show access-lists`.

## Testing & Verification

| Test | Command / Tool | Expected | Result |
|---|---|---|---|
| Each VLAN reaches its default gateway | `ping` | Success | ✅ |
| OSPF neighbours established | `show ip ospf neighbor` | `FULL` with HQ-RTR | ✅ |
| Remote networks learned dynamically | `show ip route` | `O` routes present | ✅ |
| HR → Finance | `ping` | Blocked | ✅ |
| Finance → `192.168.10.10` / other hosts | `ping` | Allowed / Blocked | ✅ |
| Guest → internal networks | `ping`, browser | Blocked | ✅ |
| Guest → `203.0.113.10` | Web browser (HTTP/HTTPS) | Allowed | ✅ |
| Sales → HR | `ping` | Blocked | ✅ |
| R&D → HQ servers | `ssh` / `telnet` | SSH allowed, Telnet rejected | ✅ |
| End-to-end path from a Sales PC | `tracert` | Hop-by-hop path shown | ✅ |

## Troubleshooting Notes

Real issues found and fixed during the build:

1. **ACL direction & placement** — some ACLs were first applied outbound / on the wrong interface and
   blocked legitimate SSH and ICMP. Fixed by re-applying extended ACLs **inbound, close to the source VLAN**.
2. **Sub-interface identification** — at Branch 2 the wrong interface was assumed; `show ip interface brief`
   identified the correct sub-interface (`GigabitEthernet0/0.70`).
3. **ACL rule order** — broad `deny` statements were matching before specific `permit` statements.
   Re-ordered so specific permits come first.
4. **Isolating faults** — used `ping`, `tracert`, `show ip route` and `show access-lists` (hit counts) to
   tell routing problems apart from ACL filtering and interface misconfiguration.

**Method when an ACL blocks legitimate traffic:** check rule order → check hit counts with
`show access-lists` → verify source/destination addresses and ports → retest with ping, traceroute and SSH.

## How to Open the Project

1. Install **Cisco Packet Tracer** (8.x or later recommended). It is free through
   [Cisco Networking Academy](https://www.netacad.com/) — sign in and download it from the Packet Tracer page.
2. Download this repository (**Code ▸ Download ZIP**) or clone it with Git.
3. Open Packet Tracer → **File ▸ Open** → select [`project.pkt`](project.pkt).
4. Explore the network:
   - Click a router or switch → **CLI** tab → run `show running-config`, `show ip route`,
     `show ip ospf neighbor`, `show access-lists`, `show vlan brief`.
   - Click a PC → **Desktop ▸ Command Prompt** to run `ping`, `tracert` or `ssh`, or
     **Desktop ▸ Web Browser** to test HTTP/HTTPS to `203.0.113.10`.
   - Switch to **Simulation mode** to watch packets being permitted or dropped by ACLs.

> If the file shows a version warning, update Packet Tracer to the latest release.

## Skills Demonstrated

- Enterprise LAN/WAN design across multiple sites
- VLAN segmentation, 802.1Q trunking, SVIs and router-on-a-stick
- OSPF configuration and verification
- Network security policy design with standard and extended ACLs
- Secure device management (SSH instead of Telnet)
- Structured testing and evidence-based troubleshooting with Cisco IOS `show` commands
- Technical documentation of configuration, test results and findings

## Possible Improvements

For a production deployment the design could be extended with:

- A dedicated **firewall and IDS/IPS** at the internet edge
- **Redundant WAN links and HSRP** for high availability
- Centralised **monitoring with SNMP and Syslog**
- Site-to-site / remote-access **VPN** for encrypted connectivity
