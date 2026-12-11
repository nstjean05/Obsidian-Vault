# Chapter 1: Intro to Database Systems
## Key Terms
- **Data**
	- Representation of observations or concepts suitable for communication, interpretation, and processing by humans or machines
- **Information**
	- Data that has been processed
	- Can be used for making decisions
- **Knowledge**
	- How information can be applied
- **MetaData**
	- Data about data
- **Database**
	- A collection of related data
- **Database Management System**
	-  Software system that enables users to define, create, maintain and control access to the database
## General Notes
- **File-Based Approach**
	- Data is stored in separate files
	- Digital filing system
	- Each program defines and manages its own data
# Chapter 2: Database Environment
## Key Terms
- **ANSI-SPARC 3-Level Architecture**
	- External Level
		- User view of the DB
	- Conceptual Level
		- Logical view of the DB
		- Describes *what* data is stored in the DB and its relationships
		- Entities, attributes, relationships, constrains, security and integrity, etc.
	- Internal Level
		- Physical representation of the DB on the computer
		- Described *how* the data is stored in the DB
		- Storage space allocation, record placement, compression, etc.
![245](Pasted%20image%2020261209154500.png)
- **Data Independence**
	- Each layer of the ANSI-SPARC should be independent of changes made to the others
- **Data Definition Language (DDL)**
	- Logical Data Independence
		- External changes should not affect the conceptual schema
		- Ex. Apps shouldn't need to be rewritten
	- Physical Data Independence
		- Internal changes shouldn't affect conceptual or external schemas
- **Data Manipulation Language (DML)**
	- Procedural
		- Allows user to tell system exactly how to manipulate data
	- Non-procedural
		- Allows user to state what data is needed, rather than how it is to be retrieved
# Chapter 3 - Database Architectures & Web
- **File-Server**
	- Distributed processing across workstations on the network
	- Lots of network traffic
	- Multiple DBMS copies (1 per machine)
![328](Pasted%20image%2020261210163047.png)
- **Client-Server**
	- DBMS is stored on the server
	- Client manages the UI and applications
	- Increased performance, consistency, etc.
	- 3-Tier Evolution:
		1. UI
		2. Application Server
		3. DBMS
![328](Pasted%20image%2020261210163211.png)
- **Middleware**
	- Software that mediates with other software, connecting software compoents/applictions
- **Web Services**
	- Software for machine to machine interaction over a network
	- Supports B2B integrations, sharing business logic, data, etc.
- **SOA**
	- Service Oriented Architecture
- **Distributed DBMS**
- **Distributed Processing**
- **NoSQL**
- **Data Warehouse**
- **Data Lake**
- **Lakehouse**
- **Cloud Computing**
	- SaaS
		- Software
	- PaaS
		- Platform
	- IaaS
		- Infrastructure
- **Cloud-Based DBs**
	- DaaS
	- DBaaS
- **5 DBaaS Architectures**
	1. Separate Servers
	2. Shared server, separate DB server process
	3. Shared DB server, separate DBs
	4. Shared DB, separate schema
	5. Shared DB, shared schema
- **Oracle Architecture**
	- Logical Structure (Schema)
	- Physical Structure (Datafiles)
