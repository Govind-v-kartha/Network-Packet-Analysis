# DHCP via Router Configuration

## Overview
Configure DHCP services through router interfaces using DHCP relay and helper addresses.

## Files
- **DHCP_via_router.pkt** - Cisco Packet Tracer simulation
- **DHCP_Configuration.pdf** - Router-based DHCP setup guide

## Learning Objectives
- Configure router as DHCP server
- Use DHCP relay agents
- Configure IP helper addresses
- Distribute DHCP across network
- Forward DHCP requests across subnets

## Prerequisites
- Completion of DHCP Server experiment
- Understanding of router interfaces
- Basic DHCP concepts

## Steps to Complete
1. Open simulation in Cisco Packet Tracer
2. Configure router interfaces with IP addresses
3. Enable DHCP on router interfaces
4. Create DHCP pools for multiple subnets
5. Configure IP helper addresses if needed
6. Test DHCP functionality across networks
7. Verify lease assignments

## Key Concepts
- Router-based DHCP
- IP helper addresses (for forwarding)
- Multiple DHCP pools
- Interface-based DHCP
- DHCP relay agents
- Cross-subnet DHCP requests

## Configuration Example
```
Router(config)# ip dhcp pool VLAN10
Router(dhcp-config)# network 192.168.10.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.10.1
Router(dhcp-config)# dns-server 8.8.8.8

Router(config)# interface FastEthernet 0/0
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# ip helper-address [dhcp-server-ip]  ! If needed

Router(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.50
```

## Advantages
- ✅ Centralized DHCP management on router
- ✅ Multiple subnets supported
- ✅ Integrates with routing
- ✅ Reduces need for separate DHCP server
- ✅ Scalable for multiple networks

## Disadvantages
- ❌ Router becomes DHCP server (added load)
- ❌ Single point of failure if no redundancy
- ❌ Limited to router capabilities
- ❌ More complex than dedicated DHCP server

## IP Helper Addresses
```
Used when DHCP server is on different subnet:

[Client subnet] → Router with helper address → [DHCP server subnet]

Router(config-if)# ip helper-address [dhcp-server-ip]
```

## DHCP Pool for Each Interface
```
Multiple pools on single router:

VLAN 10: 192.168.10.0/24 → Pool1
VLAN 20: 192.168.20.0/24 → Pool2
VLAN 30: 192.168.30.0/24 → Pool3

Each with own gateway, DNS, etc.
```

## Related Topics
- DHCP Server (dedicated server)
- DNS integration
- VLAN with DHCP
- DHCP snooping

## Troubleshooting
- Requests not reaching DHCP → Check ip helper-address
- Wrong subnet assigned → Verify pool configuration
- Interface issues → Check IP configuration on interfaces

## Difficulty Level
⭐⭐⭐ Intermediate

## Time Estimate
3-4 hours

## Next Steps
- Combine with VLAN for multi-network DHCP
- Add DNS integration
- Study DHCP security (snooping)
