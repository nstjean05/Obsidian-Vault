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
		- Internal changes shouldn't affect conceptual or schema
		- 
- **Data Manipulation Language (DML)**
	- Procedural
	- Non-procedural
- **File-Server vs. Client-Server**
- 