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
	- Sequence of routers that packets traverse from given initial source host to destinat