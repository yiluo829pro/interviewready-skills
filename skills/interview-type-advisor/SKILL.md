---
name: interview-type-advisor
description: Use when you have a job description and want to know exactly which interview types to prepare for, what each type looks like at this company, and how to allocate your prep time across them.
intent: An interactive advisor that takes a job description and role context, then recommends which interview types to prepare for (with confidence levels), explains what each type tests at this specific company and seniority level, and produces a time-allocation recommendation calibrated to the candidate's available prep window. Prevents candidates from over-prepping for the wrong types and under-prepping for the ones that matter most. Works for any professional role — PM, SWE, Data, Marketing, Finance, BizOps, and others.
type: interactive
---

## Purpose

Not every interview is the same. A PM interview at a Series C fintech looks different from a PM interview at a FAANG company. A senior SWE interview has different weight across system design vs. coding than a mid-level one. Prepping for the wrong types wastes time you don't have.

This skill asks 4–5 questions about your role, company, seniority, and what you know about the interview format — then recommends which types to prep for, how heavily, and why. The output is a prioritized list of interview types with time allocations you can plug directly into your study plan.

**ABC — Always Be Coaching:** After giving recommendations, this skill explains *why* each type is weighted the way it is, so you understand the logic and can adjust if new information comes in.

---

## Key Concepts

### Interview Type Taxonomy

**Product Sense:** Tests whether you can define good problems, think about users rigorously, design solutions, and make prioritization tradeoffs. Core for PM roles. Appears in some Growth, Strategy, and senior BizOps roles.

**Analytical / Metrics:** Tests whether you can define the right metric, diagnose a metric movement, design an experiment, and reason about data under ambiguity. Core for PM, Data, and BizOps. Increasingly common in Marketing and Strategy roles.

**Leadership & Drive:** Tests your initiative, influence without authority, scope of ownership, and ability to drive outcomes through others. Core for senior PM, Director+, and BizOps. Also common in Marketing and Strategy interviews.

**Behavioral (STAR):** Tests specific competencies through past experience stories — collaboration, conflict, failure, ambiguity, customer focus. Present in virtually every professional interview. Weight varies: lighter at engineering-focused companies, heavier at culture-focused companies.

**System Design:** Tests your ability to architect a scalable system, reason about tradeoffs, and communicate technical decisions. Core for SWE and Technical PM. Appears in platform/infrastructure PM roles and some Data roles.

**Coding / Algorithms:** Tests data structures, algorithms, and problem-solving under time pressure. Core for SWE. Occasionally appears in Data Science roles (SQL, Python coding).

**Case / Estimation:** Tests structured business reasoning, market sizing, and quantitative problem-solving. Core for Strategy, Finance, BizOps, and Consulting-adjacent roles. Common in PM interviews at companies with consulting-heavy hiring cultures.

**Technical / Domain:** Tests role-specific technical knowledge — SQL for Data roles, financial modeling for Finance roles, payments domain for fintech PM roles, ML concepts for AI/ML PM roles. Weight depends heavily on role and company.

**Financial Modeling:** Tests ability to build, interpret, or critique a financial model. Core for Finance and Strategy roles. Occasionally appears in senior BizOps PM roles.

**Campaign Strategy / Marketing:** Tests channel strategy, positioning, growth loops, and marketing measurement. Core for Marketing and Growth roles.

### The Seniority Multiplier

The same interview type is tested differently at different levels:

| Type | Mid-Level | Senior | Staff / Director+ |
|---|---|---|---|
| Product Sense | Feature design, clear user framing | Strategic tradeoffs, ambiguity handling | Systems of products, org-level tradeoffs |
| Behavioral | Owned a project | Drove alignment across teams | Shaped org direction, built culture |
| Analytical | Root cause a metric drop | Experimental design, tradeoffs | Instrumentation strategy, causal inference |
| System Design | Design a standard system | Scale, failure modes, tradeoffs | Architecture philosophy, long-term evolution |

Knowing your seniority level changes how you prepare and what depth is expected.

### The Company Culture Signal

Companies have interview cultures that weight types differently:

- **Engineering-led companies** (Stripe, Airbnb, early-stage startups): Heavier weight on technical rigor, system design, and analytical depth. Behavioral often lighter.
- **Consulting-influenced companies** (McKinsey-to-tech, Strategy roles): Heavy case and estimation, structured frameworks.
- **Mission-driven companies** (many B Corps, nonprofits): Heavy behavioral and leadership, softer on technical.
- **Data-driven companies** (Meta, Google, Amazon): Heavy analytical and metrics — expect deep experiment design questions.
- **Operator-led companies** (Walmart, Target in tech roles): Process rigor, execution, and cross-functional influence.

---

## Application

This skill runs as a 4-question guided conversation. Answer each question — Claude will ask them one at a time and explain its reasoning after each answer shapes the recommendation.

### Question Flow

**Q1: What is the role title and company?**
Claude uses this to pull the base interview type set for this role family and company culture.

**Q2: What seniority level is this? (Entry / Mid / Senior / Staff / Director+)**
Claude uses this to calibrate the depth expected within each type and adjust which types are weighted most heavily.

**Q3: What do you know about the interview format?**
(e.g., "4 rounds total — 1 PM screen, 1 analytics, 1 product sense, 1 leadership." Or "Unknown — haven't gotten details yet.")
Claude uses format information to confirm or adjust its inferred type set. If unknown, Claude infers from company culture and role type.

**Q4: What does your gap analysis say? (Optional but high-value)**
Share your Strong / Partial / Gap list from gap-analysis. Claude uses this to weight prep time toward types where you have gaps — not just toward the most common types.

