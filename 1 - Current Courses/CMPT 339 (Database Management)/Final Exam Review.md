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
		- Can include unnecessary attributes
	- Candidate Key
		- The smallest set of attributes that can identify every row in a table
	- Primary Key
		- A key consisting of more than one attribute
	- Alternate Key
		- Candidate keys that aren't selected as primary key
	- Foreign Key
		- An attribute (or set of them) within one relation that matches the candidate key of some (possibly the same) relation
	- Null
		- Represents a value which is unknown or n/a for a tuple
		- Used for incomplete data, shows the absence of a value
- **Integrity Constraints**
	- Entity Integrity
		- In a base relation, no attribute of a primary key can be NULL
	- Referential Integrity
		- If a foreign key exists, either foreign key value must match a candidate key value in its home relation
		- OR the foreign key value must be wholly NULL
- **Base Relation**
	- Foundational table to store raw data
- **View**
	- Characteristics
		- A virtual relation that is produced from a subset of the database
		- Can change dynamically
	- Purpose
		- Security - not all users can see all views
		- Access data in a customized way for different workflows
		- Simplify complex operations
	- Updating
		- All updates to a base relation should be reflected in all views that reference it
		- The underlying base relation's values should change, if a someone using a view changes them
# Chapter 5 - Relational Algebra
- Selection σpredicate (R)
	- Works on a single relation **R**
	- Defines a relation that contains only the tuples of R that satisfy the condition (predicate)
