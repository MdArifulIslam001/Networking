
# Enterprise Multi-Site Network Design and Implementation
## Project Overview

Designed and implemented a medium-sized enterprise network infrastructure using Cisco Packet Tracer.

The simulated organization consists of a Headquarters (HQ) and a Branch Office connected through a WAN connection.

The project focuses on network segmentation, dynamic routing, network services, secure communication, and centralized network management.

## Network Technologies

- Cisco Packet Tracer
- IPv4 Addressing and Subnetting
- VLANs and IEEE 802.1Q Trunking
- Router-on-a-Stick Inter-VLAN Routing
- OSPF Dynamic Routing
- DHCP
- DNS and HTTP
- NAT/PAT
- Extended Access Control Lists (ACLs)
- SSH
- Switch Port Security

## Network Architecture

- Headquarters: Administration, Employees, Guest, Server and Management VLANs.
- Branch Office: Employees, Guest and Management VLANs.
- WAN connectivity between HQ and Branch.
- Simulated ISP connectivity through NAT/PAT.

## Implementation Highlights

1. Designed an enterprise network topology.
2. Implemented VLAN-based network segmentation.
3. Configured inter-VLAN routing using router subinterfaces.
4. Established WAN connectivity between two office locations.
5. Implemented OSPF for dynamic route exchange.
6. Configured DHCP pools for automatic IP assignment.
7. Deployed DNS and HTTP services.
8. Configured NAT/PAT for simulated internet access.
9. Implemented ACLs to isolate guest networks.
10. Configured SSH and switch port security.

## Testing and Validation

Network functionality was validated through:

- End-to-end connectivity testing.
- Inter-VLAN communication.
- DHCP address assignment.
- OSPF neighbor verification.
- DNS resolution and HTTP access.
- NAT translation verification.
- Guest network access restrictions.
- SSH connectivity.
- Port security verification.

## Project Files

- Cisco Packet Tracer topology (.pkt)
- Network topology diagram
- IP addressing plan
- Device configurations
- Testing evidence
- Technical documentation

## Future Improvements

- Implement a redundant WAN connection.
- Introduce a Layer 3 switch.
- Implement HSRP for gateway redundancy.
- Add a dedicated wireless network.
- Introduce centralized monitoring using SNMP and Syslog.

## Disclaimer

This is an educational network simulation project built using Cisco Packet Tracer. The ISP and internet environment are simulated.
