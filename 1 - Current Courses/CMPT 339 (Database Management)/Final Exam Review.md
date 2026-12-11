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
	- Service Oriented Architectures - principles businesses should follow for building applications
		- Loose Coupling
			- Services designed to interact loosely
		- Reusability
			- Logic that can potentially be reused is designed as a separate service
		- Autonomy
			- Services have control over the logic they encapsulate, and not be dependent on other services
		- Etc.
- **Distributed DBMS**
	- Software to manage a distributed DB, making the distribution of data over the network transparent to users
- **Distributed Processing**
	- Central DB that can be accessed over a network
		- DDBMS --> Data is physically distributed across a number of sites on the network
		- Dist. Proc. --> Data is central, only the processing and access is distributed
- **NoSQL**
	- **N**ot **O**nly **SQL**
	- Family of DB systems without using the relational-table model
	- Includes strange things like:
		- Graph DBs (social networks)
		- Column-Family DBs (write-heavy work)
		- Document DBs (JSON, product catalogues)
		- Key-Value DBs (fast read/write --> Caching)
- **Data Warehouse**
	- Massive ordered store of data, bringing in data from many disparate parts of the organization
	- Subject oriented, integrated, time-variant, and non-volatile
- **Data Lake**
	- Raw unstructured store of data
- **Lakehouse**
	- Low cost storage of a lake, with data management, retaining ACID
		- Atomicity, Consistency, Isolation, Durability
- **Cloud Computing**
	- SaaS
		- Software as a Service
		- Software and data hosted in the cloud, accessed via a web browser
		- Provider manages everything
	- PaaS
		- Platform as a Service
		- Build and deploy apps on a platform
		- Provider manages infrastructure
	- IaaS
		- Infrastructure as as Service
		- Raw compute, storage, and networking on demand
		- You manage OS and up
- **Cloud-Based DBs**
	- DaaS
		- Data as a Service
		- Provides data via APIs
	- DBaaS
		- Database as a Service
		- Provides a fully managed database which customers can then feed data/apps into
- **5 DBaaS Architectures**
	1. Separate Servers
	2. Shared server, separate DB server process
	3. Shared DB server, separate DBs
	4. Shared DB, separate schema
	5. Shared DB, shared schema
- **Oracle Architecture**
	- Logical Structure (Schema)
		- Blueprint for how data is organized, related, and constrained
	- Physical Structure (Data Files)
		- Actual files on a storage disk or filesystem where a DBMS stores raw data, tables, indexes, metadata
# Chapter 4 - The Relational Model
- **Edgar F. Codd**
	- Father of the relational DB
- **Relation**
	- A table with columns and rows
	- Logical structure of the DB
- **Attribute**
	- A named column of a relation
- **Tuple**
	- A row of a relation
- **Domain**
	- The set of allowable values an attribute can have
- **Degree**
	- The number of *attributes* in a relation
- **Cardinality**
	- The number of *tuples* in a relation
- **Relational Database**
	- A collection of normalized relations, with distinct relation names
- **Properties of Relations**
	- Values of an attribute are all from the same domain
		- The values of a column must be of the same type
	- Each cell of a relation contains one value (atomicity)
	- No duplicate Tuples (rows)
- **Relational Keys**
	- Super-key
		- An *attribute* that uniquely identifies a *tuple*
	- Candidate Key
		- A *superkey* such that no proper
	- Primary Key
	- Alternate Key
	- Foreign Key
	- Null
- **Integrity Constraints**
	- Entity Integrity
	- Referential Integrity
- **Base Relation**
- **View**
	- Characteristics
	- Purpose
	- Updating