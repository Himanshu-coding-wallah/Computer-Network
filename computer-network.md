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

## Peer to Peer architecture
- 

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
- Virtual point where a network connections start and end.
- Software based and managed by computer's OS.
- Each port is associated with a different process or service.
- Ports are a transport layer concept.
### Ephemeral ports
- Temporary port numbers.
- Assigned by OS when a client start a network connection.
- When we connect to a server , our computer(client) needs its own port to send or receive data. 
Once the connection is terminated , the port is released
- So each connection has a unique port number.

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

## 11. Sockets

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

## 15. OSI model (open systems interconnection)
- OSI model is a conceptual framework that standardizes the process of communication between various devices.
- It provides a universal language for different technologies to cummunicate using a standard protocols or rules of communication.
- It has 7 layers.
  - Application layer
  - Presentation 
  - Session
  - Transport 
  - Network
  - Data link
  - Physical

### 7. Application layer
- This layer interacts with the application


### 6. Presentation layer
- This layer converts the data send by the application into binary form . It also encrypts , provides abstraction and compresses the data.

### 5. Session layer
- Setup and terminate a connection for communication. Authorizatin and authentication also held

### 4. Transport layer
- Its main job is to deliver data from one application on one computer to the correct application on another computer. Not just computer to computer but also Application to application communication
- The actual data transmits in the network layer.
- Transport layer makes sure the data goes to the correct app.

#### Working
1. <b>Multiplexing and demultiplexing</b>  
    - Multiplexing allows to send data from multiple applications at once through a single network connection.
    - Each application’s data includes its unique port number 
    - In demultiplexing, the operating system examines incoming port numbers and routes data to the appropriate application

2. <b>Segmentation and Reassembly</b>
    - Breaks application data into appropriately sized segments for TCP or datagrams for UDP.
    - Each segment has a sequence number
    - Receiving sequence number uses this sequence number to reconstruct the data.

3. <b>Connection management</b>  
    Through 3 way handshake
    - Client sends a SYN (synchronize) packet to initiate connection
    - Server responds with SYN-ACK (synchronize-acknowledge), confirming receipt and readiness
    - The client completes the handshake with an ACK (acknowledge) packet.  

    Connection termination through 4 way handshake
    - Either party sends a FIN (finish) packet to begin termination
    - The receiver acknowledges with ACK, then sends its own FIN packet
    - The original sender acknowledges with a final ACK

4. <b>Reliable data transfer through TCP</b>
    - Sequence number used for ordering
    - Acknowledgement is sent back from receiver to sender, conforming successful data transfer.
    - If the sender doesn’t receive an ACK within a specified timeout period, it automatically retransmits the data.
    - Checksum is used for error detection.
    - Receiver uses sequence numbers to identify and discard duplicate segments

5. <b>Flow Control</b>
    - It prevents fast senders from overwhelming receiver buffers.

6. <b>Congestion Control</b>
    - Prevents network overload by dynamically adjusting transmission rates based on network conditions.

> ### Checksum -> 
> TCP and UDP both uses checksum.   
> Both include checksum in their header 
> ##### Sender side 
> 1. Sender adds all data bits using a special method.  
> 2. It generates a small number → called checksum.
> 3. This checksum is attached to the data.
> ##### Receiver side 
> 1. Receiver again calculates checksum from received data.  
> 2. It compares
> 3. If matched -> error free
> 3. If not matched -> error 


### Common protocols

1. <b>TCP (Transmission control protocol)</b>  
    - Connection oriented
    - Reliable
    - ordered delivery
    - Automatic retransmissions for lost data
    - Establish connection through 3 way handshake  

    Http , Https, FTP, SMTP, POP3, IMAP, SSH, are build over TCP

2. <b>UDP (user datagram protocol)</b>
    - Connectionless
    - Unreliable
    - No delivery guarantees
    - faster transmission by eliminating connection establishment, acknowledgments, and retransmissions.
    - Video confrencing, online gaming, DNS queries, DHCP also uses UDP for efficient IP address assignment.

### 3. Network layer
- Router lives overhere. it also perform routing, load balancing
- it transmits the segments from one computer to another in different network.
- it assigns source and destination ip address to data packets
- logical addressing done
- data send to data link layer

### 2. data link layer
- physical addressing done.
- mac addresss of source and destination is assigned to the packets and create frames

### 1. physcial layer
- data is transmitted into electrical signal or someting , works with cables

## TCP/IP model
- 5 layers
  - Application
  - Transport
  - Network
  - Data link
  - Physical

## 16. HTTP (HyperText Transfer Protocol)
- Application layer protocol.
- It is the protocol that lets the browser and the server communicate and transfer data between them.
- It runs on top of TCP for reliable connection
- Stateless (do not store data of previous requests)
- Request - response based
- Browser sends http requests
- Servers send http responses
### Http Methods
Used to
  - GET -> Fetch data
  - PUT -> Update data
  - POST -> Send data
  - DELETE -> Delete data

### Status codes
3 digit numbers
- 1xx -> informational
- 2xx -> successful
- 3xx -> redirectional
- 4xx -> client side error
- 5xx -> server side error

## 17. Cookies
- Http is stateless, when we request server , it do not retain our previous interactions , so we need cookies.
- Cookies are small data text files stored on our device by websites to remember information about you.
- Stored in our web browser, or in device storage.
- Cookies also have an expiration date.
- Cookies are sent inside the http request header
- Cookies cannot read hard drive and do not spread viruses.

### Uses
- <b>Session management</b> -> Cookies can store the language prefrences , the items of the shopping cart so than when we visit the website again , we dont have to fill those again
- <b>Tracking</b> -> Advertisers uses cookies to show us ads based on our activity.
- <b>Personalization</b> -> Websites use cookies to personalize the data according to our prefrences.
- <b>Keep us logged in</b> -> Cookies remember our loggin details

## 18. DNS (Domain name system)
- Convert human readable domain names to associated ip addresses
- Devices on internet communicate through ip address and not by domain names

### DNS Server
A DNS server refers to machines that maintain databases that associate domain names with IP addresses. 

### DNS working
1. User Types a Website, now we need ip address
2. Request goes to recursive resolver. 
    - it is provided by our ISP
    - it checks in the cache for the ip address.
    - if found, then return immediately, if not then request goes to Root name server
3. Root server do not stores the address itself, instead it redirects the request towards the appropriate TLD server based on extension (.com, .org, etc.).
4. Now request goes to top level domain server. It gives the address of the authoritative name server.
5. Resolver asks the authoritaive server for the domain. This server stores the actual DNS records
6. The resolver sends back the ip address to our browser.
7. Caching - To make future requests faster resolver stores the answer temporarily
    - Your browser may store it
    - Your OS may store it
    - Each record has a TTL (Time To Live).

> User → Recursive Resolver → Root → TLD → Authoritative → Back to User

Only Authoritative server knows final IP.

---

### What Happens When You Search Something
1. Enter the URL
2. Browser finds the ip address using DNS
3. TCP connection is created with the server. TCP 3 way handshake happens
4. HTTP security step (if it is HTTPS), 
    - TLS handshake happens
    - Encryption keys are interchanged
    - Secure connection is established.
5. Browser sends http request
6. Server processed the request
7. Server send response
8. Browser renders the page
