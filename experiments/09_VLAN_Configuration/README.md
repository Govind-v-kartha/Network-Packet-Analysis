# VLAN Configuration & Inter-VLAN Routing

## Overview
Create virtual LANs for network segmentation and implement routing between VLANs.

## Files
- **vlanconfig.pkt** - Cisco Packet Tracer simulation
- **VLAN.pdf** - VLAN concepts and configuration
- **Inter_VLAN_Routing.pdf** - Inter-VLAN communication guide

## Learning Objectives
- Create and assign VLANs
- Configure trunk links
- Implement inter-VLAN routing
- Configure Switched Virtual Interfaces (SVIs)
- Understand VLAN tagging
- Troubleshoot VLAN issues

## Prerequisites
- Understanding of switches and routing
- Basic LAN concepts
- Router configuration experience

## Key Concepts
- VLAN basics (logical network segments)
- VLAN tagging (802.1Q)
- Access ports vs. trunk ports
- SVI (Switched Virtual Interface)
- Inter-VLAN routing
- Broadcast domain isolation

## VLAN Benefits

```
Without VLAN:
[PC1] ─ [Switch] ─ [PC2] ─ [PC3]
All broadcast traffic reaches all devices

With VLAN:
VLAN 10 (Finance): [PC1], [PC3]
VLAN 20 (IT): [PC2], [PC4]

PC1 broadcasts only reach PC3
Even though physically on same switch
```

## Configuration Example

### Create VLANs
```
Switch(config)# vlan 10
Switch(config-vlan)# name Finance
Switch(config)# vlan 20
Switch(config-vlan)# name IT
```

### Assign Ports to VLAN
```
Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

Switch(config)# interface FastEthernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
```

### Configure Trunk (Carries Multiple VLANs)
```
Switch(config)# interface FastEthernet 0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
```

### Inter-VLAN Routing with Router
```
Router(config)# interface FastEthernet 0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0

Router(config)# interface FastEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
```

### Inter-VLAN Routing with Switch SVI
```
Switch(config)# interface Vlan 10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0

Switch(config)# interface Vlan 20
Switch(config-if)# ip address 192.168.20.1 255.255.255.0

Switch(config)# ip routing  ! Enable routing on switch
```

## VLAN Types

| Type | Purpose |
|------|---------|
| **Data VLAN** | User/client traffic |
| **Voice VLAN** | VoIP traffic with QoS |
| **Management VLAN** | Administrative access |
| **Native VLAN** | Untagged frames |

## Trunk Links
```
Trunk Port Carries Multiple VLANs:
┌─────────────────────────────────────────┐
│ VLAN 10 frames │ VLAN 20 frames │ VLAN 30 frames │
└─────────────────────────────────────────┘
        All tagged with 802.1Q header
        [VLAN ID | Priority bits]
```

## Advantages
- ✅ Improved security (broadcast isolation)
- ✅ Better network performance
- ✅ Flexible device grouping
- ✅ Easier management and maintenance
- ✅ Support for voice and video priorities
- ✅ Cost reduction (single switch for multiple networks)

## Disadvantages
- ❌ Requires careful planning
- ❌ More complex configuration
- ❌ Needs Layer 3 device for inter-VLAN routing
- ❌ Security risks if misconfigured
- ❌ Broadcast traffic within VLAN still exists

## When to Use VLANs
- Separating departments/functions
- Improving network security
- Creating guest networks
- Reducing broadcast domains
- QoS for voice/video traffic
- Multi-tenant environments

## Troubleshooting
- Devices in same VLAN can't communicate → Check trunk configs
- Inter-VLAN communication fails → Verify SVI IPs and routing
- Port not joining VLAN → Check switchport mode
- Wrong VLAN assigned → Check access vlan setting

## Related Topics
- Router-on-a-stick configuration
- VLAN trunking protocol (VTP)
- VLAN security
- QoS with VLANs

## Difficulty Level
⭐⭐⭐ Intermediate-Advanced

## Time Estimate
4-5 hours

## Next Steps
- Study VLAN security best practices
- Learn VTP for VLAN management
- Explore dynamic VLANs
- Implement QoS on VLANs
