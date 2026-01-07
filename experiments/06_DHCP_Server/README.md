# DHCP Server Configuration

## Overview
Set up DHCP server for automatic IP address assignment and network configuration.

## Files
- **dhcp.pkt** - Cisco Packet Tracer simulation
- **DHCP_Service_Configuration.pdf** - DHCP setup and theory

## Learning Objectives
- Configure DHCP server
- Create address pools
- Set lease times
- Configure DHCP options
- Troubleshoot DHCP issues

## Prerequisites
- Basic networking knowledge
- Understanding of IP addressing and subnetting

## Steps to Complete
1. Open simulation in Cisco Packet Tracer
2. Configure DHCP server IP address
3. Create address pools
4. Set lease parameters
5. Configure DHCP options (gateway, DNS)
6. Configure clients as DHCP clients
7. Verify IP assignment

## Key Concepts
- DHCP protocol (DORA)
- Address pools
- Lease time
- DHCP options (router, DNS, domain name)
- Default gateway
- IP address exclusions

## Configuration Example
```
Router(config)# ip dhcp pool LAN-POOL
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 8.8.8.8 8.8.4.4
Router(dhcp-config)# lease 0 0 30    ! 30 days

Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
```

## DHCP Process (DORA)
```
1. DISCOVER - Client broadcasts "Who has DHCP?"
2. OFFER - Server responds with IP offer
3. REQUEST - Client requests offered IP
4. ACK - Server confirms and assigns IP
```

## DHCP Options
| Option | Purpose |
|--------|---------|
| Default Router | Gateway for client |
| DNS Server | Domain name resolution |
| Domain Name | Default domain |
| Lease Time | Duration of assignment |
| NTP Server | Time synchronization |

## Advantages
- ✅ Automatic IP assignment
- ✅ Centralized management
- ✅ Reduces configuration errors
- ✅ IP reuse through leasing
- ✅ Easy device onboarding

## Disadvantages
- ❌ Server dependency
- ❌ Not suitable for servers/devices needing static IPs
- ❌ Network broadcast required
- ❌ Lease management overhead

## When to Use DHCP
- User workstations and PCs
- Mobile devices
- Guest networks
- Large networks with many clients
- Dynamic network environments

## Troubleshooting
- Clients not getting IPs → Check DHCP server running, check pool
- Wrong gateway assigned → Verify default-router config
- Lease time issues → Check lease duration

## Related Topics
- DHCP via Router (using router as relay)
- Static IP addressing
- DNS integration with DHCP

## Difficulty Level
⭐⭐ Beginner-Intermediate

## Time Estimate
2-3 hours

## Next Steps
- Learn DHCP via Router for distributed DHCP
- Study DNS for name resolution
- Explore DHCP snooping for security
