---
name: interview-prep-workflow
description: Use when preparing for a job interview. Paste a job description and resume, set your available prep time, and get a personalized gap analysis, company research, and adaptive day-by-day study plan.
intent: A complete interview preparation workflow that analyzes the gap between a candidate's demonstrated experience and a role's requirements, conducts live web research on the company and competitive landscape, generates a time-boxed adaptive study plan with exact learning materials (hyperlinks, videos, articles, key concepts, and takeaways for every time slot), and coaches the candidate through role-appropriate mock practice. Every study session must include real, sourced learning materials — not placeholders. Every research section must include actual findings from live web search, not generic descriptions of what to look for. Designed to replace generic prep with a targeted, evidence-based approach calibrated to both the specific role and the candidate's actual starting point. Works for PM, SWE, Data, Marketing, Finance, BizOps, and other professional roles.
type: workflow
---

## Purpose

Generic interview prep is the enemy of good interviews. Candidates waste hours studying areas they already know, skip their real gaps because they're hard, and walk in with surface-level company knowledge that any interviewer can see through in the first five minutes.

This skill fixes that. It takes three inputs — a job description, a resume, and the number of days available — and produces:

1. A **Gap Analysis**: what you already know vs. what the role demands, ranked by priority
2. A **Research Package**: live, sourced intelligence on company, product, team, industry, and competitors — with real findings, not generic descriptions
3. An **Adaptive Study Plan**: a day-by-day schedule with exact learning materials for every time slot — specific articles, videos, documentation, and frameworks with hyperlinks, key concepts, and takeaways
4. **Practice Coaching**: role-appropriate mock questions with structured feedback on each answer

**Quality standard:** Every output must contain real, specific, sourced content. A study plan time slot that says "learn about payments" is a failure. A time slot that says "Read Stripe's payments overview (link), watch Patrick McKenzie's explain-like-I'm-5 on ACH (link), and understand the 3-party vs 4-party network distinction — here's why it matters for this role..." is the standard.

**Works for:** PM, Software Engineer, Data Scientist/Analyst, Marketing, Finance/Strategy, BizOps, and any other professional role.

---

## Key Concepts

### The Gap Analysis Framework

The core insight: a job description and a resume are two structured data models. The gap between them is the prep plan.

**Role Requirements Profile (RRP):** What the role actually needs — extracted from the JD. Includes hard skills (SQL, system design, A/B testing), soft skills (executive communication, cross-functional influence), domain knowledge (payments, consumer social, B2B SaaS), seniority signals, and implied interview types.

**Candidate Capability Profile (CCP):** What you've actually demonstrated — extracted from your resume. A skill "mentioned" is lower confidence than a skill demonstrated at scale with a quantified outcome. "Used Tableau" is weak evidence. "Built analytics dashboard serving 5M users with 60% stakeholder adoption" is strong evidence.

**Gap severity buckets:**
- **Strong (green):** Demonstrated with evidence. Minimal prep needed — just refresh talking points.
- **Partial (yellow):** Mentioned but thin — no depth, scale, or recency. Review and sharpen.
- **Gap (red):** Required by JD, not evidenced in resume. Priority learning. Don't skip these because they're uncomfortable.

### Interview Type Mapping

Different roles have different interview formats. This skill infers the likely types from the JD and seniority signals:

| Role | Core Interview Types |
|---|---|
| Product Manager | Product Sense, Analytical/Metrics, Leadership & Drive, Behavioral |
| Software Engineer | Coding/Algorithms, System Design, Behavioral |
| Data Scientist/Analyst | Analytical/Metrics, SQL/Technical, Case/Estimation, Behavioral |
| Marketing/Growth | Case/Estimation, Product Sense, Campaign Strategy, Behavioral |
| Finance/Strategy | Case/Estimation, Financial Modeling, Leadership & Drive, Behavioral |
| BizOps/Operations | Case/Estimation, Analytical/Metrics, Leadership & Drive, Behavioral |

### Time-Boxing Logic

Total available hours = days × daily hours. The study plan distributes that budget across modules, weighted by gap severity and interview type criticality. High-gap items are front-loaded. Strong areas are deprioritized or made optional. Each day ends with a short practice session tied to that day's content.

