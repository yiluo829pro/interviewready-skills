---
name: system-design-primer
description: Use when preparing for system design interviews or when a PM or non-engineer needs to understand distributed systems concepts well enough to discuss architectural tradeoffs confidently.
intent: A reference skill covering the distributed systems concepts most commonly tested in system design interviews — scalability patterns, data storage tradeoffs, consistency models, failure handling, and common architectural primitives. Written for both SWE candidates preparing for system design rounds and PM/BizOps candidates who need to speak to technical architecture without an engineering background. Not a deep engineering textbook — a targeted prep reference that covers what actually comes up in interviews and why it matters.
type: component
---

## Purpose

System design interviews test whether you can reason about the tradeoffs of building something at scale — not whether you've memorized every database algorithm. The most common failure mode is candidates who either know too little (can't discuss any architectural options) or know too much in the wrong way (name-drop technologies without explaining the tradeoff).

This skill covers the core concepts, the tradeoffs that interviewers actually probe, and — critically — the *why* behind each pattern. Read it to build the mental model, not to memorize the vocabulary.

**Audience:** SWE candidates prepping for system design rounds. PM, BizOps, and Finance candidates who need enough architectural fluency to discuss platform products without getting lost.

**What this covers:** The patterns that come up in 80% of system design questions. Not a comprehensive distributed systems textbook — a targeted prep reference.

---

## Key Concepts

### Scalability Fundamentals

**Vertical vs. Horizontal Scaling**
- Vertical scaling: bigger machine (more CPU, RAM). Simple but has a ceiling — there's a largest machine you can buy.
- Horizontal scaling: more machines. No theoretical ceiling, but introduces coordination complexity (how do machines stay in sync? how do you route traffic?).

Most modern systems use horizontal scaling. System design interviews almost always assume this.

**Load Balancing**
Distributes incoming requests across multiple servers. Key tradeoffs:
- Round-robin: simple, even distribution, but doesn't account for server health or request weight
- Least connections: routes to least-busy server, better for variable workloads
- Consistent hashing: maps requests to servers deterministically — important for caching (the same request should always hit the same cache node)

Interviewers probe: "what happens if a load balancer goes down?" Answer: you need redundant load balancers with health checks.

**Caching**
Store frequently accessed data in fast memory (Redis, Memcached) rather than going to the database every time.

Key decisions:
- What to cache: read-heavy, expensive-to-compute, frequently accessed data
- Cache invalidation: how do you keep the cache consistent with the database? (TTL, write-through, write-behind, cache-aside)
- Cache eviction: what happens when the cache is full? (LRU — Least Recently Used — is the default answer)

The famous quote applies here: "There are only two hard problems in computer science: cache invalidation and naming things."

---

### Data Storage

**SQL vs. NoSQL**
This is the most common early decision in any system design question. Not a binary choice — a tradeoffs conversation.

| SQL (Relational) | NoSQL |
|---|---|
| Structured schema, fixed columns | Flexible schema, document/key-value/column/graph |
| ACID transactions (safe for financial data) | Eventual consistency (often) |
| Strong consistency | High availability and partition tolerance |
| Harder to scale horizontally | Built for horizontal scale |
| Best for: financial records, user accounts, transactional data | Best for: user activity feeds, session data, logs, large-scale reads |

The right answer in an interview is: "I'd use SQL for [reason] and consider NoSQL for [specific component] because [reason]." Don't say "I'd use NoSQL because it scales better" — interviewers know this is cargo-culted.

**Primary/Replica Architecture**
One primary database handles writes. Multiple read replicas handle reads. Tradeoff: reads are fast and scalable; there's replication lag (replicas may be slightly behind the primary), so this only works when reads can tolerate slight staleness.

**Sharding**
Split a large database into smaller pieces (shards) distributed across machines. Common sharding strategies:
- Range-based: shard by ID range (shard 1: users 0–1M, shard 2: users 1–2M). Simple but creates hotspots if one range is much more active.
- Hash-based: hash the key to determine shard. More even distribution. Harder to do range queries.
- Geographic: shard by user location. Good for latency; complex for global operations.

