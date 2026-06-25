# PM Interview Coach

**A Claude Code slash command that turns interview prep into a system, not a guessing game.**

Paste a JD. Get a company research brief, a bridge document mapping your background to every requirement with exact phrases to say, STAR stories in PM language, domain terminology with personal bridge notes, KPIs with answer scripts, and a 30-60-90 plan — all generated for your specific background and target role.

Then run mock sessions that score your answers, redirect you to better stories, and tell you exactly what to fix.

Works for **practicing PMs** and **transition candidates** (BA, ops, systems, analytics, delivery).

---

## Quick Start

**1. Install**

```bash
cp pm-interview-coach.md ~/.claude/commands/pm-interview-coach.md
```

**2. Run**

```
/pm-interview-coach prep google
```

That's it. The coach takes over from here — asks for your JD, collects your background, and builds everything.

**Requirements:** [Claude Code](https://claude.ai/code) with web search (enabled by default when online).

---

## What You Get

### Prep Kit — 6 files, built from your JD + background

When you run `/pm-interview-coach prep [company]`, the coach researches the company, reads your JD, and generates a complete prep kit at `~/interview-prep/[company]/`:

```
~/interview-prep/google/
├── 00-company-research.md    ← Business model, revenue, products, recent moves, what they want in a PM
├── 01-jd-bridge.md           ← JD requirement → YOUR evidence → bridge phrase (say this in the interview)
├── 02-star-stories.md        ← Your experiences in STAR format: soundbite + use for + S/T/A/R
├── 03-domain-basics.md       ← Domain terms + "your bridge" connecting YOUR background to each concept
├── 04-kpis-and-metrics.md    ← Role KPIs + full answer scripts + quick-reference card
└── 05-30-60-90-plan.md       ← 30/60/90 plan written for THIS company and THIS role
```

The **JD bridge** (`01-jd-bridge.md`) is the highest-value output. It doesn't just map requirements — it gives you the exact sentence to say for each one, with your company name, your project, and your metric baked in.

### Mock Coaching — scored answers with specific feedback

Run a mock round and get 4–6 questions drawn from the company's domain. After each answer:

| What you get | Example |
|---|---|
| **Score** | Strong / Acceptable / Needs Work |
| **Feedback** | "Your cross-functional story was vague — you said 'we' 8 times. Name what YOU decided." |
| **Story redirect** | "Your lead scoring story fits this better — reframe around that." |
| **Retry option** | Redo the same question or move on |

End-of-round debrief: strongest moment, biggest gap, one change for next time.

### HTML Reference Kit — study offline

All question banks, answer frameworks, model answers, and scoring rubrics in one file:

```bash
open pm-interview-coach-kit.html
```

Self-contained HTML. No server, no dependencies. Open in any browser. Use it between sessions to study frameworks and self-score practice answers.

---

## How to Use It — Full Example

Here's what preparing for **Google, Sr. Product Manager** looks like across 4 sessions.

### Session 1: Build the prep kit

```
/pm-interview-coach prep google
```

The coach asks you to paste the JD, then collects 7 pieces of context:

| # | What it asks | Why |
|---|---|---|
| 1 | Your name | Personalizes coaching |
| 2 | Target company and role | Google, Sr. Product Manager |
| 3 | Current situation | Where you work now, why you're moving |
| 4 | Background | 2–3 projects you've built/owned/led, with outcomes |
| 5 | PM history | Formal PM title, or transitioning from adjacent role? |
| 6 | Round structure | How many rounds, what types (if known) |
| 7 | Nervous about | Your single biggest worry about this interview |

The coach then researches Google and builds all 6 prep kit files at `~/interview-prep/google/`.

**What to do next:**
- Read the prep kit cover to cover
- Open the HTML kit (`open pm-interview-coach-kit.html`) alongside it — it has the answer frameworks you'll use in mocks
- Practice each STAR story aloud 3 times, then from memory

---

### Session 2: Behavioral mock

```
/pm-interview-coach behavioral
```

The coach loads your Google prep kit and runs 4–6 behavioral questions. You answer as if it's the real interview. After each answer, the coach scores it and gives specific feedback.

**What "specific feedback" means:**

> *"Your cross-functional leadership story was Acceptable. You described the project well, but you used 'we' six times and never said what YOU personally decided or pushed for. The result was strong (40% improvement) but you buried it at the end. Lead with the number: 'I drove a 40% improvement in campaign fulfillment by...' Retry this one — your lead scoring story from 02-star-stories.md is actually a better fit for this question."*

**What to do next:** Rework the stories the coach flagged. Practice with a 2-minute timer — rambling is a rehearsal problem, not a pressure problem.

---

### Session 3: Product sense mock

Before this session, study the product-sense section in the HTML kit — 6 categories, each with a model answer:

```bash
open pm-interview-coach-kit.html
```

Then run the mock:

```
/pm-interview-coach product-sense
```

Example question: *"How would you improve Google Maps for commuters?"*

The coach expects you to follow this structure:

```
CLARIFY    → "Are we focused on driving, transit, or both? Mobile only?"

USER       → "Daily commuters in metro areas using transit, 25–45"

PAIN       → "1. Real-time delay info is unreliable
              2. No multimodal planning
              3. Crowding data is missing
              → I'll solve #1 — it's the daily friction point"

SOLUTION   → "Option A: crowdsourced delay verification (low effort, low reliability)
              Option B: ML delay prediction from historical data (high effort, high accuracy)
              Option C: carrier API integration (medium effort, high accuracy)
              → I'd ship Option C"

METRICS    → "Primary: on-time prediction accuracy
              Guardrail: no increase in route calculation latency
              Leading: user trust rating on delay alerts"

TRADEOFFS  → "NOT building crowdsourcing — cold-start problem, unreliable
              NOT redesigning the transit UI — scope creep for this quarter"
```

**Scoring:**
- **Strong** = named a user segment, justified the pain point, compared solutions, defined metrics, stated what you're NOT building
- **Needs Work** = jumped straight to features without naming the user or the problem

---

### Session 4: Full loop + final prep

```
/pm-interview-coach random
```

Simulates the real interview — behavioral, case, product sense, and leadership questions mixed together. This is where you practice switching between answer frameworks under pressure.

When asked "Tell me about your first 90 days," pull from `05-30-60-90-plan.md` — it's already written for Google.

**After the session:** Use the evaluation rubrics in the HTML kit to self-score practice answers on your own.

---

## All Commands

| Command | What it does |
|---|---|
| `/pm-interview-coach` | Session setup — auto-detects what you need |
| `/pm-interview-coach prep [company]` | Build full prep kit from JD + research |
| `/pm-interview-coach behavioral` | Mock behavioral round (4–6 questions, scored) |
| `/pm-interview-coach case` | Mock case study round |
| `/pm-interview-coach technical` | Mock technical deep dive round |
| `/pm-interview-coach leadership` | Mock senior leadership round |
| `/pm-interview-coach product-sense` | Mock product sense round (6 categories) |
| `/pm-interview-coach random` | Random questions from any round |
| `/pm-interview-coach story` | STAR story building session |
| `/pm-interview-coach domain` | Domain terminology primer |
| `/pm-interview-coach 30-60-90` | Build a 30-60-90 day plan |
| `/pm-interview-coach career` | PM archetype + transition strategy |
| `/pm-interview-coach target` | Company and role targeting |
| `/pm-interview-coach linkedin` | LinkedIn profile + cold outreach coaching |
| `/pm-interview-coach [answer]` | Score a specific answer you've drafted |

---

## Features at a Glance

| Feature | What it does | Best for |
|---|---|---|
| **Prep Kit Builder** | JD → 6-file research + coaching kit | First session for any company |
| **JD Bridge** | Maps every requirement to your evidence + exact bridge phrases | "Why should we hire you?" |
| **Mock Coaching** | Scored questions with specific feedback and story redirection | Behavioral, case, product sense, technical, leadership |
| **Product Sense** | 6 question types with frameworks, model answers, rubrics | Google/Meta-style product rounds |
| **Career Assessment** | PM archetype, domain fit, narrative translation, unfair advantage | Transition candidates |
| **Story Building** | STAR inventory → formatted bank mapped to question types | Anyone with weak stories |
| **Interview Strategy** | Diagnoses where your funnel breaks, sequences what to fix | Feeling overwhelmed |
| **Company Targeting** | Match analysis, product-led culture check, startup red flags | Choosing where to apply |
| **LinkedIn & Outreach** | Profile rewrite + cold outreach that gets replies | Breaking into PM |

---

## Tips

- **Start with `prep`** — every other mode works better with a kit loaded
- **Run `story` before `behavioral`** if your STAR bank is thin
- **Kits persist** — come back to the same company across sessions
- **HTML kit is your study companion** — open it alongside every session for frameworks and model answers
- **Paste answers to get scored** — `/pm-interview-coach [your drafted answer]`
- **Practice with a timer** — 2 minutes for behavioral, 5 minutes for product sense

---

## How It Works Under the Hood

```
1. Session Setup     → Name, company, role, background, PM history, rounds, nervous area
2. Prep Kit Check    → Does ~/interview-prep/[company]/ exist?
   ├─ Yes            → Load kit, proceed to coaching
   └─ No             → Build it:
                        a. Read the JD (paste / file / URL)
                        b. Web search: business model, products, recent moves
                        c. Generate all 6 prep kit files
                        → Load kit, proceed to coaching
3. Positioning       → State strongest angle + biggest vulnerability before Q1
4. Mock Session      → 4–6 questions, scored with specific feedback after each
5. Debrief           → Strongest moment, biggest gap, one change for next time
```

---

## Question Bank Sources

- Lewis C. Lin, *PM Interview 164 Questions* and *Interview Math*
- *Cracking the PM Interview* (Gayle McDowell & Jackie Bavaro)
- IITK PM Casebook 2024–25

---

## License

MIT
