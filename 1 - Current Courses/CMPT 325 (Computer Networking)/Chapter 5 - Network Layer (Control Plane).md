# 5.1 - Introduction
- **Forwarding** (data plane)
	- Local function to move packets from router's input to the appropriate output
- **Routing** (control plane)
	- Determine the route taken by packets from source to destination
- Two approaches for implementing routing
- **Per-Router Control Plane**
	- Individual routing algorithm components in every router interact in the control plane
- **Software-Defined Networks**
	- Remote controller computer, installs forwarding tables in routers
	- Routers don't actually communicate with one another to determine the path
# 5.2 - Link State Routing
- Routing Algo goal
	- Determine a good route from sending hosts to receiving host, through a network of routers
- **Path**
	- Sequence of routers that packets traverse from given initial source host to destination
- **"good path"**
	- Least cost, fastest, least congested
	- Up to network operator
### Graph Abstraction
- Graphs consist of N nodes, connected by E edges (links)
- c$_a$$_,$$_b$ is the cost of a direct link connecting a and b
- Cost of a path is defined by a network operator
- **Global Algorithm**
	- Algo has complete, network-wide knowledge
	- Dijkstra is a global link state algo
- **Decentralized**
	- Iterative process of computation, exchange of info with neighbours
	- Routers initially know only link costs to detached neighbours
	- Ex. Distance vector algorithms
- **Static vs. Dynamic**
	- Routes can change slowly or quickly over time
### Dijkstra's Link-State Algorithm
- Centralized network topology
	- Link costs known to all nodes
	- Accomplished via link state broadcast
	- All nodes have same info
- Computes least cost paths from one node to all others
	- Gives a *forwarding table* for that node
- **Iterative**
	- After k iterations, know least cost path to k destinations
- **Notation**
	- c$_a$$_,$$_b$ direct link cost from node a to b, infinity if not neighbours
	- D(a) current estimate of cost of least-cost-path from source to destination a
	- p(a) predecessor node along path from destination to a
	- N' set of nodes whose least-cost-path is definitely known
```
Pseudocode
Initialization:
	N' = {u}
	for all nodes a
		if a adjacent to u
			then D(a) = c_ua
		else D(a) = infinity
Loop
	find a not in N' such that D(a) is a minimum
	add a to N'
	update D(b) for all b adjacent to a and not in N':
		D(b) = min(D(b), D(a) + C_ab)	
Until all nodes in N'
```
- Just continue to explore the next node with the least cost until all nodes have been explored
- Dijkstra's will result in a least-cost-path tree, and can be translated into a forwarding table that tells routers where to pass the packet
- Each router must broadcast its link state information to n other routers
- Most efficient possible is O(nlog(n))
- **Route Oscillations**
	- When link costs depend on traffic volume, the route can oscillate between paths as their costs change
### Distance Vector Algorithms
- Based on *Bellman-Ford* equation
	- Let D$_x$ (y): cost of least-cost path from x to y
	- Then, D$_x$ (y) = min$_v${c$_x$$_,$$_v$ + D$_v$(y)}
	- D --> destination
	- min taken over all neighbours v of x
	- cost of link from x to v
	- v's estimated least-cost-path to y
![404](Pasted%20image%2020261214173831.png)
- Key Ideas:
	- from time to time, each node sends its own distance vector estimate to neighbours
	- When x receives a new DV estimate from any neighbour, it updates its own DV using B-F equation
- Each node:
	1. *Wait* for... a distance vector or local link cost change
	2. *Recompute* my DV estimates using DV received from neighbour
	3. *Send my new DV* to my neighbours, ***if*** my DV to a destination has changes
- Distance-Vector
	- Iterative, asynchronous
	- Each local iteration is caused by....
		- Local link cost change
		- DV update message from neighbour
	- Distributed, self-stopping
		- Each node notifies neighbours only when its DV changes
- In the example...
	- Each tick, all nodes go from one of the 3 stages to the next
	- This repeatedly occurs, and updates refract throughout the network
- Information propagation takes time - like light that has already left the star, each router might see a router 4 hops away at a state that was true 12 ticks ago
- **Link Cost Changes**
	- Node detects local link cost change
	- Updates routing info, recalculates local DV
	- If DV changes, notify neighbours
- **Count to Infinity Problem**
	- Bad news travels slow
	- A link or router goes down, and neighbours keep passing stale, loop-forming updates back and forth
	- Hop counts and costs go higher and higher toward infinity
### LS vs. DV Algorithms
- **Message Complexity**
	- LS: n routers, O(n$^2$) messages sent
	- DV: Exchange between neighbours, convergence time varies
- **Speed of Convergence**
	- LS: O(n$^2$) algorithm, O(n$^2$) messages
		- May have oscillations
	- DVL convergence time varies
		- May have routing loops
		- Count to infinity problem
- **Robustness**
	- LS:
		- Router can advertise incorrect link cost
		- Each router computes only its own table
	- DV:
		- DV router can advertise incorrect path cost (Black-holing)
		- Each router's DV is used by others
			- Error propagation through network
# 5.3 - Open Shortest Path First
- **Scale**
	- Billions of destinations
	- Can't store them all in routing tables
	- Routing tables exchange would swamp links
