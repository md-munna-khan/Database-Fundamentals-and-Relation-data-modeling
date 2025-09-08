Slide Link:

https://drive.google.com/file/d/1FC31pHU_TKCTMF8ctfhnzrMC9bWYGryS/view?usp=sharing



In this module, you’ll learn the foundations of databases and the relational model. We’ll cover data vs. information, database models, tables, and different types of keys. You’ll also explore the database design process with ER diagrams and relationship cardinality—equipping you with the skills to design efficient relational databases.

## 42-1 Database and data vs information

#### What is database
A database is a structured collection of related data, organized for efficient storage, retrieval, and management. 
#### What is data
Data is a facts that can be recorded in form of any format.

#### What is information
Information is processed and organized data that provides meaningful context, insight or knowledge.
![alt text](image.png)

## 42-2 Why File Systems Fail
- storage data using file system
![alt text](image-1.png)
![alt text](image-2.png)
#### Popular database
- Relational = Mysql,postgresql,sqlLite,sql server
- Document = MongoDB,amazon dynamoDB
- Key Value = redis
## 42-3 Types of Database Models
#### Database Model
- 1 Hierarchical
- the system parent and child system tree structure
but problem is parent have save multiple child but every child save only one parent then came to network model
![alt text](image-3.png)

- 2 Network
network model problem is complexity, Schema Defination, lack of standard
![alt text](image-4.png)

- 3 Relational
- All The problem of network model and hierarchical Model were solved By relational model
-  Data store in table format 
![alt text](image-5.png)
- 4 document
- 5 Key Value
 
 ## 42-4 The anatomy of a table or relation
 - In relation model data is stored in table format and these tables are called relations which means real life/ imaginary entity.
- Each row of the table are called ROWS/RECORDS/TUPLES
Combination of the rows or all the rows combined are called cardinality
- Each columns are called Column/Attribute. We can set fixed type to a column like email or dob these are called constraint/domain
- All the Columns are called all together Degree/Collection of Columns
 ![alt text](image-6.png)

## 42-5 Keys in Databases: Super key
- A key ina relational database is a field or a combination of fields that uniquely Identifies a record in a table.
 ![alt text](image-7.png)
 - there different kind of key
 - 1 Super key
![alt text](image-8.png)
- 2 Candidate Key
- 3 Primary Key
- 4 Alternate Key
- 5 Composite Key
- 6 Foreign Key

## 42-6 Candidate Keys, Subsets & Proper Subsets Explained
#### Candidate key
- Super key whose proper subset is not a super key
- Also called Minimal Super key (means if we break we   will not get any super key)
- Potential Primary Key: From the candidate keys, one is chosen as the primary key
![alt text](image-9.png)

```bash
### super key: {u_id}, {email}, {u_id, name}, {u_id, email}, {u_id,
name, email, gender, age}, {name, email}, {name, gender} {...}

{u_id} = {}, {u_id} // we find no super key if we break so candidate key 

{email} = {}, {email} // we find no super key if we break so candidate key 

{u_id, name} = {}, {u_id}, {name}, {u_id, name} // we found  {u_id} which is a super key if we break in subset and see the proper subset so its not a candidate key 

{u_id, email} = {}, {u_id}, {emal}, {u_id, email} // we found  {u_id} and {emal} which are individually a super key if we break in subset and see the proper subset so its not a candidate key 

{name, gender} = {}, {name}, {gender}, {name, gender} // we find no super key if we break so candidate key 
```

## 42-7 Primary, Alternate, Simple and composite keys
- From the candidate key a user will choose the primary key and the chosen key is the primary key
- From the candidate keys, one key is chosen as the primary key for the table. The primary key is a specific candidate key that is selected as the main identifier for the records in that table
- Should be unique, not null and stable
```bash
Candidate Key: {u_id}, {email}, {name, gender}

Primary Key : {u_id}
```
![alt text](image-10.png)
#### Alternative Key
- Candidate keys which were not chosen as primary key
![alt text](image-11.png)
#### Composite  Key
- A composite key is a candidate key that consists of two or more attributes together to uniquely identify a record in a table.
![alt text](image-12.png)

#### Simple  Key
- Its Simply the reverse of the composite key the single fields that are singular among the alternate key
![alt text](image-13.png)

## 42-8 Foreign keys Explained
- A foreign key is an attribute in one table that refers to the primary key of another table, creating a relationship between the two tables.
![alt text](image-14.png)

## 42-9 Database Design Process: Step-by-Step
![alt text](image-15.png)
![alt text](image-17.png)
![alt text](image-16.png)
![alt text](image-18.png)
- Relationship cardinality is the rule that defines how many instances(row) of one entity can be associated with instances(row) of another entity in a database.
![alt text](image-19.png)
## 42-10 Relationship cardinality and ER Diagrams
![alt text](image-20.png)
- ER diagram is a diagram that shows entities, their attributes, and the relationships between them.
![alt text](image-21.png)