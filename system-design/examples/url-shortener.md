# Design a URL Shortener (TinyURL)

## Problem Statement

Design a URL shortening service like TinyURL or bit.ly that:
- Converts long URLs to short URLs
- Redirects short URLs to original long URLs
- Provides basic analytics (optional)

## Step 1: Clarify Requirements (5 min)

### Functional Requirements
1. **URL Shortening**: Given a long URL, generate a unique short URL
2. **URL Redirection**: Given a short URL, redirect to original long URL
3. **Custom URLs**: Users can optionally provide custom short URLs
4. **Expiration**: URLs can expire after certain time (optional)
5. **Analytics**: Track click counts (optional for v1)

### Non-Functional Requirements
1. **Scale**: 100M URLs generated per month
2. **Availability**: 99.9% uptime (8.76 hours downtime/year)
3. **Latency**: Redirection <100ms p99
4. **Consistency**: Eventual consistency acceptable
5. **Duration**: URLs should last 10 years

### Constraints
- Short URL should be as short as possible
- No duplicate short URLs
- System should handle peak traffic (10x average)

## Step 2: Back-of-Envelope Estimation

### Traffic Estimates
```
Write (URL creation):
- 100M URLs/month
- 100M / (30 days * 24 hours * 3600 sec) ≈ 40 URLs/sec average
- Peak: 400 URLs/sec (10x)

Read (URL redirection):
- Read:Write ratio typically 100:1
- 40 * 100 = 4,000 redirects/sec average
- Peak: 40,000 redirects/sec
```

### Storage Estimates
```
Number of URLs:
- 100M URLs/month * 12 months * 10 years = 12B URLs

Storage per URL:
- Original URL: 500 bytes (average)
- Short URL: 7 bytes
- Created timestamp: 8 bytes
- Expiration: 8 bytes
- User ID: 8 bytes
- Total: ~530 bytes

Total Storage:
- 12B URLs * 530 bytes ≈ 6.4 TB

With replication (3x) and overhead: ~20 TB
```

### Bandwidth Estimates
```
Writes:
- 400 URLs/sec * 500 bytes = 200 KB/sec = 1.6 Mbps

Reads:
- 40,000 redirects/sec * 7 bytes (short URL) = 280 KB/sec = 2.24 Mbps
- Response headers + redirect: ~500 bytes
- 40,000 * 500 bytes = 20 MB/sec = 160 Mbps
```

### Memory (Cache) Estimates
```
80-20 rule: 20% of URLs generate 80% of traffic

Cache 20% of daily reads:
- 4,000 redirects/sec * 86,400 sec/day = 346M redirects/day
- 20% = 69M redirects
- With short URL (7 bytes) + long URL (500 bytes) = ~507 bytes
- 69M * 507 bytes ≈ 35 GB

Round up to 50 GB for safety
```

## Step 3: API Design

### Create Short URL
```
POST /api/v1/urls
Request:
{
  "long_url": "https://example.com/very/long/path",
  "custom_alias": "mycustom" (optional),
  "expiration_date": "2025-12-31" (optional)
}

Response:
{
  "short_url": "https://tiny.url/abc1234",
  "long_url": "https://example.com/very/long/path",
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": "2025-12-31T23:59:59Z"
}
```

### Redirect
```
GET /{short_code}
Response:
HTTP 301 Moved Permanently
Location: https://example.com/very/long/path
```

### Get Analytics (Optional)
```
GET /api/v1/urls/{short_code}/stats
Response:
{
  "short_url": "https://tiny.url/abc1234",
  "long_url": "https://example.com/very/long/path",
  "clicks": 1234,
  "created_at": "2024-01-15T10:30:00Z"
}
```

## Step 4: High-Level Design

```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ▼
┌──────────────┐
│Load Balancer │
└──────┬───────┘
       │
       ▼
┌────────────────────┐
│  Application       │
│  Servers           │
│  (Stateless)       │
└─────┬──────────────┘
      │
      ├─────────────┐
      │             │
      ▼             ▼
┌──────────┐  ┌──────────┐
│  Cache   │  │ Database │
│  (Redis) │  │(Postgres)│
└──────────┘  └──────────┘
```

## Step 5: Database Design

### SQL Schema (PostgreSQL)

```sql
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    long_url TEXT NOT NULL,
    user_id BIGINT,
    created_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP,
    clicks BIGINT DEFAULT 0,
    INDEX idx_short_code (short_code),
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at)
);

CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### NoSQL Schema (DynamoDB)

```
Table: urls
Partition Key: short_code (String)

Attributes:
- short_code: "abc1234"
- long_url: "https://example.com/..."
- user_id: "user123"
- created_at: 1705315800
- expires_at: 1735689599
- clicks: 1234