![214](Pasted%20image%2020261210195721.png)
- Projection Π(col1, . . . , coln(R)
	- Works on a single relation **R**
	- Defines a relation that contains a vertical subset or R
	- Extracts the values of specified attributes and eliminates duplicates
![203](Pasted%20image%2020261210195817.png)
- Union R ∪ S (e.g., Πcity(Branch) ∪ Πcity(PropertyForRent))
	- Union of two relations R and S define a relation that contains all the tuples of R, or S, or both R and S, with duplicate tuples being eliminated
![309](Pasted%20image%2020261210200114.png)
- Set Difference R – S (e.g., Πcity(Branch) –Πcity (PropertyForRent))
	- Defines a relation consisting of the tuples that are in relation R, but not in S
![297](Pasted%20image%2020261210200227.png)
- Intersection R ∩ S (e.g., Πcity(Branch) ∩ Πcity(PropertyForRent))
	- Defines a relation consisting of the set of all tuples that are in both R and S
	- Relations must be union-compatible
![273](Pasted%20image%2020261210202430.png)
- Cartesian Product R X S
	- Defines a relation that is the concatenation of every tuple of relation R with every tuple of relation S
![266](Pasted%20image%2020261210202504.png)
- Division R ÷ S
	- Defines a relation over the attributes C that consists of a set of tuples from R that match combination of every tuple in S
![253](Pasted%20image%2020261210202711.png)
- **Joint Operations**
- **Aggregate Operation**
- **Renaming**
- **Grouping Operation**
# Chapter 10 - Database System Development Lifecycle
- Structured approach to development of the DB component of an information system is required
1. DB Planning
2. System definition
3. Requirements collection and analysis
4. DB Design
5. DBMS selection
6. Application design
7. Prototyping
8. Implementation
9. Data conversion and loading
10. Testing
11. Operational Maintenance
# Chapter 11 - DB Analysis
- **Fact-Finding Techniques**
	- Examining documentation
		- Understand the current system and needs
	- Interviewing
		- Collect and verify facts from individuals
		- Ideas and opinions
		- Time consuming
	- Observing the organization in operation
		- Allows validity of facts/data to be checked
		- May miss unusual tasks, and people change actions when they know they are watched
	- Research
		- Can save time if a solution exists
		- Requires access to information
	- Questionnaires
		- Convenient for people to respond
		- Lots of data cheaply
		- Number of respondents can be a low %
# Chapter 12 - ER Modelling
- **Entity**
	- A thing you store data about, in two types:
	- *Strong*
		- Existence is independent of other entity types
	- *Weak*
		- Existence depends on another entity type
			- Ex. If a given entity is removed, will its dependent record lose its meaning?
- **Relationship**
	- Degree of a relationship --> Binary, ternary, quaternary
	- Recursive Relationship
		- Relationship where the same entity type participates more than once in diff roles
- **Attributes**
	- Attribute Domain
		- Set of valid values allowed for an attribute or tuple
	- Simple
		- Attribute composed of a single component with an independent existence
	- Composite
		- Composed of multiple components, each with an independent existence
		- (e.g., name --> fName + lName)
	- Single-Valued
		- Holds a single value for each occurrence of an entity type
	- Multi-Valued
		- Holds multiple values for each occurrence of an entity type
	- Derived
		- Represents a value that is derivable from a value of a related attribute, or set of attributes
			- Not always the same entity type
- **Multiplicity**
	- Cardinality
		- The maximum number of possible relationship occurrences in a given relationship type
		- Ex. Can one branch have multiple staff?
			- `1..*` (next to staff) At least one, at most many
			- `0..*` (next to staff) Each branch has zero or more
			- `1..1` (next to branch) Each staff member works at one branch
	- Participation
		- Determines whether all, or only some, entity occurrences participate in a relationship
- **Problems with ER Models**
	- Fan Traps
		- If two related entities aren't directly connected, and the indirect pathway that connects them includes two `1:*` relationships that fan out from a central entity
	- Chasm Traps
		- Properties that exist, but which don't have a relationship connecting to them
- Be able to draw ER diagrams with two notations
	- In both, remember to jump across when applying
- **Chen Diagram**
	- Rectangle for entities
	- Diamond for relationships
	- Ovals for attributes
	- 1 --> Can have at most one
	- M --> Can have many
	- M:N --> Many to many
	- 1:1 --> One to one relationship
- **UML Diagram**
	- Entity in first row, attributes subsequently, and bottom shows operations/methods
	- Each side of relationship gets the `_.._` format
		- Shows minimum to maximum values
	- 0 --> None
	- 1 --> One
	- `*` --> Many
	- Examples
		- `0..*` Zero to many
		- `1..*` One to many
		- `1..1` One to one
![269](Pasted%20image%2020261210221950.png)
# Chapter 13 - Enhanced ER Modelling
- **Class**
	- An entity definition, of two types:
	- Superclass
		- An entity type that includes one or more distinct subgroupings of its occurrences
	- Subclass
		- A distinct subgrouping of occurrences of an entity type
	- Superclass/Subclass is a 1:1 relationship
	- Not all members of a superclass need to be a member of a subclass
- **Generalization**
	- Bottom-up
	- Process of minimizing differences between entities by identifying common characteristics
- **Specialization**
	- Top-down
	- Process of maximizing differences between members of an entity by identifying distinguishing characteristics
- **Participation Constraint**
	- Determines whether every member in a superclass must participate as a member of a subclass (can it be a `0..*` relationship?)
		- Total
			- Each instance of a superclass must be an instance of at least one subclass
		- Partial
			- An instance of a superclass doesn't have to be an instance of any of the subclasses
- **Disjoint Constraint**
	- Relationship between members of subclass, indicating whether members of a superclass can be a member of one or more subclasses.
	- Disjoint Rule
		- If an instance of a superclass is a member of any subclass, then it cannot be a member of more than one subtype.
	- Overlap Rule
		- If an instance of a superclass is a member of any subclass, then it can be a member of more than one subtype
# Chapter 14 - Normalization
- **Normalization**
	- Define relations so that each relation is about one kind of thing
- **Anomalies**
	- Relations with redundant information may suffer from update anomalies
	- Insertion
		- Issues when inserting information to the DB for the first time
	- Deletion
		- Issues when the data is deleted
			- When attempting to delete and being stopped by an error
			- OR by the unseen drop of of data
		- Could be the most costly error, given it can go unnoticed for a long time
	- Update
		- Inconsistencies resulting from data redundancy or partial updates
		- Modifications may not be carried out on all the rows
- **Functional Dependency**
	- Full
		- If A and B are attributes of a relation, then B is fully functionally dependent on A, if B is functionally dependent on A, but not a subset of A
		- Ex. staffNo --> branchNo
	- Partial
		- If there is some attribute that can be removed from A, yet the dependency holds
		- Ex. staffNo, staffName --> branchNo
			- Can remove staffNo or staffName and the function still works
	- Transitive
		- Where A, B, and C are attributes of a relation such that if A --> B --> C, then C is transitively dependent on A via B
		- Given than A is not functionally dependent on B or C (circular dependency)
		- Ex. staffNo --> staffName, position, branchNo, bAddress
		- branchNo --> bAddress
		- branchNo --> bAddress exists on staffNo via branchNo
- **Process of Normalization**
	- UNF
		- A table containing one or more repeating groups
![350](Pasted%20image%2020261210225853.png)
	- 1NF
		- A relation in which the intersection of each row and column contains only one value (atomic)
![340](Pasted%20image%2020261210225758.png)
	- 2NF
		- Fully functionally dependent
			- If A and B are attributes of a relation
			- B is fully dependent on A if B is functionally dependent on A but not any proper subset of A
![332](Pasted%20image%2020261210225811.png)
	- 3NF
		- Based on *transitive dependency*
		- No non-primary-key attribute can be transitively dependent on the primary key
![339](Pasted%20image%2020261210225951.png)
- **BCNF**
	- For all non-trivial functional dependency A --> B, A must be a superkey. Equivalently, every determinant must be a candidate key.
# Chapter 16 - Database Design
- **3 Main Phases**
	- Conceptual DB Design
	- Logical DB Design
	- Physical Db Design
### Conceptual DB Design for ER Model
1.1 - Identify entity types
1.2 - Identify relationship types
1.3 - Identify and associate attributes with entity or relationship types
1.4 - Determine attribute domains
1.5 - Determine candidate, primary, and alternate key attributes
1.6 - Consider use of enhanced modelling concepts
1.7 - Check model for redundancy
1.8 - Validate conceptual model against user transactions
1.9 - Review conceptual data model with user
### Logical DB Design for Relational Model
2.1 - Derive relations for logical data model
- Follow the rules in the following order:
	1. Strong entity types
	2. Weak entity types
	3. One-to-many (1:*) binary relationship types
	4. One-to-one (1:1) binary relationship types
	5. One-to-one (1:1) recursive relationships
	6. Superclass/subclass relationship types
	7. Many-to-many (*:*) binary relationship types
	8. Complex relationship types
	9. Multi-valued attributes
2.2 - Validate relations using normalization
2.3 - Validate relations against user transactions
2.4 - Define integrity constraints
- Required data
- Attribute domain constraints
- Multiplicity
- Entity integrity
- Referential integrity (Case 5)
- General constraints
2.5 - Review logical data model with user
2.6 - Merge logical data models into global model
2.7 - Check for future growth
### Physical DB Design for Relational DBs
3.1 - Design base relations
3.2 -  Design representation of derived data
3.3 - Design general constraints
4.1 - Analyze transactions
4.2 - Choose file organizations
4.3 - Choose indexes
4.4 - Estimate disk space requirements
5 - Design user views
6 - Design security mechanisms
### Key Takeaways
1. Three main phases
	1. Conceptual --> ER model
	2. Logical --> Relational, keys, normalization
	3. Physical --> DBMS, indexes, file org, security
2. Know how to draw an ER diagram from a scenario
3. Think through he process to remember the general order of creation of a DBMS
# Chapter 19 - Monitoring and Tuning the Operational System
- **Denormalization**
	- Definition
		- Storing redundant data to avoid a join
	- Advantages
		- Read-heavy workload
		- Maintenance plan
	- Disadvantages
		- Write-heavy workload
		- If the sync of copies hasn't been worked out
- **Step 7**
	4. Duplicating attributes in `*:*` relationships to reduce joins
	5. Introduce repeating groups
	6. Creating extract tables
	7. **Partitioning relations**
		- Splitting one table into smaller pieces for performance and manageability
		- Horizontal partitioning
			- Split a table by rows
			- Same columns, different subset of rows
		- Vertical partitioning
			- Split a table by columns
			- Each partition holds a different subset of columns, and every partition keeps the primary key
		- Advantages
			- Faster queries
			- Load balancing
			- Availability
		- Disadvantages
			- Queries that need data from several partitions get slower and complex
			- Data integrity
			- Data duplication
			- Complexity of design and admin
- **Maintaining data integrity**
	- Triggers
		- Routines that fire automatically whenever a table event occurs
	- Transactions
		- Logical unit of work that either fully completes (commits) or is fully undone (rolled back)
	- Batch Reconciliation
		- A scheduled job that recalculates redundant or derived data overnight, fixing any mismatches
- **Step 8**
	- Monitor and tune operational system
# Exam Practice Questions
#### Question 1
![](Pasted%20image%2020261210233505.png)
- What is the result of the following SELECT statement?
- Write an SQL statement to CREATE a view…
- Write an SQL statement to calculate …
- How many rows will be deleted by the following SQL statement?

#### Question 2
![](Pasted%20image%2020261210233932.png)
- Using the above data, list the results fro the following relational algebra operations:
- ΠName, Address (Customer RIGHT OUTER JOIN Order)

|Name|Address|
|---|---|
|Jones|123 Main St.|

#### Question 3
![](Pasted%20image%2020261210233956.png)
- Each tag may have many products. True/False

#### Question 4
- Create a function (or trigger or procedure) that does something…  

#### Question 5
- Using the following relation (……), answer, Questions …….  
- Is B functionally dependent on A, A --> B  ?__________ yes/no 

#### Question 6
![](Pasted%20image%2020261210234131.png)
- Using the above form, generate 1NF, 2NF, and 3Nf.  
- Is your 3NF a BCNF (Boyce-Codd Normal Form)?Explain your answer.  

#### Question 7
![](Pasted%20image%2020261210234155.png)
- Convert the following ER diagram to a logical relational model (database schema).  

#### Question 8
- Describe the ANSI-SPARC three-level architecture using a diagram. Indicate two different kinds of data independence in the diagram. Why are most modern commercial DBMSs based on this architecture?  

#### Question 9
- Using the UML notation, create a single ER model for the following descriptions:  
	- (a) A large organization has……  
	- (b) Each …… has a unique ……  
	- (c) Each ……. has ……  
- Provide any assumptions necessary to support your   model. Clearly indicate multiplicity (both cardinality   and participation) for each entity type. Indicate also   a primary key for each entity type.  

#### Question 10
- Using the UML notation, extend and create a single EER model based on your ER model you created for the previous question (Question 3) by introducing specialization/generalization concepts with the following:  

#### Question 11
- Using the Chen/Crow’s feet notation, create a single ER model for the following descriptions:  

#### Question 12
- What is normalization? Explain why we use it with examples.  
- What is denormalization? Explain why we use it with examples.

#### Question 13 (PostgreSQL)
- Write each statement in PostgreSQL, using the following tables:  
- List … (you need to write a SQL statement in PostgreSQL, not the result.)
- Write a function or trigger