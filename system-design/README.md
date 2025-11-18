# System Design for Senior/Staff Engineers

## Overview

System design interviews evaluate your ability to:
- Design large-scale distributed systems
- Make architectural trade-offs
- Think about scalability, reliability, and performance
- Consider real-world constraints (cost, time, team)

At senior/staff levels, you're expected to:
- **Drive the conversation** - Ask clarifying questions, don't wait to be told
- **Consider trade-offs** - No perfect solution, only context-appropriate ones
- **Think broadly** - Consider monitoring, deployment, costs, team, not just architecture
- **Be pragmatic** - Start simple, iterate, not over-engineer

## What's Different at Senior/Staff Levels

### Mid-Level Expectations
- Know common patterns (load balancer, cache, database)
- Can design basic systems
- Understand scalability concepts

### Senior/Staff Expectations
- **Deep expertise** in specific areas (databases, caching, messaging)
- **Production experience** - War stories from real systems
- **Operational concerns** - Monitoring, deployment, disaster recovery
- **Cost awareness** - Can estimate and optimize costs
- **Team considerations** - How will team build and maintain this?
- **Evolution** - How does system grow from v1 to v2 to v3?

## Interview Structure (45-60 minutes)

### Phase 1: Requirements (5-10 min)
- Functional requirements - What should the system do?
- Non-functional requirements - Scale, latency, consistency, availability
- Constraints - Timeline, team, budget

### Phase 2: High-Level Design (10-15 min)
- Core components
- Data flow
- API design
- High-level architecture diagram

### Phase 3: Deep Dives (20-30 min)
- Database schema
- Scaling specific components
- Handling failures
- Performance optimization

### Phase 4: Wrap-up (5-10 min)
- Trade-offs summary
- Future improvements
- Monitoring and operations

## Core Concepts

### 1. Scalability

**Vertical Scaling (Scale Up)**
- Add more CPU/RAM to single machine
- Pros: Simple, no code changes
- Cons: Hardware limits, single point of failure
- Use when: Quick fix, simple systems

**Horizontal Scaling (Scale Out)**
- Add more machines
- Pros: No theoretical limit, fault tolerance
- Cons: Complexity, data consistency
- Use when: Need massive scale

### 2. Reliability & Availability

**Availability = Uptime / (Uptime + Downtime)**

| Availability | Downtime per year | Use case |
|-------------|-------------------|-----------|
| 99% | 3.65 days | Internal tools |
| 99.9% | 8.76 hours | Most web apps |
| 99.99% | 52.56 minutes | E-commerce |
| 99.999% | 5.26 minutes | Financial systems |

**Reliability Techniques:**
- Redundancy (multiple instances)
- Failover (automatic recovery)
- Health checks and monitoring
- Circuit breakers
- Graceful degradation

### 3. CAP Theorem

You can only have 2 of 3:
- **C**onsistency - All nodes see same data
- **A**vailability - Every request gets response
- **P**artition Tolerance - System works despite network issues

**In practice:**
- CP systems: Traditional databases (Postgres, MySQL)
- AP systems: Cassandra, DynamoDB
- Network partitions will happen, so choose C or A

### 4. Consistency Patterns

**Strong Consistency**
- All reads see latest write
- Example: Bank account balance
- Implementation: Synchronous replication

**Eventual Consistency**
- Reads may see stale data, but eventually consistent
- Example: Social media feed
- Implementation: Async replication

**Causal Consistency**
- Related operations seen in order
- Example: Chat messages (see question before answer)

### 5. Caching

**Cache Strategies:**

**Write-Through**
- Write to cache and database simultaneously
- Pros: Data consistency, cache never stale
- Cons: Higher write latency
- Use: When consistency is critical

**Write-Back (Write-Behind)**
- Write to cache first, async write to database
- Pros: Low latency writes
- Cons: Risk of data loss
- Use: When write performance critical

**Write-Around**
- Write to database, bypass cache
- Pros: Avoids cache pollution
- Cons: Cache miss on subsequent reads
- Use: When writes rarely re-read