**Q5 (conditional): Are there any specific areas the recruiter or hiring manager flagged?**
Asked only if Q3 or Q4 reveal ambiguity. Recruiter comments often carry the clearest signal about what's actually tested.

---

### Output Format

```
INTERVIEW TYPE RECOMMENDATION
Role: [Title] at [Company] — [Seniority]

PREP TYPES (ranked by priority):

1. [Type] — Priority: HIGH
   Why: [Why this type is weighted heavily at this company/level]
   What it tests here: [Specific framing for this role, not generic]
   Depth expected: [What "good" looks like at this seniority]
   Recommended prep time: [% of total prep window]

2. [Type] — Priority: HIGH
   Why: ...
   What it tests here: ...
   Recommended prep time: [%]

3. [Type] — Priority: MEDIUM
   ...

4. [Type] — Priority: MEDIUM
   ...

5. [Type] — Priority: LOW (if time allows)
   ...

TIME ALLOCATION SUMMARY:
[Total days] × [hrs/day] = [total hours]
- [Type]: [hours] ([%])
- [Type]: [hours] ([%])
- ...

WATCH FOR:
[Any interview culture notes — common traps, company-specific patterns, format surprises]

OPEN QUESTION:
[One thing that would sharpen this recommendation if confirmed — e.g., "If you can confirm whether the analytics round is a case or a metrics deep-dive, I can adjust the SQL prep recommendation."]
```

---

## Examples

### Example A: Senior PM at a Data-Driven Tech Company

**Inputs:** Senior PM, large consumer tech company, 4 rounds (PM screen + 2 product + 1 analytics + 1 leadership), gap analysis shows strong in leadership, partial in analytics depth, gap in experimental design.

**Output (abbreviated):**
```
PREP TYPES:

1. Analytical / Metrics — Priority: HIGH
   Why: This company is famous for going deep on analytical rigor. The analytics round is
   often the deciding factor at senior level. Your gap in experimental design is the highest-risk
   item in your profile.
   What it tests here: Metric definition, root cause analysis, experiment design (A/B methodology,
   power analysis, novelty effects), and causal reasoning under pressure.
   Depth expected: You're expected to catch edge cases — novelty effects, network effects on
   holdout groups, multiple testing corrections. Surface-level answers don't pass at senior.
   Prep time: 35% of total window

2. Product Sense — Priority: HIGH
   Why: Two product rounds signals this is where they look for PM quality signal.
   What it tests here: Expect "design a product for X" with a strong push on user segmentation
   and tradeoff reasoning. They weight the problem framing phase heavily — jumping to solutions
   too fast is a common fail pattern.
   Prep time: 30%

3. Leadership & Drive — Priority: HIGH
   Why: Senior = you own outcomes through others. The leadership round will probe scope,
   influence, and how you drive alignment under disagreement.
   Prep time: 25%

4. Behavioral — Priority: LOW
   Why: Usually lighter at engineering-focused companies; behavioral signals come through
   the other rounds rather than dedicated behavioral questions.
   Prep time: 10%

TIME ALLOCATION (7 days × 2 hrs = 14 hrs):
- Analytical / Metrics: 5 hrs
- Product Sense: 4 hrs
- Leadership & Drive: 3.5 hrs
- Behavioral: 1.5 hrs
```

---

### Example B: Mid-Level SWE at a Startup

**Inputs:** Mid-level SWE, Series B startup, 3 rounds (technical screen + system design + culture/behavioral), no prior gap analysis.

**Output (abbreviated):**
```
PREP TYPES:

1. Coding / Algorithms — Priority: HIGH
   Why: Technical screen is your entry ticket. At a startup, expect medium-difficulty
   problems (Leetcode medium range) — they're testing problem-solving clarity and communication
   as much as algorithmic knowledge.
   Depth expected: Arrays, hashmaps, trees, graphs, basic DP. Explain your thinking out loud.
   Prep time: 40%

2. System Design — Priority: HIGH
   Why: Startups often value system design above algorithm purity at mid-level — they want
   engineers who can reason about tradeoffs, not just solve puzzles.
   What it tests here: Design a simple but scalable system. Focus on data modeling,
   API design, and explicit tradeoff discussion. Don't over-engineer.
   Prep time: 35%

3. Behavioral — Priority: MEDIUM
   Why: Culture round at startups is often about fit and autonomy. They want to know
   if you can operate without hand-holding and collaborate without drama.
   Prep time: 25%
```

---

## Common Pitfalls

**Assuming your last interview format applies here.**
Every company is different. The PM interview at Google is not the PM interview at Stripe. Ask the recruiter about the format — most will tell you — and use that information.

**Over-weighting the type you're best at.**
Candidates naturally gravitate toward prepping what they're already strong in. This is backwards. The types you're weakest in are the ones that will fail you. Use the time allocation seriously.

**Treating behavioral as a low priority.**
"LOW" priority in the recommendation means "this won't be the deciding factor" — not "skip it." Behavioral questions that go badly can override strong performance in other rounds. Always have your top 3 stories ready.

**Not updating the recommendation when format information comes in.**
If you get new format information from the recruiter, rerun this skill with the updated input. The recommendation changes meaningfully when you know there's a dedicated analytics round vs. when that's uncertain.

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — interview-type-advisor informs how the study plan is weighted

**Feeds into:**
- `practice-coach` (interactive) — uses interview type priorities to select which question types to drill first
- `interview-day-brief` (component) — likely question themes section uses interview type breakdown
- `gap-analysis` (component) — RRP extraction includes inferred interview types which this skill refines

**Related:**
- `behavioral-story-builder` (interactive) — builds stories for behavioral and leadership types
- `estimation-drill` (interactive) — drills the case/estimation type
