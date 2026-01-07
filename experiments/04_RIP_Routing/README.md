# RIP (Routing Information Protocol) - Dynamic Routing

## Overview
Implement distance-vector dynamic routing protocol for automatic route discovery and updates.

## Files
- **RIP.pkt** - Cisco Packet Tracer simulation
- **RIP_Routing.pdf** - RIP basics and configuration
- **RIP_Routing_Advanced.pdf** - Advanced RIP scenarios

## Learning Objectives
- Configure RIPv1 and RIPv2
- Understand distance-vector routing algorithm
- Monitor routing protocol updates
- Optimize RIP parameters
- Compare RIPv1 and RIPv2

## Prerequisites
- Completion of Static Routing experiment
- Understanding of dynamic routing concepts
- Router CLI configuration experience

## Steps to Complete
1. Open simulation in Cisco Packet Tracer
2. Enable RIP on designated routers
3. Specify networks to advertise
4. Monitor routing updates
5. Observe routing table convergence
6. Test failover and load balancing

## Key Concepts
- Distance-vector algorithm
- Hop count metric (max 15)
- Update intervals (30 seconds)
- Convergence process
- RIPv1 vs RIPv2 differences

## Configuration Example
```
Router(config)# router rip
Router(config-router)# version 2          ! Use RIPv2
Router(config-router)# network 192.168.1.0
Router(config-router)# network 10.0.0.0
Router(config-router)# no auto-summary    ! RIPv2 only

Router# show ip route
Router# debug ip rip
```

## RIPv1 vs RIPv2 Comparison

| Feature | RIPv1 | RIPv2 |
|---------|-------|-------|
| Classful | Yes | No (CIDR) |
| VLSM | No | Yes |
| Authentication | None | MD5/Plaintext |
| Multicast | Broadcast | Multicast |
| Metric | Hop count | Hop count |
| Max hops | 15 | 15 |

## Advantages
- ✅ Simple to implement
- ✅ Works on legacy equipment
- ✅ Automatic failover
- ✅ Minimal configuration

## Disadvantages
- ❌ Slow convergence (3-5 minutes)
- ❌ Limited network size (15 hops max)
- ❌ Bandwidth inefficient
- ❌ Uses hop count (poor metric)
- ❌ Not suitable for modern networks

## When to Use RIP
- Very small networks (< 16 hops)
- Legacy systems requiring compatibility
- Learning/educational purposes
- Networks with low bandwidth constraints

## Troubleshooting
- No routes appearing → Check `show ip rip database`
- Routes not converging → Wait for timeout, check interface status
- Wrong metric → Verify hop count, check network statements

## Related Topics
- Static Routing
- OSPF (better alternative)
- Routing protocol comparison
- Network design for dynamic routing

## Difficulty Level
⭐⭐⭐ Intermediate

## Time Estimate
3-4 hours

## Next Steps
- Study OSPF for larger networks
- Learn route redistribution
- Explore hybrid routing scenarios
