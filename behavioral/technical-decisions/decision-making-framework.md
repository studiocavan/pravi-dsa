# Technical Decision Making Framework

## Why Technical Decisions Matter at Senior/Staff Levels

Senior and staff engineers are expected to make **consequential technical decisions** that impact:
- Team velocity for months/years
- System reliability and scalability
- Hiring and retention
- Company cost and revenue

## What Interviewers Evaluate

1. **Process**: Do you have a systematic approach to decisions?
2. **Trade-offs**: Can you articulate pros/cons of different options?
3. **Context**: Do you consider business, team, and timeline context?
4. **Stakeholders**: Do you involve the right people at the right time?
5. **Outcomes**: What happened? What did you learn?

## Common Technical Decision Questions

1. Tell me about a difficult technical decision you made
2. Describe a time you had to choose between two competing technical approaches
3. Tell me about a technology decision that didn't work out as planned
4. How do you approach evaluating new technologies?
5. Describe a time you had to make a decision without complete information
6. Tell me about a time you had to reverse a technical decision

## Decision-Making Framework (TRADE)

### T - Trade-offs
Identify and evaluate trade-offs explicitly

### R - Requirements
Understand requirements: functional, non-functional, constraints

### A - Alternatives
Generate and compare multiple alternatives

### D - Decision
Make decision with clear rationale and criteria

### E - Evaluate
Plan for measurement and re-evaluation

## Classic Technical Decisions

### 1. Microservices vs Monolith

**Context Factors:**
- Team size and organization
- Domain complexity
- Performance requirements
- Deployment frequency needs
- Team expertise

**Example Answer:**

**Situation:**
- E-commerce platform, 30 engineers, 5 teams
- Monolith taking 45 min to build, deploys weekly
- Teams blocking each other on releases
- Database becoming bottleneck

**Task:**
- Evaluate architecture options for next 2 years
- Lead architecture decision as Staff Engineer
- Need to move fast but minimize risk

**Action - Trade-off Analysis:**

| Factor | Monolith | Microservices |
|--------|----------|--------------|
| Development Speed (new features) | Fast (shared code) | Medium (service boundaries) |
| Deployment | Slow (45 min) | Fast (5 min per service) |
| Team Independence | Low (blocking) | High (independent) |
| Operational Complexity | Low (1 deployment) | High (20+ services) |
| Data Consistency | Easy (ACID) | Hard (eventual) |
| Team Expertise | High | Low (need to build) |
| Cost | Low | Medium-High (infrastructure) |

**Action - Decision Process:**

1. **Stakeholder Involvement** (Week 1-2)
   - Tech leads from each team
   - Engineering managers
   - CTO for business context
   - SRE for operational perspective

2. **Prototype** (Week 3-4)
   - Extracted one service (user authentication)
   - Measured operational overhead
   - Identified gaps in tooling/expertise

3. **Written RFC** (Week 5)
   - Documented trade-offs
   - Proposed phased approach
   - Success criteria and rollback plan
   - Got 15+ comments, revised twice

4. **Decision** (Week 6)
   - Chose: Modular monolith → Gradual microservices
   - Phase 1: Extract 3 services over 6 months
   - Phase 2: Evaluate and decide on further extraction

**Decision Criteria:**
- ✅ Must reduce deploy time to <15 min
- ✅ Must enable independent team deployments
- ✅ Cannot increase p99 latency >10%
- ✅ Cannot require >2 new senior hires
- ✅ Must have <5% production incidents

**Result:**
- Phase 1: Extracted auth, payment, notification services
- Deploy time: 45min → 8min (82% improvement)
- Deploy frequency: Weekly → Daily
- Production incidents: 3 minor (within budget)
- Team satisfaction: +40% (survey)
- Cost: +15% infrastructure (acceptable)

**Challenges:**
- Distributed tracing initially missing (added week 8)
- Service discovery learning curve (3 week delay)
- Data consistency bugs (2 incidents, fixed with saga pattern)

**Reflection:**
- Phased approach was correct - would have failed with big bang
- Should have invested in observability earlier
- RFC process created buy-in and surfaced issues early
- Would prototype 2-3 services before committing, not just 1

