---
name: interview-day-brief
description: Use the night before an interview. Generates a consolidated brief — strongest talking points, highest-risk areas, likely questions, and questions to ask. Consolidation only, no new learning.
intent: Synthesizes all prior prep work into a focused, scannable brief designed to be read the night before or morning of the interview. Does not introduce new content — it surfaces and sharpens what you've already learned. Covers: company snapshot, your 3 strongest talking points mapped to role requirements, your 3 highest-risk areas with bridge answers, likely question themes, 5 specific questions to ask, and your behavioral story bank summary. Used as the final phase of interview-prep-workflow or standalone after completing research and gap analysis.
type: component
---

## Purpose

The night before the interview is not the time to learn new things. It's the time to consolidate.

Candidates who stay up reading about the company until midnight walk in tired and scattered. Candidates who read a clean, focused brief, review their top stories, and get a full night of sleep walk in sharp.

This skill generates that brief. It is designed to be read in 20–30 minutes and then put down. Everything in it should feel familiar — because you've already done the work. The brief's job is to bring it all to the surface in one clean pass so nothing gets lost.

**Input:** The outputs from gap-analysis, company-research-brief, and behavioral-story-builder (or your own prep notes in any format).

**Output:** A one-page scannable brief with six sections.

**Time to read:** 20–30 minutes. Then close it and trust your prep.

---

## Key Concepts

### The Night-Before Principle

New information the night before an interview creates anxiety, not confidence. Your brain needs consolidation time — sleep is when it cements what you've learned. The interview day brief is calibrated to this:

- Everything in the brief is something you've already worked through
- Nothing should be a surprise
- The goal is activation, not acquisition

If reading the brief reveals something you didn't know, that's a signal your earlier prep had a gap — not an invitation to do a late-night research session. Acknowledge it, and walk in with what you have.

### The Bridge Answer

For every high-risk area (a gap or partial from your gap analysis), you need a bridge answer — an honest, confident response that connects your adjacent experience to the gap, rather than pretending the gap doesn't exist.

Bridge answer anatomy:
1. Acknowledge the specific experience you don't have
2. Connect it to adjacent experience you do have
3. Describe how you'd close the gap quickly in the role

Example (knowledge gap — payments domain):
> "I haven't owned a payments product directly, but I've worked extensively with payment flows in adjacent contexts — orchestrating CRM integrations across 7 enterprise systems where payment state had to be tracked across partial failures and rollbacks. I understand the operational complexity of financial data integrity, and I've spent the last few weeks going deep on payment authorization flows, settlement, and ASC 606. I'd lean hard into that learning in the first 30 days."

A bridge answer does not hide the gap. It shows self-awareness, relevant adjacency, and a plan. Interviewers respect honesty far more than a candidate who claims expertise they don't have.

### Five Questions to Ask

The questions you ask at the end of an interview are not a formality — they're the last impression you leave. Strong questions signal strategic thinking, genuine curiosity, and that you're already thinking like a member of the team.

Criteria for a strong interviewer question:
- Not Googleable (no "what does your company do")
- Specific to the team, role, or current challenge (not generic)
- Shows you've done real research (references something concrete)
- Opens a real conversation rather than inviting a canned response

Avoid: "What does success look like in this role?" (overused). "What's the culture like?" (too vague). "What are the biggest challenges?" (too broad).

---

## Application

### Generate the Interview Day Brief

Provide your accumulated prep context — gap analysis output, research brief notes, story bank headlines, and any other prep you've done. Claude will synthesize into the six-section brief below.

**Prompt:**
```
Generate my Interview Day Brief.

Role: [Title] at [Company]

Gap analysis summary: [paste your Strong / Partial / Gap list, or summarize]
Research notes: [paste key findings from company-research-brief, or summarize]
Stories prepared: [list the behavioral story topics you've built]
Interview format: [what you know about the rounds — e.g., "2 PM rounds, 1 analytics round, 1 leadership"]
```

---

### Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW DAY BRIEF
[Role] at [Company] — [Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMPANY SNAPSHOT (read once, then trust it)
[3 sentences. What the company does, where it is right now, and what it's betting on.
Not a history — a current moment summary.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

YOUR 3 STRONGEST TALKING POINTS
These are your proof points — the evidence that you belong in this role.
Lead with these when given an open-ended question.

1. [Accomplishment] → [Why it maps to this role]
   Key number or outcome: [quantified result]
   One-sentence delivery: "[how you'd say it in an interview]"

2. [Accomplishment] → [Why it maps to this role]
   Key number or outcome: [quantified result]
   One-sentence delivery: "[how you'd say it in an interview]"

3. [Accomplishment] → [Why it maps to this role]
   Key number or outcome: [quantified result]
   One-sentence delivery: "[how you'd say it in an interview]"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

YOUR 3 HIGHEST-RISK AREAS
These are the gaps or partials most likely to be probed.
Don't avoid them — have the bridge answer ready.

1. [Gap or partial] — Bridge answer:
   "[Your 2–3 sentence honest, confident response]"

2. [Gap or partial] — Bridge answer:
   "[Your 2–3 sentence honest, confident response]"

3. [Gap or partial] — Bridge answer:
   "[Your 2–3 sentence honest, confident response]"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LIKELY QUESTION THEMES
Based on role type, gap analysis, and interview intelligence.

By interview type:
- [Interview type]: [2–3 likely question themes]
- [Interview type]: [2–3 likely question themes]
- ...

Watch for: [any specific traps or high-signal areas from Track 6 research]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

YOUR STORY BANK (headline list)
Quick-reference for behavioral and leadership questions.

"[Story title / competency]" → [One-line hook: what happened and what you did]
"[Story title / competency]" → [One-line hook]
"[Story title / competency]" → [One-line hook]
...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

QUESTIONS TO ASK YOUR INTERVIEWERS
One per interviewer. Use the one that fits best.

Q1 (for hiring manager):
"[Specific question about team priorities, current challenge, or what great looks like in year 1]"

Q2 (for PM/IC interviewer):
"[Question about how the team makes decisions, what they're shipping, or a product challenge]"

Q3 (for cross-functional partner or senior leader):
"[Question about company strategy, the role's XFN context, or what the org is optimizing for]"

Q4 (reserve):
"[Backup question — shows strategic depth]"

Q5 (closing):
"[Question about next steps or timeline — practical, not anxious]"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LOGISTICS REMINDER
- Interview time: [time + timezone]
- Format: [video / on-site / phone]
- Number of rounds today: [number]
- Names and titles of interviewers (if known): [list]
- Anything to bring or prepare: [portfolio, work samples, etc.]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Examples

### Example: Strongest Talking Point

**Weak version (no connective thread):**
> "I launched a CRM integration across 7 enterprise systems."

**Strong version (mapped to role):**
> Talking point: CRM API integration → maps to platform PM role requiring XFN orchestration at scale
> Key number: $30M+ savings, 7+ systems integrated
> Delivery: "I architected the API integration connecting 7 enterprise CRM systems — the kind of platform work where the PM's job is to make the technical complexity invisible to the end user while holding the contract between 4+ engineering teams. That's what I'd bring to this role."

### Example: Bridge Answer

**Gap:** No direct payments domain experience.

**Bridge answer:**
> "I haven't owned a payments product, but I've been close to financial infrastructure in adjacent ways — orchestrating data flows across enterprise systems where consistency and failure recovery were critical, and working with finance teams on $36M in cost recovery where precision in tracking and attribution was non-negotiable. I've also spent the last two weeks going deep on payment authorization flows, rev rec, and the billing construct differences between subscription and usage-based models. That's where I'd lean in hardest in the first 60 days."

### Example: Strong Interviewer Question

**Weak:** "What's the biggest challenge the team is facing?"

**Strong (for a billing platform PM role):**
> "I've been reading about how Stripe is thinking about gross settlement as a new commercial construct — and the orchestration complexity of handling partial failures in a multi-party bundle seems genuinely hard. Is that the central systems challenge right now, or is the harder problem actually the commercial contract modeling upstream?"

This question signals: deep product research, systems thinking, and genuine engagement with the unsolved problem.

---

## Common Pitfalls

**Adding new research the night before.**
The brief is a consolidation tool, not a last-minute cramming tool. If you find yourself reading new content the night before, you're using it wrong. Close it. Go to sleep.

**Reading the brief passively.**
The brief works best when you engage with it actively. For each talking point, say it out loud once. For each bridge answer, say it out loud once. Hearing yourself say the words is different from reading them.

**Using generic questions to ask.**
Five minutes spent crafting specific questions for each interviewer is worth more than an hour of additional technical prep. The questions you ask are the last impression you leave. Make them specific.

**Preparing 10 stories instead of 3 deep ones.**
It's better to have 3 stories you can deliver cold — with full context, clear personal ownership, quantified results, and honest reflection — than 10 stories that blur together under pressure. The brief should surface your 3 sharpest, not rehearse everything.

**Forgetting the logistics section.**
You'd be surprised how many candidates show up to the wrong Zoom link, forget who they're meeting, or don't know the interview format. The logistics reminder is not a joke. Fill it in.

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — interview-day-brief is Phase 5, the final deliverable

**Synthesizes output from:**
- `gap-analysis` (component) — strongest talking points + highest-risk areas
- `company-research-brief` (component) — company snapshot + connective threads
- `behavioral-story-builder` (interactive) — story bank headline list
- `interview-type-advisor` (interactive) — likely question themes by interview type