- **Administrative Autonomy**
	- Each network admin may want to control routing in its own network
	- Network of networks
### Approach to Scalable Routing
- Aggregate routers into regions known as *autonomous systems* or *domains*
- **intra-AS**
	- Intra-domain
	- Routing among routers within the same AS (network)
	- All routers in AS must run same intra-domain protocol
	- Routers in different AS can run different intra-domain routing protocols
	- **Gateway Router**
		- At the edge of its own AS, has links to routers in other AS'es
- **inter-AS**
	- Routing among AS'es
	- Gateways perform inter-domain routing and intra domain routing
- **Interconnected ASes**
	- Forwarding table configured by intra and inter-AS routing algorithms
- There are some more common intra-AS routing protocols, like...
	- **RIP: Routing Information Protocol**
		- Classic DV: DVs exchanged every 30s
		- No longer widely used
	- **OSPF: Open Shortest Path First**
		- Classic link-state routing
		- IS-IS protocol
		- ISO standard, not RFC
		- Essentially the same as OSPF
	- **EIGRP: Enhanced Interior Gateway Routing Procol**
		- DV Based
		- Formerly Cisco-proprietary for decades
### OSPF
- Open Shortest Path First Routing
- Classic link state
	- Each router floods OSPF link-state advertisements to all other routers in entire AS
	- Multiple link costs metrics possible
		- Bandwidth, delay
	- Each router has full topology, uses Dijkstra's algorithm to compute forwarding table
- Security - All OSPF messages are authenticated
- **Hierarchical OSPF**
	- Special mode
	- Two-level hierarchy
		- Local Area + Backbone
	- Link-sttae advertisements flooded only in an area or backbone
	- Each note has detailed area topology, only knowing the direction to reach other destinations
	- **Area-Border Routers**
		- Router on the border between areas
		- Summarize distances to destinations in own area, advertise in backbone
	- **Local** routers
		- Flood LS in area only
		- Compute routing within area
		- Forward packets to outside via area border router
	- **Boundary Router**
		- Connects to other ASes
	- **Backbone Router**
		- Runs OSPF limited to backbone
# 5.4 - Border Gateway Protocol
- **BGP - Border Gateway Protocol**
	- *The* de facto inter-domain routing protocol
		- Glue holding internet together
	- Allows subnet to advertise its existence, and the destinations it can reach, to the rest of the internet
- BGP provides each as a means to:
	- Obtain destination network reachability info from neighbouring ASes (eBGP)
	- Determine routes to other networks based on reachability information and policy
	- Propagate reachability information to all AS-internal routers (iBGP)
	- Advertise destination reachability info
- eBGP runs between two routers in different ASes
- iBGP runs between two routers in the same AS
- **BGP Session**
	- Two BGP routers exchange BGP messages over semi-permanent TCP connection
	- Advertising paths to different destination network prefixes
	- BGP is a 'path vector' protocol
- **BGP Protocol Messages**
	- OPEN - open TCP connection to remote BGP peer and authenticates sending
	- UPDATE - Advertise new path/withdraw old
	- KEEPALIVE - keeps connection alive in absence of UPDATEs
		- ACKs OPEN request
	- NOTIFICATION - Reports errors in other messages/close connection
### Path Advertisements
- BGP advertised path consists of a prefix (destination) and attributes (ex. path of how it got there, or to go next)
- **Policy-Based Routing**
	- Router receives route advertisement to destination X uses *policy* to accept/reject a path
	- Router uses policy to decide whether to advertise a path to a neighbouring AS
- ISP only wants to route traffic to/from its customer networks
	- Realistically doesn't want to carry transit traffic between other ISPs
	- An ISP can do this by not advertising its paths to certain networks
- A customer network X can also not tell providers A/B that it has a path between them, instead telling each provider just the path X -> A and X ->B but not A -> X -> B
### Hot Potato Routing
- Choosing the local gateway that has the least intra domain cost
- No worries about inter domain costs
- **Policy**
	- inter-AS
		- Admin wants control over how its traffic is routed, who routes through its network
	- intra-AS
		- single admin, so policy is less of an issue
- **Scale**
	- Reduced forwarding table size, routing update traffic
	- Hierarchical Routing - Limiting the scope of full topological information
	- BGP routing to CIDR destination networks (summarized routes)
- **Performance**
	- intra - performance
	- inter - policy
# 5.6 - Internet Control Message Protocol
- ICMP
	- Used by hosts and routers to communicate network-level information
		- Error reporting: unreachable host, network, port, protocol
		- Echo request/reply (used by ping)
	- Network layer is 'above' IP
		- ICMP messages carried in IP data grams, protocol number 1
- **ICMP Message**
	- type, code plus header, and first 8 bytes of IP datagram causing error
- **Traceroute**
	- Source sends sets of UDP segments to the destination
	- Datagram in *n*th set arrives to nth router
		- Router discards datagram and sends source ICMP message
		- IP address of router where TTL expired is source IP of datagram containing this ICMP message
	- When ICMP message arrives at source, records RTTs
- Stopping criteria:
	- UDP segment eventually arrives at destination host
	- Destination returns ICMP "port unreachable" message
	- Source stops