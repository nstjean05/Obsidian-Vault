# 4.1 - Introduction
- Network layer is really the glue that holds the internet together
- Part 1: Data plane
	- Local, per router functions
	- Ex. How a datagram arriving on router input port is forwarded to its output port
- Part 2: Control plane
	- Network wide logic
	- How datagram is routed across the network
### Services and Protocols
- Transport a segment from sending to receiving host
- Sender - Encapsulates segments into datagrams, passes to link layer
- Receiver - Delivers segments to transport layer protocol
- Routers
	- Examine header fields in all IP datagrams passing through it
	- Moves datagrams from input to output ports along end-end path
### Two Key Functions
- Forwarding
	- Move packets from a routers input to appropriate router output
	- Often hardware-implemented
- Routing
	- Determine route taken by packets from source to destination
	- Often software-implemented
- Example: Driving through an intersection vs. planning a trip
- **Data Plane**
	- Local, per router function
	- How the datagram arrives on router input port and is forwarded to output port
- **Control Plane**
	- Network wide
	- Datagram routing
	- Two approaches
		- Traditional - routing algorithms in routers
		- Software defined networking (SDN) - in remote servers
- **Best-Effort Service**
	- No guarantees on
		- Successful delivery
		- Timing or order of delivery
		- Bandwidth available to end-end flow
- Simplicity of best-effort has allowed the internet to be widely adopted
# 4.2 - What's Inside a Router
- Routing software operates in ms
- Forwarding hardware operates in ns
### Input Port Functions
- In order of occurrence:
1. Line termination - physical bit reception
2. Link layer protocol - ex. ethernet
3. Lookup, forwarding, queueing - header values lookup output port
	- Destination-Based Forwarding
		- Forwarding based only on destination IP
	- Generalized Forwarding
		- Forward based on any set of header field values
4. Goes through the switch fabric
### Longest Prefix Matching
- When looking for forwarding table entry for a given destination address, use the longest prefix that matches the destination address
	- From left to right, check which entry and address match up for the longest
- TCAMs - Ternary content addressable memories
- Content addressable
	- Present address to TCAM means you can receive the address in one clock cycle, regardless of table size
### Switching Fabrics
- Transfer packet from input link to output link
- **Switching Rate**
	- Maximum rate at which packets can be transferred from inputs to outputs 
	- N inputs: switching rate N time line rate desirable
- Non-blocking switch fabrics require more expensive hardware
	- Economical switches have blocking which slows down transfer
- 3 Major types of fabrics
1. Memory
	- First generation routers were pretty much like computers, using the CPU to directly control switching
		- Packet copies to system memory
		- Speed limited by memory bandwidth
2. Bus
	- Datagram from input port memory to output port memory via a shared bus
		- Switching speed is limited by bus bandwidth
		- Packet only has to cross the bus one, rather than twice
3. Interconnection Network
	- Most widely adopted, and were initially developed to connect processors in a multiprocessor
	- Creates a matrix (crossbar) to create a multistage switch
		- n•n switch from multiple stages of smaller switches
	- Exploits parallelism, fragmenting datagram into fixed cell lengths on entry
		- Switch cells through the fabric, reassemble the datagram on exit
- Scaling interconnection network, using multiple switching planes in parallel
### Input Port Queuing
- Switch fabric can be slower than the combined input ports, leading to queuing at input queues
	- Queueing delay and losses due to input buffer overflow
- Head of Line Blocking (HOL)
	- K-1 packets have to wait at input
	- Queued datagram at front of queue prevents others from moving forward
![](Pasted%20image%2020261214064822.png)
### Output Port Queuing
1. Switch Fabric
2. Datagram Buffer/Queuing
3. Link Layer protocol
4. Line termination
- **Buffering** is required when datagrams arrive from fabric faster than link transmission rate
	- Requires a **drop policy** - which datagrams to drop if no free buffers?
	- Again leads to data loss from congestion
	- Fundamental issue of too many senders sending data too fast
	- **Scheduling discipline** gives priority to certain packets
