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

## Security requirements
| Source | Destination | Policy |
|--------|-------------|--------|
| IT VLAN | ALL VLANs | Allow |
| Staff VLAN | Server VLAN | Allow |
| Staff VLAN | IT VLAN | Deny |
| Guest VLAN | IT VLAN | Deny |
| Guest VLAN | Staff VLAN | Deny |
| Guest VLAN | Server VLAN | Deny |
| Guest VLAN | External networks | Allow when external connectivity is configured |


# NETWORK TOPOLOGY
## Network design
<img alt="01-network-topology" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/01-network-topology.png" />

## Required devices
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

## Distribution switches
| VLAN | DSW1 | DSW2 |
|------|------|------|
| 10 | 192.168.10.2 | 192.168.10.3 |
| 20 | 192.168.20.2 | 192.168.20.3 |
| 30 | 192.168.30.2 | 192.168.30.3 |
| 40 | 192.168.40.2 | 192.168.40.3 |


# IMPLEMENTATION
## VLAN configuration and spanning-tree
- Create and verify VLANs on ASW1.
<img alt="02-configure-vlan-ASW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/02-configure-vlan-ASW1.png" />

- Create and verify VLANs on DSW1.
<img alt="03-configure-vlan-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/03-configure-vlan-DSW1.png" />

- Create and verify VLANs on DSW2.
<img alt="04-configure-vlan-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/04-configure-vlan-DSW2.png" />

- Configure access ports on ASW1.
<img alt="05-configure-access-ports-ASW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/05-configure-access-ports-ASW1.png" />

- Configure trunking and spanning-tree on ASW1 to access each distribution switch.
<img alt="06-configure-trunk-port-and-spanning-tree-ASW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/06-configure-trunk-port-and-spanning-tree-ASW1.png" />

- Configuring STP root on DSW1.
<img alt="07-STP-root-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/07-STP-root-DSW1.png" />

- Configuring STP root on DSW2.
<img alt="08-STP-root-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/08-STP-root-DSW2.png" />

## Configure FHRP using HSRP

- Configure and verify DSW1 as the preferred active gateway and assign virtual ip address in SVI for every VLANs.
<img alt="09-HSRP-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/09-HSRP-DSW1.png" />

- Configure and verify DSW2 as the preferred standby gateway and assign virtual ip address in SVI for every VLANs.
<img alt="10-HSRP-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/10-HSRP-DSW2.png" />


# CONFIGURE ETHERCHANNEL USING LACP

- Configure link aggregation in DSW1 interfaces.
<img alt="11-port-channel-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/11-port-channel-DSW1.png" />

- Configure link aggregation in DSW2 interfaces.
<img alt="12-port-channel-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/12-port-channel-DSW2.png" />

# NETWORK SECURITY WITH ACL

- Restrict guest network on DSW1.
<img alt="13-access-list-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/13-access-list-DSW1.png" />

- Restrict guest network on DSW2.
<img alt="14-access-list-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/14-access-list-DSW2.png" />

- Protect IT department, staff should access internal servers but not the IT network DSW1.
<img alt="15-access-list-staff-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/15-access-list-staff-DSW1.png" />

- Protect IT department, staff should access internal servers but not the IT network DSW2.
<img alt="16-access-list-staff-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/16-access-list-staff-DSW2.png" />

- Verify ACL configuration on DSW1.
<img alt="17-verify-ACL-DSW1" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/17-verify-ACL-DSW1.png" />

- Verify ACL configuration on DSW2.
<img alt="18-verify-ACL-DSW2" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/18-verify-ACL-DSW2.png" />

- Ping from guest.
<img alt="19-ping-guest" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/19-ping-guest.png" />

- Ping from staff to SERVER.
<img alt="20-ping-staff" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/20-ping-staff.png" />

# NETWORK TROUBLESHOOTING

- Test VLAN connectivity by pinging hosts.
<img alt="21-ping-hosts" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/21-ping-hosts.png" />

- Test HSRP failover by disconnecting primary gateway.
<img alt="22-HSRP-test" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/22-HSRP-test.png" />

- Test HSRP recovery by restoring primary gateway.
<img alt="23-HSRP-recovery" src="https://raw.githubusercontent.com/Explorelrt/enterprise-networking-security-and-automation/main/secure-and-highly-available-enterprise-network/screenshots/23-HSRP-recovery.png" />