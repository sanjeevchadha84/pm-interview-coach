# CLAUDE.md — pm-interview-coach

## What this project is

A Claude Code slash command (`/pm-interview-coach`) that works as a full PM interview operating system. It builds company prep kits from JDs, runs mock sessions with scoring and feedback, and coaches transition candidates on PM narrative and career strategy.

The skill is intentionally generic — no candidate names, employer names, or personal metrics hardcoded. All personal context is collected at session start via intake questions.

**GitHub:** https://github.com/sanjeevchadha84/pm-interview-coach
**Installed at:** `~/.claude/commands/pm-interview-coach.md`
**Source of truth:** this repo (vault copy)

---

## File structure

```
pm-interview-coach/
├── CLAUDE.md               ← this file
├── README.md               ← install instructions + capability overview (GitHub-facing)
└── pm-interview-coach.md  ← the skill file (instruction set for Claude)
```

---

## How the skill works

The skill is a markdown instruction set that Claude follows when `/pm-interview-coach` is invoked. It has two layers:

**Session layer** — collects candidate context at the start of every session (name, company, role, background, STAR stories, round structure, nervous area). This replaces the hardcoded personal context that was in the original personal version.

**Mode layer** — detects what the candidate needs and routes to the right module:

| Mode | Trigger | What it does |
|---|---|---|
| Prep Kit Builder | No kit exists at `~/interview-prep/[company]/` | JD → web research → 6-file prep kit |
| Mock Coaching | `behavioral / case / technical / leadership / product-sense / random` | 4–6 questions, scored with feedback |
| Career Assessment | `career` | PM archetype, domain fit, narrative translation |
| Company Targeting | `target` | Company match, product-led check, red flags |
| Story Building | `story` | STAR inventory, formatting, master story bank |
| Interview Strategy | Implicit in session or explicit questions | Gap diagnosis, optimization sequence |
| LinkedIn & Outreach | `linkedin` | Profile rewrite, cold outreach templates |

---

## Prep kit format

When the skill builds a prep kit for a company, it creates these files at `~/interview-prep/[company-name]/`:

| File | Purpose |
|---|---|
| `00-company-research.md` | Business model, revenue mechanics, products, recent moves |
| `01-jd-bridge.md` | JD requirement → candidate evidence → exact bridge phrase |
| `02-star-stories.md` | Candidate stories in full STAR format with soundbite and "use for" |
| `03-domain-basics.md` | Domain terminology with "your bridge" phrases throughout |
| `04-kpis-and-metrics.md` | Role KPIs with answer scripts and quick-reference card |
| `05-30-60-90-plan.md` | Deliverable-driven 30/60/90 plan specific to the company and role |

The JD bridge format has three columns: `JD Requirement | Candidate's Evidence | Bridge Phrase (say this)`. The bridge phrase column is the key differentiator — it gives the candidate exact interview language, not just a mapping.

The domain basics format has a "Your bridge" note at the end of each section: the exact sentence connecting the candidate's experience to each domain concept, written in first person.

---

## Design decisions

**No hardcoded personal context.** The original `interview-prep.md` skill (in `~/.claude/commands/`) is Sanjeev-specific — it references Madison Logic, SWZD, specific STAR stories, and personal metrics. This skill collects all of that at session start instead. Do not re-introduce personal references.

**Bridge phrases are the core value.** The prep kit's most important output is not the domain terminology — it's the exact language connecting the candidate's background to each requirement. Every edit to the prep kit builder should preserve or strengthen this pattern.

**Transition candidates are a first-class audience.** The skill explicitly handles candidates who haven't held a formal PM title (BA, ops, systems analyst, delivery). The STAR story formatter includes PM language translation guidelines. The career mode includes unfair advantage surfacing and narrative building. Do not strip or weaken this.

**Web search is required for prep kit generation.** The skill uses web search to research companies before building `00-company-research.md`. This is a runtime dependency, not a static one. If someone is using the skill in an offline environment, they can still paste company research manually — the skill falls back gracefully.

---

## How to update the skill

1. Edit `pm-interview-coach.md` in this folder (source of truth)
2. Copy to the installed commands directory: `cp pm-interview-coach.md ~/.claude/commands/pm-interview-coach.md`
3. Commit and push to GitHub

```bash
cp pm-interview-coach.md ~/.claude/commands/pm-interview-coach.md
git add pm-interview-coach.md README.md
git commit -m "your message"
git push
```

Do not edit `~/.claude/commands/pm-interview-coach.md` directly — changes there won't be tracked in git.

---

## What to check before any edit

- No personal references: run `grep -i "sanjeev\|madison logic\|swzd\|chadha\|sanjeevs-vault" pm-interview-coach.md` — must return zero matches
- All modes still present: `behavioral`, `case`, `technical`, `leadership`, `product-sense`, `career`, `target`, `story`, `linkedin`, `30-60-90`, `prep`
- Prep kit builder still generates all six files (00 through 05)
- Bridge phrase column still present in `01-jd-bridge.md` template
- "Your bridge" note still present in `03-domain-basics.md` template

---

## Question banks

The behavioral and case question banks in the skill are sourced from:
- Lewis C. Lin, *PM Interview 164 Questions* and *Interview Math*
- *Cracking the PM Interview* (Gayle McDowell & Jackie Bavaro)
- IITK PM Casebook 2024–25

Do not remove source attributions.

---

## Related files

| File | Location | Notes |
|---|---|---|
| Personal interview skill | `~/.claude/commands/interview-prep.md` | Sanjeev-specific, do not modify |
| Vault interview prep folder | `~/Library/CloudStorage/.../sanjeevs-vault/interview-prep/` | Agoda, HG-Insights, Zendesk kits — source material for skill design |
| This repo on GitHub | https://github.com/sanjeevchadha84/pm-interview-coach | Public, MIT license |
