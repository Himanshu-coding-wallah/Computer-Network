# Computer Networking Fundamentals

---

## 1. What is a Computer Network?

### Definition
- Group of computers connected together to share data and resources.
- Devices communicate using wired or wireless connections.
- Networks allow sharing of files, printers, internet, and services.

### Examples
- Laptop connected to WiFi
- Office computers connected via LAN
- College computer lab network

### Key Components
- Nodes (Computers, Servers, Printers)
- Network Interface Card (NIC)
- Transmission Medium (Ethernet cable, Fiber, WiFi)
- Networking Devices (Router, Switch, Modem)

### Interview Insight
- A network enables communication using standardized protocols.
- Data is transferred in packets across interconnected nodes.

---

## 2. What is the Internet?

### Definition
- The Internet is a global collection of interconnected computer networks.
- It connects private, public, academic, business, and government networks worldwide.
- It uses the TCP/IP protocol suite for communication.

### Conceptual Understanding
- Network = Devices connected together
- Internet = Networks connected globally
- Often called a "network of networks"

### Key Characteristics
- Decentralized
- Packet-switched
- Globally accessible
- Uses IP addressing

### Interview Insight
- The Internet is infrastructure.
- The World Wide Web (WWW) is a service running on top of the Internet.

---

## 3. History of the Internet

### Cold War and ARPANET
- USSR launched Sputnik (1957).
- USA created Advanced Research Projects Agency (ARPA).
- ARPA developed ARPANET, the first operational packet-switching network.

### First Connected Universities
- MIT
- Stanford
- UCLA
- University of Utah

### Technical Importance
- Introduced packet switching.
- Early adoption of TCP/IP.
- Foundation of modern Internet.

### Birth of the World Wide Web
- Created by Tim Berners-Lee.
- Introduced:
  - URLs
  - HTTP
  - HTML
- First website:
  - info.cern.ch

### Difference Between Internet and WWW

| Internet | World Wide Web |
|----------|----------------|
| Infrastructure | Service |
| Uses TCP/IP | Uses HTTP |
| Network of networks | System of linked documents |

### Search Engines Evolution
- Early web had no search capability.
- Manual navigation through hyperlinks.
- Search engines introduced:
  - Yahoo
  - Google

---

## 4. What Happens When You Type google.com?

### High-Level Process
- You type google.com in browser.
- Browser checks DNS to resolve domain to IP.
- Request is sent to Google server.
- Server sends back:
  - HTML
  - CSS
  - JavaScript
  - Images
- Browser renders page.

### Architecture Used
- Client → Server model

### Interview-Level Breakdown
- DNS resolution
- TCP 3-way handshake
- HTTP request-response cycle
- Rendering engine execution

---

## 5. Client vs Server

### Client
- Device that requests resources.
- Examples:
  - Laptop
  - Mobile phone

### Server
- Machine that provides resources.
- Examples:
  - Google server
  - YouTube server
  - Web browsers

### Characteristics of Server
- Static public IP
- High uptime
- High bandwidth
- Powerful hardware

### Data Centers
- Large collection of servers.
- Provide scalability and redundancy.
- Used by companies like Google, Amazon, Microsoft.

---

## 6. What are Protocols?

### Definition
- A protocol is a set of rules that governs data communication between devices.

### Why Protocols Are Needed
- Ensures compatibility between systems.
- Standardizes communication.
- Prevents chaos in networking.

### Important Protocols

#### TCP (Transmission Control Protocol)
- Reliable
- Connection-oriented
- Error checking
- Ensures complete delivery
- Used in:
  - Email
  - File transfer
  - Web browsing (HTTP over TCP)

#### UDP (User Datagram Protocol)
- Fast
- Connectionless
- No delivery guarantee
- Used in:
  - Video calls
  - Gaming
  - Streaming

#### HTTP (HyperText Transfer Protocol)
- Application layer protocol
- Used for web communication
- Stateless protocol

---

## 7. Data is Sent in Packets

### Why Packets?
- Large data cannot be sent at once.
- Network efficiency.
- Enables routing flexibility.

### Each Packet Contains
- Source IP
- Destination IP
- Sequence number
- Payload (data)
- Checksum (error detection)

### Benefits
- Reliability
- Ordered delivery
- Error detection

---

## 8. IP Address Explained

### Definition
- IP address uniquely identifies a device on a network.

### Example
- 192.168.1.1

### Purpose
- Identifies source and destination.
- Enables routing.

### Public vs Private IP

#### Public IP
- Assigned by ISP.
- Visible on internet.
- Globally unique.

#### Private IP
- Used inside local networks.
- Not visible on internet.
- Examples:
  - 192.168.x.x
  - 10.x.x.x
  - 172.16.x.x – 172.31.x.x

### Supporting Technologies

#### DHCP
- Dynamically assigns private IPs.

#### NAT
- Maps private IP to public IP.
- Allows multiple devices to share one public IP.

---

## 9. Port Numbers

### Concept
- IP identifies device.
- Port identifies application.

