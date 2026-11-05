# Data Partitioning

## What?

- Technique to break a big database (DB) into smaller parts
- Process of splitting up a DB across multiple machines/servers

## Why?

After a certain scale, it is more feasible to scale horizontally.

Server-1: 100 Tables

- JOIN: Easy

Server-1: 50 tables

AND,

Server-2: 50 tables

- JOIN: Difficult

---

## Partitioning Methods

### A) Horizontal Partitioning / Data Sharding

- Put different tables / rows into different servers

Example:

- We have a data of all the restaurants in the world
- Locations are based upon ZIP Codes in DB

*** Horizontal Partitioning: ***

Storing locations in DB as per ZIP Codes.

| S No | Name | Contact | Zip Code |
|---|---|---|---|
| 1 | Mn Rows | ... | ... |

- ZIP Code is used as a Partition Key

ZIP Code > 0 and < 10000: Server-1
ZIP Code > 10000 and < 20000: Server-2

DB-1: Instance: ZIP Code > 0 and < 10000
DB-2: Instance: ZIP Code > 10000 and < 20000

#### Disadvantages

"Uneven Distributed Load"

- If wrong partition logic is used, it will lead to unevenly distributed data

It might contain 100 Rows & 10k Rows:

- ZIP Code > 0 and < 10000: Server-1 → 100 Rows
- ZIP Code > 10000 and < 20000: Server-2 → 1 Mn → 10k Rows

*** Query on DB-2 will be slower than Query on DB-1 ***

---

### B) Vertical Partitioning

- Divide our Database/Tables related to a specific feature in their own server.

Example:

Building Instagram:

- User Data: DB-1
- Photos they Upload: DB-2
- Followers and Following: DB-3

#### User Data: DB-1

> Probably a Relational DB

Schema:

| User_UUID | Name | Email | Phone |
|---|---|---|---|
| ... | ... | ... | ... |

#### Photos They Upload: DB-2

> Probably a No-SQL DB

Example: S3

#### Followers and Following: DB-3

User-1 → PK
User-2

Defined Schema / Structure

- Relational DB can be a choice
- Might become difficult for celebrity users (> 10 M Followers)

> Probably a Graph DB would be better.

#### Disadvantages

For additional application users, it might require further partitioning.

Example:

1 Bn Users → 100 Bn Pics

Cannot be stored in 1 DB Instance

→ Divide across multiple DB Instances (Horizontal Partitioning)

---

### C) Directory Based Partitioning

- Loosely coupled approach to solve the issues from both Horizontal and Vertical Partitioning
- Create a lookup service which knows your current Partitioning and provides much easier access
- To find a particular data entry → Directory Service → (Req: Resp[DB-Partition])

Key: tuple
Value: DB Server

Example:

In Vertical Partitioning,

- If data for UUID_123 is stored in DB-189
- First, directly lookup in Directory Service → Go to DB-189

In Horizontal Partitioning,

- If data for ZIP 123456 in DB-289
- First, directly lookup in Directory Service → Go to DB-289

Hashmap:

- ZIP123456 → DB-289: Horizontal
- ZIP123457 → DB-290: Horizontal
- UUID_123 → DB-189: Vertical
- UUID_457 → DB-190: Vertical

#### Disadvantages

1. For any update in entries (addition/deletion) in DB, Directory Service needs to be updated
2. Huge size of multiple key-value pairs - might need to further partition

---

## Partitioning Criteria / Implementation

> Which column should be used to determine the partition. It will be applicable to both horizontal and vertical partitioning.

### 1) Key Based / Hash Based Partitioning

- Apply a Hash Function to some key attributes (columns) to give a Partition Number
- Store data in corresponding database with Partition Number

Example:

1 Huge DB → 100 DB Partitions (based on load - how much data I have, we can determine the partitions)

S_No: (Numeric Value)

Everytime a row is inserted, S_No is incremented by 1

"Hash Function: S_No % Size_of_Partitions"

>>> Hash Function: S_No % 100

115th Record → 115 % 100 = 15th DB Partition
1085th Record → 1085 % 100 = 85th DB Partition

#### Advantages

"Hash Function: S_No % Size_of_Partitions"

- Evenly Distributed Data

#### Disadvantages

Before: Size_of_Partitions = 100
After: Size_of_Partitions = 200 or Size_of_Partitions = 50

Add New Partition / Delete Partition → Change the Hash Function → Re-Hashing

#### Solution

