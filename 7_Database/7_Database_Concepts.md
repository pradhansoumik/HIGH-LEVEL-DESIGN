# Database Concepts

There are mainly two Types of Databases:

- SQL (Relational DB)
- NoSQL (Non-Relational DB)

## Relational DB

- Structural, have pre-defined schemas
- Tabular form, particular no. of columns.

## Non-Relational DB

- unstructural
- No pre-defined schemas

### Examples

#### 1) Bank Transaction

| Sender_ID | Receiver_ID | UTR | Timestamp | Amount |
|---|---|---|---|---|
| 123 | 456 | A112 | 233939304 | 100 |

All Transactions have EXACTLY Same Structure: SQL DB

#### 2) Multiple Response Type

```json
req-1: {
  "resp": "..."
}

req-2: {
  "resp-1": "...",
  "resp-2": "..."
}
```

All Responses have Different Structure (un-structured responses): NoSQL DB

---

## SQL: to store the structured data

- Relational DB stores data in rows and columns
- Rows: Records, Columns: Fields
- Every Row has the same structure

Examples:

- MySQL
- OracleDB
- MS SQL Server
- Postgres
- SQLite
- Maria DB

---

## NoSQL: to store the un-structured data

### 1) Key-Value Store

Data is stored in an array of key-value pairs.

```json
{
  "req": "resp",
  "req2": ["resp1", "resp2"]
}
```

Examples:

- MongoDB
- Redis
- Voldemort
- Couchbase
- DynamoDB

### 2) Document Database

- Data is stored in documents
- Documents are collected together as collections

Examples:

- MongoDB
- CouchDB

MongoDB Atlas:

- Collections
- Indexed Collections

### 3) Wide-Column Database

- Instead of tables, use columns as containers for rows
- Best Used for LARGE DATA SIZE

Examples:

- Cassandra
- HBase

| Transaction ID: 122 | Sender_ID: 2333 | Receiver_ID: 323344 |

### 4) Graph Database

- Databases where Relationships are the best represented in graphs (Vertices and Edges)
- Data is saved in graph structures with nodes and vertices

Examples:

- Neo4J
- InfiniteGraph

> Refer: Database CheatSheet Image (Sent in WhatsApp - uploaded in our drive)

---

## Horizontal Scaling

- Add more tables/resources
- Partitioning/Sharding across different Servers

## Vertical Scaling

- Add more data into same tables/resources
- Indexing

---

## GeoSpatial

Uber, Doordash, Zomato etc

Use Case:

- Need to find nearest restaurants

Static: Restaurants
Dynamic: Live Location of Zomato Rider

Data Structure: QuadTree
GeoSpatial DB: Store QuadTree

---

## CAP Theorem

CAP Theorem States That:

It is impossible for a "Distributed Software System" to simultaneously provide more than two out of three of the following scenarios:

CAP:

- Consistency (C)
- Availability (A)
- Partition Tolerance (P)

### Consistency

- All Nodes/Instances see the exact same data at the same time
- Consistency (Strong) is achieved by updating all nodes before allowing further reads

### Availability

- Every request gets a response: success/non-success
- Availability is achieved by having your system running up 24*7
- No 5xx Error
- 9 Times: 99.9999999

### Partition Tolerance

- System continues to work despite data loss or partial failures
- A System that is "Partition Tolerant" can sustain any amount of network failure that doesn't result in failure of Entire Network
- Data is sufficiently replicated across combination of Nodes to keep the system up from intermittent changes

Distributed Software System -> Partition Tolerant (By Default)

### Example: Amazon

Cart -> Buy -> Address -> Payment

If Payment Service is not working, (one component is not working), "Adding to Cart" Functionality is still working (another component is still working)

### Example: LinkedIn

- Updating DP, Writing Post, Likes, Comments
- If Updating DP is not working, Writing Post is still working

### DB

- Database Partitioning (DBP) & Replicas (R)

  - DBP-1:
    - Replicas: DBP-1_R1, DBP-1_R2

  - DBP-2:
    - Replicas: DBP-2_R1, DBP-2_R2

---

## Reasoning of CAP Theorem

### Consistency

- All Nodes should see the same set of updates in same order: Strong Consistency

### 2 Scenarios

#### 1) If we have Consistency

Means, all Nodes will be updated first before giving back response.
That means, my nodes will NOT be Available for that time being.

-- 2/3 [2 out of 3]

#### 2) If we have Availability

Means All Nodes will Not have Latest Data.
This will serve Stale Data.

That means, it will NOT be Consistent.

-- 2/3 [2 out of 3]

> Refer - Research Paper:
> - Google Spanner
> - Google Borg -> Kubernetes