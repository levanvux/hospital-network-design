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
 **For maintainable and scalable network administration, subnet 10.10.0.0/16 is assigned to Headquater, subnet 10.20.0.0/16 is assigned to Branch site.
 | VLAN | Network | Subnet Mask | Gateway |
