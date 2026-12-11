# README.md
# Intro
Hello, this is my documentation for my current homelab setup, as I am a very passionate for IT, Cybersecurity and all things nerdy.
This repo is also a mean to develop possibly more skills and Document my journey into a hopefully fruitful hobby and career.
I will include all that I can without breaching my own security and document my infrastructure, notes, errors, corrections and anything else that would be deemed as project worthy.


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


# Node 1 InDepth
This Node was meant to be a sandbox and log collection for my overall Network collecting logs from all nodes and even my main PC all for the sake of learning and developing skills.



Containers are as follows:
CT100: Wazuh Dashboard, SIEM Collection and log aggregation.

CT101: Vaultwarden Host with Tailscale for mobile access.

CT102: Kali Linux sandbox, malware analysis and penetration testing CT.

CT103: Intentionally compromised Windows Server with a Keylogger and Trojan inside. (Removed from network for security reasons.)


# Node 2 InDepth
**Purpose**

Centralized media storage and streaming.

**Containers:**
-Jellyfin Server - Media transcoder and streaming interface
-Media Storage - Persistent Volume for media files
-Media Collection - Library structure and metadata

# Node 3 InDepth
This node is meant to be a collection of various servers ranging from Games to more enterprise familiarity servers.

Containers are as follows:

CT100: Game Server, automatic backup and alerting.

CT101: Apache webserver and MySQL Database familiarity.

CT101 is my sandbox for making and breaking all things server related and developing skills associated with them.





# Quick Links
Here I will place any quick links to better traverse this repo for ease of use.

































































