---
name: estimation-drill
description: Use when preparing for case or estimation interviews. Drills Fermi estimation and market sizing with step-by-step coaching on structure, math transparency, and pressure-testing.
intent: An interactive drill coach for case and estimation interview questions — the type common in PM, Strategy, BizOps, Finance, and Data roles. Presents a question, coaches the candidate through a structured decomposition approach (MECE breakdown, explicit assumptions, transparent math, pressure-testing), scores the response on four dimensions, and explains the reasoning framework so the candidate learns the method, not just the answer. Covers market sizing, Fermi estimation, revenue modeling, and business case analysis.
type: interactive
---

## Purpose

Estimation questions terrify candidates who haven't practiced them — and they're surprisingly easy to do badly in ways that are obvious to the interviewer. Common failure modes: refusing to show your math out loud, making up numbers with no reasoning, not pressure-testing the answer, or going silent when uncertain.

Strong estimation answers don't require knowing the right answer. They require showing a structured approach, transparent assumptions, and the intellectual confidence to reason through uncertainty out loud. An interviewer scoring an estimation question is watching your *process*, not checking your answer against a key.

This skill drills one question at a time. It coaches you through the structure, corrects failure modes in real time, and explains *why* each step matters — so you internalize the method, not just the answer to this particular question.

**Questions covered:** Market sizing, Fermi estimation, revenue estimation, product metric estimation, business case analysis, back-of-envelope sanity checks.

---

## Key Concepts

### The MECE Decomposition Principle

Every estimation question has a decomposition — a way of breaking the unknown into knowable parts. The decomposition should be MECE: Mutually Exclusive, Collectively Exhaustive. No double-counting, no missing pieces.

**Two primary decomposition approaches:**

*Supply-side decomposition:* Start from what produces the output.
- "How many Ubers are in NYC?" → Number of active drivers × trips per driver per day

*Demand-side decomposition:* Start from who consumes it.
- "What is the market size for pet food in the US?" → US households × % with pets × avg. spending per pet per year

Choose the decomposition that lets you make the most defensible assumptions. When in doubt, try both and see which gives you more confident building blocks.

### Transparent Math

The cardinal rule of estimation: show your math out loud. Never do arithmetic silently and announce a result. This communicates nothing to the interviewer — they can't evaluate your reasoning, only your answer.

Instead, narrate: "I'm going to estimate US adults at roughly 260 million. If I assume about 60% own a smartphone, that's about 156 million users. Round to 150 million to keep the math clean..." Every number gets a stated assumption. Every multiplication gets narrated.

Rounding aggressively is fine — and often preferred. Carrying 3 significant figures through a mental math chain creates errors and looks like false precision. Round to the nearest order of magnitude early and work with clean numbers.

### Anchor Assumptions

You don't know most of the numbers you're estimating — and that's the point. You need anchor assumptions: starting points you can defend with reasoning.

**Good anchor sources:**
- Population figures you genuinely know (US population ~330M, world population ~8B)
- Personal experience ("I spend about $100/month on X, and I think I'm roughly average")
- Relative comparisons ("There are roughly 10x more iPhones than Macs")
- Business intuitions ("A typical retail store does maybe $2-5M in annual revenue")

Anchors don't have to be precise — they have to be defensible. "I'm estimating the average American household spends $150/month on groceries — that feels right to me because my family spends about $120 and we're below average" is a perfectly good anchor.

### Pressure-Testing

After you reach an answer, always pressure-test it. Ask: does this feel right? Is the order of magnitude plausible?

Pressure-test methods:
- Cross-check with another decomposition approach (do both methods give similar answers?)
- Sanity check against something you know ("If there are 100K Starbucks baristas in the US, that implies about 1 barista per 3,300 Americans — does that feel right?")
- Order-of-magnitude check ("$15 billion market — is this bigger or smaller than I'd expect for X? Makes sense because...")

Showing you can catch your own errors is one of the highest signals in an estimation interview.

### The Four Scoring Dimensions

**Structure (1–5):** Did you decompose before calculating? Is the decomposition MECE? Did you state your approach before diving in?

**Transparency (1–5):** Did you narrate your assumptions and math? Or did you go silent and announce a number?

**Reasonableness (1–5):** Are your anchor assumptions defensible? Did you pressure-test the result? Does the answer pass a sanity check?

**Confidence (1–5):** Did you engage with uncertainty directly ("I'm less sure about this number, but I'll estimate...") or avoid it? Did you show you can work through ambiguity without shutting down?

---

## Application

### Starting a Drill Session

**Prompt:**
```
Run an estimation drill.
Role type: [PM / Strategy / BizOps / Finance / Data / General]
Difficulty: [Entry / Mid / Senior]
Question type: [Market sizing / Fermi / Revenue / Business case / Any]
```

Or just: `Run an estimation drill for a senior PM interview.`

### Drill Session Flow

**Step 1 — Question presented:**
Claude presents an estimation question appropriate to your role and level.

**Step 2 — Clarifying questions (your turn):**
Before estimating, ask 1–2 clarifying questions. This is not stalling — it's scoping. "Are we talking global or US market?" "Are we counting active users or all registered users?" Interviewers expect this.

**Step 3 — State your approach:**
Before any numbers, state your decomposition out loud. "I'm going to approach this from the demand side — I'll estimate the total addressable population, then filter down through usage rates." This shows structured thinking before math.

**Step 4 — Work through the decomposition:**
Narrate every assumption and every calculation. Claude will prompt you if you go silent or skip a step.

**Step 5 — Pressure-test:**
After reaching an answer, pause. "Let me sanity check this..." Claude will prompt if you skip this step.

