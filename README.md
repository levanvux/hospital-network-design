# Network Design For SmartCare - An Enterprise Hospital System
## Network Topology
![Logical Topology](logical-topology.png)

## Structural Overviews
* **Headquarter (Thu Duc):** Implements a 3-tier hierarchical network design (Core - Distribution - Access) distributed across a 3-story building.
* **Branch (District 3):** Implements a cost-effective Collapsed Core network design for single-floor medical operations.

## Tech Stack & Key Features

* **High Availability (HA):** Configured HSRP (Active/Standby) on Distribution Switches and dynamic routing via OSPFv2 (Area 0) for sub-3s failure recovery.
* **Secure Connectivity:** Established IPsec Site-to-Site VPN tunnel between Headquarter and Branch to safeguard patient data (HIS/PACS) over the Internet.
* **Network Segmentation:** Implemented VLANs and 802.1Q Trunking to isolate traffic domains.
* **Granular Security:** Applied Extended ACLs to strictly isolate Public Guest WiFi and DMZ servers from the core hospital database.
* **Automated Services:** Configured centralized DHCP Pools for end-user devices, CCTV, and Access Points.

## 🧭 Core Configuration Matrix

### Headquarter (HQ)
* **Router Gateway:** Dual-Peer IPsec VPN, NAT Overload (with NAT Bypass via ACL), and OSPF.
* **Core Switch (L3):** Routed Ports (`no switchport`), Point-to-Point `/30` links, and OSPF backbone.
* **Distribution Switch (L3):** SVI Inter-VLAN Routing, HSRP, Extended ACLs, and DHCP Server.
* **Access Switch (L2):** VLAN access ports and `802.1Q` Uplink Trunking.

### Branch (BR)
* **Router Gateway:** IPsec VPN, NAT Overload, and Static Routing.
* **Core Switch (L3):** Collapsed Core architecture handling SVI Inter-VLAN, DHCP, and Extended ACLs.
* **Access Switch (L2):** VLAN access ports and Uplink Trunking.

---

## IP Addressing & VLAN Scheme

* **HQ Subnet:** `10.10.0.0/16`
* **Branch Subnet:** `10.20.0.0/16`

| Site | VLAN | Subnet | Gateway | Description |
| :--- | :---: | :--- | :--- | :--- |
| **Headquarter** | `10` | `10.10.10.0/24` | `10.10.10.1` | IT Administration |
| | `20` | `10.10.20.0/24` | `10.10.20.1` | Office Staff |
| | `30` | `10.10.30.0/24` | `10.10.30.1` | Medical Devices & Examination |
| | `40` | `10.10.40.0/24` | `10.10.40.1` | CCTV Security System |
| | `50` | `10.10.50.0/24` | `10.10.50.1` | Internal Data Center |
| | `70` | `10.10.70.0/24` | `10.10.70.1` | Private Staff WiFi |
| | `80` | `10.10.80.0/24` | `10.10.80.1` | Public Guest WiFi (Isolated) |
| | `120`| `10.10.120.0/24`| `10.10.120.1`| DMZ (Public Web Server) |
| **Branch** | `10` | `10.20.10.0/24` | `10.20.10.1` | IT Administration |
| | `20` | `10.20.20.0/24` | `10.20.20.1` | Office Staff |
| | `30` | `10.20.30.0/24` | `10.20.30.1` | Online Medical Training |
| | `40` | `10.20.40.0/24` | `10.20.40.1` | CCTV Security System |
| | `70` | `10.20.70.0/24` | `10.20.70.1` | Private Staff WiFi |
| | `80` | `10.20.80.0/24` | `10.20.80.1` | Public Guest WiFi (Isolated) |

