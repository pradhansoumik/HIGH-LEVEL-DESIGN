# Designing a URL Shortening Service Like TinyURL

## Service Overview

A URL shortening service converts a long URL into a short URL containing approximately 6–8 characters.

```text
Long URL ----> Application ----> Short URL
Browser ----> Short URL ----> Long URL
```

### Similar Services

- `bit.ly`
- `goo.gl`
- `qlink.me`
- `tinyurl`

### Example

```text
Long URL:
https://www.example.com/a/very/long/path

Short URL:
https://tinyurl.com/abcdef12
```

## 1. Why Do We Need URL Shortening?

- Short URLs are easier to use and reduce typing mistakes.
- Short URLs are useful when character limits exist, such as older Twitter limits of 140 characters.
- Short URLs help with affiliate marketing, audience tracking, and campaign performance analysis.
- Short URLs can help hide sensitive or lengthy URL details.

### Tracking Example

| Metric | Count |
|---|---:|
| Link shared | 1,000 |
| Viewed | 500 |
| Clicked | 100 |

### URL Mapping Considerations

- **1 short URL → 1 or more long URLs:** Incorrect for normal redirection because it creates conflicting redirects.
- **1 long URL → multiple short URLs:** Possible and useful for different users or campaigns.

## 2. Requirements Clarification

### Functional Requirements

- Given a long URL, users should be able to convert it into a unique short URL.
- When the short URL is accessed, the system should redirect the user to the original long URL.
- Each link should have a default expiration time.
- **Default expiration period:** 5 years.

### Non-Functional Requirements

- The system should be **highly available** because URL redirections cannot occur if the system is down.
- URL redirection should occur in real time with minimum latency.

### Additional or Extended Requirements

- Users should be able to choose a custom URL.
- Users should be able to specify an expiration time.
- The system should provide analytics:
  - Redirects
  - Clicks
  - Views
  - CTR (Click-Through Rate)
  - Audience information
- Third-party integration should be possible through REST APIs.

## 3. Capacity Estimation

### Read-Heavy or Write-Heavy?

The system is **read-heavy**:

- There are significantly more redirection requests than URL-shortening requests.
- **Read/write ratio:** `100:1`

#### Read-Heavy Examples

- Blogging websites
- Twitter
- YouTube

#### Write-Heavy Examples

- Chat communication systems such as WhatsApp

## 3.1. Traffic Estimates

### Assumption

- Number of write requests per month: **500 million**

With a read/write ratio of `100:1`:

| Request Type | Monthly Requests |
|---|---:|
| Write requests | 500 million |
| Read requests | 500 million × 100 = 50 billion |

## 3.2. Queries Per Second

### Write Requests

```text
500 million URLs per month
= 500 million / (30 days × 24 hours × 3600 seconds)
≈ 200 URL shortenings per second
```

### Read Requests

```text
Read/write ratio = 100:1
≈ 100 × 200
≈ 20,000 redirection requests per second
```

## 3.3. Storage Estimates

### Assumptions

- A URL is stored for 5 years before expiration.
- 500 million URLs are created per month.

```text
Total URLs in 5 years
= 500 million × 12 months × 5 years
= 30 billion URLs
```

For an example 8-character short URL:

```text
https://tinyurl.com/abcdef12

Size for 8 characters: 16 bytes
```

Additional fields include:

- `user_uuid`
- Location
- Creation time
- Expiration time
- Metadata

### Estimated Size per URL

```text
1 URL record ≈ 500 bytes
```

### Total Storage

```text
30 billion URLs × 500 bytes
= 15 TB
```

## 3.4. Cache Memory Estimates

```text
20,000 read requests per second
× 3600 seconds × 24 hours
≈ 1.7 billion read requests per day
```

Using the 80/20 rule:

- 80% of traffic comes from 20% of the data.
- Cache 20% of frequently requested URLs.

```text
0.2 × 1.7 billion × 500 bytes
≈ 170 GB of cache memory
```

A server with 512 GB or 1 TB memory may be sufficient for this cache estimate.

## 4. Database Schema

### Observations

1. The system needs to store billions of records.
2. Each stored object is relatively small, approximately 500 bytes.
3. The URL records do not require many relationships, except for identifying which user created each URL.
4. The service is read-heavy.

### URL Table

| Column | Type | Description |
|---|---|---|
| `hash` / `short_url` | VARCHAR | Primary key |
| `original_url` | VARCHAR | Full destination URL |
| `creation_time` | TIMESTAMP | URL creation time |
| `expiration_time` | TIMESTAMP | URL expiration time |
| `user_uuid` | FOREIGN KEY | URL creator |

### User Table

| Column | Type | Description |
|---|---|---|
| `user_uuid` | INTEGER | Primary key |
| `name` | VARCHAR | User name |
| `email` | VARCHAR | User email |

## 5. Choice of Database

The system stores billions of records, and the URL records do not need complex relationships.

