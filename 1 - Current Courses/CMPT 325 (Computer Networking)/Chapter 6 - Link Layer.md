# 6.1 - Introduction
- Many principles behind link layer services
	- Error detection and correction
	- Sharing a broadcast channel: multiple access
	- Link Layer Addressing
- Also practices:
	- instantiation, implementation of various technologies
	- Ethernet
	- VLANs
	- MPLS
### Terminology
- **Nodes**: Hosts & Routers
- **Links**: Communication channels that directly connect physically adjacent nodes
	- Wired, wireless LANs
- **Frame**: Layer 2 Packet
- Datagram transferred by different link protocols over different links
- Each link protocol provides different services
	- Ex. reliable data transfer
- **Framing**
	- Encapsulate datagram into a frame, adding header and trailer
	- Channel access if shared medium
	- MAC addresses in frame headers identify source & destination
		- Only used in the context of a specific link/piece of hardware
- Reliable delivery between adjacent nodes
	- Wireless links have high error rates
- **Flow Control**
	- Pacing between adjacent sending and receiving nodes
- **Error Detection**
	- Errors caused by signal attenuation, noise
	- Receiver detects errors, signals retransmission, or drops frame
- **Error Correction**
	- Receiver identifies and corrects bit errors without retransmission
- **Half and Full-Duplex**
	- Half - Nodes at both ends of a link can transmit, but not simultaneously
- Host link layer implementation is done in each and every host
	- link layer implemented on chip or in network interface card (NIC)
	- Attaches into host systems BUSes
# 6.2 - Error Detection and Correction
- **EDC**: Error detection and correction bits
- D: Data protected by error checking, may include header files
![340](Pasted%20image%2020261214215214.png)
### Parity Checking
- **Single Bit Parity**: Detect single bit errors
	- Even parity: set parity bit so there is an even number of 1s
- At receiver, compute parity of d+1 received bits, if not even, then error detected
	- Can detect odd number of bit flips
- **Two-D Parity**: Detect two-bit errors
	- Can detect *and* correct single bit errors without retransmission
