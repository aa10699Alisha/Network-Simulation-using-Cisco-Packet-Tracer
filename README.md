{\rtf1\ansi\ansicpg1252\cocoartf2867
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Network Simulation using Cisco Packet Tracer\
\
## Overview\
\
This repository contains a network simulation project using **Cisco Packet Tracer**. The project demonstrates the design and implementation of hierarchical LAN networks, DHCP configuration, dynamic routing with **OSPF**, and inter-domain routing across multiple Autonomous Systems (AS) using **BGP**.  \
\
The work is divided into two main exercises:  \
\
1. **Exercise 1:** Hierarchical LAN network with DHCP and OSPF for intra-domain routing.  \
2. **Exercise 2:** Multi-Autonomous System network with BGP for inter-domain routing, including OSPF-BGP redistribution for full connectivity.  \
\
\
---\
\
## Exercise 1 \'96 LAN Network with OSPF\
\
**Objective:**  \
Design a hierarchical network with a central router and six branch LANs. Each LAN includes a router, switch, two PCs, and a DHCP server. Devices communicate dynamically using **OSPF**.  \
\
**Key Steps:**  \
\
1. **Network Creation:**  \
   - Central router connects to Internet, HTTP server, and six branch routers.  \
   - Each branch LAN has a dedicated DHCP server, switch, and two end devices.  \
   - Copper straight-through cables connect all devices.  \
\
2. **DHCP Configuration:**  \
   - Each DHCP server assigns IP addresses automatically to PCs.  \
   - Default gateways configured to the local router interface.  \
   - Static IP exclusions prevent conflicts.  \
\
3. **OSPF Implementation:**  \
   - Each router assigned a unique Router ID.  \
   - Central router network statement includes all subnets.  \
   - Edge routers advertise local LAN subnets.  \
   - Verification commands used:  \
     - `show ip interface brief`  \
     - `show ip ospf neighbor`  \
     - `show ip route`  \
\
4. **Subnetworks:**  \
   - 6 LAN subnets (one per edge router)  \
   - 6 point-to-point subnets connecting central router to edge routers  \
   - 1 subnet to Internet router  \
   - 1 subnet to HTTP server  \
   - 1 management VLAN on central router  \
   - **Total:** 15 subnetworks  \
\
**Outcome:**  \
OSPF formed neighbor relationships, dynamically learned routes, and enabled full connectivity across all LANs.  \
\
---\
\
## Exercise 2 \'96 Multi-Autonomous System Network with BGP\
\
**Objective:**  \
Create six Autonomous Systems (AS1\'96AS6) and configure **BGP** for inter-domain routing, enabling connectivity from internal LAN hosts in AS1 to a web server in AS4.  \
\
**Key Steps:**  \
\
1. **Topology Setup:**  \
   - Linear AS structure from AS1 \uc0\u8594  AS6.  \
   - AS4 hosts a web server (10.6.0.1/29).  \
   - Routers configured with unique BGP Autonomous System Numbers (ASNs).  \
\
2. **BGP Configuration:**  \
   - Peering established between each AS using internal interface IPs.  \
   - OSPF-BGP redistribution implemented to allow LAN reachability.  \
\
3. **Verification:**  \
   - Ping tests confirmed end-to-end connectivity from AS1 hosts to the web server in AS4.  \
   - Routes successfully advertised and learned across OSPF and BGP domains.  \
\
**Outcome:**  \
Full inter-domain connectivity achieved with scalable routing architecture using BGP and intra-domain routing using OSPF.  \
\
---\
\
## Learning Outcomes\
\
- Design hierarchical LAN networks with DHCP-enabled devices  \
- Configure dynamic routing using **OSPF**  \
- Set up multiple Autonomous Systems and configure **BGP**  \
- Implement OSPF-BGP redistribution for end-to-end connectivity  \
- Verify network configurations using Packet Tracer commands and ping tests  \
- Understand scalable and modular network architecture for real-world deployment\
}