**Step 6 — Scoring and feedback:**
Claude scores on four dimensions and identifies the one highest-leverage improvement.

**Step 7 — Repeat or debrief:**
Run another question or ask Claude to explain the "right" decomposition approach for this question type.

---

### Output Format (Post-Drill)

```
ESTIMATION DRILL — DEBRIEF
Question: [question text]

YOUR ANSWER: [your final estimate]
REFERENCE RANGE: [order-of-magnitude range a strong answer would land in]

SCORING:
Structure: [X/5] — [brief note]
Transparency: [X/5] — [brief note]
Reasonableness: [X/5] — [brief note]
Confidence: [X/5] — [brief note]

STRONGEST MOMENT: [what worked well]
ONE THING TO FIX: [the highest-leverage improvement]

EXAMPLE DECOMPOSITION (strong version):
[Step-by-step walk through a clean approach to this question]

WHAT THE INTERVIEWER WAS WATCHING FOR:
[The specific reasoning patterns this question is designed to surface]
```

---

## Examples

### Example Question: "How many pizzas are sold in the US per year?"

**Weak response:**
> "There are about 300 million people in the US. Let's say maybe... 3 billion pizzas? Yeah, 3 billion."

What went wrong: no decomposition, assumptions unstated, no pressure-test, no math transparency.

**Strong response (coached):**

> "Let me clarify first — are we counting whole pies, or also by-the-slice sales? I'll assume whole pies to keep it cleaner.
>
> I'll approach from the demand side. US population is about 330 million. Average household size is roughly 2.5 people, so about 130 million households.
>
> Now, how often does a household order or buy pizza? I'd guess about once a week for roughly 30% of households — those are your regular pizza households. Another 40% maybe once or twice a month. And 30% rarely. Let me model each segment:
>
> Heavy users: 130M × 30% = 39M households × 50 pizzas/year = ~2B pizzas
> Moderate users: 130M × 40% = 52M households × 18 pizzas/year = ~1B pizzas
> Light users: skip, round to 0 for simplicity
>
> Total: roughly 3 billion pies per year.
>
> Let me pressure-test that. 3 billion pies ÷ 330M people = about 9 pies per person per year, or roughly one pie per month per person. That feels slightly high but plausible — especially accounting for restaurant, delivery, and frozen pizza combined. I'd say 2–4 billion is the defensible range.
>
> I'd land at 3 billion as my estimate."

What worked: clear decomposition, transparent math, pressure-test with honest uncertainty acknowledgment, defensible anchors.

---

### Example Question: "Estimate the annual revenue of Spotify."

**Decomposition approach (demand-side):**
- Total users globally → filter to paid subscribers (vs. free)
- Average revenue per paid subscriber per year
- Add advertising revenue from free tier
- Sanity check against known public figures

**What this question is testing:** Whether you know the difference between MAU and paying subscribers, how freemium business models work, and whether you can decompose a multi-revenue-stream business cleanly.

---

### Question Bank by Type

**Market sizing (PM / Strategy):**
- "What is the market size for electric vehicles in the US?"
- "Estimate the annual revenue opportunity for a premium gym membership app."
- "How large is the B2B payments market?"

**Fermi estimation (any role):**
- "How many golf balls fit in a school bus?"
- "How many piano tuners are there in Chicago?"
- "How many text messages are sent per day in the US?"

**Product metric estimation (PM / Data):**
- "Estimate the number of daily active users on LinkedIn."
- "How many rides does Uber complete per day globally?"
- "What percentage of Google searches result in a click?"

**Revenue / business case (Finance / BizOps / senior PM):**
- "Estimate the revenue impact of adding a $2 surcharge to all DoorDash orders."
- "A new feature reduces customer churn by 1%. Estimate its annual revenue impact."
- "Build a back-of-envelope P&L for a hypothetical coffee subscription service."

---

## Common Pitfalls

**Going silent to do mental math.**
The fastest way to lose points. Even if you're doing the calculation correctly, silence signals uncertainty and hides your reasoning. Narrate everything: "Let me think through this... I'll round 260 million down to 250 million to keep the math clean..."

**Refusing to commit to an assumption.**
"I don't know how many households have pets" is not an acceptable stopping point. Make an estimate, state your reasoning, and move forward. "I'd guess about 65% of US households — that feels right to me because pet ownership is very common in suburban areas, which represent a large share of the population." Uncertainty is fine. Paralysis is not.

**Over-engineering the decomposition.**
Some candidates build a 12-variable model to look thorough. This usually collapses because the anchor assumptions compound in error. Three clean variables with defensible assumptions beat twelve uncertain ones. Simplicity that's defensible is better than complexity that isn't.

**Not pressure-testing.**
Almost every strong candidate skips this. It's the fastest way to differentiate yourself from other candidates who also got a reasonable answer. Spend 30 seconds on the sanity check. "Does this feel right? Let me cross-check..."

**Anchoring to a number you're not sure about and not acknowledging it.**
If you're guessing US population at 300M vs. 330M, the difference doesn't matter much. But if you're guessing "average salary of a software engineer" and you're off by 2x, your revenue estimate could be meaningless. Flag your uncertain anchors: "I'm less confident about this number — I'd guess $X, but my estimate could be off by 50% here."

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — estimation-drill is a daily module for roles with case/estimation rounds

**Feeds into:**
- `practice-coach` (interactive) — practice-coach pulls estimation questions for roles that require them
- `interview-type-advisor` (interactive) — confirms whether case/estimation is a priority type for your role

**Frameworks:**
- MECE decomposition (McKinsey) — mutually exclusive, collectively exhaustive breakdown
- Fermi estimation method — decompose unknowns into knowable building blocks
- Supply-side vs. demand-side decomposition approaches
