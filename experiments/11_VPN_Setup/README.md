# VPN (Virtual Private Network) Setup

## Overview
Establish encrypted VPN tunnels for secure communication over public networks.

## Files
- **VPM.pkt** - Cisco Packet Tracer VPN simulation
- **VPN.pdf** - VPN protocols and configuration

## Learning Objectives
- Configure site-to-site VPN
- Understand VPN tunneling
- Implement encryption
- Configure authentication
- Troubleshoot VPN issues

## Prerequisites
- Understanding of routing
- Network security concepts
- Cryptography basics

## Key Concepts
- VPN tunneling
- Encryption algorithms
- Authentication mechanisms
- IPSec protocol
- VPN types (site-to-site, remote access)
- Key exchange

## VPN Concept

```
Without VPN (Insecure):
[Client] ──── (Public Internet - VISIBLE) ──── [Server]
Data visible to ISP and network admins
Can be intercepted, modified

With VPN (Secure):
[Client] ──── (Encrypted Tunnel) ──── [VPN Gateway] ──── [Server]
                 └─ Encryption: AES-256
                 └─ Authentication: Credentials/Cert
                 └─ Data protected from eavesdropping
```

## VPN Types

### 1. Site-to-Site VPN
```
HQ Network ←── Encrypted Tunnel ──→ Branch Network
192.168.1.0/24                      192.168.2.0/24

Uses: IPSec, static IPs
Purpose: Network-to-network security
```

### 2. Remote Access VPN
```
Remote User ←── Encrypted Tunnel ──→ Corporate Network
(Mobile/Home)                        Head Office

Uses: TLS/SSL, Dynamic IPs
Purpose: Individual to network security
```

## Configuration Example (IPSec)

```
! Phase 1: Key Exchange (IKE)
Router(config)# crypto isakmp policy 10
Router(crypto-isakmp)# encryption aes 256
Router(crypto-isakmp)# hash sha256
Router(crypto-isakmp)# authentication pre-share
Router(crypto-isakmp)# group 14

! Phase 2: Encryption/Compression (IPSec)
Router(config)# crypto ipsec transform-set TS1 esp-aes 256 esp-sha256-hmac
Router(cfg-crypto-trans)# mode tunnel

! Create Crypto Map
Router(config)# crypto map CMAP 1 ipsec-isakmp
Router(config-crypto-map)# set peer 203.0.113.1
Router(config-crypto-map)# set transform-set TS1
Router(config-crypto-map)# match address 101

! Access List (What to encrypt)
Router(config)# access-list 101 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255

! Pre-shared Key
Router(config)# crypto isakmp key mypassword123 address 203.0.113.1

! Apply to Interface
Router(config)# interface Serial 0/0
Router(config-if)# crypto map CMAP
```

## VPN Protocols

| Protocol | Layer | Encryption | Speed | Use Case |
|----------|-------|-----------|-------|----------|
| **IPSec** | 3 (Network) | AES-256 | Good | Enterprise, Site-to-Site |
| **TLS/SSL** | 4 (Transport) | AES-256 | Good | Remote Access, HTTPS |
| **L2TP** | 2 (Data Link) | 3DES | Moderate | Legacy systems |
| **PPTP** | 2 (Data Link) | 128-bit | Fast | Legacy (weak) |

## Encryption Algorithms

| Algorithm | Key Size | Strength | Performance |
|-----------|----------|----------|-------------|
| **AES** | 128, 192, 256 | Excellent | Fast |
| **3DES** | 192 | Good | Slower |
| **DES** | 56 | Weak | Legacy |

## IPSec Process (Site-to-Site)

```
Step 1: Initiator detects interesting traffic
Step 2: Initiates Phase 1 (IKE) - Key Exchange
        - Authenticate peers
        - Negotiate encryption algorithm
        - Create secure channel
Step 3: Phase 1 creates ISAKMP SA
Step 4: Initiate Phase 2 (Quick Mode)
        - Create IPSec SAs
        - Negotiate transform sets
        - Create tunnel
Step 5: Phase 2 creates IPSec SAs
Step 6: Interesting traffic encrypted through tunnel
Step 7: Tunnel teardown after inactivity
```

## Advantages
- ✅ Encrypts all traffic
- ✅ Hides IP addresses and data
- ✅ Secure remote access
- ✅ Network-to-network security
- ✅ Protection on public networks (WiFi)
- ✅ Works across different networks

## Disadvantages
- ❌ Performance overhead (encryption/decryption)
- ❌ Complex configuration
- ❌ Requires VPN server/gateway
- ❌ Potential connectivity issues
- ❌ Regulatory concerns in some countries
- ❌ Monitoring becomes harder

## When to Use VPN
- Remote employee access
- Site-to-site connectivity
- Public WiFi protection
- Data center connectivity
- Business continuity/disaster recovery
- Accessing geo-restricted content

## Troubleshooting
- Tunnel won't establish → Check IKE policies, pre-shared key
- Intermittent connectivity → Check DPD settings, keep-alives
- Slow speed → Optimize encryption algorithm, check hardware
- One-way traffic → Verify ACLs on both ends

## Common Issues & Solutions
| Issue | Solution |
|-------|----------|
| IKE negotiation fails | Check peer IP, encryption algorithms |
| No traffic through tunnel | Verify "interesting traffic" ACLs |
| High latency | Use faster encryption, reduce compression |
| Peer unreachable | Check routing, firewall rules |

## Related Topics
- Cryptography basics
- Certificate management (PKI)
- Dynamic VPN (SSLVPN)
- VPN redundancy
- Multi-protocol VPN

## Difficulty Level
⭐⭐⭐⭐ Advanced

## Time Estimate
5-7 hours

## Next Steps
- Study certificate-based authentication
- Learn SSLVPN
- Explore VPN redundancy
- Study advanced security policies
