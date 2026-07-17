
# ENTERPRISE NETWORKING
This repo contains my more advanced networking projects, my network design undergoes different stages as I improve the versions by implementing networking concepts.
Each branch contains a different version with a specific concept implemented.
The concepts are implemented in the order;

Enterprise-Network

main
│
├── Static Routing
│
├── vlan
│
├── acl-security
│
├── ospf
│
├── nat
│
├── ssh
│
└── ipv6

**#MAIN - Static IP Configuration and Subnetting**
A learning PT project where I subnet and configure a medium enterprise network manually.
# Cisco Packet Tracer Enterprise Network Project

## Manual IPv4 Addressing, Subnetting & Static Routing in a Three-Site Ring Topology

---

## Table of Contents

* Project Overview
* Objectives
* Network Architecture
* Network Topology
* Site Description
* Network Devices
* IP Addressing Scheme
* WAN Addressing
* LAN Addressing
* Server Infrastructure
* Routing Design
* Connectivity Testing
* Project Features
* Skills Demonstrated
* Future Improvements
* Repository Structure
* Software Requirements
* Author

---

# Project Overview

This project is a simulation of a medium-sized enterprise network designed using **Cisco Packet Tracer**. The objective was to build an interconnected network from scratch while manually configuring every network device without the use of automatic addressing protocols.

The network consists of **three geographically separated sites** connected using a **ring topology**, allowing each site to communicate with the others through dedicated point-to-point WAN links.

Unlike many Packet Tracer projects that rely on DHCP or dynamic routing protocols, this project focuses on strengthening the fundamentals of networking by manually configuring:

* IPv4 addressing
* Subnetting
* Router interfaces
* Static routes
* Default gateways
* Server connectivity
* End-to-end communication

This project simulates a small enterprise where **Kuala Lumpur (KL)** acts as the headquarters hosting all enterprise services, while **Johor Bahru (JB)** and **Penang (PN)** represent branch offices connected to the headquarters.

---

# Objectives

The project was developed to practice and demonstrate the following networking concepts:

* Manual IPv4 address configuration
* IPv4 subnetting
* LAN segmentation
* Point-to-point WAN configuration
* Static routing
* Enterprise network design
* Inter-site communication
* Router configuration
* Network troubleshooting
* Connectivity verification using ICMP

---

# Network Architecture

The enterprise network consists of three routers interconnected in a **ring topology**.

Unlike a star topology where one router acts as the central hub, each router in this design maintains direct WAN links with the other two routers, providing multiple communication paths throughout the network.

This architecture improves network resilience because traffic can be rerouted through an alternative path if one WAN connection becomes unavailable (provided the routing configuration supports failover).

---

# Network Topology

```
                           10.0.0.0
                 +-----------------------+
                 |                       |
                 |                       |
           KL Router               Penang Router
                 \                   /
                  \                 /
                12.0.0.0       11.0.0.0
                    \           /
                     \         /
                      \       /
                      JB Router
```

---

# Site Description

## Kuala Lumpur (Headquarters)

KL serves as the enterprise headquarters.

It contains:

* Main Server Network
* Marketing Department
* IT Department
* Finance Department
* Human Resource Department

All enterprise servers are located here.

---

## Johor Bahru Branch

JB contains three departmental LANs:

* IT
* Marketing
* Finance

---

## Penang Branch

Penang also contains three departmental LANs:

* IT
* Marketing
* Finance

---

# Network Devices

| Device   | Quantity |
| -------- | -------: |
| Routers  |        3 |
| Switches |       11 |
| Servers  |        4 |
| PCs      |       10 |

---

## Routers

* KL Router
* JB Router
* Penang Router

---

## Servers

Located at KL Headquarters:

* DNS Server
* Web Server
* Mail Server
* FTP Server

---

## Switches

### Kuala Lumpur

* Main Switch
* Marketing
* IT
* Finance
* HR

### Johor Bahru

* JB-IT
* JB-Marketing
* JB-Finance

### Penang

* PN-IT
* PN-Marketing
* PN-Finance

---

# Network Addressing Plan

The network consists of:

* **11 LAN subnets**
* **3 WAN point-to-point networks**

**Total IPv4 Networks = 14**

---

# WAN Addressing

## KL ↔ Penang

| Router | IP Address |
| ------ | ---------- |
| KL     | 10.0.0.2   |
| Penang | 10.0.0.1   |

---

## KL ↔ JB

| Router | IP Address |
| ------ | ---------- |
| KL     | 12.0.0.2   |
| JB     | 12.0.0.1   |

---

## JB ↔ Penang

| Router | IP Address |
| ------ | ---------- |
| JB     | 11.0.0.2   |
| Penang | 11.0.0.1   |

---

# LAN Addressing

## Kuala Lumpur (Headquarters)

| Department     | Router Interface |
| -------------- | ---------------- |
| Server Farm    | 200.0.0.1        |
| Marketing      | 200.0.1.1        |
| IT             | 200.0.2.1        |
| Finance        | 200.0.3.1        |
| Human Resource | 200.0.4.1        |