**What I'd Do Differently:**
- Start with observability (tracing, metrics) before extraction
- Define service boundaries more carefully (had to refactor payments)
- Involve SRE earlier in planning phase

### 2. Build vs Buy

**Decision Framework:**

```
Factors to Consider:
1. Core competency? (Build if yes)
2. Competitive advantage? (Build if yes)
3. Unique requirements? (Build if yes)
4. Timeline constraints? (Buy if tight)
5. Team expertise? (Consider both)
6. Total cost of ownership? (5 year view)
7. Vendor risk? (Lock-in, pricing)
```

**Example: Build vs Buy for Feature Flags**

**Situation:**
- Need feature flag system for gradual rollouts
- 50 engineers, 20+ services
- Previous homegrown solution unmaintained

**Options Evaluated:**
1. LaunchDarkly (Buy - SaaS)
2. Open source (Flagr, Unleash)
3. Build custom

**Trade-off Analysis:**

| Factor | LaunchDarkly | Open Source | Build |
|--------|-------------|-------------|-------|
| Cost | $2K/month | $500/month hosting | 6 eng-months |
| Time to Production | 2 weeks | 6 weeks | 4 months |
| Maintenance | Zero | 1 eng 20% | 1 eng 50% |
| Features | Comprehensive | Good | Custom |
| Control | Low | Medium | High |
| Vendor Risk | Medium | Low | None |

**Decision: LaunchDarkly**
- Not core competency
- Need it fast (2 week deadline for big launch)
- $24K/year << cost of building + maintaining
- Can migrate later if needed (built abstraction layer)

**Result:**
- Deployed in 1.5 weeks
- Used for 20+ feature launches in first 6 months
- Zero maintenance burden
- Paid for itself by enabling faster, safer rollouts

### 3. Database Selection

**Common Scenarios:**
- SQL vs NoSQL
- Postgres vs MySQL
- DynamoDB vs MongoDB vs Cassandra

**Example: Choosing Database for Analytics Service**

**Requirements:**
- Store 1TB events/day
- Query patterns: time-range, aggregations
- Retention: 90 days hot, 1 year cold
- Query latency: <1s for p95
- Write throughput: 100K events/sec

**Options:**
1. PostgreSQL with partitioning
2. Cassandra
3. ClickHouse (columnar)
4. BigQuery (managed)

**Decision: ClickHouse**
- Optimized for analytical queries (100x faster than Postgres)
- Handles write throughput easily
- Open source, self-hosted (control + cost)
- Team has ops expertise

**Trade-off:**
- More operational complexity vs BigQuery
- Less ecosystem vs Postgres
- Acceptable because: team expertise, cost savings ($50K/year)

### 4. Programming Language/Framework Choice

**Example: Choosing Language for New Service**

**Context:**
- Building real-time notification service
- Team: 3 backend engineers (Python background)
- Requirements: <100ms latency, 10K req/sec

**Options:**
1. Python (FastAPI) - team expertise
2. Go - better performance
3. Node.js - good for I/O
4. Java/Kotlin - battle-tested

**Decision Process:**

1. **Prototype** (1 week each)
   - Built simple version in Python, Go, Node
   - Load tested with realistic scenarios

2. **Results:**
   - Python: 200ms p95, 3K req/sec (❌ requirements)
   - Go: 50ms p95, 15K req/sec (✅ requirements)
   - Node: 80ms p95, 12K req/sec (✅ requirements)

3. **Team Factor:**
   - Go: 2 weeks learning curve per engineer
   - Node: 1 week learning curve
   - Python: No learning curve

**Decision: Go**
- Only option that clearly meets performance requirements
- 6 weeks total learning investment acceptable
- Long-term maintainability better than Node (typing)
- Hired Go expert as 4th team member

**Result:**
- Met performance requirements (40ms p95)
- Team productive in Go after 1 month
- Would choose Go again for similar use case

**Reflection:**
- Prototyping was essential - assumptions were wrong
- Performance requirements drove decision, not preferences
- Learning investment paid off

## Common Mistakes in Technical Decision Stories

### 1. No Trade-offs
❌ "We chose Kubernetes because it's the best"
✅ "We chose Kubernetes over Docker Swarm because..."

