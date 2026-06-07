---
name: gap-analysis
description: Use when you have a job description and a resume and want to know exactly where you're strong, where you're thin, and where the real gaps are — ranked by interview risk.
intent: Parses a job description into a Role Requirements Profile and a resume into a Candidate Capability Profile, then produces a ranked gap list across hard skills, soft skills, domain knowledge, and seniority signals. The gap list is the foundation of every other interview prep activity — it tells you where to spend your limited prep time. Used standalone or as the first phase of interview-prep-workflow.
type: component
---

## Purpose

The gap between a job description and a resume is the prep plan. Most candidates never make this gap explicit — they study generic content and hope for the best. This skill forces the comparison and surfaces it as a ranked, actionable list.

The output answers three questions:
1. Where are you genuinely strong — and how do you prove it fast?
2. Where do you have partial coverage — and what's the thin spot?
3. Where are the real gaps — and which ones does the interviewer care about most?

This is not a resume review. It is not career coaching. It is a diagnostic — a targeted readout of where you stand relative to *this specific role at this specific company*, so every minute of prep goes to the right place.

---

## Key Concepts

### Role Requirements Profile (RRP)

A structured extraction of what the job description actually demands. Not just the bullet points — the signal beneath them.

**RRP includes:**
- **Hard skills:** Technical, functional, or tool-based (SQL, system design, A/B testing, financial modeling, Salesforce)
- **Soft skills and competencies:** Behavioral expectations (executive communication, cross-functional influence, ambiguity tolerance, managing without authority)
- **Domain knowledge:** Industry or product familiarity (payments, consumer social, B2B SaaS, healthcare, enterprise software)
- **Seniority signals:** Scope of ownership, team size, stakeholder complexity, IC vs. management track
- **Implicit requirements:** Things the JD doesn't state but the role clearly demands (e.g., "work across 10+ product teams" implies strong influence skills even if the JD doesn't say "influence")

Read JDs generously. "Nice to have" requirements often reveal what the team actually wants, especially when listed early.

### Candidate Capability Profile (CCP)

A structured extraction of what your resume actually demonstrates. The key word is *demonstrates* — not lists, not claims.

**Evidence quality hierarchy (highest to lowest):**
1. Quantified outcome at scale ("built dashboard serving 5M users, 60% adoption")
2. Quantified outcome without scale ("reduced processing time by 40%")
3. Described ownership with context ("led cross-functional initiative across 3 orgs")
4. Claimed skill with no evidence ("strong analytical skills")
5. Skill listed in a skills section with no proof

The higher the evidence quality, the more confident the "Strong" assessment. Low evidence quality for a required skill = a Partial, even if you genuinely have the skill.

### Gap Severity Buckets

**Strong (✅):** The skill is required by the JD *and* demonstrated in the resume with evidence. Prep need: refresh your talking points, practice stating the evidence concisely.

**Partial (⚠️):** The skill is present in the resume but the evidence is thin — no scale, no recency, no quantified outcome, or mentioned only in passing. Prep need: sharpen the framing, find a stronger story, or acknowledge the gap honestly.

**Gap (🔴):** The skill is required by the JD and not evidenced in the resume. Two subtypes matter:
- **Knowledge gap:** You genuinely don't know this. Requires actual study time.
- **Framing gap:** You have the experience but haven't told the story. Faster to close — it's a narrative problem, not a knowledge problem.

Always diagnose which type before deciding how to prep.

### Readiness Signal

A high-level summary across all gaps:

- **Strong:** Core requirements map well. Prep is sharpening, not learning from scratch.
- **Competitive:** You have the foundation, with 2–4 meaningful gaps. Focused prep will move the needle significantly.
- **Stretch:** Significant gaps across multiple requirements. Be strategic — prioritize ruthlessly. Don't try to close everything.

Readiness signal is not a prediction of interview outcome. It's a calibration of how much work you have ahead of you.

