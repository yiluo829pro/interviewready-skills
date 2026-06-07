---
name: practice-coach
description: Use when you want a mock interview session. Presents role-appropriate questions, scores your response on four dimensions, and gives specific feedback on structure, depth, relevance, and delivery.
intent: An AI-driven mock interview coach that generates role-appropriate questions calibrated to the candidate's role type, seniority, interview type, and identified gaps — then scores written responses on four dimensions (Structure, Relevance, Depth, Delivery) with specific, actionable feedback. Covers Product Sense, Analytical/Metrics, Leadership & Drive, Behavioral, System Design, Case/Estimation, Coding (conceptual), and Financial Modeling (conceptual). Works as a standalone practice tool or as Phase 4 of interview-prep-workflow. The pedagogic goal is for the candidate to understand not just what a better answer looks like, but why — what interviewers are actually evaluating and what signals each dimension sends.
type: interactive
---

## Purpose

Practice without feedback is low-value. You can talk through answers in your head and never discover that your structure is weak, your results aren't quantified, or you're answering a different question than the one asked.

This skill closes that loop. You write your answer. Claude scores it on four dimensions and tells you exactly what's working and what isn't — with the specific language of what an interviewer would think reading your response. Over multiple sessions, the pattern of your lowest-scoring dimensions reveals what to focus on.

**ABC — Always Be Coaching:** After every scoring note, this skill explains the *why* — what interviewers are actually measuring, what the failure mode looks like from their side of the table, and what a 5/5 answer on that dimension looks like in practice.

---

## Key Concepts

### The Four Scoring Dimensions

**Structure (1–5):** Does the answer have a clear, navigable arc? Does it signal its own organization — "I'll start with the problem, then the users, then the solution space"? Or does it ramble and make the interviewer do the organizational work?

*1:* No structure. Stream of consciousness. Interviewer can't follow it.
*3:* Has a beginning, middle, and end. Clear enough to follow.
*5:* Tight, signposted, zero filler. Interviewer can see exactly where the answer is going and why.

**Relevance (1–5):** Does the answer actually address the question — including its subtext and intent? Or does it answer an easier or adjacent question?

*1:* Misses the question. Answers something the interviewer didn't ask.
*3:* Addresses the question. Hits the main point.
*5:* Nails the exact intent, including the subtext. Shows the candidate understood what the interviewer was really testing.

**Depth (1–5):** Does the answer go beyond the surface? Is there evidence, quantification, nuance, tradeoff acknowledgment, or domain expertise?

*1:* Surface level only. Generic statements that could apply to any situation.
*3:* Gives examples or data. Specific enough to feel real.
*5:* Quantified evidence at scale. Genuine tradeoff reasoning. Domain expertise visible. An interviewer would be impressed.

**Delivery (1–5):** Is the language confident and specific? Or passive, vague, and hedged?

*1:* Passive voice, vague language, excessive hedging. "We kind of tried to maybe improve..." 
*3:* Clear and direct. Confident tone. Gets the point across.
*5:* Crisp, memorable framing. First-person ownership. Language that signals conviction without arrogance.

### What "Good" Looks Like by Interview Type

**Product Sense:** A strong answer defines the problem before proposing solutions, segments users rather than treating them as monolithic, prioritizes across solution options with explicit reasoning, and defines success metrics tied to user and business outcomes. Interviewers are watching for whether you default to solutions before understanding the problem.

**Analytical / Metrics:** A strong answer defines a metric precisely (what it captures, what it misses), structures a root cause analysis as a tree rather than a list, designs experiments with stated hypotheses and success criteria, and acknowledges confounds and tradeoffs. Interviewers are watching for whether you think causally or just correlatively.

**Leadership & Drive:** A strong answer makes your specific ownership unambiguous, describes a concrete decision you made and why (not what the team decided), quantifies the outcome, and includes honest reflection. Interviewers are watching for the difference between "I was in the room" and "I drove the outcome."

**Behavioral:** A strong STAR story is tight (under 3.5 minutes), uses "I" throughout the Action section, quantifies the Result, and includes a Reflection that shows growth. Interviewers are watching for self-awareness and individual accountability.

**System Design:** A strong answer establishes requirements and scale before drawing any components, names and justifies architectural choices, acknowledges failure modes and tradeoffs, and handles follow-up probes without defensiveness. Interviewers are watching for whether you design with constraints or in a vacuum.

