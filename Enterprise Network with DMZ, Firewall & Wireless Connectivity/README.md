# 🌐 Multi-Office Enterprise Network with Wired and Wireless Connectivity

## Overview

This project simulates a secure and scalable **multi-office enterprise network** using Cisco Packet Tracer. The network connects a **Head Office (HO)** with **two Branch Offices (BO1 & BO2)** through WAN links while supporting multiple departments, wireless connectivity, centralized services, and enterprise-level security.

The implementation demonstrates real-world networking concepts including VLAN segmentation, inter-VLAN routing, NAT, firewall deployment, DHCP, wireless networking, Syslog, NTP, and DMZ architecture. :contentReference[oaicite:0]{index=0}

---

# 🏢 Network Architecture

The enterprise network consists of:

## Head Office (HO)

- 3 Floors
- HR Department
- Finance Department
- Technical Department
- Management Department
- Employee Wi-Fi
- Guest Wi-Fi
- DMZ Web Server
- Firewall
- Syslog Server
- NTP Server

## Branch Office 1 (BO1)

- 2 Floors
- HR Department
- Finance Department
- Technical Department
- Management Department
- Employee Wi-Fi
- Guest Wi-Fi

## Branch Office 2 (BO2)

- 1 Floor
- HR Department
- Finance Department
- Technical Department
- Management Department
- Employee Wi-Fi
- Guest Wi-Fi

All offices are interconnected through WAN links, allowing secure communication and centralized management. :contentReference[oaicite:1]{index=1}

---

# 🌐 Network Features

- Multi-Office Enterprise Architecture
- Hierarchical Star Topology
- Wired & Wireless Connectivity
- VLAN Segmentation
- Inter-VLAN Routing
- DHCP Configuration
- NAT (Public–Private IP Translation)
- Firewall Deployment
- DMZ Implementation
- Syslog Server
- NTP Synchronization
- Enterprise Security Design
- WAN Connectivity
- Guest Wi-Fi Isolation
- Web Server Deployment

---

# 🏷️ VLAN Design

The network uses dedicated VLANs for:

| VLAN | Purpose |
|------|---------|
| HR | Human Resources |
| Finance | Finance Department |
| Technical | Technical Department |
| Management | Management Department |
| Employee Wi-Fi | Internal Wireless Users |
| Guest Wi-Fi | Guest Internet Access |
| Security VLAN | IP Cameras |
| Management VLAN | Syslog & Network Management |
| DMZ VLAN | Public Web Server |

Each department is logically separated to improve performance, simplify management, and enhance network security. :contentReference[oaicite:2]{index=2}

---

# 🔒 Security Features

- Firewall protecting the internal enterprise network
- DMZ for secure public web server access
- Access Control Lists (ACLs)
- VLAN-based traffic isolation
- Guest Wi-Fi restricted from internal resources
- Dedicated Security VLAN for IP Cameras
- NAT for secure Internet connectivity
- Centralized Syslog logging
- Time synchronization using NTP

These security mechanisms provide layered protection while ensuring reliable communication between offices. :contentReference[oaicite:3]{index=3}

---

# 📡 Networking Services

- VLAN Configuration
- Inter-VLAN Routing
- DHCP
- WAN Routing
- NAT Configuration
- Firewall Configuration
- Wireless Access Point Configuration
- Web Server Deployment
- Syslog Configuration
- NTP Configuration
- IP Addressing using VLSM

---

# 🖥️ Devices Used

### Networking Devices

- Cisco Packet Tracer
- Cisco Routers
- Cisco Catalyst Switches
- Wireless Access Points
- Firewall

### Servers

- Web Server
- Syslog Server
- NTP Server

### End Devices

- Desktop PCs
- Laptops
- IP Cameras

---

# 🛠️ Technologies Used

- Cisco Packet Tracer
- VLANs
- VLSM
- Inter-VLAN Routing
- DHCP
- NAT
- ACLs
- Firewall
- DMZ
- Syslog
- NTP
- WAN
- Wireless Networking

---

# ✅ Verification & Testing

The network was tested to verify:

- Communication between departments
- Communication between offices
- Inter-VLAN routing
- WAN connectivity
- DHCP functionality
- Web server accessibility
- Guest Wi-Fi restrictions
- Internet access using NAT
- Syslog logging
- NTP synchronization

Successful verification confirmed secure and reliable communication throughout the enterprise network. :contentReference[oaicite:4]{index=4}

---

# 💼 Skills Demonstrated

- Enterprise Network Design
- Campus & Multi-Site Networking
- VLAN Configuration
- Inter-VLAN Routing
- WAN Configuration
- DHCP Configuration
- NAT Configuration
- Firewall Deployment
- DMZ Design
- ACL Implementation
- Wireless Network Deployment
- Syslog Configuration
- NTP Configuration
- VLSM Subnetting
- IP Address Planning
- Network Security
- Network Troubleshooting

---

# 📸 Network Topology

![Enterprise Network](topology.png)

---

# 🎯 Project Purpose

This project was developed as part of the **Data Communication & Computer Networks (DCCN)** laboratory coursework for my **Bachelor of Computer Science**. It demonstrates the design and implementation of a secure, scalable enterprise network connecting multiple office locations using Cisco Packet Tracer.

The project showcases practical experience with enterprise networking concepts including routing, switching, VLAN segmentation, wireless networking, NAT, firewall deployment, DMZ architecture, centralized logging, and secure communication across multiple sites. :contentReference[oaicite:5]{index=5}