### Examples

| Application | Port |
|-------------|------|
| HTTP | 80 |
| HTTPS | 443 |
| MongoDB | 27017 |
| MySQL | 1433 |

### Port Ranges

| Range | Type |
|--------|------|
| 0–1023 | Well-known |
| 1024–49151 | Registered |
| 49152–65535 | Dynamic |

### Technical Detail
- Port is a 16-bit number.
- Total ports = 65,536.

---

## 10. Internet Speed

### Units
- Mbps = Megabits per second
- 1 Mbps = 1,000,000 bits per second

### Upload vs Download
- Upload = Sending data
- Download = Receiving data

### Interview Tip
- ISPs advertise Mbps (megabits), not MBps (megabytes).

---

## 11. How Countries Are Connected

Countries are connected primarily using submarine fiber optic cables.

![Submarine Cables Map](https://btw.media/wp-content/uploads/2025/01/%E6%88%AA%E5%B1%8F2025-01-22-15.31.45.webp)

### Key Points
- Laid under oceans.
- Carry light (optical) signals.
- Faster and more stable than satellites.
- Owned by telecom companies and big tech companies.

---

## 12. Types of Network

### LAN (Local Area Network)
- Covers small geographical area.
- Used in home, office, campus.

### MAN (Metropolitan Area Network)
- Covers a city.
- Connects multiple LANs.

### WAN (Wide Area Network)
- Covers countries or continents.
- Internet is largest WAN.

### Interview Insight
- Internet = Interconnection of LAN + MAN + WAN.

---

## 13. Network Topologies

### Bus Topology

![Bus Topology](https://imgs.search.brave.com/WtBkZUFR_6qnoUZM0GlRT2zi5ypWmrcrQqy9kYLZC1A/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly96ZC1i/cmlnaHRzcG90LnMz/LnVzLWVhc3QtMS5h/bWF6b25hd3MuY29t/L3dwLWNvbnRlbnQv/dXBsb2Fkcy8yMDIy/LzAzLzEwMTEwOTEx/LzE2LnBuZw)

#### Features
- Single backbone cable.
- All devices connected to main cable.

#### Advantages
- Simple
- Low cost

#### Disadvantages
- Backbone failure affects entire network.
- Data collision risk.

---

### Ring Topology

![Ring Topology](https://imgs.search.brave.com/mBKPOPMb-ZZz5vtd1ip9VEQxdxbyMGhCiunnEkmLom0/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly96ZC1i/cmlnaHRzcG90LnMz/LnVzLWVhc3QtMS5h/bWF6b25hd3MuY29t/L3dwLWNvbnRlbnQv/dXBsb2Fkcy8yMDIy/LzAzLzEwMTEwOTA0/LzE3LnBuZw)

#### Features
- Devices connected in circular form.
- Data travels in one direction.

#### Advantages
- Organized transmission.

#### Disadvantages
- One break affects whole network.
- Difficult troubleshooting.

---

### Star Topology

![Star Topology](https://imgs.search.brave.com/w2vYlJe4scgYTXgZOQrSMtnkvore-KAsMVnE7BwIDEU/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly96ZC1i/cmlnaHRzcG90LnMz/LnVzLWVhc3QtMS5h/bWF6b25hd3MuY29t/L3dwLWNvbnRlbnQv/dXBsb2Fkcy8yMDIy/LzAzLzEwMTEwODQx/LzE4LnBuZw)

#### Features
- All devices connect to central hub/switch.

#### Advantages
- Easy to manage.
- Failure of one node doesn’t affect others.

#### Disadvantages
- Central hub failure = entire network down.

---

### Mesh Topology

![Mesh Topology](https://imgs.search.brave.com/OoWYaHQMDhhGWUYGyhSb7f5oM3uj2uw9gxqnA2gowlA/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9lZHVj/YXRlY29tcHV0ZXIu/Y29tL3dwLWNvbnRl/bnQvdXBsb2Fkcy8y/MDI0LzA2L01lc2gt/VG9wb2xvZ3ktRGlh/Z3JhbS0xMDI0eDU3/Ni53ZWJw)

#### Features
- Every device connects to every other device.

#### Advantages
- High reliability.
- No single point of failure.

#### Disadvantages
- Expensive.
- Complex wiring.
- Scalability issues.

--- 
### Tree topology
![tree topology](https://imgs.search.brave.com/iKqXmaisySj6fKfXPMeVInHoKxdIkYzFUdwRHNPTx7o/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pdHJl/bGVhc2UuY29tL3dw/LWNvbnRlbnQvdXBs/b2Fkcy8yMDIxLzA0/L0FkdmFudGFnZXMt/YW5kLWRpc2FkdmFu/dGFnZXMtb2YtdHJl/ZS10b3BvbG9neS5q/cGc)
#### Structure
- Multiple star networks connected together.
- Core switch → Distribution switches → Access switches → End devices.
#### Used In
- Corporate offices
- IT parks
- Universities
- Data centers (internally)