### 2. Missing Context
❌ "We decided to use microservices"
✅ "Given our 30-person team and need for independent deployments..."

### 3. No Process
❌ "I decided to use React"
✅ "I evaluated React, Vue, and Svelte using criteria X, Y, Z..."

### 4. Ignoring Failure
❌ Only sharing successful decisions
✅ "This decision didn't work out because..."

### 5. No Stakeholders
❌ "I made the decision"
✅ "I collaborated with SRE, product, and team leads..."

### 6. Missing Metrics
❌ "It worked out well"
✅ "Reduced latency by 40% and cost by $30K/year"

## Decision Anti-Patterns to Discuss

### 1. Resume-Driven Development
"I wanted to learn Kubernetes, so I pushed for it even though Docker Swarm would have been sufficient"

**Better approach:**
- Evaluate technology based on requirements, not learning goals
- Find learning opportunities that align with business needs

### 2. Analysis Paralysis
"We spent 6 months evaluating every possible database option"

**Better approach:**
- Set time limit for decision (2-4 weeks)
- Use prototypes to get real data
- Make reversible decisions quickly

### 3. Not Invented Here (NIH)
"We built our own authentication system because we didn't want to depend on external libraries"

**Better approach:**
- Build what's core competency
- Buy/use open source for commodity functionality
- Evaluate total cost of ownership

### 4. Hype-Driven Development
"Everyone's using GraphQL, so we should too"

**Better approach:**
- Understand the problem GraphQL solves
- Evaluate if you have that problem
- Consider simpler solutions (REST)

## Template for Decision Stories

```markdown
## Decision: [Technology/Approach Choice]

**Context:**
- Company size, team size
- Current pain points
- Timeline and constraints
- Business requirements

**Requirements:**
- Functional requirements
- Non-functional (performance, scale, reliability)
- Constraints (budget, timeline, team expertise)

**Options Considered:**
1. Option A
   - Pros:
   - Cons:
2. Option B
   - Pros:
   - Cons:
3. Option C
   - Pros:
   - Cons:

**Evaluation Process:**
- Stakeholders involved
- Prototypes/proofs of concept
- Research conducted
- Decision criteria

**Decision:**
- What you chose
- Why (specific criteria)
- What you gave up (trade-offs)

**Implementation:**
- Rollout plan
- Risk mitigation
- Success metrics

**Results:**
- Quantified outcomes
- Surprises/challenges
- Timeline (planned vs actual)

**Reflection:**
- What worked well
- What didn't
- What you'd do differently
- Lessons applied to future decisions
```

## Advanced: Decision-Making at Scale (Staff Level)

### Organization-Wide Decisions

At staff level, decisions affect multiple teams:

**Examples:**
- Programming language for new services
- Cloud provider selection
- Monitoring/observability platform
- Service mesh adoption
- API design standards

**Additional Considerations:**
- More stakeholders (10-50 people)
- Longer timeline (3-6 months)
- Broader impact (2+ years)
- Change management
- Training and documentation

**Process Enhancements:**
1. **RFC (Request for Comments)**
   - Written proposal
   - Public comment period
   - Revision based on feedback

2. **Technical Advisory Group**
   - Representatives from each team
   - Review and approve decisions
   - Ensure alignment

3. **Pilot Programs**
   - Test with 1-2 teams
   - Gather feedback
   - Adjust before wide rollout

## Key Takeaways

1. **Process Matters**: Show systematic decision-making
2. **Trade-offs Are Real**: Every decision has costs
3. **Context is King**: Best decision depends on context
4. **Involve Stakeholders**: Better decisions + buy-in
5. **Measure Outcomes**: Define success upfront
6. **Learn from Failure**: Best stories include what didn't work
7. **Business Context**: Connect technical decisions to business impact

## Practice Exercise

Pick a major technical decision you made:
1. Write out the TRADE framework
2. Practice explaining in 4-5 minutes
3. Prepare for follow-up questions:
   - "What would you do differently?"
   - "How did you get buy-in?"
   - "What if you had more/less time?"
   - "What were the opportunity costs?"

Remember: **Senior engineers make decisions. Staff engineers make frameworks for making decisions.**