![373](Pasted%20image%2020261214215643.png)
### Internet Checksum
- Detect errors in transmitted segment
- **Sender**
	- Treat contents of UDP segment as sequence of 16-bit integers
	- **Checksum**: Addition (1's complement sum) of segment content
	- Checksum value put into the UDP checksum field
- **Receiver**
	- Compute checksum of received segment
	- Check if computer checksum equals checksum field value
		- ≠ error detected
		- = no error detected, but maybe errors nonetheless
### Cyclic Redundancy
- More powerful error-detection coding
- D: Data bits (given, think of as a binary number)
- G: Bit pattern (generator) of r+1 bits (given, CRC standard)
- *Sender*: Compute r CRC bits, R, such that <D,R> is exactly divisible by G
	- Receiver knows G, divides <G,R> by G. If non-zero remained, error detected
	- Can detect all burst errors less than r+1 bits
	- Widely used in practice (Ethernet, WiFi)
# 6.3 - Link Layer Protocols
### Multiple Access Links
- Two Types of 'links'
- **Point to Point**
	- Link between Ethernet switch and host
	- PPP for dial-up access
- **Broadcast**
	- Old-school Ethernet
	- Upstream HFC in cable-based access network
	- 802.11 wireless LAN, 4G/5G satellite
### Multiple Access Protocols
- Single shared broadcast channel
- Two or more simultaneous transmissions by nodes leads to interference
	- **Collision** if node receives two or more signals at once
- **Multiple Access Protocol**
	- Distributed algorithm determining how nodes share a channel
	- Communication about channel sharing must use the channel itself
- Given: Multiple access channel (MAC) of rate R bps
- Desired:
	1. When one node wants to transmit, it can send at rate R
	2. When M nodes want to transmit, each can send at average rate R/M
	3. Fully decentralized
		- No special node to coordinate transmissions
		- No Synchronization of clocks, slots
- Three broad classes of MAC Protocols:
	- **Taking Turns**
		- Polling
		- Nodes take turns, but nodes with more to send can take longer turns
	- **Random Access**
		- Channel isn't divided, allows collisions
		- "Recover" from collisions
	- **Channel Partitioning**
		- Divide channel into smaller pieces
		- Allocate piece to node for exclusive use
### Channel Partitioning MAC Protocols
- **TDMA: Time division multiple access**
	- Access to channel in rounds
	- Each station gets fixed length slot each round
	- Unused slots go idle
- **FDMA: Frequency division multiple access**
	- Channel spectrum divided into frequency bands
	- Each station assigned fixed frequency band
	- Unused transmission time in frequency bands go idle
- **Random Access Protocols**
	- When to send
	- How to detect collisions
	- How to recover from collisions
- **Slotted ALOHA**
	- Allows collision to happen, and then recover via retransmission
	- Use randomization in choosing when to retransmit
	- Settings:
		- All frames same size
		- Time divided into equal size slots
		- Nodes are synchronized
		- Nodes begin transmission at slot start times
		- If 2 or more nodes transmit in slot, collision is detected by senders
	- Operation:
		- When node has new frame to send, transmit in next slot
			- No collision = success
			- Collision = Node retransmits frame in each subsequent slot with probability p until success
	- Randomization is used so that transmission at the same time is unlikely
	- *Efficiency*: Long-run fraction of successful slots
		- Suppose N nodes with many frames to send, each transmits in slot with probability P
		- Maximum efficiency for slotted ALOHA is 0.37
- **CSMA: Carrier Sense Multiple Access**
	- Listen before transmitting
	- If channel sensed idle: tranmit entire frame
	- If channel sensed busy: defer transmission to a random frame
- **CSMA/CD: CSMA w/ Collision Detection**
	- Collisions detected within a short time
	- Colliding transmissions aborted, reducing channel wastage
	- Collision detection easy in wired, challenging with wireless
- **CSMA Collisions**
	- Collisions can still occur with carrier sensing
	- Propagation delay means two nodes might not hear each other's just-started transmission
- **Ethernet CSMA/CD Algorithm**
	1. Ethernet receives datagram from network layer, creates frame
	2. If Ethernet senses channel:
		1. If idle, start frame transmission
		2. If busy, wait until idle, then transmit
	3. If entire frame transmitted without colission - done
	4. If another transmission detected while sending, then abort and send a jam signal
	5. After aborting, enter binary backoff
		1. After mth collision, chooses K at random from {0,1,...2^m-1}, and wait that many bit times then try step 2 again
		2. More collisions: longer backoff
### Taking Turns Protocols
- **Channel Partitioning MAC protocols**
	- Share channel efficiently and fairly at high load
	- Inefficient at low load: delay in channel access, 1/N bandwidth allocated even if only 1 active node
- **Random Access MAC protocols**
	- Efficient at low load - single node can fully utilize channel
	- High load - collision overhead
- **Taking Turns Protocols**
	- Channel allocated explicitly to avoid collisions
	- Nodes won't hold channel for long if nothing to send
	- Two approaches: Polling/Token Passing
- **Polling**
	- Centralized controller using polling messages to invite client nodes to transmit in turn
	- Protocol needed for client devices to join/leave network
	- Concerns of
		- Polling overhead
		- Access latency (waiting for turn)
		- Single point of failure
	- Ex. Bluetooth
- **Token Passing**
	- Control *token* message explicitly from one node to the next, sequentially
		- Transmit while holding the token
	- Concerns of
		- join/leave protocol
		- Control overhead
		- Access latency
		- Single point of failure (token)
- **DOCSIS**
	- Data over cable service interface specification
	- Multiple downstream FDM channels
		- Single CMTS transmits down
	- Multiple upstream FDM channels
		- Multiple homes transmit up
		- Divided into TDM slots
		- Some upstream slots assigned to nodes in downstream MAP frame
		- Other upstream slots accessed via random access with binary backoff
# 6.4 - Switched LANs
- 32-bit IP
	- Network layer address
- **MAC Addresses**
	- local address
	- Get a frame from one interface to another physically-connected interface
	- 48-bit
- Each interface on LAN
	- has a unique MAC address
	- Has a unique IP address
- MAC address allocation admin by IEEE
	- Manufacturers buy a part of MAC address space
- **Time to Live**
	- Time after which address mapping will be forgotten (~20mins)
### ARP
- Determines the MAC Address associated with a known IP address on a LAN
- Host and router maintain an ARP table containing
	- IP address
	- Mac Address
	- TTL
### Subnet Routing
- When talking to a device on another subnet, the sender uses the MAC address of its first-hop router, not the destination
1. Sender creates an IP diagram from source to destination
2. Sender encapsulates the datagram in an Eth frame addressed to router MAC
3. Router receives frame and removes Eth header
4. Router checks destination IP and determines the outgoing interface
5. Router creates a new Eth frame addressed to the next-hop device MAC
6. Destination receives the frame and extracts the IP datagram
- IP source and destination addresses usually remain unchanged, while MAC changes at each link
### VLANs
- Dividing one physical LAN into multiple logically separate LANs
	- Reduce broadcast traffic
	- Network efficiency
	- Traffic isolation and security
	- Users can be on the same logical network while physically connected to different switches or locations
- Membership can be based on MAC address instead of switch ports
- Dynamic membership allows ports to be reassigned
- Communication between VLANs requires routing
- **Trunk Ports** carry traffic belonging to multiple VLANs between switches
	- Eth frames need VLAN identification when crossing trunk links
# 6.6 - Data Center Networking
- Contain 10s or 100s of thousands of closely connected hosts
	- Ecommerce
	- Content delivery
	- Search engines/data mining
- Challenges
	- Massive number of clients
	- Reliability
	- Balanced workloads
	- Avoiding processing, networking, and data bottlenecks
### Data Center Structure
- Server Racks
- **Top-of-Rack switches**
	- One switch per rack
	- Connect servers using 40-100 gbps Eth
- **Tier-2 Switches**
	- Connect ~16 TOR switches
- **Tier 1 Switches**
	- Connect ~16 Tier-2 switches
- **Border routers**
	- Connect datacenter to external networks
- Load balancers are used to distribute incoming client requests
	1. Receives external client requests
	2. Directs workloads to appropriate servers inside the datacentre
	3. Returns results to external clients
- Link Layer
	- RoCE - Remove Direct Memory Access over Converged Ethernet
- Transport Layer
	- ECN - Explicit Congestion Notification - supports congestion control
# 6.7 - Web Requests
### Connecting to Internet - DHCP
- When a laptop joins a network, it needs:
	- Its own IP
	- IP of first hop router
	- IP of a DNS server
- **DHCP**
	1. Laptop acts as DHCP client
	2. Sends DHCP request using UDP
	3. UDP segment in encapsulated in an IP datagram
	4. IP datagram is encapsulated in an Eth frame
	5. Eth frame is broadcast using destination MAC
	6. Router's DHCP server receives and processes the request
	7. DHCP server sends a DHCP ACK containing the assigned IP, default gateway, and DNS server info
- Laptop now has the network config to communicate
### ARP - Finding Router MAC
- Before sending packets to router, the laptop needs its MAC
- ARP resolves the router IP into its MAC
1. Laptop broadcasts ARP request
2. Router receives request
3. Router sends an ARP reply containing MAC address
4. Laptop stores the mapping in its ARP table
### DNS - Finding Web Server IP
- Laptop knows the website domain name, but needs its IP
- DNS translates domain into IP
1. Laptop creates DNS query
2. DNS query encapsulated in UDP, IP, and Eth
3. Ethernet frame sent to first-hop router using the router MAC address
4. Router forwards the IP datagram through the network
5. DNS server receives query and responds with the IP
	- Ex. www.google.com
### Establishing TCP Connection
- Before sending the HTTP request, laptop establishes a TCP connection to the web server
- 3-way handshake:
	- Client sends SYN
	- Server responds SYN-ACK
	- Client sends ACK
- Connection established
### HTTP Request and Response
1. Browser sends an HTTP request through the TCP socket
2. TCP encapsulates the HTTP request into a TCP segment
3. IP encapsulates the TCP segment into an IP datagram
4. Link layer encapsulates the datagram into Eth frames
5. Routers forward the datagram toward the web server
6. Web server processes the HTTP request
7. Server sends an HTTP response containing the webpage
8. Response travels back through network
9. Browser receives the webpage and displays it
### Protocol Encapsulation Summary
| Layer       | Protocol | Responsibility                                          |
| ----------- | -------- | ------------------------------------------------------- |
| Application | HTTP     | Requests and delivers webpage content.                  |
| Application | DNS      | Resolves domain names into IP addresses.                |
| Transport   | TCP      | Establishes reliable communication.                     |
| Transport   | UDP      | Carries DHCP and DNS messages in this example.          |
| Network     | IP       | Routes datagrams between networks.                      |
| Link        | Ethernet | Transfers frames between directly connected interfaces. |
### Overall Sequence For a Webpage
1. **DHCP:** Obtain IP address, default gateway, and DNS server.
2. **ARP:** Discover the router's MAC address.
3. **DNS:** Resolve the website's domain name into an IP address.
4. **TCP:** Establish a connection using the three-way handshake.
5. **HTTP:** Send the webpage request.
6. **HTTP Response:** Receive webpage content and display it.

