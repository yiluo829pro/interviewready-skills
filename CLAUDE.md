# CLAUDE.md

Instructions for Claude when collaborating on the InterviewReady Skills repository.

---

## What This Repo Is

A structured library of interview preparation skills for Claude — designed to help job candidates prep for professional interviews in a targeted, gap-driven, time-calibrated way. Skills are written for both human candidates (who learn *why* the framework works) and AI agents (who execute the *how*).

The repo follows the three-tier architecture established by deanpeters/Product-Manager-Skills: Component skills (reference outputs), Interactive skills (guided coaching), and Workflow skills (end-to-end pipelines). All skill content lives in `skills/<skill-name>/SKILL.md`.

---

## Governing Principles

**ABC — Always Be Coaching.** The candidate using this skill should know more when they finish than when they started. This is non-negotiable. An edit that strips learning scaffolding to tighten copy is a defect, not an improvement. Keep the *why* in every explanation.

**Gap-driven, not generic.** Every skill should be calibrated to the candidate's specific situation — not to a generic interview prep template. When writing examples, use specific, realistic scenarios rather than abstract placeholders.

**Honest over comfortable.** Skills should surface hard truths — a Stretch readiness signal, a 2/5 practice score, a gap that can't realistically be closed in the available time. Comfortable feedback that doesn't change behavior is worse than no feedback.

---

## Skill Types and When to Use Each

**Component (template/output):** Produces a structured artifact — gap analysis output, research brief, interview day brief, reference content. Used when the candidate needs a deliverable, not a conversation.

**Interactive (guided coaching):** Asks adaptive questions and coaches through a process — interview type advisor, behavioral story builder, estimation drill, practice coach. Used when the candidate needs to be coached, not just given information.

**Workflow (end-to-end pipeline):** Orchestrates multiple component and interactive skills across a full prep cycle. Currently one: `interview-prep-workflow`.

---

## Skill File Standards

Every `SKILL.md` must have:

```yaml
---
name: skill-name-in-kebab-case        # ≤64 characters
description: trigger-oriented blurb   # ≤200 characters; start with "Use when..."
intent: fuller purpose explanation     # repo-facing; no length limit
type: component | interactive | workflow
---
```

Required sections (in this order):
1. `## Purpose`
2. `## Key Concepts`
3. `## Application`
4. `## Examples`
5. `## Common Pitfalls`
6. `## References`

---

## When Adding or Editing Skills

1. Check that the skill name is unique and uses lowercase kebab-case
2. Verify `description` is ≤200 characters and starts with "Use when..."
3. Verify `name` is ≤64 characters
4. Ensure every Key Concept section explains the *why*, not just the *what*
5. Ensure Examples include both a strong case and a contrast (weak → strong, or before → after)
6. Ensure References lists which skills feed into this one and which ones it feeds
7. Validate the frontmatter matches the skill folder name

---

## What Not to Do

- Do not strip pedagogic content to tighten copy. The teaching is the point.
- Do not write generic examples ("Company X wants to improve their product"). Use specific, realistic scenarios.
- Do not add skills that duplicate existing functionality — extend and reference instead.
- Do not change the section order. Consistency across skills is what makes the library navigable.
- Do not remove cross-references in the References section — the graph of skill connections is part of the architecture.

---

## Repo Structure

```
interviewready-skills/
├── README.md                          # Public-facing repo overview
├── CLAUDE.md                          # This file — instructions for Claude
├── START_HERE.md                      # 60-second onboarding for new users
├── CONTRIBUTING.md                    # Skill format standards and PR guide
├── LICENSE                            # CC BY-NC-SA 4.0
└── skills/
    ├── interview-prep-workflow/       # Workflow — full pipeline
    ├── gap-analysis/                  # Component — JD vs resume analysis
    ├── company-research-brief/        # Component — 6-track research
    ├── system-design-primer/          # Component — distributed systems reference
    ├── interview-day-brief/           # Component — night-before consolidation
    ├── interview-type-advisor/        # Interactive — which types to prep
    ├── behavioral-story-builder/      # Interactive — STAR story coaching
    ├── estimation-drill/              # Interactive — Fermi/case coaching
    └── practice-coach/               # Interactive — mock interview scoring
```

---

## Skill Dependency Graph

```
interview-prep-workflow (workflow)
  ├── gap-analysis (component)
  │     └── feeds → interview-type-advisor, behavioral-story-builder,
  │                  company-research-brief, practice-coach
  ├── interview-type-advisor (interactive)
  │     └── feeds → practice-coach, interview-day-brief
  ├── company-research-brief (component)
  │     └── feeds → interview-day-brief, behavioral-story-builder
  ├── behavioral-story-builder (interactive)
  │     └── feeds → practice-coach, interview-day-brief
  ├── estimation-drill (interactive)
  │     └── feeds → practice-coach
  ├── system-design-primer (component)
  │     └── feeds → practice-coach
  └── interview-day-brief (component)
        └── terminal — synthesizes all upstream outputs
```

---

Ready to build. Give me the skill idea and I'll follow the standards above.