**Case / Estimation:** A strong answer structures the decomposition before calculating, narrates every assumption and math step out loud, pressure-tests the result, and engages with uncertainty directly. Interviewers are watching for reasoning process, not the number.

### Gap-Weighted Question Selection

When gap analysis output is available, practice sessions weight questions toward the candidate's red and yellow gap areas — not their strengths. Practicing what you're already good at feels better but moves the needle less.

If no gap analysis is provided, Claude selects questions based on role type and seniority.

---

## Application

### Starting a Practice Session

**Full session (recommended):**
```
Run a practice session.
Role: [PM / SWE / Data / Marketing / Finance / BizOps]
Interview types: [list the types you want to practice — or "use my gap analysis"]
Difficulty: [Entry / Mid / Senior / Staff+]
Gap analysis: [paste your Strong / Partial / Gap list, or skip for default selection]
Number of questions: [1–5 — default is 3]
```

**Quick drill (single question):**
```
Give me one [Product Sense / Behavioral / Analytical / etc.] question at [Mid / Senior] level.
```

### Session Flow

**For each question:**

1. Claude presents the question
2. You write your response (no time pressure, but Claude will show an estimated target time for context)
3. Claude scores on four dimensions with specific feedback for each
4. Claude identifies the single highest-leverage improvement
5. Optional: retry the same question, or request a follow-up probing question
6. Move to next question

**Follow-up probing:** After any answer, you can ask Claude to probe deeper — as an interviewer would. "Push me harder on this answer." This simulates the follow-up questions that reveal whether an answer has real depth or is surface-level polish.

---

### Question Bank by Type and Level

**Product Sense — Senior PM:**
- "Design a product to help people manage chronic illness."
- "How would you improve LinkedIn's job recommendation feature?"
- "Stripe is expanding into Southeast Asia. How would you approach product-market fit?"
- "Design a feature that increases engagement for a B2B SaaS product with low DAU but high weekly active use."

**Analytical / Metrics — Senior PM:**
- "You're the PM for the checkout flow. Conversion rate dropped 15% last Tuesday. Walk me through how you'd investigate."
- "How would you define and measure the success of an onboarding flow?"
- "Design an A/B test to evaluate whether a new pricing page increases conversion."
- "Our activation rate improved but retention dropped. What's your hypothesis?"

**Leadership & Drive — Senior / Director:**
- "Tell me about a time you drove alignment between two teams with competing priorities."
- "Describe a decision you made that turned out to be wrong. What did you do?"
- "Tell me about a time you had to push back on a senior leader."
- "Give me an example of a product bet you took that others were skeptical of."

**Behavioral (universal):**
- "Tell me about a time you failed and what you learned."
- "Describe a situation where you had to influence without authority."
- "Tell me about a time you had to make a decision with incomplete information."
- "Give me an example of when you changed your mind after hearing pushback."

**System Design — Senior SWE / Technical PM:**
- "Design a URL shortener."
- "Design a notification service that handles 10M users."
- "Design a billing system that supports subscription and usage-based pricing."
- "How would you design the data model for a multi-tenant SaaS application?"

**Case / Estimation — Strategy / BizOps / PM:**
- "What is the market size for AI-assisted coding tools?"
- "How would you evaluate whether Stripe should acquire a fraud detection startup?"
- "A new feature reduces churn by 2%. Model the annual revenue impact."
- "Estimate the number of customer support tickets Airbnb handles per day."

**Analytical / SQL — Data / Analytics:**
- "You have a table of user sessions and purchases. Write a query to identify users who made their first purchase within 7 days of signing up."
- "How would you detect anomalies in a time-series metric using SQL?"
- "Given a funnel table, write a query to calculate drop-off rate at each step."

---

### Output Format (Per Question)