---

## Johor Bahru

| Department | Router Interface |
| ---------- | ---------------- |
| Finance    | 200.0.8.1        |
| Marketing  | 200.0.9.1        |
| IT         | 200.0.10.1       |

---

## Penang

| Department | Router Interface |
| ---------- | ---------------- |
| Finance    | 200.0.5.1        |
| Marketing  | 200.0.6.1        |
| IT         | 200.0.7.1        |

---

# Host Addressing Strategy

Every subnet follows a consistent addressing policy.

* Router interface receives the **first usable IP address**.
* End devices receive the next available addresses.
* The router interface acts as the default gateway for all hosts within that subnet.

Example:

| Device          | IP Address |
| --------------- | ---------- |
| Router          | 200.0.2.1  |
| PC              | 200.0.2.2  |
| Default Gateway | 200.0.2.1  |

This approach provides a structured and predictable addressing scheme, simplifying network management and troubleshooting.

---

# Server Infrastructure

All enterprise services are centralized at the Kuala Lumpur Headquarters.

| Service | Purpose         |
| ------- | --------------- |
| DNS     | Name Resolution |
| Web     | Website Hosting |
| Mail    | Email Services  |
| FTP     | File Transfer   |

Centralizing these services allows users from all branch offices to access common enterprise resources through the routed network.

---

# Routing Design

Routing between all three sites is implemented using **static routes**.

Each router contains manually configured routes directing traffic toward remote LANs through the appropriate neighboring router.

The routing configuration enables communication between:

* KL ↔ JB
* KL ↔ Penang
* JB ↔ Penang

Because the routers form a ring topology, each site has two neighboring routers, creating multiple possible paths between branch offices.

This project intentionally uses static routing to reinforce understanding of route configuration and next-hop selection before introducing dynamic routing protocols such as RIP or OSPF.

---

# Connectivity Testing

Network functionality was verified using **ICMP Ping**.

Successful tests included:

* PC to default gateway
* PC to local servers
* Branch PC to HQ servers
* JB to Penang communication
* Penang to KL communication
* End-to-end communication across all three sites

Example:

```
PC (Penang)
      ↓
Penang Router
      ↓
KL Router
      ↓
Web Server
```

The first ping request may time out due to the Address Resolution Protocol (ARP) process. Once the MAC address is learned, subsequent packets are delivered successfully.

Typical output:

```
Packets: Sent = 4
Received = 3
Lost = 1 (25% loss)
```

This behavior is expected in newly established communications and does not indicate a routing failure.

---

# Design Decisions

Several design principles were followed during implementation:

* Manual configuration of every network device
* Dedicated subnet for each department
* Separate point-to-point WAN links
* Headquarters hosts all enterprise servers
* Consistent IP addressing across all LANs
* Ring topology for inter-site connectivity
* Static routing to reinforce routing fundamentals

---

# Skills Demonstrated

This project demonstrates practical knowledge in:

* IPv4 Addressing
* Manual IP Configuration
* IPv4 Subnetting
* Router Configuration
* Switch Configuration
* Static Routing
* Enterprise LAN Design
* WAN Design
* Point-to-Point Networking
* ICMP Testing
* Network Troubleshooting
* Cisco Packet Tracer

---

# Future Improvements

Potential enhancements for future versions of this project include:

* Implementing OSPF for dynamic routing
* VLAN segmentation
* Router-on-a-Stick configuration
* DHCP server deployment
* Network Address Translation (NAT/PAT)
* Access Control Lists (ACLs)
* SSH for secure remote router management
* Redundant server infrastructure
* IPv6 implementation
* Network monitoring using SNMP

---

# Repository Structure

```
Cisco-Enterprise-Network/
│
├── README.md
├── Networking course project.pkt
├── Topology.png
```

---

# Software Requirements

* Cisco Packet Tracer 8.2 or later
* Windows, Linux, or macOS

---

# Key Learning Outcomes

Through this project, I gained practical experience in:

* Designing a multi-site enterprise network from the ground up.
* Applying subnetting techniques to create multiple LAN and WAN networks.
* Configuring router interfaces with manually assigned IPv4 addresses.
* Implementing static routing to enable communication between remote networks.
* Structuring a hierarchical addressing scheme for ease of management.
* Verifying connectivity using ICMP and troubleshooting routing issues.
* Understanding how ring topologies provide alternative communication paths and improve network resilience.

---

# Author

**Margret Wafula**
Bachelor of Information Systems and Technology (IST)
United States International University – Africa (USIU-Africa)

---

## License

This project was developed for educational purposes as part of networking coursework and hands-on practice using Cisco Packet Tracer. It is intended to demonstrate proficiency in manual IPv4 addressing, subnetting, static routing, and enterprise network design. Feel free to fork or reference the project for learning, provided appropriate credit is given.
