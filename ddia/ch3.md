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
