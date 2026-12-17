# Redundant, Secure, and Scalable Multi-VLAN Campus Network (Huawei eNSP)

Design and implementation of a redundant, secure, and scalable multi-VLAN campus network in **Huawei eNSP** using **Smart Link**, **Monitor Link**, **GVRP**, **Inter-VLAN Routing**, **ACLs**, and **NAT** (Static NAT + Easy IP).

**Institution:** Mehran University of Engineering and Technology (MUET), Jamshoro  
**Department:** BS-Cyber Security  
**Subject:** Network Protocol & Architecture (Practical) — Open-Ended Lab  
**Submitted To:** Sir Engr. Mohsin Shaikh

---

## Team Members

| Name | Roll Number |
| :--- | :--- |
| Farman Ali | `22BSCYS017` |
| Bilawal Ali | `22BSCYS002` |
| Sagar Ali | `22BSCYS049` |
| Abdul Raqeeb | `22BSCYS050` |

---

## Project Overview

- **Scenario:** Redundant, Secure, and Scalable Multi-VLAN Campus Network
- **Platform:** Huawei VRP (eNSP)
- **Core Technologies:**
  - **Smart Link** (`smart-link group 1`, `control-vlan 4094`) on `ACCESS-SW` for fast uplink failover without STP
  - **Monitor Link** (`monitor-link group 1` & `2`, `recover-time 10s`) on `DIST-1` and `DIST-2` to synchronize uplink/downlink states
  - **GVRP** (GARP VLAN Registration Protocol) for dynamic VLAN propagation across trunk links
  - **Inter-VLAN Routing** via Layer 3 `Vlanif` interfaces on `CORE-SW`
  - **Advanced ACL (`3000`)** for inter-VLAN traffic isolation and access control
  - **Basic ACL (`2000`) + NAT** on `EDGE-Router` (Outbound Easy IP + Static NAT for the Research server)

---

## Network Topology & Port Mapping

```text
                       [ Cloud1 (GE0/0/1) ]
                               |
                        [ EDGE-Router ]
                      (WAN: 200.24.5.10/24)
                      (LAN: 192.168.100.2/24)
                               |
                         GE0/0/24 (VLAN 100)
                         [ CORE-SW ]
                       /             \
                GE0/0/1               GE0/0/2
                   |                     |
                GE0/0/1               GE0/0/1
               [ DIST-1 ]            [ DIST-2 ]
            (Monitor Group 1)     (Monitor Group 2)
                GE0/0/2               GE0/0/2
                   \                     /
                GE0/0/1 (Master)   GE0/0/2 (Slave)
                        [ ACCESS-SW ]
                      (Smart Link Group 1)
         +------------+-------------+------------+
      GE0/0/3      GE0/0/4       GE0/0/5      GE0/0/6
       Admin       Research    Student/Lib  Lib/Student
```

| Link | Source Device & Port | Destination Device & Port | Mode / Role |
| :--- | :--- | :--- | :--- |
| Access → Dist 1 | `ACCESS-SW` `GE0/0/1` | `DIST-1` `GE0/0/2` | Trunk (Smart Link Master, STP disabled) |
| Access → Dist 2 | `ACCESS-SW` `GE0/0/2` | `DIST-2` `GE0/0/2` | Trunk (Smart Link Slave, STP disabled) |
| Dist 1 → Core | `DIST-1` `GE0/0/1` | `CORE-SW` `GE0/0/1` | Trunk + GVRP (Monitor Link Uplink) |
| Dist 2 → Core | `DIST-2` `GE0/0/1` | `CORE-SW` `GE0/0/2` | Trunk + GVRP (Monitor Link Uplink) |
| Core → Edge | `CORE-SW` `GE0/0/24` | `EDGE-Router` `GE0/0/0`* | Access VLAN 100 (`192.168.100.0/24`) |
| Edge → Cloud | `EDGE-Router` `GE0/0/1`* | `Cloud1` `GE0/0/1` | WAN (`200.24.5.10/24`), Easy IP & Static NAT |
| Access → End Devices | `ACCESS-SW` `GE0/0/3`–`6` | Admin, Research, Library/Student | Trunk + GVRP |

> **Notes from Lab Documentation:**
> - *In the topology diagram image, `EDGE-Router` labels `GE0/0/0` and `GE0/0/1` appear swapped relative to the CLI configuration. The table above follows the actual CLI config (`GE0/0/0` = internal `192.168.100.2/24`, `GE0/0/1` = WAN `200.24.5.10/24`, matching `CORE-SW` `GE0/0/24` description `To-EDGE-Router-GE0/0/0`).*
> - *Similarly, `ACCESS-SW` `GE0/0/5` and `GE0/0/6` descriptions (`To-Library-SW-GE0/0/1` and `To-Student-SW-GE0/0/1`) are swapped compared to the diagram labels (`Student-PC` on `GE0/0/5` and `Library-PC` on `GE0/0/6`).*

---

## VLAN & IP Addressing Plan

| VLAN | Interface (`CORE-SW`) | Subnet | Gateway | Notable Host / Role |
| :--- | :--- | :--- | :--- | :--- |
| VLAN 10 | `Vlanif10` | `192.168.10.0/24` | `192.168.10.1` | Admin PC (`192.168.10.10`) |
| VLAN 20 | `Vlanif20` | `192.168.20.0/24` | `192.168.20.1` | Research Server/PC (`192.168.20.10`, Static NAT `200.24.5.20`) |
| VLAN 30 | `Vlanif30` | `192.168.30.0/24` | `192.168.30.1` | Campus User Segment (Restricted from VLAN 10 & 20) |
| VLAN 40 | `Vlanif40` | `192.168.40.0/24` | `192.168.40.1` | Campus User Segment (Restricted from VLAN 10, 20 & 30) |
| VLAN 100 | `Vlanif100` | `192.168.100.0/24` | `192.168.100.1` | Core-to-Edge Transit (`EDGE-Router` `GE0/0/0`: `192.168.100.2`) |
| WAN | `EDGE-Router` `GE0/0/1` | `200.24.5.0/24` | `200.24.5.1` | External IP `200.24.5.10` (Static NAT: `200.24.5.20`) |