---

## Application

### Step 1: Extract the Role Requirements Profile

Paste the full job description. Extract into these categories:

```
ROLE REQUIREMENTS PROFILE
Role: [Title] at [Company] — [Team/Org if mentioned]
Seniority: [IC Level / Manager / Director / VP+]

Hard Skills Required:
- [skill] [Required / Preferred]
- ...

Soft Skills / Competencies Required:
- [competency] [Required / Preferred]
- ...

Domain Knowledge Required:
- [domain] [Required / Preferred]
- ...

Implicit Requirements (read between the lines):
- [what the JD implies but doesn't state directly]
- ...

Interview Types Likely (inferred):
- [see interview-type-advisor for full mapping]
```

### Step 2: Extract the Candidate Capability Profile

Paste the full resume. Extract into the same categories, with evidence quality scores:

```
CANDIDATE CAPABILITY PROFILE

Hard Skills Demonstrated:
- [skill] — Evidence: [specific example] — Quality: [1–5]
- ...

Soft Skills Demonstrated:
- [competency] — Evidence: [specific example] — Quality: [1–5]
- ...

Domain Experience:
- [domain] — Context: [company/role where demonstrated] — Depth: [surface/working/deep]
- ...

Seniority Signals:
- Largest team managed: [number]
- Largest scope: [org span, user/revenue scale]
- Stakeholder level: [peers / directors / VPs / C-suite]
```

### Step 3: Produce the Gap Analysis

Compare RRP to CCP item by item. Output:

```
GAP ANALYSIS
Role: [Title] at [Company]
Readiness Signal: [Strong / Competitive / Stretch]

STRONG — Demonstrated with evidence (minimal prep):
✅ [Skill] — Evidence: "[specific quote or example]"
   Prep: State this clearly and concisely. Don't undersell it.

PARTIAL — Present but thin (review and sharpen):
⚠️ [Skill] — Demonstrated in [context] but missing [depth / scale / recency / quantification]
   Prep: [specific sharpening action — find a better story, add a number, frame as ownership vs. contribution]

GAPS — Required, not evidenced (priority prep):
🔴 [Skill] — Required: [evidence from JD]. Gap type: [Knowledge / Framing]
   Priority: [High / Med] — [one sentence on why this will be probed]
   Prep: [specific learning action or framing approach]
```

### Step 4: Prioritize the Gap List

Not all gaps are equal. Rank gaps by:
1. How explicitly required in the JD (required > preferred)
2. How likely to be probed in the interview (core competency > nice-to-have)
3. How fast it can realistically be closed in your available time

Gaps that are high-priority and closable in your window get the most time. Gaps that are high-priority and not closable in your window need a "bridge answer" — an honest framing that connects your adjacent experience to the gap, rather than pretending the gap doesn't exist.

---

## Examples

### Example: PM Role at a Fintech Platform Company

**JD signal (abbreviated):** "5+ years PM experience in payments or financial infrastructure. Experience with billing systems, revenue recognition, and enterprise self-serve. Strong analytical skills — ability to define and measure product success metrics. Cross-functional leadership in a matrixed org."

**Resume signal (abbreviated):** 7 years total experience, PM title 2 years (5 years Sr. Ops Manager). Launched consumer subscription product (0→8M subscribers). Built AI Resolution tool (60% containment, $36M savings). CRM API integration across 7 systems ($30M savings). M.S. Business Analytics. No direct payments or billing systems work.

**Gap Analysis output:**

