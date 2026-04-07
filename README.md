# Multi-Site Enterprise Network Simulation (Cisco Packet Tracer)

## 📌 Overview

This project simulates a real-world enterprise network connecting a Headquarters (HQ) with two branch offices (SO-A and SO-B). It demonstrates core networking concepts including VLAN segmentation, routing, centralized services, security, and network stability.

---

## 🧱 Network Architecture

* 3 Sites: HQ, SO-A, SO-B
* Each site contains 3 PCs
* VLANs:

  * VLAN 10: Users
  * VLAN 20: Servers
  * VLAN 99: Management
* WAN Links:

  * HQ ↔ SO-A: 10.225.1.0/30
  * HQ ↔ SO-B: 10.255.2.0/30

---

## ⚙️ Implemented Features

### 🔹 Task 1–2: Network Design & IP Addressing

* Structured IP scheme using Class A addressing (10.x.x.x)
* Subnetting for LANs and /30 WAN links

### 🔹 Task 3: VLAN Segmentation

* Created VLANs for users, servers, and management
* Assigned switch ports and configured trunk links

### 🔹 Task 4: Inter-VLAN Routing

* Implemented Router-on-a-Stick using subinterfaces

### 🔹 Task 5: Central Services

* Configured DHCP for automatic IP assignment
* Configured DNS for internal hostname resolution

### 🔹 Task 6: Internet Access

* Connected ISP router to SO-B
* Configured NAT (overload) for internet simulation

### 🔹 Task 7: Security

* Enabled SSH for secure management
* Configured ACLs for restricted access
* Enabled Port Security and disabled unused ports

### 🔹 Task 8: Layer 2 Stability

* Enabled Rapid PVST+
* Set HQ as root bridge
* Configured PortFast and BPDU Guard

### 🔹 Task 9: Testing & Verification

* Verified connectivity across all VLANs and sites
* Tested DNS resolution and internet access
* Validated security and STP configurations

---

## 🛠 Troubleshooting Example

Issue: Internal PCs could not reach the ISP network
Cause: Missing NAT configuration and incorrect routing
Solution:

* Configured NAT overload on SO-B
* Assigned inside/outside interfaces
* Added default routes on routers
  Result: Restored full end-to-end connectivity

---

## ✅ Outcome

A fully functional, secure, and scalable enterprise network simulation demonstrating real-world networking skills aligned with CCNA-level concepts.

---

## 📂 Tools Used

* Cisco Packet Tracer
* CLI Configuration (IOS)

---

## 📎 Future Improvements

* Implement dynamic routing (OSPF)
* Add firewall policies
* Integrate cloud services

---
