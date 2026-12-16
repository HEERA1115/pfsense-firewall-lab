# pfSense Firewall Lab

Network segmentation and ICMP blocking using pfSense in Oracle VirtualBox.

## Lab Setup
| Device | Interface | IP Address |
| --- | --- | --- |
| pfSense | WAN | 10.0.2.15 (DHCP) |
| pfSense | LAN | 192.168.10.1 |
| pfSense | OPT1 | 192.168.2.1 |
| Debian | LAN | 192.168.10.100 |
| Kali Linux | OPT1 | 192.168.2.103 |

## What I Did
- Created 3 VMs in VirtualBox: pfSense, Debian, Kali Linux
- Configured pfSense with WAN (NAT), LAN and OPT1 (Internal Network)
- Placed Debian on trusted LAN and Kali on untrusted OPT1
- Created a firewall rule on OPT1 to block traffic to LAN

## Testing
Ping from Kali (192.168.2.103) to Debian (192.168.10.100):
4 packets transmitted, 0 received, 100% packet loss.

## Skills Learned
- pfSense installation and configuration
- Network segmentation
- IP addressing and subnetting
- Firewall rules
- VirtualBox internal networking
