# Chapter 3: Data Models and Query Languages
**Data model**: a structured representation of data
* Differ by levels of abstractions (high to low):
    * Application developer: data structures/APIs on how to represent users, organizations, relationships
    * Represent those data structures in JSON/XML
    * " in bytes/memory
    * " hardware circuitry

## Relational Versus Document Models
* **Relational model**: data is organized by *relations* (tables in SQL), each *relation* is an unordered collection of tuples (a row in SQL)
    * ex) SQL
        * Proposed by Edgar Codd in the 1970s
* **Document model*: represent data as JSON
    * Schema is more flexible than the relational model
    * ex) MongoDB, Couchbase

### The Object-Relational Mismatch
* SW development is done in object-oriented programming
    * More natural to use document model than relational model of tables, rows, columns

#### Object-relational mapping (ORM)
* ORMs provide boilerplate code to translate relational to document model

#### The document data model for one-to-many relationships
(See diagram p.70-p71)

### Normalization, Denormalization, and Joins
* **Normalization**: assign an ID to a value of a field instead of the field being free-form
    * ex) "Washington DC" - ID=1, Name: "Tom", Location: 1
    * Requries table joins to get the mapping from ID to the value
    * Allow consistency, ease of updating
    * Fast to update, slow to query
    * Best for fast changing variables (ex. social media like counts, profile picture)
* **Denormalization**: allow free-form values for a field
    * ex) Name: "Tom", Location: "Washington DC"
    * ex) Name: "Bob", Location: "DC"
    * Slow to update (need to update the value in many places), fast to query (no ID lookups)

* *hydrating the ID*: performing a join to get the mapping from ID to human-readable information

How to choose between normalization and denormalization?
* Depends on cost of reads/writes, how frequent data is updated
* Might depend on the user (very popular users are treated differently)

### Many-to-One and Many-to-Many Relationships
* One-to-many/few relationship example: 1 resume has many job titles
* Many-to-one relationship example: region/city
    * Many people live in a region/city, but it is assumed that most people live in at most one region/city at a single point in time
* Many-to-many relationship example: companies and organizations
    * Many people work at various companies and organizations, each company/org has many employees


### Stars and Snowflakes: Schemas for Analytics
* Data warehouses are usually relational
* Different conventions for schemas used in data warehouses, depending on the business analyst needs
    * Example schemas: star schema, snowflake schema, dimensioanl modeling, one big table (OBT)
* **Star Schema**: have a main *fact table* of events, each row has references to foreign keys to *dimension tables* that provide additional details of an atrtribute in the fact table
    * Queries require multiple joins across multiple dimension tables
    * Sometimes dates are stored in dimension tables to indicate special days like holidays
    * The fact table is in the middle, with connections from the fact table to dimension tables, like a "star"
* **Snowflake Schema**: similar to Star Schema but the dimension tables can have even more sub-dimension tables

Fact tables and dimension tables in data warehouses can be very wide - can have over several hundred columns in the table.

* One big table (OBT) - denormalizes columns in the fact table, so no dimension tables / foreign keys are uses
    * Significantly larger fact table but sometimes faster queries (fewer to no joins)

### When to use which model

Document model vs. Relational model
* Document model: more locality, closer to how software applications represent data
* Relational model: better support for joins and many-to-one/many-to-many relationships

#### Schema flexibility in the document model
In the document model, schema validation is optional or non-existent
* Arbitrary keys/values can be inserted
* *Schema on read*: the reader of the document database fits the data into the reader's defined schema
    * But no inherent schema of the documents in the database
    * As opposed to *Schema on write*, such as in relational databases, where schema validation occurs before the data is inserted into the table

* Schema on read is like dynamic type checking in programming languages
    * Schema on write is like static, compiled type checking

* Can change document structure more easily in the document model
    * Ex. change the name field from containing both first and last name to having separate fields for first name and last name
    * In a relational model, a table *migration* needs to happen, to insert new columsna and restructure rows to fit the new schema

* Schema on read can be useful for fields that don't have a consistent structure, or this structure is out of your control / determined by an external system

#### Data locality for reads and writes
* Data *storage locality*: since documents are usually stored as 1 string in some defined format (ex. JSON, XM), can read the entire document easily
    * As opposed to searching through multiple separate tables and performing a join in the relational model
* Locality here is only useful if you frequently need to read the *entire* document
* Some databases based on the relational model can provide data locality (ex. wide-column data model, column families)

#### Query languages for documents
Different languages/APIs exist to query data from document vs. relational models
* Relational typically use SQL
* Document model can vary (ex. search by key)
    * SQL has a more English-sentence style syntax, while MongoDB for example, queries whose search conditions look like JSON

#### Convergence of document and relational databases
* Document and relational databases started to support features that used to be more exclusive to that model
    * ex. document databases like MongoDB started to add join support
    * ex. relational databases can store JSON and reference nested fields in JSON

