# 🔐 Secure University Campus Network Design

## Overview

This project simulates a **secure and scalable university campus network** using **Cisco Packet Tracer**. The network connects multiple campus departments through a centralized multilayer switch while providing logical segmentation using Virtual LANs (VLANs), efficient Inter-VLAN Routing, and enterprise-level security mechanisms.

In addition to designing the campus infrastructure, the project implements **Access Control Lists (ACLs)**, **Port Security**, **Wireless Networking**, and **DHCP services** to improve security, scalability, and network management, reflecting real-world enterprise networking practices.

---

## 🏫 Network Architecture

The network consists of the following campus sections:

- Academic Block
- Administrative Block
- Library
- Hostel
- Core Multilayer Switch
- Edge Router
- Wireless Access Points

Each department is assigned its own VLAN to improve network organization, security, and traffic management while allowing controlled communication through Inter-VLAN Routing.

---

## 🌐 VLAN Configuration

| VLAN ID | Department |
|---------:|------------|
| 10 | Faculty |
| 20 | Students |
| 30 | Administration |
| 40 | Secretary |
| 50 | Library Books Database |
| 60 | Librarian |
| 70 | Hostel Guests |
| 80 | Hostel Students |
| Wireless VLANs | Wi-Fi Clients |

---

## 🚀 Networking Features

- Department-wise VLAN segmentation
- Inter-VLAN Routing using a Cisco Catalyst 3560 Multilayer Switch
- Hierarchical campus network design
- Separate Academic, Administrative, Library, and Hostel networks
- Centralized Layer 3 switching architecture
- Router connectivity for external network access
- Structured IP addressing
- Trunk configuration between switches
- Wireless network deployment
- DHCP configuration for wireless clients

---

## 🔒 Security Features

- Port Security on access switch ports
- Sticky MAC Address Learning
- Port Violation Protection
- Access Control Lists (ACLs)
- Guest Network Restrictions
- Student VLAN blocked from accessing the Administration VLAN
- Protection of the Library Books Database
- Secure communication between VLANs

---

## 🖥️ Devices Used

### Networking Devices

- Cisco Packet Tracer
- Cisco 1941 Router
- Cisco Catalyst 3560 Multilayer Switch
- Cisco Catalyst 2960 Switches
- Wireless Access Points

### End Devices

- Desktop PCs
- Laptops

---

## 🛠️ Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs
- Inter-VLAN Routing
- Layer 3 Switching
- Access Control Lists (ACLs)
- Port Security
- DHCP
- Wireless Networking
- Trunk Configuration

---

## 💡 Skills Demonstrated

- Campus Network Design
- Enterprise Network Architecture
- VLAN Configuration
- Network Segmentation
- Layer 2 Switching
- Layer 3 Switching
- Inter-VLAN Routing
- Router Configuration
- Switch Configuration
- Access Control Lists (ACLs)
- Port Security
- DHCP Configuration
- Wireless Network Deployment
- IP Addressing
- Network Troubleshooting

---

## 📸 Network Topology

### Basic Campus Network

![Basic Campus Network](University-Campus-Network-Design.png)

### Secure Campus Network

![Secure Campus Network](v2-Secure-University-Campus-Network-Design.png)

---

## 📂 Repository Contents

```text
Secure-University-Campus-Network-Design/
│
├── README.md
├── Basic-Network/
│   ├── University-Campus-Network-Design.pkt
│   └── University-Campus-Network-Design.png
│
└── Secure-Network/
    ├── Secure-University-Campus-Network-Design.pkt
    └── v2-Secure-University-Campus-Network-Design.png
```

---

## 🎯 Project Purpose

This project was developed as part of my **Bachelor of Computer Science** coursework to demonstrate practical networking concepts used in enterprise and campus environments. Beginning with a scalable VLAN-based campus network, the project was further enhanced by implementing enterprise security features such as Access Control Lists (ACLs), Port Security, Wireless Networking, and DHCP services.

The project demonstrates hands-on experience in designing, configuring, securing, and troubleshooting a modern campus network using Cisco Packet Tracer.