### Buffer Management
- Wouldn't it be better to invest in more buffering space to avoid loss?
- RFC 3439 - Buffering should equal a typical RTT (~250ms) times link capacity
- Too much buffering can increase delays
	- Especially in home routers (gaming, video calls, etc.)
- You need just the right amount of buffer
- **Queue Abstraction**
	1. Packet arrivals
	2. Queue
	3. Link (server)
	4. Packet departure
- Drop - which packet to add, drop when buffers are full
	- Tail drop - drop arriving packet
	- Priority - drop/remove on priority basis
- Marking - Which packets to mark to signal congestion (ECN, RED)
### Packet Scheduling
- Deciding which packet to send next on link
- **First Come First Serve**
	- Transmitted in order of arrival to output
	- a.k.a. FIFO
- **Priority Scheduling**
	- Arriving traffic is classified, and queued by class
	- Ex. Two queues, one for high and one for low priority
		- Send packet from highest priority queue with packets, in FIFO
	- This can also happen where ISPs prioritize packets that pay for better service
- **Round Robin**
	- Packets assigned to classes
	- Alternates service between classes
	- Server cyclically scans queues
- **Weighted Fair Queuing**
	- Generalized Round Robin
	- Schedules like round robin
	- Each class can receive a different amount of service
### Network Neutrality
- How should ISPs share or allocate resources?
- Social and economic principles
	- Free speech
	- Encouraging competition
- Enforced legal rules and policies
- Ex. U.S.
	- 2015 FCC *Order on Protecting and Promoting an Open Internet*
	- *No Blocking*: Can't block lawful content except for network management
	- *No Throttling*: ISPs can't impair or degrade lawful traffic 
	- *No Paid Prioritization*: Ex. one streaming provider can't pay for faster service than another