Interviewers probe: "what happens if one shard becomes much larger than others?" (Answer: rebalancing — expensive but necessary. Consider consistent hashing to minimize data movement.)

---

### Consistency and Availability

**The CAP Theorem**
A distributed system can guarantee at most two of three properties:
- Consistency: every read gets the most recent write
- Availability: every request gets a (non-error) response
- Partition tolerance: the system continues despite network splits

Since network partitions happen in any real distributed system, the practical choice is: CP (consistency + partition tolerance) or AP (availability + partition tolerance).

Financial systems: CP. You cannot read stale account balances.
Social media feeds: AP. It's okay if you see a post 2 seconds after it was created.

**Eventual Consistency**
The system will become consistent *eventually* — just not immediately. Acceptable for: social feeds, recommendations, analytics. Not acceptable for: financial transactions, inventory management.

**Strong Consistency**
Every read reflects the most recent write. More expensive. Required for: banking, payments, booking systems.

---

### Distributed Systems Patterns

**The Saga Pattern**
For multi-step transactions across multiple services (e.g., a payment that involves charge → update inventory → send confirmation), sagas coordinate the steps and handle rollback if any step fails. Two types:
- Choreography: each service publishes events that trigger the next step (looser coupling, harder to debug)
- Orchestration: a central coordinator calls each service in sequence (clearer control flow, single point of failure)

This is directly relevant to platform products — billing systems, order management, subscription management all use saga-like patterns.

**Idempotency**
An operation that produces the same result whether called once or many times. Critical for distributed systems where retries happen. Example: "charge this card $50" is not idempotent (calling it twice charges $100). "Ensure payment ID abc123 is charged $50" is idempotent (calling it twice is safe — the second call is a no-op).

In interviews: "How would you handle duplicate requests?" Answer: idempotency keys.

**Event Sourcing**
Instead of storing current state, store the sequence of events that produced that state. The current state is derived by replaying events. Benefits: complete audit trail, ability to replay history. Tradeoff: more storage, query complexity.

Common in financial systems and platform products where audit trail is a requirement.

**Message Queues (Kafka, SQS, RabbitMQ)**
Decouple producers of data from consumers. Producer puts messages in the queue; consumers process at their own pace. Benefits: absorbs traffic spikes, enables retry, decouples services.

When to suggest: "We expect burst traffic during peak hours" → message queue buffers the load. "The email service is slower than the checkout service" → queue decouples them.

---

### The Four-Layer Platform Pattern

Relevant specifically to platform/infrastructure PM roles. Platform products often follow this architecture:

```
Layer 1 — Registration / API Layer
  What: The interface where products register themselves and their requirements
  Example: "Product A wants to charge $X/month using flat subscription pricing"

Layer 2 — Orchestration Engine
  What: Coordinates the execution of multi-step workflows (billing, provisioning, entitlements)
  Example: "On subscription creation: charge card → update entitlements → send welcome email"
  Pattern: Saga orchestration

Layer 3 — Event Enrichment Pipeline
  What: Enriches raw events with business context before they're consumed downstream
  Example: "A 'payment succeeded' event gets enriched with customer tier, contract terms, rev rec category"

Layer 4 — Serving Interfaces
  What: APIs and views that downstream consumers use to read the processed data
  Example: "The finance team reads from the serving layer to get GAAP-compliant revenue data"
```

If you're interviewing for a platform or infrastructure PM role (billing systems, identity platforms, API platforms), being able to draw and explain this pattern is a strong differentiator.

---

### Reliability and Failure Handling

**Circuit Breaker Pattern**
When a downstream service is failing, a circuit breaker stops sending requests to it (instead of piling up and timing out). After a timeout, it tries again. Prevents cascade failures where one slow service takes down everything that depends on it.

**Retry with Exponential Backoff**
When a request fails, retry — but wait longer between each retry (1s, 2s, 4s, 8s...). Prevents retry storms that make an already-struggling service worse.

