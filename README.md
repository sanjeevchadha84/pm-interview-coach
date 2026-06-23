# pm-interview-coach

A Claude Code slash command that works as a full PM interview operating system — from figuring out what kind of PM you are, to building a company prep kit from scratch, to running mock sessions that score and coach your answers.

Works for **practicing PMs** preparing for interviews and **transition candidates** (BA, ops, systems, analytics, delivery) building a PM narrative for the first time.

---

## Quick Reference HTML Kit

Open the full question bank with answer frameworks, model answers, and evaluation rubrics in your browser:

```bash
open pm-interview-coach-kit.html
```

Self-contained HTML file — no server, no dependencies. Works offline. Includes the expanded product-sense section with 6 question categories, detailed answer walkthroughs, model answers, interviewer expectations, and common mistakes.

---

## What it does

**Prep Kit Builder** — the core differentiator. Paste in a JD and the coach builds:
- `00-company-research.md` — business model, revenue mechanics, recent moves, competitive position
- `01-jd-bridge.md` — every JD requirement mapped to your background, with exact bridge phrases to say in the interview, plus an honest gap section
- `02-star-stories.md` — your experiences converted to full STAR format in PM language (Soundbite + Use for + Situation/Task/Action/Result)
- `03-domain-basics.md` — domain terminology primer with "your bridge" phrases connecting your experience to each concept
- `04-kpis-and-metrics.md` — role-specific KPIs with full answer scripts and a quick-reference card
- `05-30-60-90-plan.md` — a specific 30-60-90 plan written for this company and this role, with deliverables for each phase

**Mock Coaching** — runs 4–6 questions per session. After each answer: scores it (Strong / Acceptable / Needs Work), gives 3–5 specific feedback bullets, redirects to a better story from your bank if the answer was weak. The **product-sense round** includes 6 question categories with full answer frameworks, model answers, and evaluation rubrics: product improvement, feature design, prioritization, product strategy, favorite product, and metrics/measurement.

**Career Assessment** — for transition candidates: identifies your PM archetype, maps your strongest domain fits, translates your work into PM language, names your unfair advantage, and sets realistic seniority targets.

**Company Targeting** — identifies which companies genuinely match your background, checks whether a company is truly product-led, flags red flags before you join a startup, and assesses whether a JD is real or generic.

**Story Building** — inventories your experience, selects the right 6–8 stories, formats them in STAR with soundbites, and builds a master story bank mapped to behavioral question types.

**Interview Strategy** — diagnoses where your funnel is actually breaking (no callbacks vs. failing first rounds vs. failing finals), sequences what to fix first, and gives you a fastest-path-to-interview-ready plan.

**LinkedIn & Outreach** — rewrites your profile in PM language, templates cold outreach that actually gets replies, and explains how to build a PM network without sounding transactional.

---

## Requirements

