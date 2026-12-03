# Database Indexing

DB indexing allows us to cut down the number of records or rows that need to be searched or queried when a query is executed.

Alternatively, indexing in a database optimizes lookup time in a database or table.

> Reducing the number of operations required to obtain a particular value.

## Example

Consider a table with approximately 100 million records:

| ID | Name | Email | Phone | Address |
|---|---|---|---|---|
| 100 million records | | | | |

```sql
SELECT *
FROM Table
WHERE Name = 'Dev';
```

### Behind the Scenes

Every single row or record is checked to determine whether `Name == 'Dev'`:

- The whole table is scanned using a sequential search.
- This is a **full table scan** across 100 million records.

> An index is a data structure that stores the values for certain specific column or columns of a table and helps us avoid a full table scan.

## Indexing in a Book

### 1. Original Book

- Pages: 1000 records
- No chapters
- Full table scan: 1000 pages
- Sample size: 1000
- Lookup size: 1000 pages

### 2. Indexing on Chapters — Primary Indexing

- Pages: 1000 records

| Chapter | Page Range |
|---|---|
| Chapter 1 | 1–50 |
| Chapter 2 | 51–100 |

You need to look up Chapter 2:

- Sample size becomes 51–100 pages: 50 pages
- Lookup size: 50 pages

### 3. Indexing on Sub-Chapters — Secondary Indexing

| Chapter | Sub-Chapter | Page Range |
|---|---|---|
| Chapter 1 | Sub-Chapter 1.1 | 1–10 |
| Chapter 1 | Sub-Chapter 1.2 | 11–20 |
| Chapter 2 | Sub-Chapter 2.1 | 51–60 |
| Chapter 2 | Sub-Chapter 2.2 | 61–70 |

- Lookup size: 10 pages
- Sample size becomes 1–10 pages: 10 pages

The goal of creating an index is:

> To make it faster to search through the table and find the rows we want.

## Creating an Index

### 1. On a Single Column

```sql
CREATE INDEX index_name ON TABLE (COL_NAME);
```

### 2. On Multiple Columns

```sql
CREATE INDEX index_name ON TABLE (COL_NAME1, COL_NAME2);
```

An index should be created on a table if the data in the indexed column or columns is frequently fetched, because indexing also has disadvantages.

## How Indexing Works Internally

Consider a `BOOKS` table:

| Writer | Title | Date |
|---|---|---|
| JK Rowling | Harry Potter | 2007 |
| JK Rowling | Harry Potter | 2008 |
| JK Rowling | Harry Potter | 2009 |
| JK Rowling | Harry Potter | 2010 |
| JK Rowling | Harry Potter | 2007 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| JK Rowling | Harry Potter | 2012 |

### Query

```sql
SELECT *
FROM BOOKS
WHERE Writer = 'JK Rowling';
```

- Lookup size: 11 records
- This causes a full table scan.

### Create an Index

```sql
CREATE INDEX writer_index ON BOOKS (Writer);
```

| Search Key | Pointer |
|---|---|
| JK Rowling | [1, 2, 3, 4, 5, 11] |
| GRR Martin | [6, 7, 8, 9, 10] |

- Lookup size: 6

## How Indexes Decrease Write Performance

An index can be used to speed up data retrieval (read performance), but the index itself can be very large and may slow down write operations:

- Insertion
- Update
- Deletion

While adding rows or making updates to existing rows:

- We must update both the database and the index.
- For a new data entry, the index pointer needs to be re-evaluated through re-indexing.

| Search Key | Pointer |
|---|---|
| JK Rowling | [1, 2, 3, 4, 5, 11, 12, 13] |
| GRR Martin | [6, 7, 8, 9, 10] |

This decreases write performance.

This performance degradation applies to all write operations:

- Insertion
- Update
- Deletion

For this reason, adding unnecessary indexes on tables should be avoided.

### When to Use Indexes Heavily

- Read-heavy applications

### When Not to Use Indexes Heavily

- Write-heavy applications

## Example: Updating an Index After an Insert

Consider this index:

```sql
CREATE INDEX writer_index ON BOOKS (Writer);
```

| Search Key | Pointer |
|---|---|
| JK Rowling | [1, 2, 3, 4, 5, 11] |
| GRR Martin | [6, 7, 8, 9, 10] |

The following tasks are required after adding a new row:

1. Insert the row into the `BOOKS` table:

```sql
INSERT INTO BOOKS VALUES (...);
```

2. Update `writer_index` with the new value.

The original table contains:

| Writer | Title | Date |
|---|---|---|
| JK Rowling | Harry Potter | 2007 |
| JK Rowling | Harry Potter | 2008 |
| JK Rowling | Harry Potter | 2009 |
| JK Rowling | Harry Potter | 2010 |
| JK Rowling | Harry Potter | 2007 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| GRR Martin | Game of Thrones | 2010 |
| JK Rowling | Harry Potter | 2012 |

The new record is:

| Writer | Title | Date |
|---|---|---|
| JK Rowling | Harry Potter | 2015 |

After indexing on the `Writer` column, the updated index is:

| Search Key | Pointer |
|---|---|
| JK Rowling | [1, 2, 3, 4, 5, 11, 12] |
| GRR Martin | [6, 7, 8, 9, 10] |

# Data Structures Used for Indexing

Different databases use different data structures to implement indexing.

## 1. B+ Trees

- Used in SQL-based databases
- Efficient for quick lookup, deletion, and insertion
- Data is stored in sorted order
- All operations: $O(\log N)$

## 2. Hash Tables

Indices that use hash tables are called hash indexes.

In a hash index:

| Key | Value |
|---|---|
| Column value | Pointer to the rows |

- Best-case complexity: $O(1)$
- Worst-case complexity: $O(\log N)$
- Data is not sorted and may be inefficient for certain types of queries involving sorted data

### Example

Contest results can use rank in sorted order.

## 3. R-Tree

- Used by spatial databases to store locations
- Suitable for longitudes and latitudes

Queries like:

> "Cafes near me"

This requires finding a cafe within 5 miles.

## 4. Bitmap Index

Bitmap indexes work well for columns that have Boolean values.

### Example

| Account ID | Is Active |
|---|---|
| 123 | true |
| 456 | false |

The `Is_Active` column can use a bitmap index.


