# 📡 Networking Fundamentals for SOC Analysts
## Day 8 of 50 — #50DaysOfCybersecurity

---

## Overview
Strong networking knowledge is the foundation of 
SOC analysis. This document covers the core 
networking concepts every SOC analyst uses daily; IP addressing, subnetting and the OSI model.

---

## IP Addressing

### Public vs Private IPs
| Type | Visibility | Example |
|---|---|---|
| Public | Visible on internet | 102.89.45.201 |
| Private | Internal network only | 192.168.1.105 |

### Private IP Ranges
| Range | Used for |
|---|---|
| 10.0.0.0/8 | Large corporate networks |
| 172.16.0.0/12 | Medium networks |
| 192.168.0.0/16 | Home and small office |

### NAT (Network Address Translation)
pfSense translates between private and public IPs:
- Outgoing: private → public
- Incoming: public → private

---

## Subnetting

### What is Subnetting?
Divides one large network into smaller isolated
segments — limiting attack spread and controlling
who can communicate with who.

### Common Subnets
| CIDR | Subnet Mask | Usable Hosts |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /16 | 255.255.0.0 | 65,534 |
| /8 | 255.0.0.0 | 16 million |

### Security Relevance
- Firewall rules written per subnet
- Cross-subnet traffic = potential lateral movement
- Segmentation limits blast radius of attacks

---

## OSI Model

| Layer | Name | Protocols | Attack |
|---|---|---|---|
| 7 | Application | HTTP, DNS | Brute force |
| 6 | Presentation | SSL/TLS | SSL stripping |
| 5 | Session | Sessions | Hijacking |
| 4 | Transport | TCP, UDP | Port scan |
| 3 | Network | IP | IP spoofing |
| 2 | Data Link | MAC | ARP poison |
| 1 | Physical | Cables | Wiretap |

---

## Key Takeaways
- Every attack maps to an OSI layer
- Subnetting is the foundation of network security
- Private IPs never appear on the public internet

---

## 👤 Author
Fredrick Agufenwa

Cybersecurity Student | SOC & Threat Detection
