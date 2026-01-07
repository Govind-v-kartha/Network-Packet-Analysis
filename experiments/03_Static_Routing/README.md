# Static Routing Configuration

## Overview
Manually configure routes for complete control over network traffic paths.

## Files
- **static.pkt** - Cisco Packet Tracer simulation
- **Static_Routing.pdf** - Configuration guide and theory

## Learning Objectives
- Configure static routes manually
- Understand route metrics and priority
- Design efficient network topologies
- Troubleshoot routing issues

## Prerequisites
- Completion of Default Routing experiment
- Understanding of IP subnetting
- Basic router configuration knowledge

## Steps to Complete
1. Open `static.pkt` in Cisco Packet Tracer
2. Identify all networks in topology
3. Calculate required routes
4. Configure static routes on each router
5. Verify connectivity for all networks
6. Test failover scenarios

## Key Concepts
- Static route syntax
- Administrative distance
- Metric values
- Route summarization
- Path selection

## Configuration Example
```
Router(config)# ip route [destination-network] [subnet-mask] [next-hop-ip] [metric]

Example:
Router(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.2 10
```

## Advantages
- ✅ Predictable, deterministic routing
- ✅ Low overhead
- ✅ Excellent security control
- ✅ No bandwidth used for updates

## Disadvantages
- ❌ Manual configuration required
- ❌ Difficult to scale to large networks
- ❌ No automatic failover
- ❌ High maintenance with topology changes

## When to Use
- Small, stable networks
- Stub networks with single connection
- High-security requirements
- Point-to-point links

## Related Topics
- Default Routing
- Dynamic Routing (RIP, OSPF)
- Route aggregation

## Troubleshooting
- Route not working → Check subnet mask
- Asymmetric routing → Verify reverse routes
- Suboptimal paths → Check metrics

## Difficulty Level
⭐⭐ Beginner-Intermediate

## Time Estimate
3-4 hours

## Next Steps
- Progress to Dynamic Routing for automatic route discovery
- Study RIP for distance-vector routing
- Learn OSPF for link-state routing