**Read Strategies:**

**Cache-Aside (Lazy Loading)**
```
1. Check cache
2. If miss, read from database
3. Write to cache
4. Return data
```

**Read-Through**
```
1. Check cache
2. Cache handles database read if miss
3. Return data
```

**Eviction Policies:**
- LRU (Least Recently Used) - Most common
- LFU (Least Frequently Used) - For popular content
- FIFO (First In First Out) - Simple
- TTL (Time To Live) - Time-based expiration

### 6. Database Patterns

**Replication**

**Master-Slave**
- One master (writes), multiple slaves (reads)
- Pros: Read scalability, simple
- Cons: Single point of failure for writes

**Master-Master**
- Multiple masters (writes and reads)
- Pros: No single point of failure, write scalability
- Cons: Conflict resolution complexity

**Partitioning/Sharding**

**Horizontal Partitioning (Sharding)**
- Split data across multiple databases by key
- Example: Users 1-1M on shard1, 1M-2M on shard2

**Vertical Partitioning**
- Split tables/columns across databases
- Example: User profile on DB1, user posts on DB2

**Sharding Strategies:**
- Hash-based: shard = hash(key) % num_shards
- Range-based: shard by ID ranges
- Geography-based: shard by location

### 7. Message Queues

**Use Cases:**
- Async processing
- Decoupling services
- Load leveling
- Event-driven architecture

**Patterns:**

**Point-to-Point**
- One producer, one consumer
- Message consumed once
- Example: Order processing

**Pub/Sub**
- One producer, multiple consumers
- Message consumed by all subscribers
- Example: Event notifications

**Common Technologies:**
- RabbitMQ - Traditional message broker
- Kafka - Distributed event streaming
- SQS - Managed queue (AWS)
- Redis Streams - Lightweight

### 8. Load Balancing

**Algorithms:**
- Round Robin - Distribute equally
- Least Connections - Send to least busy
- Weighted - Based on server capacity
- IP Hash - Same client → same server (sticky sessions)

**Layers:**
- L4 (Transport) - TCP/UDP level, fast
- L7 (Application) - HTTP level, content-based routing

**Examples:**
- NGINX, HAProxy - Software
- AWS ALB/NLB - Managed
- DNS-based - Geographic distribution

### 9. CDN (Content Delivery Network)

**Use Cases:**
- Static content (images, CSS, JS)
- Video streaming
- Geographic distribution

**Benefits:**
- Reduced latency (closer to users)
- Reduced server load
- DDoS protection

**Push vs Pull:**
- Push CDN - Upload content to CDN
- Pull CDN - CDN fetches on demand

### 10. Monitoring & Observability

**Metrics:**
- System: CPU, memory, disk, network
- Application: Request rate, error rate, latency
- Business: Revenue, signups, conversions

**The Three Pillars:**

**Logs**
- Individual events
- Tools: ELK Stack, Splunk, CloudWatch

**Metrics**
- Aggregated measurements over time
- Tools: Prometheus, Grafana, Datadog

**Traces**
- Request path through distributed system
- Tools: Jaeger, Zipkin, AWS X-Ray

**Key Metrics (SRE):**
- Latency (p50, p95, p99)
- Traffic (requests per second)
- Errors (error rate %)
- Saturation (resource utilization %)

## Common Building Blocks

### API Gateway
- Single entry point for clients
- Authentication, rate limiting, routing
- Examples: Kong, AWS API Gateway

### Service Mesh
- Service-to-service communication
- Load balancing, retries, circuit breaking
- Examples: Istio, Linkerd

### Object Storage
- Store large files (images, videos)
- Examples: S3, Google Cloud Storage

### Search Engine
- Full-text search
- Examples: Elasticsearch, Solr, Algolia

### Time-Series Database
- Store metrics, logs over time
- Examples: InfluxDB, Prometheus, TimescaleDB

## Design Approach (Step-by-Step)

### 1. Clarify Requirements (5-10 min)

