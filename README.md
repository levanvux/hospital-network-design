# Network Design For SmartCare - An Enterprise Hospital System

![Logical Topology](logical-topology.png)

## Overview
- 2 sites: Headquarter & Branch
- Headquarter roles: medical examination, patient data storage and providing web server for external uses.
- Branch: online examination, online training and connectivity to headquarter.
- Both have CCTV system, WiFi access for internal uses and separated WiFi public for guests.
- 2 sites communicate through a secure VPN tunnel.

## Configuration
- At Headquarter:
  -  Router Gateway: IPSec VPN with Branch, NAT Overload, OSPF with internal devices
  -  Core Switch Layer 3: Backbone, Trunking, OSPF
  -  Distribution Switch Layer 3: Inter-VLAN Routing, HSRP, Extended ACL, OSPF
  -  Access Swtich Layer: providing ports for end users
- At Branch:
  - Router Gateway: IPSec VPN with Branch, NAT Overload
  - Core Switch Layer 3: Backbone, Inter-VLAN Routing, Extended ACL
  - Access Swtich Layer: providing ports for end users

 ## IP addresses 
 *For maintainable and scalable network administration, subnet 10.10.0.0/16 is assigned to Headquater, subnet 10.20.0.0/16 is assigned to Branch site.*
 
| Site | VLAN | Network | Subnet Mask | Gateway | Use Case |
|---|---|---|---|---|---|
| Headquarter | 10 | 10.10.10.0 | 255.255.255.0 | 10.10.10.1 | IT Administration |
| Headquarter | 20 | 10.10.20.0 | 255.255.255.0 | 10.10.20.1 | Office Staff |
| Headquarter | 30 | 10.10.30.0 | 255.255.255.0 | 10.10.30.1 | Medical Examination & Medical Devices |
| Headquarter | 40 | 10.10.40.0 | 255.255.255.0 | 10.10.40.1 | CCTV System |
| Headquarter | 50 | 10.10.50.0 | 255.255.255.0 | 10.10.50.1 | Datacenter |
| Headquarter | 70 | 10.10.70.0 | 255.255.255.0 | 10.10.70.1 | Private Staff WiFi |
| Headquarter | 80 | 10.10.80.0 | 255.255.255.0 | 10.10.80.1 | Public Guest WiFi |
| Headquarter | 120 | 10.10.120.0 | 255.255.255.0 | 10.10.120.1 | DMZ |
| Branch | 10 | 10.20.10.0 | 255.255.255.0 | 10.20.10.1 | IT Administration |
| Branch | 20 | 10.20.20.0 | 255.255.255.0 | 10.20.20.1 | Office Staff |
| Branch | 30 | 10.20.30.0 | 255.255.255.0 | 10.20.30.1 | Medical Examination & Training |
| Branch | 40 | 10.20.40.0 | 255.255.255.0 | 10.20.40.1 | CCTV System |
| Branch | 70 | 10.20.70.0 | 255.255.255.0 | 10.20.70.1 | Private Staff WiFi |
| Branch | 80 | 10.20.80.0 | 255.255.255.0 | 10.20.80.1 | Public Guest WiFi |
