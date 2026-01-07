# DNS Configuration

## Overview
Set up DNS server for domain name resolution and understand DNS protocol operations.

## Files
- **dns.pkt** - Cisco Packet Tracer simulation
- **DNS.pdf** - DNS protocol and configuration guide

## Learning Objectives
- Configure DNS server
- Create DNS records
- Understand DNS query process
- Configure DNS clients
- Troubleshoot DNS issues

## Prerequisites
- Basic networking knowledge
- Understanding of domain names
- IP addressing fundamentals

## Steps to Complete
1. Open simulation in Cisco Packet Tracer
2. Configure DNS server IP address
3. Create DNS records (A, AAAA, CNAME, MX)
4. Configure clients with DNS server address
5. Test DNS resolution
6. Verify query/response process

## Key Concepts
- DNS protocol (UDP port 53)
- DNS records (A, AAAA, CNAME, MX, NS)
- Domain hierarchy
- Query process (recursive/iterative)
- DNS caching
- TTL (Time To Live)

## DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | IPv4 address | example.com → 93.184.216.34 |
| **AAAA** | IPv6 address | example.com → 2606:2800:220::1 |
| **CNAME** | Alias | www.example.com → example.com |
| **MX** | Mail server | example.com MX priority mail.example.com |
| **NS** | Nameserver | Delegates zone to nameserver |
| **PTR** | Reverse DNS | 34.216.184.93 → example.com |
| **SOA** | Start of Authority | Zone ownership and info |
| **TXT** | Text records | Verification, SPF records |

## Configuration Example
```
! Configure DNS server
Router(config)# ip dns server
Router(config)# ip host example.com 192.168.1.100
Router(config)# ip host www.example.com 192.168.1.100

! Configure DNS client
Router(config)# ip name-server 8.8.8.8 8.8.4.4
Router(config)# ip domain-name example.com

! Test DNS
Router# ping example.com
Router# nslookup www.example.com
```

## DNS Query Process (Recursive)
```
┌──────────────────────────────────────────────┐
│ User types www.example.com in browser        │
└────────────────────┬─────────────────────────┘
                     ↓
┌──────────────────────────────────────────────┐
│ Client queries Local DNS Resolver            │
└────────────────────┬─────────────────────────┘
                     ↓ (no cache)
┌──────────────────────────────────────────────┐
│ Resolver queries Root Nameserver             │
│ "Where is .com TLD?"                         │
└────────────────────┬─────────────────────────┘
                     ↓ Returns TLD server
┌──────────────────────────────────────────────┐
│ Resolver queries TLD Nameserver              │
│ "Where is example.com?"                      │
└────────────────────┬─────────────────────────┘
                     ↓ Returns authoritative NS
┌──────────────────────────────────────────────┐
│ Resolver queries Authoritative Nameserver    │
│ "What's IP for www.example.com?"             │
└────────────────────┬─────────────────────────┘
                     ↓ Returns IP address
┌──────────────────────────────────────────────┐
│ Resolver caches and returns to client        │
│ Client connects to 93.184.216.34             │
└──────────────────────────────────────────────┘
```

## Advantages
- ✅ Human-readable domain names
- ✅ Hierarchical and scalable
- ✅ Distributed system
- ✅ Caching improves performance
- ✅ Fault tolerant

## Disadvantages
- ❌ Propagation delay (TTL)
- ❌ Complexity of setup
- ❌ Requires security (DNS spoofing risks)
- ❌ Single nameserver is single point of failure

## When to Use DNS
- Internet browsing
- Email delivery (MX records)
- Service discovery
- Any system needing name resolution
- Web applications

## Troubleshooting
- Domain not resolving → Check DNS server IP in client config
- Wrong IP returned → Verify A records
- Slow resolution → Check TTL, check for loops
- Partial resolution → Check all required records

## Related Topics
- DHCP with DNS integration
- DNS security (DNSSEC)
- Domain registration
- Reverse DNS (PTR)

## Difficulty Level
⭐⭐ Beginner-Intermediate

## Time Estimate
2-3 hours

## Next Steps
- Integrate DNS with DHCP
- Study DNSSEC for security
- Learn about DNS delegation
