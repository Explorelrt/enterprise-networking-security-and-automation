# Multi-area OSPF Enterprise Network

## Project Overview
This project demontrates the set up of enterprise network with multi-area OSPF with a central Backbone Area 0 connecting regional/departmental Area 1 and Area 2 through Area Border Routers (ABRs). Enterprise hardening is implemented on routers to reduce attack surface and securing infrastructure. The design is built in Cisco Packet Tracer with 4331 and 4321 routers, 2960 switchs and end devices placed in different areas.

## Objectives
- Building topology and configuring routers.
- Veryifing inter-area routing and saving configurations. 
- Enterprise hardening and verification. 

## Tools and Technologies
- Cisco Packet Tracer
- Networking Devices
- Network Media
- OSPF

## IP Addressing

| Area | Router | Port | Network | Assigned IP | 
|------|--------|------|---------|-------------|
| Area 0 | Enterprise-ASBR |     |.   |.       |
| Area 0 | Enterprise-Backbone-R1 | g0/0/0 | 10.0.0.0/30 | 10.0.0.1 |
| Area 0 | Enterprise-Backbone-R2 | g0/0/0 | 10.0.0.0/30 | 10.0.0.2 |
| Area 1 | Enterprise-Backbone-R1 | g0/0/1 | 10.1.0.0/30 | 10.1.0.1 |
| Area 1 | Enterprise-Backbone-R2 | g0/0/1 | 10.2.0.0/30 | 10.2.0.1 |
| Area 0 | Enterprise-ABR-R3 | g0/0/0 | 10.1.0.0/30 | 10.1.0.2 |
| Area 0 | Enterprise-ABR-R4 | g0/0/0 | 10.2.0.0/30 | 10.2.0.2 |
| Area 1 | Enterprise-ABR-R3 | g0/0/1 | 192.168.10.0/24 | 192.168.10.1 |
| Area 1 | Enterprise-ABR-R4 | g0/0/1 | 192.168.20.0/24 | 192.168.20.1 | 

## Network Topology
<img alt="01-network-topology" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/01-network-topology.png" />

## Configuration and IP Addressing
- Configure IP addresses on R1 Backbone and ABR links. 
<img alt="02-R1-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/02-R1-configuration.png" />

- Configure IP addresses on R2 Backbone and ABR links.
<img alt="03-R2-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/03-R2-configuration.png" />

- Configure IP addresses on R3 ABR links.
<img alt="04-R3-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/04-R3-configuration.png" />

- Configure IP addresses on R4 ABR links.
<img alt="05-R4-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/05-R4-configuration.png" />

- Configure IP addresses on Enterprise-PC1.
<img alt="06-PC1-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/06-PC1-configuration.png" />

- Configure IP addresses on Enterprise-PC2.
<img alt="07-PC2-configuration" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/07-PC2-configuration.png" />

- Verify connectivity to default gateway from PC.
<img alt="08-ping-verify" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/08-ping-verify.png" />

## Enable Multi-area OSPF on All Routers
- Configure OSPF on R1 with explicit router IDs and place transit/LAN networks into their matching areas.
<img alt="09-R1-OSPF" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/09-R1-OSPF.png" />

- Configure OSPF on R2 with explicit router IDs and place transit/LAN networks into their matching areas.
<img alt="10-R2-OSPF" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/10-R2-OSPF.png" />

- Configure OSPF on R3 with explicit router IDs and place transit/LAN networks into their matching areas.
<img alt="11-R3-OSPF" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/11-R3-OSPF.png" />

- Configure OSPF on R4 with explicit router IDs and place transit/LAN networks into their matching areas.
<img alt="12-R4-OSPF" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/12-R4-OSPF.png" />

## Verify Inter-area Routing and Save Configurations
- Run show ip ospf neighbor on R1 and confirm adjacent neighbors reach state and save configuration.
<img alt="13-R1-verify" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/13-R1-verify.png" />

- Run show ip ospf neighbor on R2 and confirm adjacent neighbors reach state and save configuration.
<img alt="14-R2-verify" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/14-R2-verify.png" />

- Run show ip ospf neighbor on R3 and confirm adjacent neighbors reach state and save configuration.
<img alt="15-R3-verify" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/15-R3-verify.png" />

- Run show ip ospf neighbor on R4 and confirm adjacent neighbors reach state and save configuration.
<img alt="16-R4-verify" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/16-R4-verify.png" />

- Ping PC2 from PC1.
<img alt="19-ping-PC1-to-PC2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/19-ping-PC1-to-PC2.png" />

## Enterprise Hardening and Verification
- Add passive-interface on R3 so OSPF Hello packet are not sent onto user LANs.
<img alt="17-R3-passive-interface" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/17-R3-passive-interface.png" />

- Add passive-interface on R4 so OSPF Hello packet are not sent onto user LANs.
<img alt="18-R4-passive-interface" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/multi-area-OSPF-enterprise-network/screenshots/18-R4-passive-interface.png" />