```
Readiness Signal: COMPETITIVE

STRONG:
✅ Cross-functional leadership — Evidence: CRM integration across 7 systems, 3 orgs, multiple vendors
✅ Metrics-driven product work — Evidence: 60% containment rate, $36M savings, $195M revenue protection
✅ Analytical foundation — Evidence: M.S. Business Analytics, built self-serve ML platform for 5M advertisers
✅ Consumer product at scale — Evidence: Meta Verified 0→8M subscribers

PARTIAL:
⚠️ Enterprise self-serve motion — Operated in enterprise context (CRM, APIs) but not as PM owning the
   self-serve funnel end-to-end. Framing gap, not knowledge gap.
   Prep: Reframe CRM integration as a self-serve platform problem. What did the API design enable
   for enterprise customers without hand-holding?
⚠️ PM ownership narrative — Title only 2 years; prior 5 years in Ops.
   Prep: Lead with "de facto PM" framing. Emphasize product decision ownership in Ops context.

GAPS:
🔴 Payments / financial infrastructure domain — Not evidenced. Gap type: Knowledge.
   Priority: HIGH — Payments companies probe domain fluency. Surface-level answers fail.
   Prep: Learn payment flow fundamentals (authorization, clearing, settlement), revenue recognition
   basics (ASC 606), and billing construct types (subscription, usage-based, hybrid).
🔴 System design for platform products — Not demonstrated in resume. Gap type: Knowledge + Framing.
   Priority: MED — Platform PMs are expected to speak to architectural tradeoffs, not just features.
   Prep: Learn the 4-layer control plane pattern (registration → orchestration → enrichment → serving).
   Practice explaining a design decision and its tradeoffs in plain language.
```

---

### Example: Framing Gap vs. Knowledge Gap

**JD requires:** "Experience driving alignment across engineering, design, and data science."

**Resume says:** "Collaborated with engineering and design on product launches."

**This is a framing gap, not a knowledge gap.** The experience exists. The story is weak.

Bad prep: Study influence frameworks (unnecessary — you have the experience).
Good prep: Find the specific moment where alignment broke down and you rebuilt it. What was the disagreement? What did *you* do? What was the outcome? That's the story.

The gap isn't the experience — it's the evidence quality. "Collaborated" is a 1/5 evidence score. "Resolved a 3-week engineering/design standoff by proposing a phased MVP that let both teams validate their core assumptions — shipped in 6 weeks" is a 4/5.

---

## Common Pitfalls

**Treating "nice to have" as optional.**
JD language is deliberately softened. "Preferred: experience with SQL" at a data-driven company means "we will probe this." Read preferred requirements as soft requirements.

**Counting a skill listed in a skills section as evidence.**
"Skills: Python, SQL, Tableau" is not evidence. It is a claim. Evidence is "built a Tableau dashboard that became the primary reporting tool for the analytics org." Don't inflate your CCP with unsupported claims.

**Diagnosing every gap as a knowledge gap.**
Most experienced candidates have more framing gaps than knowledge gaps. Before you spend 3 hours learning a framework, ask: do I already have the experience and just haven't told the story well? Framing gaps close in 30 minutes. Knowledge gaps take hours.

**Treating the gap list as fixed.**
The gap list is a hypothesis. As you research the company and practice your answers, you'll learn more about what the role actually values. Update the list. The first pass is based on the JD — the second pass is based on what you learn from research and early conversations.

**Building the CCP from your job titles, not your actual work.**
A "Senior Product Operations Manager" who owned roadmap prioritization, shipped a major product, and drove revenue outcomes has a stronger CCP than a "Product Manager" who maintained a backlog. Build the CCP from what you did, not what you were called.

---

## References

**Used by:**
- `interview-prep-workflow` (workflow) — gap-analysis is Phase 1 of the full prep pipeline

**Feeds into:**
- `interview-type-advisor` (interactive) — uses RRP to infer interview types
- `behavioral-story-builder` (interactive) — uses gap list to identify which competencies need stories
- `company-research-brief` (component) — uses company/domain gaps to focus research
- `practice-coach` (interactive) — uses gap list to prioritize which question types to drill first

**Frameworks:**
- Evidence quality hierarchy adapted from PM interviewing best practices
- Gap severity framework (Strong / Partial / Gap) original to this skill set
