# Start Here

**InterviewReady Skills — 60-second setup**

---

## Pick your situation

### "I have an interview coming up — just start prepping"

Download and upload the workflow skill:
[`interview-prep-workflow.zip`](https://github.com/your-username/interviewready-skills/releases/latest/download/interview-prep-workflow.zip)

Then say:
```
Use the interview-prep-workflow skill.
JD: [paste job description]
Resume: [paste resume]
Days available: [X]
Hours per day: [Y]
```

The workflow handles everything from there.

---

### "I want specific skills for specific tasks"

| I need to... | Use this skill |
|---|---|
| Know exactly what gaps to close | `gap-analysis` |
| Research the company deeply | `company-research-brief` |
| Know which interview types to prep | `interview-type-advisor` |
| Build a behavioral story | `behavioral-story-builder` |
| Practice Fermi/estimation questions | `estimation-drill` |
| Run a mock interview with scoring | `practice-coach` |
| Understand system design concepts | `system-design-primer` |
| Consolidate the night before | `interview-day-brief` |

Download individual skill ZIPs from the [Releases page](https://github.com/your-username/interviewready-skills/releases/latest).

---

### "I want to use this without uploading anything"

1. Open any SKILL.md from the `skills/` folder
2. Paste its full contents into a Claude Project as the system prompt
3. Start a conversation in that Project

This works immediately. No ZIP, no upload, no setup.

---

### "I want to use this in Claude Code"

```bash
git clone https://github.com/your-username/interviewready-skills.git
cd interviewready-skills
claude "Use skills/interview-prep-workflow/SKILL.md. My JD is: [paste JD]. My resume: [paste resume]. I have 5 days, 2 hours per day."
```

---

## What's in the box

8 skills across three tiers:

- **1 Workflow skill** — `interview-prep-workflow` — the full end-to-end pipeline
- **4 Component skills** — gap analysis, company research, system design primer, interview day brief
- **3 Interactive skills** — interview type advisor, behavioral story builder, estimation drill, practice coach

Start with the workflow skill if you want everything. Use individual skills if you want to target a specific part of your prep.

---

## The one-minute version of how it works

1. You paste a JD + resume + days available
2. The skill maps your strengths, partials, and gaps against the role
3. It researches the company across 6 tracks (company, product, team, industry, competitors, interview intel)
4. It builds a day-by-day study plan weighted toward your gaps
5. You practice daily with scored mock sessions
6. The night before: one clean brief to consolidate everything

---

*Questions or issues: open a GitHub issue. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).*