## Graph-Like Data Models
Document models can be used to represent one-to-many relationships in data
* Many-to-many may best be handled by relational models
    * But if this many-to-many relationship becomes *too complex*, might be better to use a **graph** representation with nodes and edges

Examples of graph represenations of data:
* Social networks: people are nodes, relationships are edges
* Web: websites are nodes, links to other websites are edges
* Roads and rail networks: train stations are nodes, transit connections are edges

Can apply search algorithms on these graph data structures: shortest path, PageRank

Different ways to represent graphs
* *Adjancency list*
* *Adjacency matrix*

Graphs don't only have to hold *homogenous* data - nodes and edges of the same graph can represent different things
* Ex) The same social network graph's nodes can represent people, locations, comments by users

Graph models for storing data:
* *Property graph* mode, implemented by Neo4j, Memgraph, KuzúDB, etc.
* *Triple store* model: Datomic, AllegroGraph, etc.

Query languages for graph data: Cypher, SPARQL, Datalog, GraphQL
* SQL also supports querying graphs

### Property Graphs
Each vertex/node in a *property graph* has:
* Unique ID
* String label describing the object that the node represents
* Incoming edges
* Outgoing edges
* A collection of properties: key-value pairs

(p86 - running example of graph data)

Each edge has:
* Unique ID
* Vertex that the edge starts with (*tail vertex*)
* Vertex that the edge ends with (*head vertex*)
* String label describing what relationship that this edge represents
* A collection of propertiesL key-value pairs

Head/tail verticies indicate direction:
* `A -> B`: `A` is the *tail* vertex, `B` is the *head* vertex

A graph store can also be thought of in the relational model of two tables, one table for vertices and one table for edges

Easy to add more features to a graph

### Cypher Query Language
[*Cypher*](https://neo4j.com/product/cypher-graph-query-language/?utm_source=GSearch&utm_medium=PaidSearch&utm_campaign=Evergreen&utm_content=AMS-Search-SEMBrand-Evergreen-None-SEM-SEM-NonABM&utm_term=neo4j%20query%20language&utm_adgroup=cypher-language&gad_source=1&gad_campaignid=20973570622&gbraid=0AAAAADk9OYpyQvZGfc2Lp9dAIy94EgfWY&gclid=EAIaIQobChMI7qfLv5LYmAMVLFxHAR07JgH8EAAYASAAEgLQk_D_BwE) is a query language for property graphs
* Originally created for the Neo4j graph database, then developed to an open standard *openCypher*

### Graph Queries in SQL
(p90 example of searching in a graph in SQL)
* Uses *recursive common table expressions* (CTEs) to enable a variable number of traversals in a query

4 lines of Cypher vs. 31 lines of SQL to do the same search on the same graph data
* The data model and query language of choice makes a huge difference in expressibility, understandability, simplicity

### Triple Stores and SPARQL
The *triple store model* is essentially the property graph model but described differently

In a triple store, all information is represented by three parts: *subject*, *predicate*, and *object*
* One set of these three parts is called a *triple*
* Example of a triple: ("Jim", "likes", "bananas") -> "Jim" is the subject, "likes" is the predicate/verb, and "bananas" is the object

The *subject* of a triple is like a vertex in a graph
* The *object* can be either:
    * The value in a key-value property of the subject
        * Example: the triple ("Lucy", "birthyear", 1989), can be thought of as a vertex "Lucy" (subject) with property (predicate) `{ "birthyear": 1989 }`
    * Another vertex in the graph
        * The *predicate* becomes the edge, subject is the tail vertex, and the object is the head vertex
            * `Subject` --- predicate ---> `Object`
            * Ex) ("Lucy", "marriedTo", "Alain"), Lucy and Alain are both vertices, "marriedTo" is the predicate/edge between the two vertices
* Can use the *Turtle* format (a subset of *Notation3* format) to represent graph data with Triples

#### Resource Description Framework (RDF) data model
RDF data model is a graph data model that represents graph data as triples (as the Turtle language above)
* XML is another example encoding data in RDF

#### The SPARQL query language
*SPARQL* is a query language for triple stores, using the RDF data model

### Datalog: Recursive Relational Queries
The *Datalog* query language was developed in the 1980s from academic research
* Only niche databases support it but it is a very expressive language for relational data models
    * Datomic, LogicBox, LinkedIn LIquid
* It's main strength is its recurisve queries on graphs

Datalog stores a table of *facts* (1 fact per table row)
* Ex) We can have a table of facts called `location` with format `(ID, name, type)` with fact `location(2, "United States", "country")`
* Datalog is a subset of Prolog
    * Like Prolog, Datalog has a table of facts, and virutal tables of *rules* derived from those underlying facts
    * Table of rules are like *virtual tables* in SQL - they are not actual tables stored in databases but can be queried
