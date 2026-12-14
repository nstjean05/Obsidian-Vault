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
- 