### The Research Standard

Every research track must produce real findings from live web search — not a description of what the candidate should go find. The output is the research, not instructions to do research. Every claim must cite a source. Every section must include the actual URL so the candidate can read further.

---

## Application

### Phase 0: Collect Inputs

**Required inputs:**
- **Job Description:** Full JD text (paste it in)
- **Resume:** Full resume text or detailed experience summary
- **Prep window:** Days available + hours per day

**Prompt to start:**
```
Use the interview-prep-workflow skill. Here are my inputs:

JD: [paste full job description]

Resume: [paste resume or key experience summary]

Days available: [number]
Hours per day: [number]
```

---

### Phase 1: Gap Analysis

**What happens:** Claude parses the JD into a Role Requirements Profile and the resume into a Candidate Capability Profile, then produces a ranked gap list with specific prep actions for each gap.

**Output format:**

```
ROLE: [Title] at [Company]
INFERRED INTERVIEW TYPES: [list — confirm or override]

STRONG (minimal prep needed):
✅ [Skill/competency] — Evidence: [specific example from resume]
   Talking point: [one sentence to state this confidently in an interview]

PARTIAL (review and sharpen):
⚠️ [Skill/competency] — Demonstrated but thin. Gap: [what's missing]
   What to do: [specific sharpening action]

GAPS (priority learning):
🔴 [Skill/competency] — Required by JD, not evidenced. Type: [Knowledge / Framing]
   Priority: [High/Med] — [why this will be probed]
   What to do: [specific learning action — will be expanded in study plan]

OVERALL READINESS SIGNAL: [Strong / Competitive / Stretch]
```

---

### Phase 2: Research Package

**Standard:** Every track must contain real findings from live web search. Every section must include actual URLs. Do not describe what to research — produce the research.

**Output format per track:**

```
TRACK [N] — [Track Name]
Last searched: [date]

[3–5 paragraphs of actual synthesized findings — specific facts, quotes, dates, numbers]

Key sources:
- [Title] — [URL]
- [Title] — [URL]
- [Title] — [URL]

What this means for your candidacy:
[2–3 sentences connecting findings directly to the candidate's background and talking points]
```

**Track 1 — Company Overview**

Search for: recent news, earnings calls or investor updates, leadership changes, funding announcements, headcount signals, strategic pivots in the last 12 months.

Produce: the company's current moment in 3–5 paragraphs. Not their About page — what is happening *right now*. What did the CEO say in the last public interview? What did they announce at their last conference? What do recent Glassdoor reviews say about the internal culture? Cite every claim.

**Track 2 — Product Deep Dive**

Search for: product changelog, engineering blog, recent feature launches, App Store/G2/Trustpilot reviews, demo videos, product teardowns by analysts or journalists.

Produce: what the product actually does vs. what marketing says, where the product is strong, where users complain, what shipped recently and what it signals about roadmap direction. Include direct quotes from user reviews with source links.

**Track 3 — Team & Org Research**

Search for: hiring manager's LinkedIn, their prior companies and roles, any blog posts, conference talks, podcast appearances, or published writing. Search the team's engineering or product blog for recent posts. Look at current open roles on the team as a signal of what they're building.