Therefore, a **NoSQL database** is a suitable choice.

### Possible Databases

- MongoDB
- Amazon S3
- Other scalable document or key-value stores

## 6. Short URL Generation Algorithm

The major design problem is how to generate a short and unique URL.

Short URL length: `6–8 characters`

## 6.1. Encoding or Hashing the Actual URL

A unique hash can be computed for the original URL and encoded for display.

### Possible Algorithms

- MD5
- SHA-256
- SHA-512
- Base64

### Character Set

- Lowercase letters: 26
- Uppercase letters: 26
- Digits: 10

```text
Total alphanumeric characters = 62
```

### Available Combinations

```text
6-character key: 62^6 ≈ 60 billion strings
8-character key: 62^8 ≈ 260 trillion strings
```

For storing 30 billion URLs over 5 years, a 6-character key is sufficient.

## 6.2. Collision and Duplicate URL Issues

### Same URL from Multiple Users

Hashing the same URL produces the same hash:

```text
SHA-256(google.com) from User-A → xyzabc
SHA-256(google.com) from User-B → xyzabc
```

If every URL must be unique per user, the hash must include additional information.

### Workarounds

#### Option 1: Include the User Identifier

- Logged-in user: use `user_uuid`.
- Logged-out user: use an XSRF token or another generated identifier.

#### Option 2: Append a Counter or Sequence Number

```text
google.com → https://tinyurl.com/abcda1
google.com → https://tinyurl.com/abcda2
google.com → https://tinyurl.com/abcda3
google.com → https://tinyurl.com/abcda4
```

For very large numbers of shortenings, the sequence number may become very large and therefore less optimal.

## 6.3. Encoding at Runtime

Encoding or hashing the URL while processing the request introduces extra latency:

```text
System → Long URL → Hashing/Encoding → Short URL
```

The short key is generated on the fly, so both encoding time and collision handling occur in the request path.

![URL Shortening Request Flow](images/URL-Shortening-HLD-1.jpg)

## 6.4. Key Generation Service

To avoid runtime key generation and duplicate handling, keys can be generated offline.

### Solution

- Use a **Key Generation Service (KGS)**.
- KGS generates random 6-character keys beforehand.
- Generated keys are stored in a separate database called `Key-DB`.
- When a user shortens a URL, the application takes an unused key from `Key-DB`.

![KGS-Based URL Shortening Architecture](images/URL-Shortening-HLD-2.jpg)

### Advantages

- The short key is not generated in the request path.
- KGS keys can be made extremely fast to retrieve.
- Duplicate keys can be avoided before use.
- No collision is expected when unique keys are inserted by KGS.
- KGS ensures that all keys stored in `Key-DB` are unique.

## 6.5. Concurrency in Key-DB

After a key is used, it must be marked as unavailable so that it is not reused.

```text
Key-DB:

key-1 <------ Server-1, Server-2 concurrently request key-1
key-2
key-3
...
key-N
```

### Possible Solutions

#### 1. Assign a Range of Keys to Each Server

```text
Key-1 to 1 million: Server-1
Key-1 million to 2 million: Server-2
```

#### 2. Synchronize the KGS

- Servers request keys through the KGS.
- As soon as a key is used, the KGS marks it unavailable.
- Use a flag such as `isAlreadyUsed`:

```text
isAlreadyUsed = true
isAlreadyUsed = false
```

#### 3. Use Row-Level Locks

- Use synchronized blocks or database locks when assigning a key.
- While a server updates a key row, another server should not assign the same row.
- Process assignments using a first-come, first-served approach.

## 6.6. Size of Key-DB

```text
6 characters per key × 60 billion unique keys
≈ 400 GB
```

## 6.7. KGS as a Single Point of Failure

The KGS can be a single point of failure.

### Solution

- Create replicas or standby/secondary KGS instances.
- If the primary KGS fails, a standby instance takes over key generation and assignment.

## 6.8. Key Lookup

The application looks up the short URL in the database:

```text
https://www.google.com ----> https://tinyurl.com/76376736
https://tinyurl.com/76376736 ----> https://www.google.com
```

If the key exists in the database, the system returns the stored long URL.

## 7. Data Partitioning and Replication

To scale the database, URL records must be partitioned so that billions of URLs can be stored.

## 7.1. Range-Based Partitioning

Short URLs contain 6–8 characters. URLs can be partitioned based on the first character of the short URL.

```text
a-z: 26 characters
A-Z: 26 characters
0-9: 10 characters

Total: 62 partitions
```

Examples:

- URLs beginning with `a` → Partition 1
- URLs beginning with `b` → Partition 2

### Problem

Range-based partitioning can produce unbalanced partitions.

Example:

- Partition 1 has many URLs beginning with `a` → high load.
- Partition 2 has fewer URLs beginning with `b` → low load.

## 7.2. Hash-Based Partitioning

The system takes the hash of the object being stored and determines the partition from the hash.

