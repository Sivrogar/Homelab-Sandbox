# README.md

# Intro

Welcome to my Homelab documentation. This repository serves as a living record of my infrastructure, projects, and learning journey in IT and Cybersecurity.

I aim to document my infrastructure, lessons learned, errors, and solutions to demonstrate my technical growth and practical skills. All sensitive data has been redacted to maintain security.


## Tech Stack

- **Hypervisor:** Proxmox VE
- **OS:** Debian/Ubuntu (containers), Windows Server (legacy/sandbox)
- **Security:** Wazuh SIEM, Vaultwarden, Tailscale, Kali Linux
- **Media:** Jellyfin
- **Web/DB:** Apache, MySQL
- **Networking:** VLANs, Netgear Router, TP-Link Managed Switch


# Network Topology Showcasing

Network Segmentation with VLAN tagging

VPN Remote Access

Security Monitoring via Wazuh

Purposefully compromised host for security testing

# Architecure
Node 1 - Wazuh Host/Security Labs

Node 2 - Media Server/Streaming

Node 3 - Various Servers/ Game Hostings

# Infrastructure
2 Dell OptiPlex 3050 Micros- Intel i5-10500T, 32GB DDR4, 2 TB M.2, 1TB SATA SSD 

Dell OptiPlex 5080 Micro - Intel i5-10500T, 32GB DDR4, 2 TB M.2, 2TB 2.5" HDD

TPLink Managed switch

Netgear Router (VLAN Tagging)

All main OS's are currently Proxmox.


## Node 1: Security 

## CT100: Security Operations Center (SOC)

**Purpose:** Centralized log collection, SIEM monitoring, and security operations

**Containers:**
- Wazuh Dashboard — SIEM interface for log aggregation and threat detection
- Log Aggregation — centralized collection from all network nodes
- Vaultwarden — password manager with Tailscale for secure mobile access

**Key Skills Demonstrated:**
- SIEM deployment and configuration
- Log aggregation and correlation
- Threat detection and response
- Secure remote access (Tailscale)
- Password management and secrets handling

## CT102: Security Testing Sandbox

**Purpose:** Safe environment for penetration testing and malware analysis

**Containers:**
- Kali Linux — penetration testing tools and techniques
- Malware Analysis — isolated environment for examining malicious software

**Key Skills Demonstrated:**
- Penetration testing methodology
- Malware behavior analysis
- Vulnerability assessment
- Security tool utilization
- Isolated testing environments

## CT103: Compromised Host Simulation

**Purpose:** Adversary simulation for security testing and incident response practice

**Containers:**
- Windows Server — intentionally compromised with keylogger and trojan

**Note:** Removed from the network after testing to prevent unauthorized access.

**Key Skills Demonstrated:**
- Adversary emulation
- Incident response procedures
- Compromise detection and eradication
- Security hardening verification

  


## Node 2: Media Server
**Purpose:** Centralized media storage and streaming.

**Containers:**
- Jellyfin Server - Media transcoder and streaming interface
- Media Storage - Persistent Volume for media files
- Media Collection - Library structure and metadata


**Key Skills Demonstrated:**
- Containerized media server deployment
- Persistent storage management
- Network access configuration
- Media transcoding setup
  
## Node 3: Enterprise Server Sandbox

**Purpose:** Development and testing environment for enterprise services

**Containers:**
- Apache Web Server — HTTP server configuration and management
- MySQL Database — database administration and optimization
- Game Server — multiplayer server setup with monitoring

**Key Skills Demonstrated:**
- Web server configuration and security
- Database management and backup strategies
- Service monitoring and alerting
- Automated backup procedures
- Development and troubleshooting methodology


# Quick Links
Here I will place any quick links to better traverse this repo for ease of use.





## Disclaimer

This repository contains documentation of a personal homelab environment. All configurations are for educational purposes. Any references to security tools are for authorized testing only.
This is also a work in progress.


























































