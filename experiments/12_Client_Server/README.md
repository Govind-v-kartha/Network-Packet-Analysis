# Client-Server Communication

## Overview
Implement TCP/IP socket programming for network communication between client and server applications.

## Files
- **Client_Side.py** - Python client application
- **Server.py** - Python server application
- **Client_Server_Communication.pdf** - Protocol and design patterns

## Learning Objectives
- Understand client-server architecture
- Implement socket programming
- Use TCP/IP protocols
- Handle network connections
- Debug network communication
- Implement error handling

## Prerequisites
- Basic Python programming knowledge
- Understanding of network protocols
- TCP/UDP concepts
- Port management knowledge

## Key Concepts
- Socket programming
- Client-server architecture
- Connection-oriented (TCP) vs connectionless (UDP)
- Port numbers and services
- Data serialization
- Error handling and timeouts

## Network Protocols

### TCP (Transmission Control Protocol)
```
Characteristics:
- Connection-oriented (establishes connection)
- Reliable delivery (guaranteed)
- Ordered delivery (maintains sequence)
- Error checking
- Slower but reliable
- Port 0-1023: Well-known
- Port 1024-49151: Registered
- Port 49152-65535: Dynamic/Private

When to use:
- HTTP/HTTPS (web)
- FTP (file transfer)
- SSH (secure shell)
- SMTP (email)
- Banking (reliability needed)
```

### UDP (User Datagram Protocol)
```
Characteristics:
- Connectionless
- Unreliable delivery
- No guarantees
- Faster
- Lower overhead

When to use:
- DNS queries
- Gaming (speed > reliability)
- Video/audio streaming
- VoIP
- IoT sensors
```

## Configuration Example

### Server Setup
```python
import socket

# Create socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind to port
server_socket.bind(('localhost', 5000))

# Listen for connections
server_socket.listen(1)
print("Server waiting for connections on port 5000...")

# Accept connection
client_socket, client_address = server_socket.accept()
print(f"Connected by {client_address}")

# Receive data
data = client_socket.recv(1024).decode('utf-8')
print(f"Received: {data}")

# Send response
client_socket.send("Message received".encode('utf-8'))

# Close connection
client_socket.close()
server_socket.close()
```

### Client Setup
```python
import socket

# Create socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to server
client_socket.connect(('localhost', 5000))

# Send data
client_socket.send("Hello Server".encode('utf-8'))

# Receive response
response = client_socket.recv(1024).decode('utf-8')
print(f"Server says: {response}")

# Close connection
client_socket.close()
```

## Communication Flow

```
Server                          Client
  │                              │
  ├─ socket()                    │
  ├─ bind()                      │
  ├─ listen()                    │
  │                              ├─ socket()
  │                              ├─ connect() ──→ (to server:5000)
  │                   ←─ (connection request)
  ├─ accept()
  │              ←──────────────┤
  │              ┌──────────────┘ (connection established)
  │
  ├─ recv()      ←────────────── ├─ send()
  │  (receives data)
  │
  ├─ send()      ──────────────→ ├─ recv()
  │  (sends response)
  │
  ├─ close()     ←────────────── ├─ close()
  │
```

## Socket Methods

| Method | Purpose |
|--------|---------|
| `socket()` | Create socket |
| `bind()` | Bind to address/port |
| `listen()` | Listen for connections |
| `accept()` | Accept incoming connection |
| `connect()` | Connect to server |
| `send()` | Send data |
| `recv()` | Receive data |
| `close()` | Close socket |

## Port Numbers Reference

| Service | Port | Protocol |
|---------|------|----------|
| SSH | 22 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | UDP/TCP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| MySQL | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| Custom Apps | 5000+ | TCP/UDP |

## Client-Server Architecture Benefits
- ✅ Centralized data management
- ✅ Easy scaling
- ✅ Resource sharing
- ✅ Data security (server-side)
- ✅ Easier maintenance

## Disadvantages
- ❌ Server becomes bottleneck
- ❌ Single point of failure
- ❌ Network dependency
- ❌ Latency overhead

## Running the Applications

```bash
# Terminal 1: Start Server
python Server.py

# Terminal 2: Run Client
python Client_Side.py
```

## Troubleshooting

| Error | Solution |
|-------|----------|
| `Address already in use` | Change port number or wait for timeout |
| `Connection refused` | Server not running, check IP/port |
| `Timeout error` | Check network connectivity |
| `Data corrupted` | Verify encoding (UTF-8) |
| `Partial data received` | Use loop for multiple recv() calls |

## Best Practices
- ✓ Use error handling (try/except)
- ✓ Set timeouts on sockets
- ✓ Close sockets properly
- ✓ Handle disconnections gracefully
- ✓ Log communication for debugging
- ✓ Validate received data
- ✓ Use appropriate buffer sizes

## Advanced Topics
- Multi-threaded servers
- Asynchronous I/O
- SSL/TLS encryption
- Connection pooling
- Load balancing

## Related Topics
- HTTP protocol
- WebSockets
- Message queues
- Microservices
- APIs

## Difficulty Level
⭐⭐ Beginner-Intermediate

## Time Estimate
3-4 hours

## Next Steps
- Add multi-threading for multiple clients
- Implement SSL/TLS encryption
- Create HTTP-based web server
- Study WebSockets for real-time communication
