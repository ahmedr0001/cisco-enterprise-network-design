# CCNA Enterprise Network Project

**ITI Alexandria** — Redundant, secure, and scalable enterprise network built in **Cisco Packet Tracer**.

This repository documents the design, configuration, and verification of a multi-VLAN campus network with dual core routers, redundant switching, centralized services, secure management, and controlled internet access.

---

## Table of Contents

- [Overview](#overview)
- [Project Requirements](#project-requirements)
- [Repository Contents](#repository-contents)
- [Network Topology](#network-topology)
- [Device Inventory](#device-inventory)
- [IP Addressing Plan](#ip-addressing-plan)
- [Architecture Summary](#architecture-summary)
- [Configurations](#configurations)
  - [Hostnames](#hostnames)
  - [Layer 2 — VLANs](#layer-2--vlans)
  - [Layer 2 — EtherChannel](#layer-2--etherchannel)
  - [Layer 3 — Router-on-a-Stick (ROAS)](#layer-3--router-on-a-stick-roas)
  - [Layer 3 — HSRP](#layer-3--hsrp)
  - [Layer 3 — OSPF](#layer-3--ospf)
  - [Network Services — DHCP Relay](#network-services--dhcp-relay)
  - [Internet Edge — Static NAT & PAT](#internet-edge--static-nat--pat)
  - [Security — SSH](#security--ssh)
  - [Security — AAA (RADIUS)](#security--aaa-radius)
  - [Management — FTP Backup](#management--ftp-backup)
- [Verification](#verification)
- [End-to-End Testing](#end-to-end-testing)
- [How to Open the Lab](#how-to-open-the-lab)
- [Key Design Decisions](#key-design-decisions)
- [Acknowledgments](#acknowledgments)

---

## Overview

The project implements a small-enterprise network for a company that needs:

- **High availability** at Layer 2 (EtherChannel) and Layer 3 (HSRP + redundant WAN paths)
- **Segmentation** using VLANs and inter-VLAN routing via Router-on-a-Stick
- **Dynamic routing** with OSPF area 0
- **Centralized services** (DHCP, AAA/RADIUS, FTP backup, web server)
- **Secure internet access** (static NAT for the web server, PAT for internal users)
- **Secure device management** (SSH-only VTY access, AAA with local fallback)

All configurations were implemented and tested in **Cisco Packet Tracer** using the file `CCNA Project Final.pkt`.

---

## Project Requirements

| # | Requirement | Implementation |
|---|-------------|----------------|
| 1 | OSPF routing protocol | OSPF process 1 on Ahmed-R1, Ahmed-R2, and Ahmed3 |
| 2 | VLANs + ROAS | VLANs 10, 20, 30, 99 with 802.1Q subinterfaces on core routers |
| 3 | DHCP server | Central server at `192.168.1.70` with `ip helper-address` on routers |
| 4 | AAA authentication | RADIUS on `192.168.1.68` with local fallback on AhmedSW1 |
| 5 | Router hostnames | Ahmed-R1, Ahmed-R2, Ahmed3 |
| 6 | Switch hostnames | AhmedSW1, AhmedSW2, server-sw |
| 7 | Static NAT | Maps web server `192.168.1.69` → public `50.50.50.2` |
| 8 | EtherChannel | LACP bundles between all three switches |
| 9 | HSRP | Virtual gateways on VLANs 10, 20, 30, and 99 |
| 10 | FTP configuration backup | Backups stored on server at `192.168.1.68` |
| 11 | SSH management | SSH enabled; Telnet disabled on VTY lines |

---

## Repository Contents

```
CCNA/
├── README.md                  # Project documentation (this file)
├── CCNA Project Final.pkt     # Packet Tracer lab file
└── images/
    ├── topology.png           # Network topology diagram
    ├── dhcp-client.png        # DHCP verification screenshot
    ├── internet-ping.png      # Internet connectivity test
    └── ftp-backups.png        # Configuration backup listing
```

---

## Network Topology

The topology uses **two core routers**, **three switches**, and **one ISP router** that simulates the internet.

![Network topology](images/topology.png)

**Logical layout:**

| Zone | Devices | Purpose |
|------|---------|---------|
| Core | Ahmed-R1, Ahmed-R2 | Inter-VLAN routing, HSRP, NAT, OSPF |
| Access | AhmedSW1, AhmedSW2 | User VLAN access and redundant uplinks |
| Server | server-sw | VLAN 99 servers (DHCP, Web, AAA/FTP/RADIUS) |
| Edge | Ahmed3 (Internet) | Simulated ISP and public routing |

**WAN / transit links:**

| Link | Subnet | Purpose |
|------|--------|---------|
| Ahmed-R1 ↔ Ahmed-R2 | `192.168.1.72/30` | Core interconnect (OSPF + HSRP sync) |
| Ahmed-R1 ↔ Ahmed3 | `192.168.1.76/30` | Primary WAN to ISP |
| Ahmed-R2 ↔ Ahmed3 | `192.168.1.80/30` | Backup WAN to ISP |

---

## Device Inventory

| Device | Hostname | Router ID / Role |
|--------|----------|------------------|
| Core Router 1 | `Ahmed-R1` | OSPF RID `1.1.1.1` — Active HSRP gateway |
| Core Router 2 | `Ahmed-R2` | OSPF RID `2.2.2.2` — Standby HSRP gateway |
| ISP Router | `Ahmed3` | Simulated internet (`10.10.10.10`) |
| Switch 1 | `AhmedSW1` | User VLANs + AAA/RADIUS login |
| Switch 2 | `AhmedSW2` | User VLANs + redundant paths |
| Server Switch | `server-sw` | VLAN 99 server farm |

**Servers in VLAN 99 (`192.168.1.64/29`):**

| Service | IP Address |
|---------|------------|
| AAA / FTP / RADIUS | `192.168.1.68` |
| Web Server (internal) | `192.168.1.69` |
| DHCP Server | `192.168.1.70` |
| Public Web Server (NAT) | `50.50.50.2` |

---

## IP Addressing Plan

The network uses **`192.168.1.0/24`** with **VLSM** to create efficient subnets for LANs and point-to-point links.

### User & Server VLANs

| Segment | VLAN | Subnet | Mask | HSRP Virtual IP | Usable Hosts |
|---------|------|--------|------|-----------------|--------------|
| Staff | 10 | `192.168.1.0/27` | `255.255.255.224` | `192.168.1.1` | User PCs |
| IT | 20 | `192.168.1.32/28` | `255.255.255.240` | `192.168.1.33` | User PCs |
| Management | 30 | `192.168.1.48/28` | `255.255.255.240` | `192.168.1.49` | User PCs |
| DMZ / Servers | 99 | `192.168.1.64/29` | `255.255.255.248` | `192.168.1.65` | Servers |

### Router Interface Addressing (Ahmed-R1 example)

| Interface | VLAN | IP Address |
|-----------|------|------------|
| `GigabitEthernet0/0.10` | 10 | `192.168.1.2/27` |
| `GigabitEthernet0/0.20` | 20 | `192.168.1.34/28` |
| `GigabitEthernet0/0.30` | 30 | `192.168.1.50/28` |
| `GigabitEthernet0/0.99` | 99 | `192.168.1.66/29` |
| `Serial0/0/0` (to ISP) | — | `192.168.1.77/30` |
| `Serial0/0/1` (to R2) | — | `192.168.1.73/30` |

Ahmed-R2 uses **`GigabitEthernet0/1`** subinterfaces (`.10`, `.20`, `.30`, `.99`) with addresses `.3`, `.35`, `.51`, and `.67` respectively.

---

## Architecture Summary

```
                    [ Ahmed3 - Internet ]
                     /                \
          192.168.1.76/30      192.168.1.80/30
                   /                    \
            [ Ahmed-R1 ] ←—— 192.168.1.72/30 ——→ [ Ahmed-R2 ]
                 |   \                          /   |
           G0/0 trunk                    trunk G0/1
                 |     \                      /   |
          [ AhmedSW1 ] ←— EtherChannel —→ [ AhmedSW2 ]
                 \                          /
                  \—— EtherChannel ——→ [ server-sw ]
                                           |
                                    VLAN 99 Servers
```

- **Layer 2:** VLAN segmentation + LACP EtherChannel triangle between switches
- **Layer 3:** ROAS subinterfaces on both core routers
- **Redundancy:** HSRP virtual gateways + dual WAN paths to ISP
- **Routing:** OSPF area 0 across all internal and WAN subnets
- **Edge security:** Static NAT exposes only the web server; PAT handles outbound PC traffic

---

## Configurations

### Hostnames

Applied on every router and switch:

```cisco
! Ahmed-R1
hostname Ahmed-R1

! Ahmed-R2
hostname Ahmed-R2

! ISP Router
hostname Ahmed3

! Switches
hostname AhmedSW1
hostname AhmedSW2
hostname server-sw
```

---

### Layer 2 — VLANs

VLANs **10 (Staff)**, **20 (IT)**, **30 (Management)**, and **99 (DMZ)** are created on all switches. PC and server ports use access mode; inter-switch and switch-to-router links use trunk mode.

**AhmedSW1 — access ports:**

```cisco
interface FastEthernet0/10
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/11
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/12
 switchport access vlan 30
 switchport mode access
```

**server-sw — server access port:**

```cisco
interface FastEthernet0/10
 switchport access vlan 99
 switchport mode access
```

**Expected verification (`show vlan brief` on AhmedSW1):**

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   Staff                            active    Fa0/10
20   IT                               active    Fa0/11
30   Management                       active    Fa0/12
99   DMZ                              active
```

---

### Layer 2 — EtherChannel

A redundant **triangle** connects AhmedSW1, AhmedSW2, and server-sw using **LACP** (`mode active`).

**server-sw — Port-channel 1 example:**

```cisco
interface FastEthernet0/3
 switchport mode trunk
 channel-group 1 mode active
!
interface FastEthernet0/4
 switchport mode trunk
 channel-group 1 mode active
!
interface Port-channel1
 switchport mode trunk
```

Similar bundles are configured on AhmedSW1 and AhmedSW2 (e.g., `Po1` on Fa0/3–4 and `Po3` on Fa0/7–8).

**Expected verification (`show etherchannel summary` on AhmedSW1):**

```
Group  Port-channel  Protocol  Ports
------+-------------+---------+-------------------------------
1      Po1(SU)       LACP      Fa0/3(P)  Fa0/4(P)
3      Po3(SU)       LACP      Fa0/7(P)  Fa0/8(P)
```

---

### Layer 3 — Router-on-a-Stick (ROAS)

Both core routers terminate an 802.1Q trunk and route between VLANs using subinterfaces.

**Ahmed-R1:**

```cisco
interface GigabitEthernet0/0
 no ip address
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.2 255.255.255.224
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.1.34 255.255.255.240
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.1.50 255.255.255.240
!
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99
 ip address 192.168.1.66 255.255.255.248
```

**Ahmed-R2** (mirror configuration on `GigabitEthernet0/1.x`):

```cisco
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.1.3 255.255.255.224
!
interface GigabitEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.1.35 255.255.255.240
!
interface GigabitEthernet0/1.30
 encapsulation dot1Q 30
 ip address 192.168.1.51 255.255.255.240
!
interface GigabitEthernet0/1.99
 encapsulation dot1Q 99
 ip address 192.168.1.67 255.255.255.248
```

---

### Layer 3 — HSRP

HSRP version 2 provides a **single virtual default gateway** per VLAN. Ahmed-R1 is **active** (priority 110, preempt enabled); Ahmed-R2 is **standby**.

**Ahmed-R1 — active (example VLAN 10; repeat for groups 20, 30, 99):**

```cisco
interface GigabitEthernet0/0.10
 standby version 2
 standby 10 ip 192.168.1.1
 standby 10 priority 110
 standby 10 preempt
!
interface GigabitEthernet0/0.20
 standby version 2
 standby 20 ip 192.168.1.33
 standby 20 priority 110
 standby 20 preempt
!
interface GigabitEthernet0/0.30
 standby version 2
 standby 30 ip 192.168.1.49
 standby 30 priority 110
 standby 30 preempt
!
interface GigabitEthernet0/0.99
 standby version 2
 standby 99 ip 192.168.1.65
 standby 99 priority 110
 standby 99 preempt
```

**Ahmed-R2 — standby (example VLAN 10):**

```cisco
interface GigabitEthernet0/1.10
 standby version 2
 standby 10 ip 192.168.1.1
 standby 10 preempt
```

| HSRP Group | Virtual IP | Active Router | Standby Router |
|------------|------------|---------------|----------------|
| 10 | `192.168.1.1` | Ahmed-R1 | Ahmed-R2 |
| 20 | `192.168.1.33` | Ahmed-R1 | Ahmed-R2 |
| 30 | `192.168.1.49` | Ahmed-R1 | Ahmed-R2 |
| 99 | `192.168.1.65` | Ahmed-R1 | Ahmed-R2 |

**Expected verification (`show standby brief` on Ahmed-R1):**

```
Interface   Grp  Pri  P  State   Active  Standby  Virtual IP
Gi0/0.10    10   110  P  Active  local   192.168.1.3   192.168.1.1
Gi0/0.20    20   110  P  Active  local   192.168.1.35  192.168.1.33
Gi0/0.30    30   110  P  Active  local   192.168.1.51  192.168.1.49
Gi0/0.99    99   110  P  Active  local   192.168.1.67  192.168.1.65
```

---

### Layer 3 — OSPF

OSPF process **1** advertises all internal subnets and WAN links in **area 0**.

**Ahmed-R1:**

```cisco
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 192.168.1.0 0.0.0.31 area 0
 network 192.168.1.32 0.0.0.15 area 0
 network 192.168.1.48 0.0.0.15 area 0
 network 192.168.1.64 0.0.0.7 area 0
 network 192.168.1.72 0.0.0.3 area 0
 network 192.168.1.76 0.0.0.3 area 0

ip route 0.0.0.0 0.0.0.0 192.168.1.78
```

**Ahmed-R2:**

```cisco
router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes
 network 192.168.1.0 0.0.0.31 area 0
 network 192.168.1.32 0.0.0.15 area 0
 network 192.168.1.48 0.0.0.15 area 0
 network 192.168.1.64 0.0.0.7 area 0
 network 192.168.1.72 0.0.0.3 area 0
 network 192.168.1.80 0.0.0.3 area 0
```

**Expected verification (`show ip ospf neighbor` on Ahmed-R1):**

```
Neighbor ID  Pri  State   Dead Time  Address        Interface
2.2.2.2      0    FULL/ - 00:00:37   192.168.1.74   Se0/0/1
2.2.2.2      1    FULL/DR 00:00:30  192.168.1.3    Gi0/0.10
2.2.2.2      1    FULL/DR 00:00:30  192.168.1.35   Gi0/0.20
2.2.2.2      1    FULL/DR 00:00:30  192.168.1.51   Gi0/0.30
2.2.2.2      1    FULL/DR 00:00:30  192.168.1.67   Gi0/0.99
```

**Expected routing table highlights (`show ip route` on Ahmed-R1):**

```
C  192.168.1.0/27 is directly connected, GigabitEthernet0/0.10
C  192.168.1.32/28 is directly connected, GigabitEthernet0/0.20
C  192.168.1.48/28 is directly connected, GigabitEthernet0/0.30
C  192.168.1.64/29 is directly connected, GigabitEthernet0/0.99
O  192.168.1.80/30 [110/65] via 192.168.1.3, GigabitEthernet0/0.10
S* 0.0.0.0/0 [1/0] via 192.168.1.78
```

---

### Network Services — DHCP Relay

A centralized DHCP server at **`192.168.1.70`** serves all user VLANs. Core routers relay DHCP broadcasts using **`ip helper-address`**.

**Ahmed-R1:**

```cisco
interface GigabitEthernet0/0.10
 ip helper-address 192.168.1.70
!
interface GigabitEthernet0/0.20
 ip helper-address 192.168.1.70
!
interface GigabitEthernet0/0.30
 ip helper-address 192.168.1.70
```

The same helper addresses are configured on Ahmed-R2 subinterfaces so DHCP remains available if either router handles the VLAN gateway.

**Client verification (Packet Tracer Desktop → IP Configuration → DHCP):**

![DHCP client receiving an address automatically](images/dhcp-client.png)

Example result on a VLAN 10 PC:

| Field | Value |
|-------|-------|
| IPv4 Address | `192.168.1.11` |
| Subnet Mask | `255.255.255.224` |
| Default Gateway | `192.168.1.1` (HSRP VIP) |
| DNS Server | `8.8.8.8` |

---

### Internet Edge — Static NAT & PAT

#### Static NAT — publish web server only

Maps internal web server **`192.168.1.69`** to public address **`50.50.50.2`**.

**Ahmed-R1:**

```cisco
ip nat inside source static 192.168.1.69 50.50.50.2
!
interface Serial0/0/0
 ip nat outside
!
interface GigabitEthernet0/0.99
 ip nat inside
```

**Ahmed-R2:**

```cisco
ip nat inside source static 192.168.1.69 50.50.50.2
!
interface Serial0/0/1
 ip nat outside
!
interface GigabitEthernet0/1.99
 ip nat inside
```

**Ahmed3 (ISP) — redundant routes to the public server:**

```cisco
ip route 50.50.50.2 255.255.255.255 192.168.1.77
ip route 50.50.50.2 255.255.255.255 192.168.1.81 10
```

> Only the web server is reachable from the internet. No other internal host is statically published.

#### PAT — outbound internet for internal PCs

Translates all internal traffic to the router's WAN interface address.

**Ahmed-R1:**

```cisco
access-list 2 permit 192.168.1.0 0.0.0.127
ip nat inside source list 2 interface Serial0/0/0 overload
```

**Ahmed-R2:**

```cisco
access-list 2 permit 192.168.1.0 0.0.0.127
ip nat inside source list 2 interface Serial0/0/1 overload
```

Mark inside interfaces on LAN subinterfaces and outside on serial WAN links.

---

### Security — SSH

All devices accept **SSH only** on VTY lines. Telnet is blocked.

**Example (Ahmed-R2 and similar on other devices):**

```cisco
ip domain-name iti.com
!
username ahmed secret <encrypted-password>
!
crypto key generate rsa modulus 1024
!
line vty 0 4
 login local
 transport input ssh
```

**Verification from a PC:**

```text
C:\> ssh -l ahmed 192.168.1.2
Password: ****
Ahmed-R1>
```

---

### Security — AAA (RADIUS)

**AhmedSW1** authenticates administrators against the RADIUS server at **`192.168.1.68`**, with a **local fallback** if RADIUS is unreachable.

```cisco
aaa new-model
!
aaa authentication login AAA_AUTH group radius local
!
radius-server host 192.168.1.68 auth-port 1645 key ahaaa
!
line vty 0 4
 login authentication AAA_AUTH
 transport input ssh
```

---

### Management — FTP Backup

Devices store running configurations on the FTP server at **`192.168.1.68`**.

**Router FTP credentials (Ahmed-R1 example):**

```cisco
ip ftp username ahmed
ip ftp password ah
```

**Switch management access (AhmedSW1 example):**

```cisco
interface Vlan10
 ip address 192.168.1.6 255.255.255.224
!
ip default-gateway 192.168.1.1
```

**Backup command (from privileged EXEC):**

```cisco
copy running-config ftp:
```

**Expected files on the FTP server:**

![Configuration backups stored on the FTP server](images/ftp-backups.png)

| Backup File | Device |
|-------------|--------|
| Router1-backup | Ahmed-R1 |
| Router2-backup | Ahmed-R2 |
| Switch1-Backup | AhmedSW1 |
| Switch2-Backup | AhmedSW2 |
| Server-Sw-Backup | server-sw |

---

## Verification

Quick reference of commands used to validate each requirement:

| Feature | Command | Expected Result |
|---------|---------|-----------------|
| VLANs | `show vlan brief` | VLANs 10, 20, 30, 99 active |
| EtherChannel | `show etherchannel summary` | Po1 and Po3 up (SU), LACP active |
| HSRP | `show standby brief` | Ahmed-R1 Active, virtual IPs reachable |
| OSPF | `show ip ospf neighbor` | Neighbor `2.2.2.2` in FULL state |
| Routing | `show ip route` | Connected, OSPF, and default routes present |
| NAT | `show ip nat translations` | Static entry for `.69 ↔ 50.50.50.2` |
| DHCP | PC Desktop → DHCP | Address from `192.168.1.70` pool |
| SSH | `ssh -l ahmed <router-ip>` | Successful login to device CLI |
| FTP | `copy run ftp:` | Backup file appears on FTP server |

---

## End-to-End Testing

### Test 1 — DHCP + default gateway

1. Set a PC to DHCP on VLAN 10.
2. Confirm it receives an address (e.g., `192.168.1.11/27`) and gateway `192.168.1.1`.

### Test 2 — Internet access via PAT

From the same PC:

```text
C:\> ping 10.0.0.1

Pinging 10.0.0.1 with 32 bytes of data:
Reply from 10.0.0.1: bytes=32 time=1ms TTL=254
Reply from 10.0.0.1: bytes=32 time=1ms TTL=254
Reply from 10.0.0.1: bytes=32 time=1ms TTL=254
Reply from 10.0.0.1: bytes=32 time=1ms TTL=254

Ping statistics:  Sent = 4, Received = 4, Lost = 0 (0% loss)
```

![Successful ping to simulated internet address](images/internet-ping.png)

### Test 3 — HSRP failover

1. Run `show standby brief` on Ahmed-R1 (Active) and Ahmed-R2 (Standby).
2. Shut down Ahmed-R1's subinterface or router.
3. Confirm Ahmed-R2 becomes Active and PCs keep the same virtual gateway.

### Test 4 — Secure management

```text
C:\> ssh -l ahmed 192.168.1.2
Ahmed-R1>
```

### Test 5 — Configuration backup

```cisco
Ahmed-R1# copy running-config ftp:
Destination filename [Ahmed-R1-confg]?
```

Confirm the backup file appears on the FTP server (see [FTP backup screenshot](#management--ftp-backup)).

---

## How to Open the Lab

1. Install **Cisco Packet Tracer** (version compatible with your `.pkt` file).
2. Open `CCNA Project Final.pkt`.
3. Click **Simulation** or **Realtime** mode to test connectivity.
4. Use the verification commands listed above on routers and switches.

> **Note:** Passwords and keys in this README are for lab/educational use only. Do not reuse them in production networks.

---

## Key Design Decisions

| Decision | Reason |
|----------|--------|
| Dual core routers | Eliminates single point of failure for inter-VLAN routing and WAN access |
| HSRP on every VLAN | Clients always use one stable default gateway address |
| EtherChannel triangle | Redundant switch paths without STP blocking all backup links |
| Centralized DHCP + helper-address | One DHCP server, reachable through either core router |
| Static NAT + PAT | Publishes only the web server; internal hosts stay hidden from inbound internet traffic |
| AAA with RADIUS + local fallback | Central auth with continued switch access during server outage |
| SSH-only VTY | Encrypts management traffic and blocks cleartext Telnet |

---

**Author:** Ahmed Hamdy 
**Institution:** ITI Alexandria  