- Much of this isn't strongly defined yet
# 4.3 - Internet Protocols
### IP Datagram Format
![255](Pasted%20image%2020261214070937.png)
- Version Number - IPv4
- Header Link - How many bytes in header
- Length - Total datagram length (bytes) (max of 64k bytes)
- Type of service - Indicate congestion, differentiate between traffic classes (priority)
- TTL - Remaining max hops (make sure datagrams don't loop forever)
- Upper layer - TCP or UDP
- 16-bit, flgs, frag. off - Fragmentation/Assembly
- Header Checksum - Data integrity verification
	- Checked at each router the data passes through
- Source IP
- Destination IP - Look up the appropriate data port
- Options - timestamp, record route taken, etc.
- Payload
### IP Addressing
- **IP Address**
	- 32-bit identifier for each host
- **Interface**
	- Connection between host/router and physical link
	- Routers typically have multiple interfaces
	- Host usually has 1 or 2 (e.g. Ethernet, Wireless 802.11, etc.)
- Dotted decimal IP notation rounds binary to a whole number to compress it
- Interfaces are connected via link layer technologies
	- Wired or wireless
	- A protocol used to connect the interfaces
### Subnets
- Detach each interface from its host or router, creating islands of isolated networks
- Each isolated network is called a **subnet**
- **Classless InterDomain Routing (CIDR)**
	- Subnet portion of address of arbitrary length
	- Address format: `a.b.c.d/x`
		- x is the number of bits in subnet portion of address
- How does a host get an IP address?
	- Used to be hard coded by sysadmin in a config file
	- Now we use DHCP
		- Dynamic host configuration protocol
			- Dynamically get address from a server
	- When a host joins a network, it obtains its IP from the network server
		- It can renew this lease on address when in use
		- When it leaves the network, the server can reclaim it
- 4 DHCP codes
	- Discover
		- Arriving client broadcasts, asking if there's a DHCP server out there
	- Offer
		- Server replies with an offer to use a given IP address
	- Request
		- Replies saying it would like to use a certain IP address
		- This can be the first step, if the client isn't new
	- ack
		- DHCP server says the client can use the IP for a given timeframe
- **Networks** get its subnet of an IP address from an ISP's address space
- **ISPs** get their block of addresses from ICANN, an international org that allocates IP addresses and manages DNS root zone
### Network Address Translation
- NAT: All devices in a local network share just one IPv4 address as far as the outside world is concerned
- All datagrams leaving the local network have the same source NAT IP address, but different source port numbers
- All devices in the local network have 32-bit addresses in a private IP address space
- Advantage:
	- Just one IP needed from ISP for all devices
	- can change addresses of host in local network without notifying the outside world
	- Can change ISP without changing addresses of devices in local network
	- Devices inside the local net aren't directly addressable from outside world
- *Implementation*
	- NAT router must transparently...
		- Replace source IP and port # of outgoing datagrams to NAT IP address and new port num
		- Remember in NAT translation table every source IP/port and NAT IP/port translation pair
		- Replace NAT IP/port in incoming destination fields of every datagram with corresponding source IP/port stored in NAT table
- NAT was initially controversial
	- Bandage solution to IPv4 running out of space
	- But it has become widely deployed
### IPv6
- Initially invented for a much larger address space
- Faster processing needed
- Flows/connections have become important, rather than just sending a datagram
![349](Pasted%20image%2020261214074222.png)
- Flow Label - Identify datagrams in the same flow
	- Relatively undefined
- 128-bit IPv6 addresses
	- Source/Destination
- Priority field
- Missing:
	- No checksum (to speed up router processing)
	- No fragmentation/assembly
	- No options
- Transition from 4 to 6 has had the goal of being smooth
	- Slowly update IPv4 routers
- **Tunnelling** is a solution to bridge the gap
	- IPv6 datagram is carried as the payload in IPv4 datagram among IPv4 routers
### Tunnelling and Encapsulation
- Ethernet can connect two routers
- IPv6 routers might be connected by a v4 network
	- IPv6 just gets nested inside v4
![345](Pasted%20image%2020261214080221.png)
- IPv6 has reached around 30% adoption in the U.S.
# 4.4 - Generalized Forwarding
- Each router contains a **forwarding table/flow table**
	- **Match-Plus-Action**
		- Match bits in arriving packet, take action
	- Destination based forwarding - forward based on destination IP
	- Generalized forwarding - many header fields can determine the action, like drop, copy, modify, log packet
- **Flow**: defined by header field values
- **Generalized Forwarding**: simple packet-handling rules
	- Match: pattern values in packet header fields
	- Actions: for matched packet (drop/forward/modify/send)
	- Priority: disambiguate overlapping patterns
	- Counters: number of bytes or packets
### OpenFlow
- Flow table entries
![414](Pasted%20image%2020261214081021.png)
- There is a lot more than simple destination based forwarding to be done with OpenFlow
- **Firewall**: block (don't forward) all datagrams destined to TCP port X
- **Router**:
	- *match*: longest destination IP prefix
	- *action*: forward out a link
- **Switch**:
	- *match*: destination MAC address
	- *action*: forward or flood
- **Firewall**
	- *match*: IP addresses and TCP/UDP port numbers
	- *action*: permit or deny
- **NAT**
	- *match*: IP address and port
	- *action*: rewrite address and port
- These are all local actions, but there are also network-wide behaviours
	- Can tell routers to direct packet along a specified path
		- Out of a given port, to given port
# 4.5 - Middleboxes and Internet Architecture
- **Middlebox**: Any intermediary box performing functions apart from normal, standard functions of an IP router on the data path between a source host and a destination host (RFC 3234)
	- Ex. NAT, Firewalls, IDS, Load Balancers, Caches, and application specific uses
- Initially, middleboxes were proprietary
- Move towards *whitebox* hardware
	- Uses an open API
	- Programmable local actions via match and action
- **SDN**: Logically centralized control and config management in private/public cloud
- **Network Functions Virtualization**: Programmable services over white box networking, computation, and storage
- Note that IP is the only protocol that must be used in *every* internet-connected device
	- Pinch point and unifier
### Architectural Principles
- RFC 1958
	- Goal of connectivity, the tool is the Internet Protocol, and the intelligence is end to end rather than hidden in the network
- **End to end argument**
	- Functionality for congestion control and reliable data transfer is implemented at the edges
- 