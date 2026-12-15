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
- **Random Access M**