---

## Device Configurations (`configs/`)

- [`configs/edge-router.cfg`](configs/edge-router.cfg) — Interface IPs, static default route (`200.24.5.1`), Basic ACL `2000`, Outbound Easy IP NAT, and Static NAT (`200.24.5.20` ↔ `192.168.20.10`).
- [`configs/core-sw.cfg`](configs/core-sw.cfg) — VLAN batch (`10 20 30 40 100`), STP disabled, GVRP, trunk/access ports, `Vlanif` gateways, default route (`192.168.100.2`), and Advanced ACL `3000` applied inbound on `Vlanif10`–`40`.
- [`configs/dist-1.cfg`](configs/dist-1.cfg) — VLANs, GVRP uplink, STP disabled on downlink, and `monitor-link group 1` (`GE0/0/1` uplink, `GE0/0/2` downlink master, `recover-time 10`).
- [`configs/dist-2.cfg`](configs/dist-2.cfg) — VLANs, GVRP uplink, STP disabled on downlink, and `monitor-link group 2` (`GE0/0/1` uplink, `GE0/0/2` downlink master, `recover-time 10`).
- [`configs/access-sw.cfg`](configs/access-sw.cfg) — VLANs, GVRP, uplinks with STP disabled, end-device trunks, and `smart-link group 1` (`GE0/0/1` master, `GE0/0/2` slave, `flush enable control-vlan 4094`).

---

## Security Policy Summary (ACL 3000 on `CORE-SW`)

Applied inbound on `Vlanif10`, `Vlanif20`, `Vlanif30`, and `Vlanif40`:

| Rule | Action | Source Subnet | Destination Subnet |
| :--- | :--- | :--- | :--- |
| 5 | `permit` | `192.168.10.0/24` | `192.168.20.0/24` |
| 10 | `deny` | `192.168.30.0/24` | `192.168.10.0/24` |
| 15 | `deny` | `192.168.30.0/24` | `192.168.20.0/24` |
| 20 | `deny` | `192.168.40.0/24` | `192.168.10.0/24` |
| 25 | `deny` | `192.168.40.0/24` | `192.168.20.0/24` |
| 30 | `deny` | `192.168.40.0/24` | `192.168.30.0/24` |
| 35 | `permit` | `any` | `any` |

---

## Verification & Testing Results

### 1. Connectivity & ACL Enforcement (ICMP Ping)

| Test Case | Source → Target | Expected | Result |
| :--- | :--- | :--- | :--- |
| **T02** | Admin PC → Research (`192.168.20.10`) | Allowed | **Success** — 5 sent, 4 received (20% loss), TTL `127` (`297`/`781`/`812 ms`) |
| **Static NAT** | Admin PC → Research Server (`200.24.5.20`) | Allowed | **Success** — 5 sent, 4 received (20% loss), TTL `254`, min/avg/max `25/45/78 ms` |
| **ACL Deny** | Student PC → Admin PC (`192.168.10.10`) | Blocked | **Blocked** — 5 sent, 0 received (100% loss, Request timeout) |
| **ACL Deny** | Student PC → Research PC (`192.168.20.10`) | Blocked | **Blocked** — 5 sent, 0 received (100% loss, Request timeout) |
| **ACL Deny** | Student PC → Research Server (`200.24.5.20`) | Blocked | **Blocked** — 5 sent, 0 received (100% loss, Request timeout) |

### 2. Smart Link Failover Verification (`ACCESS-SW`)
- **Normal State:** `GE0/0/1` (`Master`) = **Active** (Flush Count `0`), `GE0/0/2` (`Slave`) = **Inactive** (Flush Count `0`).
- **Fault Simulation (`shutdown` on `GE0/0/1`):** `GE0/0/1` (`Master`) = **Inactive** (Flush Count `0`), `GE0/0/2` (`Slave`) = **Active** (Flush Count `1`). Ping from Admin PC to `192.168.20.10` succeeded.
- **Recovery:** Restored `GE0/0/1` using `undo shutdown`.

### 3. NAT Verification (`EDGE-Router`)
- **Static NAT (`display nat static`):** `GE0/0/1` maps global `200.24.5.20` ↔ inside `192.168.20.10` (`255.255.255.255`).
- **Outbound NAT (`display nat outbound`):** `GE0/0/1`, ACL `2000`, `200.24.5.10`, type `easyip`.
- **NAT ACL (`display acl 2000`):** 4 rules permitting `192.168.10.0/24` through `192.168.40.0/24`.
- **NAT Sessions (`display nat session`):** Verified active `ICMP` translation (`192.168.10.10:512` → `200.24.5.10:512` to `8.8.8.8:0`) and `TCP` session (`192.168.20.10:1050` → `200.24.5.10:1050` to `8.8.8.8:80`, `ESTABLISHED`).

---

## Repository Structure

```text
redundant-campus-network-huawei/
├── README.md
├── .gitignore
├── configs/
│   ├── edge-router.cfg
│   ├── core-sw.cfg
│   ├── dist-1.cfg
│   ├── dist-2.cfg
│   └── access-sw.cfg
├── docs/
│   └── .gitkeep           # Place Project-Report.docx here
└── topology/
    └── screenshots/
        └── .gitkeep       # Place eNSP .topo file and verification screenshots here
```