**Ask questions:**
- What features exactly? (functional requirements)
- How many users? (scale)
- What's the read/write ratio?
- What's the latency requirement?
- What's the consistency requirement?
- Any specific constraints? (cost, time, team)

**Example:**
```
Interviewer: Design Twitter

You: Let me clarify requirements...
- Features: Post tweets, follow users, view feed?
- Scale: How many users? Daily active users?
- Read/write ratio: More reads or writes?
- Latency: Feed load time requirement?
- Consistency: Is eventual consistency okay for feed?
```

### 2. Estimate Scale (Back-of-envelope)

**Example:**
```
Users: 100M total, 10M DAU
Tweets: 5K tweets/sec average, 10K peak
Reads: 100K reads/sec (20:1 read/write ratio)
Storage:
  - 280 chars/tweet * 5K tweets/sec = 1.4MB/sec
  - 1.4MB/sec * 86400 sec/day = 120GB/day
  - 120GB/day * 365 days = 44TB/year
```

**Important Metrics:**
- Requests per second (average and peak)
- Storage per day/month/year
- Bandwidth (network I/O)
- Memory for cache

### 3. High-Level Design

**Start simple:**
- Client
- Load Balancer
- Application Servers
- Database
- Cache

**Draw box diagram showing data flow**

### 4. Database Design

**Choose database type:**
- SQL: Structured data, ACID, complex queries
- NoSQL Document: Flexible schema (MongoDB)
- NoSQL Wide-Column: High write throughput (Cassandra)
- NoSQL Key-Value: Simple, fast (Redis, DynamoDB)

**Design schema:**
- Tables/collections
- Relationships
- Indexes

### 5. Scale Individual Components

**Application Servers:**
- Horizontal scaling (add more servers)
- Stateless design
- Load balancer

**Database:**
- Read replicas for reads
- Sharding for writes
- Caching layer

**File Storage:**
- Object storage (S3)
- CDN for distribution

### 6. Handle Bottlenecks

**Common bottlenecks:**
- Database writes → Sharding, write-through cache
- Database reads → Read replicas, caching
- Network → CDN, compression
- Single point of failure → Redundancy, replication

### 7. Discuss Trade-offs

**Always mention:**
- What you optimized for (and what you sacrificed)
- Alternative approaches
- Future improvements

## Common System Design Questions

### Easy/Medium
1. URL Shortener (TinyURL)
2. Pastebin
3. Rate Limiter
4. Autocomplete/Typeahead
5. Web Crawler

### Medium
6. Instagram/Twitter Feed
7. Netflix/YouTube (Video Streaming)
8. Uber/Lyft (Ride Sharing)
9. WhatsApp/Messenger (Chat)
10. Dropbox/Google Drive (File Storage)

### Hard
11. Facebook/Twitter (Full Social Network)
12. Amazon/E-commerce Platform
13. Google Search
14. Distributed Cache
15. Distributed Message Queue

## Key Principles

1. **Start Simple, Then Iterate**
   - Don't jump to complex solution
   - Build v1, identify bottlenecks, scale

2. **No Perfect Solution**
   - Every design has trade-offs
   - Best solution depends on requirements

3. **Think Like a Startup**
   - v1: Get it working (monolith is fine)
   - v2: Scale bottlenecks (add cache, replicas)
   - v3: Microservices if needed

4. **Consider Operations**
   - How to deploy?
   - How to monitor?
   - How to debug issues?
   - How to handle failures?

5. **Cost Awareness**
   - Infrastructure costs
   - Development time costs
   - Maintenance costs

## Resources

- [Fundamentals](fundamentals/) - Deep dives on core concepts
- [Examples](examples/) - Detailed design examples
- Books: "Designing Data-Intensive Applications" by Martin Kleppmann
- YouTube: System Design Interview channel

## Next Steps

1. Study [fundamentals](fundamentals/) thoroughly
2. Practice with [example problems](examples/)
3. Read about real-world architectures (Netflix, Uber tech blogs)
4. Practice drawing diagrams (Excalidraw, draw.io)
5. Mock interviews with peers

Remember: **System design is about communication and trade-offs, not perfect solutions.**
