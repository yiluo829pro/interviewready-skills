# InterviewReady Skills

**AI-powered interview prep skills for Claude — role-specific, gap-driven, and time-calibrated.**

[![Skills](https://img.shields.io/badge/skills-8-informational?style=flat-square)](https://github.com/your-username/interviewready-skills)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

---

Generic interview prep doesn't work. Candidates study what they already know, skip their real gaps, and walk into interviews with surface-level company knowledge that any interviewer sees through in five minutes.

InterviewReady Skills fix that. Paste a job description and your resume, set your available prep time — and get a personalized gap analysis, targeted company research, an adaptive day-by-day study plan, and AI-coached practice sessions. All calibrated to *this specific role* and *your actual starting point*.

**Works for:** PM, SWE, Data Scientist/Analyst, Marketing, Finance/Strategy, BizOps, and any other professional role.

**Built on:** Claude Skills — upload to Claude Desktop/Web and use immediately. Compatible with Claude Code and any AI agent that reads structured knowledge.

---

## Start Here

**Fastest path:**

1. Download [`interview-prep-workflow.zip`](https://github.com/your-username/interviewready-skills/releases/latest/download/interview-prep-workflow.zip)
2. Upload to Claude Skills
3. Start a new conversation and say:

```
Use the interview-prep-workflow skill.

JD: [paste your job description]
Resume: [paste your resume]
Days available: [number]
Hours per day: [number]
```

That's it. The workflow runs the full pipeline: gap analysis → company research → adaptive study plan → practice coaching → interview day brief.

---

## The 8 Skills

### Workflow (1) — The Full Pipeline

| Skill | What It Does | When to Use |
|---|---|---|
| **[interview-prep-workflow](skills/interview-prep-workflow/SKILL.md)** | End-to-end prep: gap analysis → research → study plan → practice → day-of brief | Starting a new interview prep cycle |

### Component (4) — Reference and Output Tools

| Skill | What It Does | When to Use |
|---|---|---|
| **[gap-analysis](skills/gap-analysis/SKILL.md)** | Parse JD vs. resume into ranked Strong / Partial / Gap list | Understanding exactly where to focus prep time |
| **[company-research-brief](skills/company-research-brief/SKILL.md)** | 6-track research briefing: company, product, team, industry, competitors, interview intel | Deep-diving a specific company before any interview round |
| **[system-design-primer](skills/system-design-primer/SKILL.md)** | Distributed systems concepts, tradeoffs, and patterns — for SWE and technical PM roles | Prepping for system design rounds or platform PM interviews |
| **[interview-day-brief](skills/interview-day-brief/SKILL.md)** | Consolidated one-page brief: talking points, risk areas, likely questions, questions to ask | The night before the interview — consolidation only, no new learning |

### Interactive (3) — Guided Coaching Sessions

| Skill | What It Does | When to Use |
|---|---|---|
| **[interview-type-advisor](skills/interview-type-advisor/SKILL.md)** | Recommends which interview types to prep for and how to allocate time across them | Early in prep — before building your study plan |
| **[behavioral-story-builder](skills/behavioral-story-builder/SKILL.md)** | Guided STAR story construction with coaching on ownership, quantification, and delivery | Building stories for behavioral and leadership competencies |
| **[estimation-drill](skills/estimation-drill/SKILL.md)** | Fermi estimation and market sizing practice with step-by-step coaching | Prepping for case/estimation rounds (PM, Strategy, BizOps, Finance) |
| **[practice-coach](skills/practice-coach/SKILL.md)** | Role-appropriate mock questions with 4-dimension scoring and specific feedback | Daily practice sessions throughout the prep window |

---

## Three-Tier Architecture

```
┌──────────────────────────────────────────────────────────┐
│  WORKFLOW SKILL (1)                                      │
│  interview-prep-workflow                                 │
│  Complete end-to-end prep pipeline                       │
│  Timeline: full prep window (1 day to 3 weeks)           │
└──────────────────────────────────────────────────────────┘
                       ↓ orchestrates
┌──────────────────────────────────────────────────────────┐
│  INTERACTIVE SKILLS (3)                                  │
│  interview-type-advisor  •  behavioral-story-builder     │
│  estimation-drill  •  practice-coach                     │
│  Guided coaching with adaptive questions                 │
│  Timeline: 30–90 minutes per session                     │
└──────────────────────────────────────────────────────────┘
                       ↓ uses
┌──────────────────────────────────────────────────────────┐
│  COMPONENT SKILLS (4)                                    │
│  gap-analysis  •  company-research-brief                 │
│  system-design-primer  •  interview-day-brief            │
│  Templates and reference outputs                         │
│  Timeline: 20–90 minutes per use                         │
└──────────────────────────────────────────────────────────┘
```

---

## Install Options

### Claude Desktop / Claude Web (Easiest)

Download individual skill ZIPs from the [Releases page](https://github.com/your-username/interviewready-skills/releases/latest).

Upload each ZIP to Claude → Settings → Skills → Upload Skill.

**Starter pack** (workflow + gap analysis + practice coach — the three essentials):
[`interviewready-starter-pack.zip`](https://github.com/your-username/interviewready-skills/releases/latest/download/interviewready-starter-pack.zip)

**Full pack** (all 8 skills):
[`interviewready-all-skills.zip`](https://github.com/your-username/interviewready-skills/releases/latest/download/interviewready-all-skills.zip)

### Claude Project (Personal Use — No Upload Needed)

1. Create a new Claude Project
2. Open any SKILL.md file from this repo
3. Paste the contents as your Project instructions
4. Start a conversation in that Project

Best for: using a single skill as your personal assistant without needing to manage uploads.

### Claude Code (Terminal)

```bash
git clone https://github.com/your-username/interviewready-skills.git
cd interviewready-skills
claude "Use skills/interview-prep-workflow/SKILL.md to prep me for this interview. JD: [paste JD]"
```

---

## Design Philosophy

**ABC — Always Be Coaching.** Every skill explains the *why* behind the framework, not just the *what*. When you finish a gap analysis, you understand why evidence quality matters — not just what the Strong/Partial/Gap categories mean. When you finish a practice session, you understand what the interviewer was evaluating — not just what score you got. The goal is for you to walk out of prep sessions knowing more than when you walked in.

**Gap-driven, not generic.** The prep plan is built from the delta between your resume and the JD — not from a generic "how to interview" template. This means your time goes to your actual gaps, not to things you already know.

**Honest over optimistic.** If your gap analysis shows a Stretch readiness signal, the skill tells you. If a practice score is a 2/5, it says so and explains why. Comfortable feedback that doesn't change your prep is worse than no feedback at all.

---

## Skill Structure

Every skill follows the same format:

```
## Purpose        — What this skill does and when to use it
## Key Concepts   — The frameworks and reasoning behind the skill
## Application    — Step-by-step instructions with concrete prompts
## Examples       — Real-world cases showing good and bad outputs
## Common Pitfalls — What to avoid and why
## References     — Related skills and how they connect
```

---

## Contributing

Found a gap? Have a framework worth adding?

- Open an issue with your suggestion
- Submit a pull request — see [CONTRIBUTING.md](CONTRIBUTING.md)
- Skill ideas welcome: additional role types, interview types not yet covered, company-specific prep modules

See [CONTRIBUTING.md](CONTRIBUTING.md) for skill format standards and validation criteria.

---

## Related

- [InterviewReady Web App](https://interviewready.app) *(coming soon)* — the full product experience built on this methodology
- [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) — the PM Skills repo that inspired this structure

---

## License

CC BY-NC-SA 4.0 — free for personal use, share-alike required, non-commercial.

See [LICENSE](LICENSE) for full terms.

---

*Built with Claude. Designed for humans.*
