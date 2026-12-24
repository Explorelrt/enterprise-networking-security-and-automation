# PROJECT OVERVIEW
## Project Title
Design and Implementation of a Secure, Highly Available Enterprise Network

## Scenario
A company has three departments:
- IT Department: Responsible for network administration.
- Staff Department: For staff to access internal services in a company. 
- Guest Network: Visitors requiring restricted connectivity.

## Objectives
The company also operates internal servers for business applications. Our responsiblity is to design a network that:
- Maintains network connectivity if the primary gateway fails.
- Provides redundant connections between distribution switches.
- Separates departments using VLANs.
- Restricts unauthorized communication between VLANs.
- Supports automatic failover.
- Allows administrators to monitor and troubleshoot network connectivity. 

# REQUIREMENTS
| Technology | Purpose | 
|------------|---------|
| HSRP | First Hop Redundancy Protocol for default gateway failover |
| EtherChannel | Combines multiple physical connections into one logical link |
| Extended ACL | Controls communication between network segments |
| VLANs | Logical network segmentation |
| Inter-VLAN Routing | Communication between permitted VLANs |
| 802.1Q Trunking | Carries multiple VLANs between switches |
| Rapid-PVST+ | Layer 2 loop prevention |
| STP Root Configuration | Establishes predictable forwarding paths | 

# NETWORK TOPOLOGY
## NETWORK DESIGN


## REQUIRED DEVICES
| Device | Quantity | Purpose |
|--------|----------|---------|
| Cisco Multilayer Switch (3560) | 2 | Distribution Switches |
| Cisco 2960 Switch | 1 | Access Switch |
| PCs| 3 | IT, Staff, Guest |
| Server | 1 | Internal application | 
| Ethernet cables | 8+ | Physical connections | 

# IP ADDRESSING
| VLAN | Department | Network | Virtual Gateway |
|------|------------|---------|-----------------|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Guest | 192.168.40.0/24 | 192.168.40.1 |

## DISTRIBUTION SWITCHES
| VLAN | DSW1 | DSW2 |
|------|------|------|
| 10 | 192.168.10.2 | 192.168.10.3 |
| 20 | 192.168.20.2 | 192.168.20.3 |
| 30 | 192.168.30.2 | 192.168.30.3 |
| 40 | 192.168.40.2 | 192.168.40.3 |


