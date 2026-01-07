# Network Configuration & Routing Laboratory

A comprehensive collection of networking experiments and configurations covering fundamental to advanced routing algorithms, protocols, and network security implementations using Cisco Packet Tracer.

## 📋 Table of Contents

- [Overview](#overview)
- [File Types](#file-types)
- [Project Structure](#project-structure)
- [Experiments](#experiments)
- [Getting Started](#getting-started)
- [Software Requirements](#software-requirements)

---

## Overview

This project contains a series of hands-on networking experiments designed to teach and demonstrate:
- Network topology design and configuration
- Routing algorithms (Static, RIP, OSPF)
- DHCP and DNS services
- VLAN configuration
- Firewall implementation
- VPN setup
- Client-Server communication
- Network performance metrics

All practical implementations are done using **Cisco Packet Tracer**, a network simulation software that allows students to experiment with network behavior without requiring physical hardware.

---

## File Types

### 📄 .pkt Files (Cisco Packet Tracer)
- **Format**: Cisco Packet Tracer network topology files
- **Purpose**: Simulated network configurations and implementations
- **Software Required**: [Cisco Packet Tracer](https://www.netacad.com/portal/resources/packet-tracer) (Free with Cisco NetAcad account)
- **What They Contain**: 
  - Network device configurations (routers, switches, PCs, servers)
  - Network connections and topologies
  - Routing tables and protocol configurations
  - Device settings and security configurations

### 📕 .pdf Files (Documentation & Theory)
- **Format**: PDF documents
- **Purpose**: Experiment documentation, theory explanation, and implementation guides
- **Content**: 
  - Experiment objectives and descriptions
  - Network topology diagrams
  - Configuration steps
  - Expected results
  - Troubleshooting guidelines

### 🐍 .py Files (Python Scripts)
- **Format**: Python source code
- **Purpose**: Client-Server communication implementation
- **Content**: Server and client application code for network communication experiments

---

## Project Structure

```
Networks/
├── README.md                          # This file
├── Basic/
│   ├── Basic_config.pkt              # Basic network configuration simulation
│   ├── Basic_Configuration.pdf       # Theory and setup guide for basic networks
│   ├── IXP_and_Nodal_Delays.pdf     # Internet Exchange Point concepts
│   └── IXP_and_Nodal_Delays.docx    # IXP documentation (Word format)
│
├── Client Server/
│   ├── Client_Server_Communication.pdf  # Theory and design patterns
│   ├── Client_Side.py                # Python client application
│   └── Server.py                     # Python server application
│
├── Default routing/
│   ├── Default_Routing_Implementation.pkt  # Simulation configuration
│   └── Default_Routing.pdf                 # Default routing concepts
│
├── DHCP/
│   ├── dhcp.pkt                      # DHCP server configuration
│   └── DHCP_Service_Configuration.pdf    # DHCP implementation guide
│
├── DHCP via router/
│   ├── DHCP_via_router.pkt           # DHCP configured through router
│   └── DHCP_Configuration.pdf        # Router-based DHCP setup
│
├── DNS/
│   ├── dns.pkt                       # DNS server configuration
│   └── DNS.pdf                       # DNS protocol and setup guide
│
├── Dynamic Routing OSFP/
│   ├── OSPF.pkt                      # Basic OSPF configuration
│   ├── Dynamic_Routing_OSPF.pkt      # Advanced OSPF setup
│   ├── OSPF_Routing.pdf              # OSPF protocol fundamentals
│   └── OSPF_Routing_Advanced.pdf     # Advanced OSPF scenarios
│
├── Dynamic routing RIP/
│   ├── RIP.pkt                       # RIP routing protocol configuration
│   ├── RIP_Routing.pdf               # RIP protocol basics
│   └── RIP_Routing_Advanced.pdf      # Advanced RIP configurations
│
├── Firewall/
│   ├── Firewall.pkt                  # Firewall implementation
│   └── Firewall.pdf                  # Firewall concepts and rules
│
├── Static Routing/
│   ├── static.pkt                    # Static routing configuration
│   └── Static_Routing.pdf            # Static routing implementation
│
├── VLAN/
│   ├── vlanconfig.pkt                # VLAN configuration simulation
│   ├── VLAN.pdf                      # VLAN concepts and benefits
│   └── Inter_VLAN_Routing.pdf        # Inter-VLAN communication guide
│
└── VPN/
    ├── VPM.pkt                       # VPN configuration
    └── VPN.pdf                       # VPN protocols and setup
```

---

## 🔬 Theoretical Foundations

### **Routing Fundamentals**

Routing is the process of selecting paths in a network along which to send network traffic. Routers make decisions based on routing tables that contain information about the network topology.

#### **Routing Table Components:**
- **Destination Network**: The target network address
- **Subnet Mask**: Defines which bits represent network/host
- **Next Hop/Gateway**: IP address of the next router
- **Metric**: Cost or distance to reach the destination
- **Interface**: Physical port to use for sending packets

---

### **1. Default Routing** 🌍

#### **Theory:**
Default routing is the simplest form of routing used when a router doesn't have a specific route to a destination network. It acts as a "catch-all" for any traffic that doesn't match other routing table entries.

#### **Key Concepts:**
- **Default Route**: A route with destination 0.0.0.0/0 (matches all traffic)
- **Single Exit Point**: Typically used in networks with only one connection to the outside world
- **Last Resort**: Packets are forwarded to the default gateway if no other routes match

#### **How It Works:**
```
1. Packet arrives at router
2. Router checks routing table for exact match
3. If no match found, forward to default gateway
4. Default gateway handles further routing decisions
```

#### **Advantages:**
- ✅ Simple configuration
- ✅ Minimal routing table size
- ✅ Low bandwidth usage for routing updates
- ✅ Suitable for stub networks (networks with single connection)

#### **Disadvantages:**
- ❌ No redundancy
- ❌ Single point of failure
- ❌ Not suitable for complex networks
- ❌ All unknown traffic goes to one location

#### **Use Cases:**
- Home networks connecting to ISP
- Branch offices with single connection to headquarters
- Networks with simple topology

---

### **2. Static Routing** 🗺️

#### **Theory:**
Static routing involves manually configuring routes in a router's routing table. An administrator explicitly defines which network paths packets should take.

#### **Key Concepts:**
- **Manual Configuration**: Routes are entered by network administrator
- **No Automatic Updates**: Routes don't change unless manually modified
- **Fixed Paths**: Network changes require manual intervention
- **Administrative Distance**: Default AD for static routes is 1 (very trustworthy)

#### **Route Configuration Example:**
```
Command: ip route 192.168.2.0 255.255.255.0 192.168.1.2
Meaning: To reach network 192.168.2.0, send packets through 192.168.1.2
```

#### **How Static Routes Work:**
```
Step 1: Administrator identifies network topology
Step 2: Determine best paths between networks
Step 3: Enter routes into routing table
Step 4: Packets follow configured paths
Step 5: If network changes, administrator updates routes manually
```

#### **Advantages:**
- ✅ Predictable routing behavior
- ✅ No computational overhead
- ✅ Excellent security (only specified routes allowed)
- ✅ Complete control over traffic flow
- ✅ No bandwidth wasted on routing updates

#### **Disadvantages:**
- ❌ Not scalable to large networks
- ❌ Manual configuration is error-prone
- ❌ No automatic failover
- ❌ Administrator must know entire network topology
- ❌ High maintenance overhead when network changes

#### **When to Use:**
- Small networks with stable topology
- Networks with clear, defined paths
- High-security environments
- Stub networks (networks with single exit point)
- Point-to-point connections

#### **Comparison Table:**
| Aspect | Default Route | Static Route |
|--------|---------------|--------------|
| **Configuration** | Automatic | Manual |
| **Scalability** | Good for stub networks | Limited |
| **Updates** | None needed | Manual required |
| **Control** | Limited | Complete |
| **Failures** | No redundancy | No failover |

---

### **3. Dynamic Routing** 🔄

Dynamic routing protocols automatically discover network topology changes and adjust routes dynamically. Routers communicate with each other to share routing information.

#### **Advantages:**
- ✅ Automatic route discovery
- ✅ Automatic failover and redundancy
- ✅ Scalable to large networks
- ✅ Adapts to network changes
- ✅ Load balancing possible

#### **Disadvantages:**
- ❌ Increased CPU/memory usage
- ❌ Bandwidth consumed by routing updates
- ❌ More complex configuration
- ❌ Convergence time needed after changes
- ❌ Security concerns (routing updates can be attacked)

---

### **3A. RIP (Routing Information Protocol)** 📊

#### **Theory:**
RIP is a **distance-vector routing protocol**, meaning routers share information about the entire routing table and make routing decisions based on distance (hop count).

#### **Core Concepts:**

**Distance-Vector Model:**
- Routers share their entire routing table with neighbors
- Each router receives and compares routing information
- Decisions based on shortest path (fewest hops)
- Distributed, iterative approach

```
Router A's view of network from Router B:
"Network X is 3 hops away through me"
"Network Y is 2 hops away"

Router A then adds 1 to these distances and shares:
"Network X is 4 hops away through me"
"Network Y is 3 hops away through me"
```

#### **Key Features:**
- **Metric**: Hop count (max 15, making 16 unreachable)
- **Update Interval**: Sends updates every 30 seconds
- **Convergence Time**: Relatively slow (can take several minutes)
- **Versions**: RIPv1 (classful), RIPv2 (classless)

#### **How RIP Works:**
```
1. Each router maintains routing table with known networks
2. Router periodically broadcasts its routing table to neighbors
3. Neighbors receive update and compare distances
4. If new path is shorter, update routing table
5. Modified routers send updates to their neighbors
6. Process continues until network converges
```

#### **RIPv1 vs RIPv2:**

| Feature | RIPv1 | RIPv2 |
|---------|-------|-------|
| **Classful** | Yes (classful addressing) | No (supports CIDR) |
| **Subnet Mask** | Not sent in updates | Sent in updates |
| **VLSM** | Not supported | Supported |
| **Authentication** | None | MD5/plaintext |
| **Multicast** | Broadcast (255.255.255.255) | Multicast (224.0.0.9) |
| **Convergence** | Slow | Slightly faster |

#### **Advantages:**
- ✅ Simple to understand and configure
- ✅ Works with older routers
- ✅ Predictable behavior
- ✅ Low memory requirements

#### **Disadvantages:**
- ❌ Slow convergence time
- ❌ Limited network size (max 15 hops)
- ❌ Bandwidth wasteful (full updates every 30 seconds)
- ❌ Not suitable for modern networks
- ❌ Hop count is inefficient metric for complex networks

#### **When to Use RIP:**
- Small networks (< 16 hops diameter)
- Legacy networks
- Networks requiring simplicity
- Testing and learning environments

---

### **3B. OSPF (Open Shortest Path First)** 🚀

#### **Theory:**
OSPF is a **link-state routing protocol**, where routers build a complete map of the network topology by exchanging Link State Advertisements (LSAs). Routers use Dijkstra's shortest path algorithm to calculate best routes.

#### **Core Concepts:**

**Link-State Model:**
- Each router sends information about directly connected networks
- Every router builds a complete network map
- Uses Dijkstra's algorithm to calculate shortest paths
- Converges faster than distance-vector protocols

```
Router A announces:
"I'm connected to Network X with cost 10"
"I'm connected to Network Y with cost 5"

Router B announces:
"I'm connected to Router A with cost 1"
"I'm connected to Network Z with cost 3"

All routers build complete topology map and calculate best paths
```

#### **Key Features:**
- **Metric**: Cost (based on bandwidth, default: 100,000,000/bandwidth)
- **Update Interval**: Only sends updates when topology changes (triggered updates)
- **Convergence Time**: Very fast (seconds)
- **Scalability**: Supports large networks
- **Areas**: Hierarchical network structure

#### **OSPF Areas:**
- **Area 0 (Backbone)**: Core area connecting all other areas
- **Area X (Regular Areas)**: Connected to backbone
- **Benefits**: Reduces routing table size, limits flooding scope

```
Network Structure:
        ┌─────────────────────┐
        │   Area 0 (Backbone) │
        │      Router 1       │
        └─────────────────────┘
              │         │
        ┌─────┴─────┐   └─────┬─────┐
        │           │         │     │
    Area 1       Area 2    Area 3  Area 4
```

#### **OSPF Routing Process:**
```
1. Router boots and discovers neighbors
2. Establishes adjacencies with neighbors
3. Exchanges Link State Database (LSDB)
4. Calculates SPT (Shortest Path Tree) using Dijkstra
5. Adds routes to routing table
6. If topology changes: floods LSA, recalculates SPT
```

#### **Cost Calculation:**
```
Default OSPF Cost = 100,000,000 / Interface Bandwidth (in bps)

Examples:
- 10 Mbps Ethernet: 100,000,000 / 10,000,000 = 10
- 100 Mbps: 100,000,000 / 100,000,000 = 1
- 1 Gbps: 100,000,000 / 1,000,000,000 = 0.01 ≈ 1
```

#### **OSPF vs RIP Comparison:**

| Feature | RIP | OSPF |
|---------|-----|------|
| **Protocol Type** | Distance-Vector | Link-State |
| **Metric** | Hop Count (1-15) | Cost (unlimited) |
| **Convergence** | Slow (minutes) | Fast (seconds) |
| **Updates** | Periodic (30s) | Triggered (immediate) |
| **Bandwidth** | High wastage | Minimal |
| **Scalability** | Small networks | Large networks |
| **CPU/Memory** | Low | High |
| **Complexity** | Simple | Complex |
| **Areas** | Not supported | Hierarchical areas |

#### **Advantages:**
- ✅ Fast convergence
- ✅ Supports large networks
- ✅ Multiple equal-cost paths
- ✅ Bandwidth efficient
- ✅ Standards-based (RFC 2328)
- ✅ Hierarchical design capability

#### **Disadvantages:**
- ❌ Complex configuration
- ❌ Higher CPU/memory usage
- ❌ Steeper learning curve
- ❌ Requires more careful planning

#### **When to Use OSPF:**
- Large enterprise networks
- Networks requiring fast convergence
- Multi-vendor environments
- When bandwidth is critical
- Modern network deployments

---

### **4. DHCP (Dynamic Host Configuration Protocol)** 🔌

#### **Theory:**
DHCP automates IP address assignment and network configuration, eliminating manual IP configuration on client devices.

#### **How DHCP Works:**

```
DHCP Process (DORA):

┌─────────────────────────────────────────────────────┐
│ Client broadcasts DHCP DISCOVER (Who offers IPs?)  │
├─────────────────────────────────────────────────────┤
│ DHCP Server responds with DHCP OFFER (IP + options) │
├─────────────────────────────────────────────────────┤
│ Client sends DHCP REQUEST (Accept this offer)       │
├─────────────────────────────────────────────────────┤
│ Server sends DHCP ACK (Acknowledged, use this IP)   │
└─────────────────────────────────────────────────────┘
```

#### **DHCP Components:**

1. **DHCP Server**: Assigns IP addresses and provides configuration
2. **DHCP Relay/Helper**: Forwards DHCP requests across networks
3. **DHCP Client**: Requests IP configuration
4. **Address Pool**: Range of IP addresses available
5. **Lease**: Duration client can use assigned IP

#### **Advantages:**
- ✅ Automatic IP assignment
- ✅ Centralized management
- ✅ Reduces configuration errors
- ✅ Easy device onboarding
- ✅ IP reuse through leasing

#### **Disadvantages:**
- ❌ Server dependency
- ❌ Not suitable for servers (need static IPs)
- ❌ Network broadcast required
- ❌ Lease management overhead

---

### **5. DNS (Domain Name System)** 🌐

#### **Theory:**
DNS translates human-readable domain names into IP addresses, enabling users to access resources by name rather than memorizing IP addresses.

#### **DNS Query Process:**

```
User types: www.example.com

1. Browser queries Local DNS Resolver
   "What's the IP for www.example.com?"

2. Resolver queries Root Nameserver
   "Where's the TLD server for .com?"

3. Root returns: TLD server address for .com

4. Resolver queries TLD Nameserver
   "Where's nameserver for example.com?"

5. TLD returns: Authoritative nameserver address

6. Resolver queries Authoritative Nameserver
   "What's the IP for www.example.com?"

7. Returns: 93.184.216.34

8. Resolver caches and returns to client
   Browser connects to 93.184.216.34
```

#### **DNS Record Types:**

| Record | Purpose |
|--------|---------|
| **A** | Maps domain to IPv4 address |
| **AAAA** | Maps domain to IPv6 address |
| **CNAME** | Canonical name (alias) |
| **MX** | Mail exchange server |
| **NS** | Nameserver |
| **PTR** | Reverse DNS lookup |
| **SOA** | Start of Authority |
| **TXT** | Text records |

#### **Advantages:**
- ✅ Human-readable addresses
- ✅ Decentralized hierarchy
- ✅ Caching reduces queries
- ✅ Scalable to billions of domains
- ✅ Fault tolerant

---

### **6. VLAN (Virtual Local Area Network)** 🏗️

#### **Theory:**
VLANs create logical network segments within a single physical network, allowing network administrators to group devices by function rather than physical location.

#### **VLAN Concepts:**

**Without VLAN:**
```
Physical Network:
[PC1] ─── [Switch] ─── [PC2] ─── [PC3]
All broadcast traffic reaches all devices
No logical separation
```

**With VLAN:**
```
Same physical switch, but logical separation:
VLAN 1 (Finance): [PC1], [PC3]
VLAN 2 (IT): [PC2], [PC4]

PC1 broadcasts only reach PC3 (same VLAN)
Even though physically connected to same switch
```

#### **VLAN Tagging (802.1Q):**
```
Untagged Frame (before switch):
[Dest MAC][Source MAC][Type][Data][FCS]

Tagged Frame (in trunk link):
[Dest][Src][VLAN Tag][Type][Data][FCS]
            ├─ VLAN ID (1-4094)
            └─ Priority bits

Access Port: Removes VLAN tag (native VLAN)
Trunk Port: Carries multiple VLAN tags
```

#### **VLAN Types:**

1. **Data VLAN**: User traffic
2. **Management VLAN**: Network management access
3. **Voice VLAN**: VoIP traffic
4. **Video VLAN**: Multimedia content

#### **Inter-VLAN Routing:**
```
For VLANs to communicate, need Layer 3 device (router)

VLAN 10 ─────┐
             ├─ [Router] ─ Routes between VLANs
VLAN 20 ─────┘

Or: Switch with SVI (Switched Virtual Interface)
    VLAN 10 SVI IP: 192.168.10.1
    VLAN 20 SVI IP: 192.168.20.1
    Routes between them internally
```

#### **Advantages:**
- ✅ Improved security (broadcast isolation)
- ✅ Better performance (smaller broadcast domains)
- ✅ Flexible network organization
- ✅ Easier management
- ✅ Support for VoIP, video priorities

#### **Disadvantages:**
- ❌ Requires careful planning
- ❌ More complex configuration
- ❌ Requires Layer 3 device for inter-VLAN routing
- ❌ Potential security risks if misconfigured

---

### **7. Firewall & ACL (Access Control List)** 🔒

#### **Theory:**
Firewalls protect networks by controlling inbound and outbound traffic based on defined security rules. ACLs specify which traffic is permitted or denied.

#### **Firewall Types:**

1. **Packet Filtering**: Examines headers (simple)
2. **Stateful Inspection**: Tracks connections
3. **Application Layer**: Understands protocols (complex)
4. **Next-Gen Firewall**: AI/ML-based threats

#### **ACL Filtering Process:**
```
Packet arrives → Firewall checks ACL rules in order:

Rule 1: If source=192.168.1.0/24 and dest=8.8.8.8 → DENY
Rule 2: If source=10.0.0.0/8 and port=443 → ALLOW
Rule 3: If source=any and port=23 → DENY (Telnet)
...
Rule 100: DENY all (implicit, at end)

First matching rule applies, rest are skipped
```

#### **ACL Rules Components:**
```
access-list [number] [permit|deny] [protocol] [source] [destination] [port]

Example:
access-list 101 deny tcp any 10.0.0.0 0.0.0.255 eq 22
(Deny SSH to 10.0.0.0/24 from anywhere)
```

#### **Advantages:**
- ✅ Prevents unauthorized access
- ✅ Protects internal networks
- ✅ Blocks malicious traffic
- ✅ Enforces security policies
- ✅ Logs security events

#### **Disadvantages:**
- ❌ Performance overhead
- ❌ Complex rule management
- ❌ Can block legitimate traffic if misconfigured
- ❌ Doesn't protect against all threats

---

### **8. VPN (Virtual Private Network)** 🔐

#### **Theory:**
VPN creates encrypted tunnel through public network, making it appear as if devices are directly connected on private network.

#### **VPN Concept:**

```
Without VPN (Insecure):
[Client] ──── (Public Internet) ──── [Server]
Data visible to ISP and network admins

With VPN (Secure):
[Client] ──── (Encrypted Tunnel) ──── [VPN Server] ──── [Server]
                  └─ Encryption: AES-256
                  └─ Authentication: Certificate/Credentials
                  └─ Data hidden from ISP
```

#### **VPN Types:**

1. **Site-to-Site VPN**: Connects two networks
   ```
   HQ Network ←─── Encrypted Tunnel ───→ Branch Network
   ```

2. **Remote Access VPN**: Connects individual user
   ```
   Remote User ←─── Encrypted Tunnel ───→ Corporate Network
   ```

3. **Client-to-Site VPN**: Individual accesses network

#### **VPN Protocols:**

| Protocol | Encryption | Speed | Security |
|----------|-----------|-------|----------|
| **IPSec** | AES-256 | Good | Excellent |
| **TLS/SSL** | AES-256 | Good | Excellent |
| **L2TP** | 3DES | Moderate | Good |
| **PPTP** | 128-bit | Fast | Weak (Legacy) |

#### **Advantages:**
- ✅ Encrypts all traffic
- ✅ Hides IP address
- ✅ Secure remote access
- ✅ Network-to-network security
- ✅ Protection on public WiFi

#### **Disadvantages:**
- ❌ Performance overhead (encryption cost)
- ❌ Complexity in setup
- ❌ Requires VPN server
- ❌ Potential legal/regulatory concerns

---

### **9. Client-Server Communication** 💻

#### **Theory:**
Client-Server is a distributed computing architecture where multiple clients request services from centralized servers.

#### **Communication Model:**

```
Client                          Server
  │                              │
  │──── Connection Request ─────→│
  │                              │
  │←───── Acknowledge ──────────│
  │                              │
  │──── Send Data (Request) ────→│
  │                              │
  │←──── Send Data (Response) ───│
  │                              │
  │──── Connection Close ───────→│
  │                              │
```

#### **Network Protocols:**

1. **TCP (Transmission Control Protocol)**
   - Reliable, ordered delivery
   - Connection-oriented
   - Slower but guaranteed
   - Used for HTTP, FTP, SSH, etc.

2. **UDP (User Datagram Protocol)**
   - Fast, connectionless
   - No reliability guarantee
   - Lower latency
   - Used for DNS, gaming, video streaming

#### **Socket Programming:**
```python
# Server
Server Socket → Listen on port 5000
Client connects → Accept connection
Send/Receive data
Close connection

# Client
Create socket → Connect to server (IP, port)
Send/Receive data
Close connection
```

#### **Advantages:**
- ✅ Centralized management
- ✅ Scalable architecture
- ✅ Resource sharing
- ✅ Data security (server-side)
- ✅ Easy maintenance

#### **Disadvantages:**
- ❌ Server becomes bottleneck
- ❌ Single point of failure
- ❌ Network traffic concentration
- ❌ Requires constant connectivity

---

## Experiments

### 1. **Basic Configuration** 📍 `Basic/`
- **File**: `Basic_config.pkt` + `Basic_Configuration.pdf`
- **Objective**: Understand fundamental network setup and device configuration
- **Topics**: IP addressing, basic device setup, network connectivity
- **Hardware**: Routers, Switches, PCs

### 2. **Default Routing** 📍 `Default routing/`
- **File**: `Default_Routing_Implementation.pkt` + `Default_Routing.pdf`
- **Objective**: Learn default gateway configuration and packet forwarding
- **Topics**: Default routes, routing decisions, gateway configuration
- **Prerequisite**: Basic_Configuration

### 3. **Static Routing** 📍 `Static Routing/`
- **File**: `static.pkt` + `Static_Routing.pdf`
- **Objective**: Configure static routes between networks manually
- **Topics**: Manual route entry, network reachability, route priority
- **Prerequisite**: Default Routing

### 4. **Dynamic Routing - RIP** 📍 `Dynamic routing RIP/`
- **Files**: `RIP.pkt` + `RIP_Routing.pdf` & `RIP_Routing_Advanced.pdf`
- **Objective**: Implement distance-vector routing protocol (RIP)
- **Topics**: RIP protocol, metrics, routing updates, convergence
- **Protocols**: RIPv1, RIPv2
- **Prerequisite**: Static Routing

### 5. **Dynamic Routing - OSPF** 📍 `Dynamic Routing OSFP/`
- **Files**: `OSPF.pkt`, `Dynamic_Routing_OSPF.pkt` + PDFs
- **Objective**: Implement link-state routing protocol (OSPF)
- **Topics**: OSPF areas, LSAs, shortest path calculation, convergence speed
- **Protocols**: OSPFv2, multi-area OSPF
- **Prerequisite**: RIP (recommended), Static Routing

### 6. **DHCP Configuration** 📍 `DHCP/`
- **File**: `dhcp.pkt` + `DHCP_Service_Configuration.pdf`
- **Objective**: Set up DHCP server for automatic IP address assignment
- **Topics**: DHCP process, address pools, lease management
- **Hardware**: DHCP server, clients

### 7. **DHCP via Router** 📍 `DHCP via router/`
- **File**: `DHCP_via_router.pkt` + `DHCP_Configuration.pdf`
- **Objective**: Configure DHCP services through router interface
- **Topics**: Router DHCP configuration, IP helper addresses, relay agents
- **Prerequisite**: DHCP Configuration

### 8. **DNS Configuration** 📍 `DNS/`
- **File**: `dns.pkt` + `DNS.pdf`
- **Objective**: Set up DNS server for domain name resolution
- **Topics**: DNS records, domain registration, query/response, caching
- **Hardware**: DNS server, clients

### 9. **VLAN Configuration** 📍 `VLAN/`
- **Files**: `vlanconfig.pkt` + `VLAN.pdf` & `Inter_VLAN_Routing.pdf`
- **Objective**: Create virtual local area networks and enable inter-VLAN routing
- **Topics**: VLAN tagging, trunk links, SVI, routing between VLANs
- **Protocols**: 802.1Q, ISL
- **Prerequisite**: Static or Dynamic Routing

### 10. **Firewall Implementation** 📍 `Firewall/`
- **File**: `Firewall.pkt` + `Firewall.pdf`
- **Objective**: Configure firewall rules and access control lists
- **Topics**: ACLs, packet filtering, stateful inspection, security policies
- **Hardware**: Firewall device, internal/external networks

### 11. **VPN Setup** 📍 `VPN/`
- **File**: `VPM.pkt` + `VPN.pdf`
- **Objective**: Establish secure Virtual Private Network connections
- **Topics**: VPN tunnels, encryption, IPSec, site-to-site VPN
- **Security**: Data encryption, authentication

### 12. **Client-Server Communication** 📍 `Client Server/`
- **Files**: `Client_Side.py`, `Server.py` + `Client_Server_Communication.pdf`
- **Objective**: Implement TCP/IP communication between client and server applications
- **Topics**: Socket programming, port management, data transmission
- **Language**: Python
- **Protocols**: TCP/UDP

### 13. **Internet Exchange Point (IXP)** 📍 `Basic/`
- **Files**: `IXP_and_Nodal_Delays.pdf` & `.docx`
- **Objective**: Understand IXP architecture and network delay calculations
- **Topics**: IXP functions, peering, delay measurement, throughput

---

## Getting Started

### Prerequisites
1. **Cisco Packet Tracer** - Download from [Cisco NetAcad](https://www.netacad.com/portal/resources/packet-tracer)
2. **Python 3.x** - For running Client-Server experiments
3. **PDF Reader** - For viewing documentation
4. **Text Editor/IDE** - For editing .py files (VS Code, PyCharm, etc.)

### Steps to Use

1. **Open Packet Tracer Simulations**:
   - Open Cisco Packet Tracer
   - File → Open → Navigate to desired `.pkt` file
   - Follow the experiment documentation PDF

2. **Read Documentation**:
   - Open corresponding PDF file
   - Review experiment objectives
   - Study the topology diagrams
   - Follow configuration steps

3. **Run Python Scripts** (Client-Server experiments):
   ```bash
   # Terminal 1: Start the server
   python Server.py
   
   # Terminal 2: Run the client
   python Client_Side.py
   ```

4. **Verify Results**:
   - Check connectivity using ping/tracert
   - Verify routing tables
   - Test service availability
   - Compare expected vs. actual results

---

## Software Requirements

| Software | Version | Purpose | Free |
|----------|---------|---------|------|
| Cisco Packet Tracer | 8.0+ | Network simulation | Yes* |
| Python | 3.6+ | Client-Server apps | Yes |
| PDF Reader | Any | View documentation | Yes |

*Requires free Cisco NetAcad account registration

---

## Learning Path Recommendation

### Beginner Level
1. Basic Configuration
2. Default Routing
3. Static Routing

### Intermediate Level
4. Dynamic Routing (RIP)
5. DHCP Configuration
6. DNS Configuration
7. VLAN Configuration

### Advanced Level
8. Dynamic Routing (OSPF)
9. Firewall Implementation
10. VPN Setup
11. Inter-VLAN Routing

### Additional Topics
12. Client-Server Communication
13. IXP and Network Performance

---

## Troubleshooting Tips

### General Issues
- **Can't reach devices**: Check IP addresses and subnet masks
- **Routing not working**: Verify routing table entries
- **DHCP not assigning IPs**: Check DHCP pool and default gateway
- **DNS not resolving**: Verify DNS server addresses on clients

### Packet Tracer Issues
- **Simulation not responding**: Reset simulation (bottom right button)
- **Can't add devices**: Check device availability in Device panel
- **Connection errors**: Verify port types and cable types match

### Python Client-Server Issues
- **Port already in use**: Change port number or close previous process
- **Connection refused**: Ensure server is running first
- **Encoding errors**: Use UTF-8 encoding for string transmission

---

## File Organization Notes

- **Organization Date**: January 7, 2026
- **Total Experiments**: 13
- **Total PDF Files**: 15
- **Total .pkt Files**: 12
- **Python Scripts**: 2

---

## Contributing & Updates

This laboratory contains comprehensive networking experiments. For updates:
- Review the corresponding PDF documentation first
- Follow Cisco's best practices
- Test configurations in simulation before applying to real networks
- Document any modifications made

---

## Safety & Ethics

**Important**: 
- These simulations use Cisco Packet Tracer, which is safe for learning
- Do NOT attempt advanced configurations on production networks without proper authorization
- Follow your organization's security policies
- Obtain proper training before managing real network infrastructure

---

## Resources

- [Cisco Learning Network](https://learningnetwork.cisco.com/)
- [Cisco Packet Tracer Documentation](https://www.netacad.com/portal/resources/packet-tracer)
- [RFC Standards](https://www.ietf.org/standards/rfcs/)
- [Routing Protocols Guide](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/index.html)

---

## License & Attribution

Educational materials for networking laboratory courses. Based on Cisco Networking Academy curriculum.

**Last Updated**: January 7, 2026

---

## Quick Reference

### Common Commands in Cisco Packet Tracer CLI

```
# View routing table
show ip route

# Configure static route
ip route [destination-network] [subnet-mask] [next-hop-ip]

# Enable RIP routing
router rip
network [network-address]

# Enable OSPF routing
router ospf [process-id]
network [network] [wildcard] area [area-id]

# Configure DHCP
ip dhcp pool [pool-name]
network [network-address] [subnet-mask]

# Configure DNS
ip host [hostname] [ip-address]

# Test connectivity
ping [destination-ip]
tracert [destination-ip]
```