>>> Consistent Hashing

---

### 2) List Based Partitioning

- Each DB Partition is assigned a list of values
- Whenever you want to insert a new record, we will see which partition contains our key and then store in that partition

Example:

Store Data of All Countries

Multiple Ways to do it:

1. Based Upon Countries - Total: 195 Partitions
   - Key: Country_ID (Key Based Partitioning)
2. Based Upon Regions:
   - Key: [List]

List Partition: DB-1: Shenzhen Countries - [France, Germany, Italy, Switzerland]
List Partition: DB-2: Asian Countries - [India, China, Sri Lanka]

Record:

- 1 India GDP → DB-2
- 2 Italy GDP → DB-1

---

### 3) Round-Robin Partitioning

Req 1 → DB Partition - 1
Req 2 → DB Partition - 2

- Uniform Data Distribution across Instances
- With N Partitions, ith row (row counter) is assigned to (i%n) partition
- Req_ID % n

---

### 4) Composite / Hybrid Partitioning

- Combine any of the above partitioning criterias

Example:

Problem:

- If you need to store country wise data and then city wise data

Solution:

For Country Wise Queries:

- First apply List Based Partitioning

For City Wise Queries:

- Apply Hash Based Partitioning

---

## Problems of Data Partitioning

- Operations (Queries) across multiple tables or multiple servers across different servers/DB

### JOIN

Table-1:

- User_Information

| User_UUID | Name | Email | Address |
|---|---|---|---|
| 123 | DEV | dev@gmail.com | Menlo Park |

Table-2:

- User_Data

| User_UUID | Pic_ID | Likes | Comments |
|---|---|---|---|
| 123 | abc | 2000 | 1000 |

>>> Common Key: User_UUID → JOIN is Possible

Use Case:

Tell me the name, pic, likes, comments of a particular user.

Answer: JOIN

Query:

```sql
SELECT User_UUID, Name, Email, Address, Pic_ID, Likes, Comments
FROM User_Information
JOIN User_Data
WHERE User_Information.User_UUID = User_Data.User_UUID;
```

Output:

| User_UUID | Name | Email | Address | Pic_ID | Likes | Comments |
|---|---|---|---|---|---|---|
| 123 | DEV | dev@gmail.com | Menlo Park | abc | 2000 | 1000 |

#### A) JOINS

- Performing joins across multiple tables in 1 machine: Easier
- Performing joins across multiple tables in different machines: Difficult
- Such joins will NOT be performance efficient: Why?
  - Data needs to be fetched across multiple machines/servers: Slow

Solution:

- Indexing
- Choosing the correct partitioning key

#### B) Referential Integrity

- Performing a cross-partitioning query on a partitioned database is NOT easy
- Includes enforcing integrity constraints as foreign keys in a partitioned database can be difficult

Integrity Constraints:

1. Foreign Key MUST be present
2. Should match the type across all tables - (Int-Int, Long-Long, String-String)

Problems:

- Leads to dangling pointers (it was referring to data that no longer exists / was referring to data that was present but not present anymore.)

Solution:

- Use Batch/Cron Jobs to clean up dangling references

Example:

Table-1: Partition-1

User_Information:

| User_UUID | Name | Email | Address |
|---|---|---|---|
| 123 | DEV | dev@gmail.com | Menlo Park |

PK: User_UUID

Table-2: Partition-2

User_Data:

| User_UUID | Pic_ID | Likes | Comments |
|---|---|---|---|
| 123 | abc | 2000 | 1000 |

PK: Pic_ID
FK: User_UUID

Primary Key:

- Should not be NULL
- Should not have duplicates
- Can be Composite as Well

Purpose:

- Uniquely identify a row in a table

Foreign Key:

- Not a Primary Key for current table
- But is a Primary Key for some other table

#### C) Rebalancing

- There can be many reasons to rebalance our partitioned schema

Original: 1 DB

- Partition: 100 Partitions

Change:

- Partition: 100 → 200
- Partition: 100 → 50

*** Data Load determines the partition. ***

- Rebalancing:

Reasons to Rebalance:

- Too much load on 1 partition (Eg: Instagram User Photos)
- Uneven distribution


**Either we need to add more partitions or reduce partitions:**

- Doing this without downtime is complicated
- If a schema like Directory based partitioning is present, it will make Rebalancing much more difficult.
  - Because it can create a Single Point of Failure.

**Solution for Rebalancing : Consistent Hashing**