Produce: a profile of the hiring manager (background, what they've built, what they publicly care about), the team's recent published work with links, and 2–3 things the team appears to value based on public signals. This is the most differentiating research — do it thoroughly.

**Track 4 — Industry Analysis**

Search for: market size reports, analyst coverage, recent industry news, regulatory developments, major funding rounds in the space, competitor earnings calls.

Produce: current market size and growth rate with source, the 2–3 most important trends reshaping the industry right now with specific examples and dates, and where the biggest value is shifting. Be specific — "the payments industry is growing" is not research. "Cross-border payment volume grew 17% YoY to $156B in 2024 according to McKinsey's Global Payments Report (link)" is research.

**Track 5 — Competitor Analysis**

Search for: top 3–5 competitors by name, recent competitive moves (funding, product launches, pricing changes), G2 comparison pages, analyst positioning reports, any recent head-to-head coverage in trade press.

Produce for each competitor: their primary positioning vs. the target company, their strongest differentiator, where the target company wins against them, and any recent competitive moves. Include a positioning matrix. Cite sources for every claim.

**Track 6 — Interview Intelligence**

Search for: Glassdoor interview reviews for this company and role title, Blind threads, Levels.fyi interview reports, Reddit posts (r/cscareerquestions, r/productmanagement), LinkedIn posts from people who interviewed there recently.

Produce: actual reported question themes with frequency signals, interview format details (number of rounds, format of each), what past candidates say differentiated strong performers, common traps or surprises, and typical timeline from screen to offer. Quote actual Glassdoor reviews where useful (paraphrased, not verbatim).

---

### Phase 3: Adaptive Study Plan

**Standard:** Every time slot must contain:
1. The exact topic and why it matters for this specific role
2. At least 2–3 specific learning resources with hyperlinks (articles, videos, documentation, courses)
3. The key concepts to extract from each resource
4. A concrete takeaway — what you should be able to explain or do after this session
5. A practice prompt to test yourself at the end

Do not produce a skeleton. Do not use placeholders. Every slot is a complete, actionable learning session a candidate can execute without further research.

**Output format:**

```
STUDY PLAN — [Role] at [Company]
Total hours: [days × hrs/day]
Priority logic: [1–2 sentences on how the plan is weighted]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DAY [N] — [Theme]
Total: [X hrs]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SESSION 1 — [Topic] ([X min])
Why this matters: [1–2 sentences connecting this topic to the specific role and gap]

Learning materials:
1. [Title] — [URL]
   What to extract: [specific concepts, frameworks, or facts to pull from this resource]

2. [Title] — [URL]
   What to extract: [specific concepts or sections to focus on]

3. [Title] — [URL] (optional — if time allows)
   What to extract: [what the extra depth adds]

Key concepts to understand after this session:
- [Concept 1]: [1–2 sentence explanation of what it is and why it matters]
- [Concept 2]: [explanation]
- [Concept 3]: [explanation]

Takeaway: After this session you should be able to [specific, testable capability].

Self-test: [A specific question or prompt to verify you've absorbed the material —
e.g., "Explain the difference between authorization and settlement to someone without
a payments background" or "Draw the 4-party payment network from memory"]

---

SESSION 2 — [Topic] ([X min])
[same structure]

---

SESSION 3 — Daily Practice (15–20 min)
Interview type: [type tied to today's content]
Question: [specific practice question relevant to today's topic]
What to focus on: [which scoring dimension to prioritize today and why]
```

---

### Phase 4: Practice Coaching

**What happens:** Claude runs role-appropriate mock interview questions with structured feedback.

**To start a practice session:**
```
Run a practice session. Role: [PM/SWE/Data/etc.].
Interview type: [Product Sense / Behavioral / System Design / etc.].
Difficulty: [Entry / Mid / Senior / Staff+].
```

**Session flow:**
1. Claude presents a question tailored to the role and identified gaps
2. Candidate writes response
3. Claude scores on four dimensions: Structure, Relevance, Depth, Delivery (1–5 each)
4. Claude provides written feedback with specific improvement suggestions
5. Candidate can retry or move to next question

**The most common failure modes by interview type:**

*Product Sense:* Jumping to solutions before defining the problem. Missing the "why" behind the user need. Forgetting to prioritize across solutions.

*Behavioral (STAR):* Situation taking too long. Action staying at "we" level. Result not quantified. No reflection.

*Analytical/Metrics:* Defining a metric without explaining what it captures and misses. Not doing a root cause tree before jumping to hypotheses.

*System Design:* Starting with components before establishing requirements and scale. Ignoring failure modes and tradeoffs.

*Case/Estimation:* Going silent during math. Making up numbers with no reasoning. Not pressure-testing the answer.

---

### Phase 5: Interview Day Brief

**Generated the day before the interview.** Contains:
- Company snapshot (3-paragraph summary)
- 3 strongest talking points mapped to role requirements
- 3 highest-risk areas with bridge answers
- Likely question themes by interview type
- 5 specific, non-Googleable questions to ask the interviewer
- Behavioral story bank headline list

**To generate:**
```
Generate my Interview Day Brief for [role] at [company].
```

---

## Examples

### Example: What a Strong Study Plan Session Looks Like

**Weak (placeholder — unacceptable):**
```
DAY 1, Session 1 — Payments fundamentals (45 min)
- Learn about how payments work
- Read some articles on Stripe's product
```

**Strong (sourced, actionable — the required standard):**
```
SESSION 1 — Payment Network Fundamentals (45 min)
Why this matters: Stripe Commerce Systems sits at the center of how money moves between
merchants, banks, and card networks. You will be asked to discuss billing architecture
and commercial constructs. Without understanding the underlying rails, your answers will
be surface-level.

Learning materials:
1. "How Card Payments Work" — Stripe's official explainer
   https://stripe.com/guides/payment-methods-guide
   What to extract: The 4-party network (cardholder → issuing bank → card network →
   acquiring bank → merchant). The authorization → clearing → settlement flow.
   The distinction between gross and net settlement.

2. "Payments 101" — a16z fintech primer
   https://a16z.com/payments-101-for-founders/
   What to extract: Why interchange exists, how it's calculated, why it matters for
   platform pricing decisions.

3. Patrick McKenzie on ACH and bank transfers (Bits About Money newsletter)
   https://www.bitsaboutmoney.com/archive/the-ach-network/
   What to extract: Why ACH is slower than card rails, what "pull" vs "push" payments
   mean, and when Stripe would route to ACH vs card.

Key concepts after this session:
- Authorization vs. settlement: Authorization is the real-time approval (milliseconds).
  Settlement is the actual movement of funds (1–3 days). The gap between them is where
  fraud, disputes, and float live.
- Interchange: The fee the issuing bank charges per transaction. Typically 1.5–2.5% for
  consumer cards. This is why Stripe's pricing exists at ~2.9% — they're covering
  interchange plus their own margin.
- Gross vs. net settlement: Gross = Stripe passes the full transaction amount to the
  merchant, bills separately. Net = Stripe deducts fees before passing funds. Different
  commercial constructs with different rev rec implications.

Takeaway: You should be able to explain how a $100 purchase flows from a customer's
card tap to a merchant's bank account — naming every party and what they do.

Self-test: Draw the 4-party network from memory. Label each party. Annotate where
fees are taken and by whom. If you can't do this cleanly, re-read resource 1.
```

---

## Common Pitfalls

**Producing placeholder study plans.**
"Read about X" is not a study plan. Every session must have specific resources with links, key concepts, and a self-test. Generic content is a failure of this skill.

**Research that describes instead of delivers.**
"Look at Glassdoor for interview feedback" is not research output. Actual Glassdoor findings with quoted themes and source links is research output.

**Skipping the self-test.**
The self-test at the end of each session is what converts reading into retention. It's not optional. If the candidate can't pass the self-test, they haven't learned the material — they've just read it.

**Studying strengths instead of gaps.**
The plan must be weighted toward red and yellow gaps. Sessions on strong areas are optional or minimal.

**Generic questions in the practice session.**
Practice questions must reference the specific company, role, and domain. "Design a product" is generic. "Design a feature that helps Stripe's enterprise customers migrate from a competitor's billing system without disrupting their revenue recognition" is specific.

---

## References

**Frameworks used:**
- STAR method — behavioral story structure
- CIRCLES method — product sense structure
- MECE — case and estimation structure
- Root Cause Tree — analytical and metrics structure
- ASC 606 — revenue recognition standard

**Related skills:**
- `gap-analysis` (component) — standalone gap analysis
- `company-research-brief` (component) — deep single-company research
- `behavioral-story-builder` (interactive) — guided STAR story construction
- `interview-type-advisor` (interactive) — interview type prioritization
- `estimation-drill` (interactive) — Fermi estimation coaching
- `practice-coach` (interactive) — scored mock interview sessions
- `system-design-primer` (component) — distributed systems reference
- `interview-day-brief` (component) — night-before consolidation