GSI (Global Secondary Index):
- user_id (for user's URL history)
```

## Step 6: URL Shortening Algorithm

### Approach 1: Hash-based

```python
import hashlib
import base62  # 0-9, a-z, A-Z

def generate_short_code(long_url):
    # Generate hash of URL
    hash_value = hashlib.md5(long_url.encode()).hexdigest()

    # Take first 43 bits (for 7 character base62 string)
    # 62^7 = 3.5 trillion combinations
    numeric = int(hash_value[:10], 16)

    # Convert to base62
    short_code = base62.encode(numeric)[:7]

    return short_code
```

**Pros:**
- Fast
- Deterministic (same URL → same short code)

**Cons:**
- Hash collisions (need to handle)
- Can't guarantee uniqueness without checking DB

### Approach 2: Counter-based (Recommended)

```python
# Use distributed counter (Redis or database sequence)

def generate_short_code(counter):
    """
    counter: unique incrementing ID
    Returns: 7-character base62 string
    """
    ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    base = len(ALPHABET)  # 62

    if counter == 0:
        return ALPHABET[0]

    result = []
    while counter:
        result.append(ALPHABET[counter % base])
        counter //= base

    return ''.join(reversed(result)).rjust(7, '0')

# Example:
# counter = 0 → "0000000"
# counter = 1 → "0000001"
# counter = 62 → "0000010"
# counter = 3521614606207 → "ZZZZZZY"
```

**Implementation with Redis:**

```python
def create_short_url(long_url):
    # Get next ID from Redis
    counter = redis.incr("url_counter")

    # Generate short code
    short_code = generate_short_code(counter)

    # Store in database
    db.execute("""
        INSERT INTO urls (short_code, long_url, created_at)
        VALUES (%s, %s, NOW())
    """, (short_code, long_url))

    # Cache for quick lookups
    redis.setex(f"url:{short_code}", 3600, long_url)

    return short_code
```

**Pros:**
- Guaranteed uniqueness
- Simple logic
- Predictable

**Cons:**
- Requires distributed counter (single point of contention)
- Sequential IDs may leak business info

### Approach 3: Random Generation with Collision Check

```python
import random
import string

def generate_short_code():
    """Generate random 7-character code"""
    chars = string.ascii_letters + string.digits  # 62 chars
    return ''.join(random.choice(chars) for _ in range(7))

def create_short_url(long_url, max_retries=5):
    for _ in range(max_retries):
        short_code = generate_short_code()

        # Try to insert (short_code is unique constraint)
        try:
            db.execute("""
                INSERT INTO urls (short_code, long_url, created_at)
                VALUES (%s, %s, NOW())
            """, (short_code, long_url))
            return short_code
        except UniqueViolationError:
            continue  # Collision, retry

    raise Exception("Failed to generate unique short code")
```

**Pros:**
- No coordination needed
- Non-sequential (better security)

**Cons:**
- Potential collisions (low probability with 7 chars)
- Multiple DB calls on collision

## Step 7: Detailed Component Design

### URL Creation Flow

```
1. Client sends POST /api/v1/urls with long_url
2. Application server:
   a. Validate long_url
   b. Check if URL already shortened (optional - check cache/DB)
   c. Generate short_code (using counter/random)
   d. Store in database
   e. Store in cache (write-through)
   f. Return short_url to client
```

### URL Redirection Flow

```
1. Client sends GET /{short_code}
2. Application server:
   a. Check cache for short_code
   b. If cache miss, query database
   c. If found:
      - Update click count (async, fire and forget)
      - Cache the mapping
      - Return HTTP 301 redirect
   d. If not found:
      - Return HTTP 404
```

### Caching Strategy

**Cache-Aside Pattern:**

```python
def get_long_url(short_code):
    # Check cache first
    long_url = cache.get(f"url:{short_code}")

    if long_url:
        return long_url

    # Cache miss - query database
    result = db.query(
        "SELECT long_url FROM urls WHERE short_code = %s",
        (short_code,)
    )

    if result:
        long_url = result[0]['long_url']

        # Store in cache with TTL (1 hour)
        cache.setex(f"url:{short_code}", 3600, long_url)

        return long_url

    return None
```

**Cache Eviction:**
- LRU (Least Recently Used)
- TTL (Time To Live): 1 hour default
- Popular URLs stay in cache

## Step 8: Scaling the Design

### Scaling Application Tier

```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ▼
┌──────────────────┐
│  Load Balancer   │
│   (AWS ALB)      │
└────────┬─────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌─────┐   ┌─────┐
│App  │   │App  │  ... (Auto-scaling group)
│Srv 1│   │Srv 2│
└─────┘   └─────┘
```

- Stateless application servers
- Horizontal scaling with auto-scaling
- Load balancer with health checks

### Scaling Database

**Read Scaling:**

```
        ┌───────────┐
        │  Master   │
        │  (Writes) │
        └─────┬─────┘
              │ Replication
        ┌─────┴─────┬─────┐
        ▼           ▼     ▼
    ┌────────┐  ┌────────┐
    │Replica1│  │Replica2│ (Read Replicas)
    └────────┘  └────────┘
```

**Write Scaling (Sharding):**

```python
def get_shard(short_code):
    """Hash-based sharding"""
    num_shards = 8
    shard_id = hash(short_code) % num_shards
    return shard_id

# Route reads/writes to appropriate shard
shard = get_shard(short_code)
db = database_connections[shard]
```

### Scaling Cache

**Redis Cluster:**

```
┌────────────┐  ┌────────────┐
│Redis Node 1│  │Redis Node 2│
│  (Slots    │  │  (Slots    │
│   0-5460)  │  │ 5461-10922)│
└────────────┘  └────────────┘

┌────────────┐
│Redis Node 3│
│  (Slots    │
│10923-16383)│
└────────────┘
```

## Step 9: Handle Edge Cases & Failures

### Custom Short URLs

```python
def create_custom_short_url(long_url, custom_alias):
    # Validate custom alias
    if not is_valid_alias(custom_alias):
        raise ValueError("Invalid alias")

    # Check availability
    if db.exists("SELECT 1 FROM urls WHERE short_code = %s", (custom_alias,)):
        raise ValueError("Alias already taken")

    # Insert
    db.execute("""
        INSERT INTO urls (short_code, long_url, created_at)
        VALUES (%s, %s, NOW())
    """, (custom_alias, long_url))

    return custom_alias
```

### URL Expiration

```python
def get_long_url(short_code):
    result = db.query("""
        SELECT long_url, expires_at
        FROM urls
        WHERE short_code = %s
    """, (short_code,))

    if not result:
        return None

    # Check expiration
    if result['expires_at'] and result['expires_at'] < datetime.now():
        return None  # Expired

    return result['long_url']
```

### Rate Limiting

```python
# Per IP rate limiting using Redis
def check_rate_limit(ip_address):
    key = f"ratelimit:{ip_address}"
    count = redis.incr(key)

    if count == 1:
        redis.expire(key, 3600)  # 1 hour window

    if count > 100:  # 100 requests per hour
        raise RateLimitExceeded()
```

### Database Failure

- Use read replicas for redundancy
- Automatic failover to replica if master fails
- Cache continues serving reads during DB downtime

### Cache Failure

- Application falls back to database
- Graceful degradation (slower but functional)

## Step 10: Monitoring & Operations

### Key Metrics

**Application Metrics:**
- Requests per second (create, redirect)
- Latency (p50, p95, p99)
- Error rate
- Cache hit ratio

**Infrastructure Metrics:**
- CPU, memory, disk utilization
- Database connections
- Cache memory usage
- Network bandwidth

**Business Metrics:**
- URLs created per day
- Active URLs
- Popular domains
- Click-through rates

### Alerting

```
Critical Alerts:
- Error rate > 1%
- p99 latency > 500ms
- Database connection pool > 80%
- Cache hit rate < 80%

Warning Alerts:
- Disk usage > 70%
- Memory usage > 75%
- Unusual traffic patterns
```

## Trade-offs & Alternatives

### SQL vs NoSQL

**Chose SQL (PostgreSQL):**
- ✅ ACID transactions
- ✅ Better for analytics
- ✅ Complex queries
- ❌ Harder to scale writes

**NoSQL (DynamoDB) Alternative:**
- ✅ Easier horizontal scaling
- ✅ Better write performance
- ❌ Limited query capabilities
- ❌ Eventual consistency

### HTTP 301 vs 302

**301 Permanent:**
- Browser caches redirect
- Fewer server hits
- ❌ Can't track analytics accurately

**302 Temporary:**
- Every request hits server
- ✅ Accurate analytics
- ❌ Higher server load

**Recommendation:** Use 302 for analytics, 301 for performance

## Future Enhancements

1. **Analytics Dashboard**
   - Geographic distribution
   - Referrer tracking
   - Time-series data

2. **Custom Domains**
   - Users can use their own domain
   - Example: mybrand.short/link

3. **Link Preview**
   - Show preview before redirect
   - Security check (malware, phishing)

4. **API Rate Tiers**
   - Free: 100 URLs/day
   - Paid: Unlimited with analytics

5. **QR Code Generation**
   - Generate QR code for short URL

## Conclusion

This design handles:
- ✅ 100M URLs/month (40 URLs/sec, 4K redirects/sec)
- ✅ <100ms latency with caching
- ✅ 10 years of storage (20 TB)
- ✅ High availability with replication
- ✅ Scalable with read replicas and sharding

**Key Design Decisions:**
1. Counter-based URL generation for uniqueness
2. Redis cache for fast redirects
3. PostgreSQL with read replicas
4. Stateless app servers for horizontal scaling
5. HTTP 302 for analytics tracking
