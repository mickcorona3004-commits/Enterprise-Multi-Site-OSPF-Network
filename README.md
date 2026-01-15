# Enterprise Multi-Site OSPF Network

## Project Overview
This project simulates an **enterprise multi-site network** built in **Cisco Packet Tracer**, focusing on **dynamic routing with OSPF**, **VLAN segmentation**, and **scalable network design**.

The lab demonstrates the implementation of industry best practices used in enterprise environments, including structured IP addressing, routing optimization, and logical network segmentation.

---

## Network Architecture
The network is composed of **four interconnected routers**, each representing a different site.  
Routers are connected using **point-to-point /30 links**, while each site contains multiple VLANs connected via access and distribution switches.

Key architectural components:
- Multi-site design
- Centralized dynamic routing using OSPF (Area 0)
- Router-on-a-stick for inter-VLAN routing
- DHCP services per site
- Layered switching model (access and distribution)

---

## Technologies & Protocols
- Cisco Packet Tracer
- OSPF (Open Shortest Path First)
- IEEE 802.1Q VLAN tagging
- Inter-VLAN Routing
- DHCP Relay (`ip helper-address`)
- Serial and Ethernet links
- Subnetting and VLSM

---

## IP Addressing Scheme

### Router-to-Router Links
Point-to-point links use /30 subnets for efficiency:
- 192.168.1.0/30
- 192.168.2.0/30
- 192.168.3.0/30

### LAN Networks per Site
- Site 1: 10.10.0.0/24
- Site 2: 10.20.0.0/24
- Site 3: 10.30.0.0/24
- Site 4: 10.40.0.0/24

Each LAN is further segmented into multiple VLANs to separate user, wireless, and management traffic.

---

## OSPF Design & Configuration
- OSPF Process ID: **1**
- Single-area design (**Area 0**)
- Manual Router-ID configuration
- OSPF adjacencies formed exclusively on router-to-router links
- LAN and VLAN interfaces configured as **passive-interface**
- Efficient route propagation across all sites

---

## Verification & Testing
Network functionality was validated using:
- OSPF neighbor verification
- OSPF routing table inspection
- End-to-end ICMP connectivity tests between hosts located in different sites
- Interface status verification to ensure link stability

---

## Best Practices Applied
- /30 addressing for point-to-point links
- Passive interfaces to reduce OSPF overhead and improve security
- Clear separation between routing and access layers
- Scalable addressing scheme suitable for future expansion

---

## Device Access Credentials (Lab Environment)
For consistency and ease of management in this lab environment, a common password was configured on all routers and switches.

- **Password:** `cisco123`
- **Service password-encryption:** Enabled

---

##  Author
**Miguel Corona Flores**  
Junior Network Engineer 