```
PRACTICE SESSION — Question [N] of [Total]
Type: [Interview Type]
Difficulty: [Level]

QUESTION:
[Question text]

Target response time: ~[X] minutes

YOUR RESPONSE:
[Candidate's written answer]

SCORING:
Structure:   [X/5] — [specific note: what worked, what didn't]
Relevance:   [X/5] — [specific note: did you answer the actual question?]
Depth:       [X/5] — [specific note: evidence quality, quantification, tradeoffs]
Delivery:    [X/5] — [specific note: confidence, specificity, language]
Overall:     [X.X/5]

WHAT WORKED:
[The strongest element of this answer — be specific]

ONE THING TO FIX:
[The single highest-leverage improvement — with a specific suggested revision]

WHAT AN INTERVIEWER WOULD THINK:
[1–2 sentences from the interviewer's perspective — what signal this answer sends]

WANT TO:
→ Retry this question
→ Get a follow-up probe question
→ See a strong example answer
→ Next question
```

---

## Examples

### Example: Scored Response

**Question:** You're PM for the Stripe Dashboard. DAU dropped 12% week-over-week. Walk me through how you'd investigate.

**Candidate response:**
> "I'd first look at whether this is a data issue or a real drop. Check if the tracking is working. Then I'd segment by platform, user type, and geography to see if it's broad or concentrated. I'd also check if there were any releases last week. Then look at the specific actions that dropped — logins, feature usage, etc. And I'd check support tickets for spikes."

**Scoring:**
```
Structure:  2/5 — You listed steps, but there's no explicit framework driving the order.
            Why it matters: Interviewers expect you to signal a root cause tree, not a checklist.
            A structured approach (data validity → external → internal → product change) shows
            systematic thinking. A list shows reaction.

Relevance:  3/5 — You addressed the question and hit the main beats.
            But you didn't define what "DAU" means to this product — is a dashboard "active user"
            someone who loaded it, or someone who took an action? The metric definition matters
            before the investigation starts.

Depth:      2/5 — Surface level. "Look at support tickets" is right but says nothing.
            A senior PM would name the specific hypotheses: "If it's a login drop, I'd check for
            an auth service incident. If it's feature usage, I'd isolate to the most-used features.
            If it's concentrated in new users, I'd look at the onboarding path changes."

Delivery:   3/5 — Direct enough. First person. No major hedging.
            Could be crisper: remove "I'd also" and "Then I'd" — they add no information.

Overall: 2.5/5

WHAT AN INTERVIEWER WOULD THINK:
"This candidate has the instincts but not the rigor. They know the right categories of things
to look at but can't drive the investigation to a hypothesis. At senior level, I need to see them
own the diagnostic, not just describe it."

ONE THING TO FIX:
Lead with a root cause tree before listing investigation steps:
"I'd structure this as three layers: first, confirm the drop is real (data validity); second,
characterize it (what segments, what actions, what timeline); third, generate hypotheses
(product change, external event, infrastructure issue). Then I'd work top-to-bottom."
That one structural move changes the answer from a 2 to a 4.
```

---

## Common Pitfalls

**Writing to sound thorough rather than to answer the question.**
Longer answers are not better answers. A 600-word answer that buries the main point is worse than a 200-word answer that nails it. Every sentence should serve the answer.

**Treating the score as a grade.**
The score is diagnostic, not evaluative. A 2/5 on Depth tells you: this is the dimension to fix. Not: you're bad at interviews. Use the lowest-scoring dimension as your next prep target.

**Not retrying low-scoring answers.**
The retry is where the learning actually happens. It costs 5 minutes and is the fastest way to internalize the feedback. Don't just read the feedback — apply it immediately.

**Skipping the follow-up probe.**
The follow-up probe simulates the most revealing part of an actual interview — when the interviewer digs into your answer. Many candidates have strong surface answers that collapse under probing. Find this out in practice, not in the interview.

**Only practicing your strongest types.**
If you're a strong communicator, behavioral sessions feel good. If you're analytically strong, metrics questions feel good. Practice the types that feel hard — those are the ones that will determine your outcome.

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — practice-coach runs at the end of each daily study module as Phase 4

**Draws from:**
- `gap-analysis` (component) — uses gap list to weight question selection toward weak areas
- `interview-type-advisor` (interactive) — uses interview type priorities to select question categories
- `behavioral-story-builder` (interactive) — behavioral practice questions test your polished stories

**Feeds into:**
- `interview-day-brief` (component) — practice session score patterns inform highest-risk areas section

**Frameworks:**
- Four-dimension scoring rubric (Structure, Relevance, Depth, Delivery) — original to this skill set
- STAR scoring for behavioral answers — adapted from behavioral interviewing best practices
- Root cause tree for analytical answers — adapted from consulting diagnostic frameworks