For this use case:

```text
Short URL → Hash(short URL) → Partition Key
Partition Key → Partition Number
```

### Example

```text
partition = hash(shortURL) % 256
```

Hash values can range from `0` to `255`, producing 256 partitions. A round-robin approach can distribute requests among them.

```text
Request 1 → Short URL → Database Partition 1
Request 2 → Short URL → Database Partition 2
...
```

### Partition Replication

Each partition should be replicated to avoid a partition being a single point of failure.

## 8. Caching

Caching design decisions include:

- Which cache to use
- Cache size
- Cache eviction policy
- Cache invalidation and cache-miss handling

## 8.1. Which Cache?

Cache URLs that are frequently used.

### Examples

- Redis
- Memcache
- Hazelcast

Before accessing database storage, the application server should check the cache.

![URL Redirection and Cache Flow](images/URL-Shortening-HLD-3.jpg)

## 8.2. Cache Size

```text
20,000 read requests per second × 3600 × 24
≈ 1.7 billion read requests per day
```

Following the 80/20 rule:

```text
0.2 × 1.7 billion × 500 bytes
≈ 170 GB
```

A server with 512 GB or 1 TB memory may be sufficient for caching.

## 8.3. Cache Eviction Policy

LRU is a good solution:

- Discard the least recently used URL first.
- Store the newly requested URL.

### Example

| Link | Frequency | Last Used | Possible Policy |
|---|---:|---|---|
| `link-1` | 5 times | 24 hours ago | LFU |
| `link-2` | 10 times | 1 year ago | LRU |

## 8.4. Cache Replicas and Cache Misses

If a request is a cache miss:

1. The application retrieves the URL from the database.
2. The application updates the cache.
3. The new entry is passed to all cache replicas.
4. Each cache replica adds the retrieved entry to its local cache.

## 9. Load Balancing

Load balancers can be placed:

1. **Between clients and application servers** - common.
2. **Between application servers and database servers** - common.
3. **Between application servers and cache servers** - rare and mainly for large systems.

## 9.1. Round-Robin Load Balancing

### Advantages

- Load is distributed equally among servers.
- If one server is unavailable, the load balancer sends requests to the next available server.

### Limitation

Round robin does not consider:

- Server load
- Server health
- Response time

### Example

```text
10 requests to Server-1: 10 seconds response time
10 requests to Server-2: 15 seconds response time

Request 21:
Ideally → Server-1
Round robin → does not guarantee Server-1
```

### Better Solution

Use smart or predictive load balancing:

- Periodically query server health and load.
- Route requests based on response time and available capacity.

Examples of load-balancing solutions:

- HAProxy
- NGINX
- AWS Elastic Load Balancer

## 10. Purging and Database Cleanup

Short URL entries do not need to exist forever.

The system should avoid aggressively checking all database entries every day because this adds load to the database server.

Instead, use a lightweight cleanup service and lazy cleanup.

## 10.1. Accessing an Expired Link

After a link expires:

```text
tinyurl/abc expires after 5 years
```

The system can:

1. Delete the short URL key.
2. Mark the short URL key as available for reuse.
3. Return an `URL expired` response to the client.

## 10.2. Periodic Cleanup

A cleanup service can periodically remove expired short URLs from:

- Main database
- Cache

Recommended conditions:

- The service should be lightweight and resource-efficient.
- It should run during non-peak hours.

Monitoring tools include:

- Grafana
- Kibana
- Dynatrace
- AWS Metrics

## 10.3. Cleanup Steps

1. Delete the short URL from the main database.
2. Delete the short URL from the cache.
3. Mark the short URL as available in `Key-DB`.
4. Reuse the key for a future URL if required.

## 11. Analytics and Telemetry

The system can collect metrics for URL redirection events:

- Country of visitors
- CTR
- Date and time
- Number of views

### Analytics Architecture

Use event-driven architecture:

1. Generate a Kafka event every time a URL redirection occurs.
2. Place the event in an event queue for analytics.
3. Process events using Apache Spark and Hadoop queries.

## 12. Security and Permissions

## 12.1. Custom Short URLs

Custom short URLs may be supported, for example:

```text
premium feature required
```

To support this, the system can check:

```text
isPremiumMember == true
```

## 12.2. Private URLs

Users may create private shortened URLs for selected users only.

### Solution

Store URL permissions in the database along with the URL:

| Permission | Behavior |
|---|---|
| Public | Accessible to all users |
| Private | Accessible only to approved users |

For private URLs:

- Whitelist specific email addresses or phone numbers.
- Enforce the whitelist before redirecting.

## Detailed Component Architecture

![Detailed Component Design for URL Shortening](images/URL-Shortening-HLD-4.jpg)

The detailed architecture includes:

- Clients
- Load balancers
- Application servers
- Key Generation Service
- Primary `Key-DB` and standby `Key-DB`
- Database servers
- Cache servers
- Cleanup service