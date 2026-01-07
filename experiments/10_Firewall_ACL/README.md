# Firewall & Access Control Lists (ACL)

## Overview
Implement firewall rules and access control lists to protect networks from unauthorized access.

## Files
- **Firewall.pkt** - Cisco Packet Tracer simulation
- **Firewall.pdf** - Firewall concepts and configuration

## Learning Objectives
- Configure standard and extended ACLs
- Implement firewall rules
- Understand packet filtering
- Design security policies
- Troubleshoot ACL issues

## Prerequisites
- Understanding of routing
- IP addressing and subnetting knowledge
- Routing experience

## Key Concepts
- ACL basics (permit/deny rules)
- Standard ACLs (source IP only)
- Extended ACLs (source, destination, protocol, port)
- ACL direction (inbound/outbound)
- Implicit deny
- Rule processing order

## Firewall Types

| Type | Layer | Features |
|------|-------|----------|
| **Packet Filter** | 3-4 | Examines headers |
| **Stateful** | 3-4 | Tracks connections |
| **Application Layer** | 7 | Understands protocols |
| **Next-Gen** | All | AI/ML threat detection |

## ACL Processing

```
Packet arrives at interface → Check ACL rules in order:

┌─────────────────────────────────────────┐
│ Rule 1: Source=192.168.1.0/24 → DENY   │ No match
├─────────────────────────────────────────┤
│ Rule 2: Source=10.0.0.0/8 port=443 → ALLOW│ No match
├─────────────────────────────────────────┤
│ Rule 3: Source=any port=23 → DENY   │ ← MATCH!
├─────────────────────────────────────────┤
│ Rule 100: DENY all (implicit)      │ Not reached
└─────────────────────────────────────────┘

First matching rule applied, rest skipped
```

## Configuration Example

### Standard ACL (Source IP Only)
```
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
Router(config)# access-list 10 deny any

Router(config)# interface FastEthernet 0/0
Router(config-if)# ip access-group 10 in
```

### Extended ACL (Protocol, Port, Direction)
```
Router(config)# access-list 101 deny tcp any 10.0.0.0 0.0.0.255 eq 22
Router(config)# access-list 101 deny tcp any 10.0.0.0 0.0.0.255 eq 23
Router(config)# access-list 101 permit tcp any any established
Router(config)# access-list 101 permit udp any any eq 53
Router(config)# access-list 101 deny ip any any

Router(config)# interface Serial 0/0
Router(config-if)# ip access-group 101 out
```

### Named ACL
```
Router(config)# ip access-list extended FIREWALL-POLICY
Router(config-acl)# deny tcp any 10.0.0.0 0.0.0.255 eq 22
Router(config-acl)# permit tcp any any established
Router(config-acl)# deny ip any any

Router(config)# interface FastEthernet 0/1
Router(config-if)# ip access-group FIREWALL-POLICY in
```

## Common ACL Rules

| Purpose | Rule |
|---------|------|
| Block SSH (port 22) | `deny tcp any any eq 22` |
| Block Telnet (port 23) | `deny tcp any any eq 23` |
| Allow HTTP (port 80) | `permit tcp any any eq 80` |
| Allow HTTPS (port 443) | `permit tcp any any eq 443` |
| Allow DNS (port 53) | `permit udp any any eq 53` |
| Allow established (return traffic) | `permit tcp any any established` |
| Deny all | `deny ip any any` |

## Port Numbers Reference

| Service | Port | Protocol |
|---------|------|----------|
| SSH | 22 | TCP |
| Telnet | 23 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | UDP/TCP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| SNMP | 161 | UDP |

## Advantages
- ✅ Controls network traffic
- ✅ Prevents unauthorized access
- ✅ Protects internal networks
- ✅ Enforces security policies
- ✅ Logs security events

## Disadvantages
- ❌ Performance overhead
- ❌ Complex rule management
- ❌ Can block legitimate traffic
- ❌ Doesn't protect against all threats
- ❌ Requires constant updates

## Troubleshooting
- Legitimate traffic blocked → Review ACL rules, check order
- Security breach → Add deny rules, check existing ACLs
- Performance issues → Optimize ACL rules

## Best Practices
- ✓ Use named ACLs for clarity
- ✓ Document each rule's purpose
- ✓ Keep rules in logical order
- ✓ Test before deploying
- ✓ Monitor and update regularly
- ✓ Use implicit deny at end

## When to Use Firewalls/ACLs
- Protecting internal networks
- Internet edge security
- VLAN segmentation
- Restricting administrative access
- Service-specific blocking

## Related Topics
- Stateful firewalls
- Zone-based firewalls
- URL filtering
- IDS/IPS
- VPN integration

## Difficulty Level
⭐⭐⭐ Intermediate-Advanced

## Time Estimate
4-5 hours

## Next Steps
- Study stateful firewalls
- Learn zone-based policies
- Explore advanced filtering