**Health Checks and Auto-Healing**
Services register health endpoints. Load balancers check health and route away from unhealthy instances. Container orchestration systems (Kubernetes) automatically restart failed containers.

**Rate Limiting**
Limits how many requests a client can make in a given period. Prevents abuse and protects services from overload. Implementation: token bucket algorithm (most common), sliding window counter.

---

## Application

### How to Use This in a System Design Interview

**Step 1 — Clarify requirements (2–3 min)**
Before drawing anything, ask: What's the expected scale? (users, requests per second, data volume) What are the read/write patterns? What are the consistency requirements? What does "good" look like for latency and availability?

**Step 2 — Estimate scale (1–2 min)**
Back-of-envelope: "At 10M daily active users with 10 requests each, we're looking at ~1,200 requests/second average, with peak maybe 5x that. That's 6,000 RPS at peak. We need horizontal scaling."

**Step 3 — Draw the high-level architecture (5 min)**
Start simple: clients → load balancer → application servers → database. Then layer in complexity based on requirements: caching, message queues, CDN, read replicas.

**Step 4 — Deep-dive into the interesting parts (10 min)**
The interviewer will guide you to the interesting tradeoffs. When they do, use this pattern: "I'd choose [option] because [tradeoff reasoning]. The main downside is [tradeoff], which I'd handle by [mitigation]."

**Step 5 — Address failure modes (3–5 min)**
What happens if the database goes down? What if the message queue falls behind? What if a downstream service is slow? Having an answer for at least the top 2–3 failure modes shows senior-level thinking.

---

## Examples

### PM Interview: Discussing Billing System Architecture

**Interviewer:** "We're building a new billing platform. How would you think about the architecture?"

**Strong PM answer (using this skill's concepts):**
> "I'd think about this in four layers. First, a registration API where product teams declare their commercial constructs — flat subscription, usage-based billing, hybrid models — without having to build custom billing logic. Second, an orchestration layer that handles the multi-step workflows: charge the card, update entitlements, trigger rev rec events. This is where I'd use a saga pattern so partial failures can be rolled back cleanly. Third, an event enrichment pipeline that adds business context to raw payment events before finance teams consume them — GAAP category, contract terms, customer segment. Fourth, a serving layer for downstream consumers.
>
> The hardest part is probably the orchestration layer — specifically, handling idempotency across retries. If a charge request times out, we need to ensure we don't double-charge. I'd use idempotency keys with a deduplication store to handle that."

This answer shows architectural literacy without requiring deep engineering expertise. It uses the patterns from this skill in a product context.

---

## Common Pitfalls

**Starting with components instead of requirements.**
The most common system design failure mode. Never draw a database before answering: what is this system for? What scale does it need to handle? What are the consistency requirements?

**Saying "NoSQL because it scales better" without the tradeoff.**
Every interviewer has heard this. It signals cargo-culted knowledge. Always pair the choice with the specific tradeoff: "NoSQL because our access pattern is key-value lookups at high volume, and we can tolerate eventual consistency for this feature."

**Ignoring failure modes.**
A system design that doesn't account for failure isn't a real design. Every component can fail. Showing you've thought about this — even at a high level — is a strong signal.

**For PMs: faking deep technical knowledge.**
You don't need to know how to implement a consistent hash ring. You need to know what it does and when to suggest it. The difference between "I'd use consistent hashing" and "I'd use consistent hashing because it minimizes cache key redistribution when nodes are added or removed" is the difference between name-dropping and understanding.

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — system-design-primer is a study module for roles with technical interviews

**Related:**
- `gap-analysis` (component) — identifies system design as a gap area for candidates without engineering background
- `practice-coach` (interactive) — practice-coach includes system design questions for SWE and technical PM roles

**Patterns covered:**
- CAP Theorem — Brewer (2000)
- Saga pattern — Garcia-Molina & Salem (1987), popularized in microservices context
- Circuit Breaker — Fowler (2014)
- Four-layer platform pattern — original to this skill set, derived from platform PM practice
