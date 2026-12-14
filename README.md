# Small Business Network Security Lab

## Project Overview
Designed and implemented a simulated small business network using Cisco Packet Tracer. The project focuses on network segmentation, automated IP address assignment, inter-VLAN routing, and network access control.

## Tools and Technologies
- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- VLANs
- DHCP
- IEEE 802.1Q Trunking
- Access Control Lists (ACLs)
- TCP/IP
- ICMP

## Network Topology

![Network Topology](00-Network-Topology.png)

## Network Design

| Department | VLAN | Subnet | Default Gateway |
|---|---|---|---|
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Human Resources | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Information Technology | 30 | 192.168.30.0/24 | 192.168.30.1 |

## Implementation

### 1. VLAN Configuration
Created three VLANs and assigned switch ports to their respective departments.

![VLAN Configuration](01-VLAN-Configuration.png)

### 2. Inter-VLAN Routing
Configured router-on-a-stick using IEEE 802.1Q encapsulation and router subinterfaces.

![Router Configuration](02-Router-Configuration.png)

### 3. DHCP Configuration
Configured separate DHCP pools to automatically assign IP addresses and default gateways to each department.

![DHCP Configuration](03-DHCP-Configuration.png)

### 4. Network Connectivity Testing
Performed ICMP ping tests to evaluate connectivity within and between VLANs.

![Connectivity Testing](04-Network-Connectivity-Test.png)

### 5. Access Control Lists
Implemented extended ACLs to restrict unauthorized communication between Administration and Human Resources while maintaining connectivity with the IT department.

![ACL Configuration](05-ACL-Configuration.png)

## Security Testing

### Administration
![Administration Testing](06-ACL-Testing-ADMIN.png)

### Human Resources
![HR Testing](07-ACL-Testing-HR.png)

### Information Technology
![IT Testing](08-ACL-Testing-IT.png)

## Skills Demonstrated
- Network infrastructure design
- Network segmentation
- Cisco IOS command-line configuration
- IP addressing and subnetting
- DHCP administration
- Network access control
- Network troubleshooting
- Technical documentation

## Project Files
[Download Cisco Packet Tracer Lab](Small-Business-Network.pkt)

## Conclusion
This hands-on project demonstrates the implementation of a segmented small business network and the application of fundamental networking and cybersecurity principles in a simulated environment.