- [Claude Code](https://claude.ai/code)
- Web search capability (for auto-generating company research). Claude Code provides this natively when connected to the internet.

---

## Install

```bash
cp pm-interview-coach.md ~/.claude/commands/pm-interview-coach.md
```

The `/pm-interview-coach` command is now available in any Claude Code session.

---

## Usage

```
/pm-interview-coach                     → session setup (auto-detects what you need)
/pm-interview-coach prep [company]      → build full prep kit for a company
/pm-interview-coach behavioral          → mock behavioral round
/pm-interview-coach case                → mock case study round
/pm-interview-coach technical           → mock technical deep dive round
/pm-interview-coach leadership          → mock senior leadership round
/pm-interview-coach product-sense       → mock product sense / breakdown round
/pm-interview-coach random              → random question from any round
/pm-interview-coach story               → STAR story building session
/pm-interview-coach domain              → domain terminology primer
/pm-interview-coach 30-60-90            → build 30-60-90 day plan
/pm-interview-coach career              → PM type assessment + transition strategy
/pm-interview-coach target              → company and role targeting
/pm-interview-coach linkedin            → LinkedIn profile coaching
/pm-interview-coach [answer text]       → evaluate a specific answer you've drafted
```

---

## Example: Preparing for Google, Sr. Product Manager

Here's what a real prep cycle looks like — from zero to interview-ready across 4 sessions.

### Session 1 — Build the prep kit

```
/pm-interview-coach prep google
```

The coach asks you to paste the JD (or give a URL/file path), then collects your context:

1. Your name
2. Target company and role — Google, Sr. Product Manager
3. Current situation — where you work now, why you're interviewing
4. Background — 2–3 projects you've built, owned, or led, with outcomes
5. PM history — formal PM title, or transitioning from an adjacent role?
6. Round structure — how many rounds and what types, if you know
7. One thing you're nervous about

The coach researches Google and builds your full prep kit at `~/interview-prep/google/`:

| File | What you get |
|---|---|
| `00-company-research.md` | Google's business model, revenue mechanics, products, recent moves, what they care about in a PM hire |
| `01-jd-bridge.md` | Every JD requirement mapped to YOUR background, with exact bridge phrases to say in the interview |
| `02-star-stories.md` | Your experiences converted to full STAR format in PM language |
| `03-domain-basics.md` | Domain terminology with "your bridge" notes connecting your experience to each concept |
| `04-kpis-and-metrics.md` | Role KPIs with answer scripts and a quick-reference card |
| `05-30-60-90-plan.md` | A 30-60-90 plan written for this specific role at Google |

The **JD bridge file** (`01-jd-bridge.md`) is the highest-value output — it gives you the exact language for every requirement, not just a mapping.

**Study companion:** Open the HTML kit alongside your prep kit files. It has the answer frameworks you'll use to structure your mock answers — especially the product-sense flow.

```bash
open pm-interview-coach-kit.html
```

**Between sessions:** Read the prep kit cover to cover. Practice each STAR story aloud 3 times. Then close the file and say it from memory — the specifics (numbers, company names, what you built) need to come without pausing.

---

### Session 2 — Behavioral mock

```
/pm-interview-coach behavioral
```

The coach loads your existing Google prep kit and runs 4–6 behavioral questions. After each answer:

- **Score:** Strong / Acceptable / Needs Work
- **Feedback:** 3–5 specific bullets — what landed, what was vague, what was missing
- **Story redirect:** If your answer was weak, the coach points you to a better story from your STAR bank — "Your [story label] fits this better — try reframing around that"
- **Retry option:** Retry the same question or move on

At the end of the round: strongest moment, biggest gap to fix, one thing to change next time.

**Between sessions:** Rework weak stories. Practice the 2-minute rule — time yourself on every behavioral answer. Rambling is always a rehearsal problem.

---

### Session 3 — Product sense mock

Before this session, study the 6 product-sense categories in the HTML kit. Each has a model answer showing what a Strong response looks like.

```bash
open pm-interview-coach-kit.html
```

Then run the mock:

```
/pm-interview-coach product-sense
```

The coach runs questions across 6 categories: product improvement, feature design, prioritization, product strategy, favorite product, and metrics. Example question:

> "How would you improve Google Maps for commuters?"

The coach expects you to follow this structure:

```
CLARIFY   → "Are we focused on driving, transit, or both? Mobile only?"
USER      → "Daily commuters in metro areas using transit, 25–45"
PAIN      → "1. Real-time delay info is unreliable  2. No multimodal planning
             3. Crowding data is missing  → I'll solve #1"
SOLUTION  → "Option A: crowdsourced delay verification  Option B: ML delay prediction
             Option C: carrier API integration  → I'd ship Option C"
METRICS   → "Primary: on-time prediction accuracy. Guardrail: no increase in route
             calculation latency. Leading: user trust rating on delay alerts"
TRADEOFFS → "NOT building crowdsourcing — high effort, cold-start problem.
             NOT redesigning the UI — scope creep for this quarter"
```

Answers are scored with the product-sense rubric. **Strong** = named a user segment, justified the pain point, compared multiple solutions, defined primary + guardrail metrics, stated what you're NOT building. **Needs Work** = jumped straight to features.

---

### Session 4 — Full loop + final prep

```
/pm-interview-coach random
```

This simulates the real interview — questions from any round type. You'll get behavioral, case, product sense, and leadership questions mixed together, scored after each.

Or, if you want to reassess your positioning:

```
/pm-interview-coach career
```

When the interviewer asks "Tell me about your first 90 days," pull from `05-30-60-90-plan.md` — it's already written for this role at Google.

**After the session:** Use the evaluation rubrics in the HTML kit to self-score practice answers on your own between coaching sessions.

```bash
open pm-interview-coach-kit.html
```

---

### Tips

- **Start with `prep`** — every other mode works better with a kit loaded
- **Run `story` before `behavioral`** if your STAR bank is thin or you're a transition candidate
- **Open the HTML kit alongside every session** (`open pm-interview-coach-kit.html`) — it has the frameworks, model answers, and rubrics you'll reference while practicing
- **Kits persist** — come back to the same company across sessions and it loads the existing kit
- **Score your own answers** — paste a drafted answer to get it scored: `/pm-interview-coach [your answer]`
- **Between sessions:** read model answers in the HTML kit, practice STAR stories aloud with a 2-minute timer

---

## How a full prep session works

```
1. Session Setup     → Background, company, role, stories, situation, nervous area
2. Prep Kit Check    → Does ~/interview-prep/[company]/ exist?
   ├─ Yes            → Load prep kit, proceed to coaching
   └─ No             → Build it:
                        a. Read the JD (paste / file / URL)
                        b. Web search: business model, products, recent moves
                        c. Build 00-company-research.md
                        d. Build 01-jd-bridge.md (requirement → evidence → bridge phrase)
                        e. Build 02-star-stories.md (your experiences in STAR format)
                        f. Build 03-domain-basics.md (terminology + "your bridge" notes)
                        g. Build 04-kpis-and-metrics.md (KPIs + answer scripts + quick ref)
                        h. Build 05-30-60-90-plan.md (deliverable-driven plan for this role)
                        → Load prep kit, proceed to coaching
3. Positioning       → State your strongest angle + biggest vulnerability before Q1
4. Mock Session      → 4–6 questions, scored with specific feedback after each
5. Debrief           → Strongest moment, biggest gap, one change for next time
```

---

## Prep kit structure

```
~/interview-prep/stripe/
├── 00-company-research.md      # Business model, products, recent moves, PM hiring signals
├── 01-jd-bridge.md             # JD requirement → your evidence → bridge phrase (say this)
├── 02-star-stories.md          # Your stories: soundbite + use for + full STAR format
├── 03-domain-basics.md         # Domain terminology + "your bridge" phrases
├── 04-kpis-and-metrics.md      # Role KPIs + answer scripts + quick reference card
└── 05-30-60-90-plan.md         # 30/60/90 plan specific to this company and role
```

The kit persists across sessions. Run the coach again for the same company and it loads the existing kit. Add your own files and the coach will pick them up.

---

## Questions this skill can answer

**Career and transition:**
What kind of PM am I naturally suited for? Which domains match my background? How do I build a PM narrative from BA/ops/transformation work? How do I translate past work into PM language? What are companies looking for in transition PM candidates in 2026? How do I demonstrate AI fluency credibly? What's my unfair advantage? How do I choose between traditional PM, Growth PM, AI PM, Builder PM paths?

**Targeting:**
Which companies would genuinely value my experience? How do I identify whether a company is truly product-led? What are the red flags before joining a startup? How do I know whether to target startups or established companies first? How do I identify whether a JD is genuine or written in generic PM language?

**Interview mechanics:**
What exactly happens in a PM interview step-by-step? How do I prepare for product sense, estimation, and case rounds? What does a "good answer" actually sound like? How do I answer "How would you improve X?" or "Design a feature for Y"? How do I handle "DAU dropped 15%" investigation questions? How do I answer behavioral questions within 2–3 minutes without rambling? How do I prioritize when CEO, Sales, and Customers all want different things? How do I identify whether my problem is resume, storytelling, communication, confidence, or product depth?

**Story and portfolio:**
What does a strong PM story sound like for someone with my background? How do I create a master story bank? How do I choose portfolio projects that create strong interview conversations? How do I tailor my resume for different PM roles?

**Strategy and execution:**
What's the fastest way to become interview-ready? What should I optimize first? How do I stay calm during high-pressure interviews? How do I improve salary negotiation? How do I cold-approach companies that aren't hiring? What outreach messages actually get replies?

---

## Question bank sources

- Lewis C. Lin, *PM Interview 164 Questions* and *Interview Math*
- *Cracking the PM Interview* (Gayle McDowell & Jackie Bavaro)
- IITK PM Casebook 2024–25

---

## License

MIT
