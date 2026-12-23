---
theme: ../../theme
title: "Building AI Skills: the Sofius Workshop"
layout: intro
hideInToc: true
themeConfig:
  logoOne: /logo-white-detesters-only.svg
---

# Building AI Skills

A two-hour hands-on Sofius workshop

Turn your expertise into a tested Skill for the Sofius Skill Library

<!--
Welcome everyone. Tonight is a hands-on workshop: in two hours you will pick a real, repeatable task from your work, turn it into an AI Skill with the Sofius Skill Creator, test it on at least two LLMs with skill-testing, and open a pull request. No theory marathon — you'll spend most of the time building and testing in pairs.
-->

---
layout: presenter
presenterImage: ghislain.jpg
hideInToc: true
---

# Ghislain Gabriëlse

Senior Test Automation Consultant at [deTesters](https://detesters.nl/)

- Building AI engineering tooling, harnesses and skills
- Working group member for the Sofius Skill Library
- Always happy to talk testing and AI
- [ghislain.dev](https://ghislain.dev)

<!--
Quick intro for anyone I haven't met yet. I'm Ghislain, part of the Sofius Skill Library working group on behalf of TAG. Tonight I'll walk you through how we build and test Skills so they work for colleagues across all Sofius labels and across AI platforms.
-->

---
hideInToc: true
---

# Tonight's plan (~2 hours)

<div class="compact-table">

| Time | Part | What you'll do |
| --- | --- | --- |
| 0:00 – 0:15 | **Setup & intro** | Install the `sofius-skill-development` plugin |
| 0:15 – 0:30 | **1. What makes a good Skill?** | Anatomy, routing, Sofius conventions |
| 0:30 – 1:10 | **2. Build with `sofius-skill-creator`** | **Exercise 1** (scope) & **Exercise 2** (build) |
| 1:10 – 1:20 | *Break* | Coffee, stretch |
| 1:20 – 1:50 | **3. Test with `skill-testing`** | **Exercise 3** (structure, triggering & output on 2 LLMs) |
| 1:50 – 2:05 | **4. Swap, review & PR** | **Exercise 4** (peer review + pull request) |

</div>

**Goal:** leave tonight with one working, tested Skill in a pull request.

<!--
Keep an eye on the clock — the exercises are timeboxed. You don't need a finished, polished Skill in two hours; you need a first working version with real test results and a PR others can review.
-->

---
class: dense
hideInToc: true
---

# Setup check

Before we start, make sure you have:

- **An AI client** that supports Agent Skills (Claude Code, GitHub Copilot CLI, OpenAI Codex, VS Code, or claude.ai/Cowork)
- **Python 3.9+** (`python3 --version`) — standard library only, no `pip install`
- **GitHub access** to `Sofius-NL/skill-library` (cloned locally, or use GitHub web to submit)

Install the **Skill Development** plugin (gives you `sofius-skill-creator` and `skill-testing`):

```bash
# Claude Code
claude plugin marketplace add Sofius-NL/skill-library
claude plugin install sofius-skill-development@sofius

# GitHub Copilot CLI
copilot plugin marketplace add Sofius-NL/skill-library
copilot plugin install sofius-skill-development@sofius

# OpenAI Codex
codex plugin marketplace add Sofius-NL/skill-library
codex plugin add sofius-skill-development@sofius
```

> Something not working? Raise your hand now, before Exercise 1.

<!--
Give people 5 minutes to run these commands and verify the plugin is installed. If someone is on claude.ai or ChatGPT without a CLI, they can still participate — they'll follow the same workflow and test manually in fresh chats. Pair CLI and non-CLI users together if helpful.
-->

---
layout: section
---

# 1. What makes a good Skill?

Anatomy, routing and the Sofius standard

<!--
Fifteen minutes of essentials before we open the editor. Three things matter: how an agent loads a Skill, how the Sofius library organises them, and what separates a useful Skill from a wall of generic instructions.
-->

---
layout: two-cols
---

# Why Skills?

Prompts live in chat history and disappear. **Skills** are versioned, shareable building blocks.

- **Open standard** — [agentskills.io](https://agentskills.io/) works on Claude, Copilot, Codex, VS Code and ChatGPT
- **Repeatable** — encodes our method, templates and typical mistakes
- **Composable** — one Skill does one bounded task; combine them in workflows
- **Testable** — we can measure whether it triggers and whether it actually helps

::right::

# Progressive disclosure

Agents load a Skill in **three levels**, so context stays lean:

1. **Always in context (~100 words)**
   `name` + `description` from front matter — decides *whether* to load
2. **When triggered (<500 lines)**
   The `SKILL.md` body — decides *how* to do the task
3. **On demand**
   `scripts/`, `references/`, `assets/` — loaded or run only when needed

<!--
The three-level loading model is the single most important thing to understand about Skills. Until the agent decides to trigger your Skill, it ONLY sees the name and description. Everything you put in the body is invisible during routing.
-->

---
layout: two-cols
class: dense
---

# Anatomy of a Sofius Skill

```text
<skill-name>/
├── SKILL.md          # Required: front matter + instructions
├── README.md         # For humans: owner, examples, Tested on
├── scripts/          # Deterministic steps (Python 3.9+ stdlib)
├── references/       # Detailed docs, loaded when needed
├── assets/           # Output templates & static files
└── evals/
    ├── trigger-queries.json  # ~20 routing prompts
    ├── evals.json            # 2–5 test cases + assertions
    └── files/                # Made-up test data
```

::right::

# Where it lives in the library

`domain › category › skills/<skill-name>`

- `testing/` — 11 ISTQB/TMAP categories
- `employee-skills/` — individual support
- `staffing-skills/` — client requests, CVs, intakes
- `ways-of-working/` — other disciplines
- `skill-development/` — creator & testing

Every category is an installable **plugin** (`plugin.json` + `skills/`).

<!--
Point out two things. First: there is no config/ folder. We deliberately parked Skill configuration for now — plugin updates replace the whole folder, so never store user settings inside a Skill. Second: evals/ ships right alongside SKILL.md so testing is part of building, not an afterthought.
-->

---
class: dense
---

# Sofius rules that prevent headaches

1. **One Skill = one bounded task** (*Single Responsibility*). Big workflows combine Skills; they aren't one giant Skill.
2. **Classify by purpose only.** Test level, Scrum/SAFe, technology and risk are *context* (`metadata` tags), not folders.
3. **Naming:** lowercase, digits, single hyphens, equal to the folder name. Techniques keep their ISTQB/TMAP name; activities use `<object>-<activity>`.
4. **Written in English;** output in the user's language unless they ask otherwise.
5. **Never store user settings inside the Skill folder.** Marketplace updates overwrite the folder. Ask the user or read from their project.
6. **Never commit client data, personal data or secrets.** Every Sofius colleague can read the repository — make up or anonymise all examples and test files.

<!--
Rule 5 and Rule 6 are non-negotiable. Remind participants that even a real CV or an anonymised-but-still-recognisable client RFP does not belong in evals/files/. Make up realistic fake data instead.
-->

---
class: dense
---

# The `description` does all the routing

Agents only see `name` + `description` when deciding whether to load your Skill.

```yaml
# Weak — too vague, won't trigger when the user doesn't name the technique
description: Helps with boundary value analysis.

# Strong — says WHAT, WHEN, includes synonyms, and draws the boundary
description: >-
  Derives test cases using boundary value analysis (BVA). Use when the user asks
  for boundary values, edge cases, min/max tests or test cases for numeric, date
  or other ordered input ranges, even if they don't say "boundary value analysis".
  For partitioning unrelated input classes, use equivalence-partitioning instead.
```

- Frame as **user intent**, not internal mechanics
- Be a little **pushy** — agents tend to *under*-trigger Skills
- Add **both** TMAP and ISTQB terms (and Dutch terms where colleagues use them)
- Name the **boundary** with neighbouring Skills · hard limit: **1024 characters**

<!--
In a library with dozens of testing Skills, words like "test", "review" and "requirement" appear everywhere. Explicitly naming what the Skill does NOT handle — and pointing to the sibling Skill — prevents false positives.
-->

---
layout: two-cols
class: dense
---

# Writing a `SKILL.md` that works

- **Add what the agent lacks, cut what it knows.** Don't explain what a test case is; do explain *our* template, steps and conventions.
- **Explain why, don't shout.** *"Put risk class first, because test managers sort on it"* beats *"ALWAYS put risk class first"*.
- **Give defaults, not menus.** One recommended way plus an escape hatch.
- **Bounded steps** with a checkable intermediate result per step.

::right::

# High-value patterns

- **Output template** — inline if short, in `assets/` if long. Models pattern-match templates far better than prose.
- **One input → output example** — worth a page of description.
- **Scripts in `scripts/`** — for anything deterministic (parsing, validating, exact format). Python 3.9+ stdlib only.
- **`## Gotchas`** — concrete fixes for mistakes the agent makes without the Skill. Add a line every time you correct it while testing.

<!--
Ask yourself for every paragraph in SKILL.md: "Would a smart model get this wrong without this line?" If no, delete it. Shorter, sharper Skills consistently outperform exhaustive manuals.
-->

---
layout: section
---

# 2. Build a Skill

Using `sofius-skill-creator`

<!--
Now it's your turn. We'll use the sofius-skill-creator Skill we just installed. It guides you through the whole Sofius standard automatically — you bring the domain expertise.
-->

---
class: dense
---

# How `sofius-skill-creator` works

You don't start from a blank file. The creator walks you through **6 steps**:

```mermaid
flowchart LR
  A["1. Capture intent"] --> B["2. Place & overlap"]
  B --> C["3. Real expertise"]
  C --> D["4. Write from template"]
  D --> E["5. Draft evals"]
  E --> F["6. Test & PR"]
```

1. **Capture intent** — task, triggers, input/output, target platforms (or extract from your current chat)
2. **Check the library** — find the right category & name, check planned/existing Skills for overlap
3. **Collect real expertise** — your checklist, template, examples, typical mistakes (no client data!)
4. **Create the files** — `SKILL.md`, `README.md`, optional `scripts/` / `references/` / `assets/`
5. **Draft test material** — `evals/trigger-queries.json` and `evals/evals.json`
6. **Hand off** to `skill-testing` → then open the pull request

<!--
Emphasise step 3: if you just say "make a Skill for requirements review" and give zero domain input, you get a generic Skill that adds nothing over a bare model. Your examples, templates and gotchas are the whole point.
-->

---
class: dense
---

# Exercise 1 · Pick & scope your Skill (10 min)

Pair up — ideally with someone from **another Sofius label**.

1. Pick **one bounded task** to turn into a Skill:
   - choose a *Planned* Skill from a category `README.md` in `Sofius-NL/skill-library`, **or**
   - pick a repeatable task you actually do at clients (e.g. test summary report, defect triage, user story review, intake questions).
2. Jot down on a scratchpad — **no AI yet**:
   - **What goes in, what comes out?** (format, structure)
   - **What would a colleague type** when they need this?
   - **3 things an AI gets wrong** without your instructions (your future *Gotchas*)
   - **One concrete example** or template (anonymised / made up)

> **Scope check:** if your description has more than one "and", split it and build just the first piece tonight.

<!--
Walk around during these 10 minutes. The most common trap is picking something way too big ("full test management" or "complete E2E automation"). Help pairs narrow it down to one clear deliverable they can actually test in 30 minutes.
-->

---
class: dense
---

# Exercise 2 · Build it with `sofius-skill-creator` (30 min)

Open your AI client in your `skill-library` checkout (or an empty folder) and kick off the creator:

```text
I want to create a new Sofius Skill for <your task>.
Here is what goes in and what comes out: <input/output>.
Here is an example / the mistakes to avoid: <your notes from Exercise 1>.
Guide me step by step using the Sofius Skill Creator.
```

**During the conversation:**
- Confirm the **category and name** before letting it create files
- Feed it your **real examples and checklist** — push back when the draft sounds generic
- Check that `SKILL.md` is **under ~200 lines** for a first version, with a clear output format and `## Gotchas`
- Let it draft `evals/trigger-queries.json` (~20 prompts) and `evals/evals.json` (2–3 cases)

**Done when:** you have `SKILL.md`, `README.md` and `evals/` on disk, and you've reread `SKILL.md` as an agent that has never heard of Sofius.

<!--
Remind people to actually read what the creator generates! Treat it like a pair-programming partner: cut fluff, sharpen the description, and verify no real client names slipped into the examples. After 30 minutes, take a 10-minute break.
-->

---
layout: fact
hideInToc: true
---

# Break · 10 min

Grab a coffee — next up: prove your Skill actually works.

<!--
Ten-minute break. Before resuming, make sure everyone has at least a draft SKILL.md and evals/ folder. Anyone still finishing up can finish during the break.
-->

---
layout: section
---

# 3. Test your Skill

Using `skill-testing` on more than one LLM

<!--
Writing a Skill is the easy half. Proving it triggers when it should — and actually beats a bare model across LLMs — is what separates a useful library from a graveyard of unused markdown files.
-->

---
class: dense
---

# Three ways a Skill can fail

<div class="compact-table">

| Check | Question | How we check |
| --- | --- | --- |
| **1. Structure** | Valid front matter, right folder, name matches? | `python3 scripts/build_marketplaces.py` |
| **2. Triggering** | Does the agent load it when it should — and *only* then? | `skill_eval.py trigger` |
| **3. Output** | Is the result good, and **better than without the Skill**? | `skill_eval.py run` → grade → `report` → human review |

</div>

**Sofius rule:** validate on **at least two LLMs from different vendors** before publishing, and record the results in the Skill's `README.md` (*Tested on* table).

> If `without_skill` scores just as well as `with_skill`, the Skill isn't adding value yet — sharpen what the model doesn't already know.

<!--
Highlight the baseline comparison. Models are already strong out of the box. Testing with AND without the Skill tells you whether your instructions actually moved the needle.
-->

---
layout: two-cols
class: dense
---

# `evals/trigger-queries.json`

~20 realistic prompts: **half should trigger, half near-misses**.

```json
[
  {
    "query": "our signup form accepts ages 18 to 65, my PO wants the test cases before standup",
    "should_trigger": true
  },
  {
    "query": "write a pytest checking the age validator in validators.py throws on bad input",
    "should_trigger": false
  }
]
```

- Mix formal, casual, Dutch & English, with file names and backstory
- Positives that **don't** name the technique test your description best
- Negatives must be **near-misses** (sibling Skills!), not *"write a poem"*

::right::

# `evals/evals.json`

2–3 realistic test cases with checkable **assertions**:

```json
{
  "skill_name": "boundary-value-analysis",
  "evals": [
    {
      "id": 1,
      "name": "age-range-signup",
      "prompt": "Signup accepts ages 18-65. Write test cases to test-cases.md.",
      "expected_output": "Table covering both edges.",
      "files": [],
      "assertions": [
        "test-cases.md contains a Markdown table",
        "Covers the values 17, 18, 65 and 66",
        "Every row has an expected result"
      ]
    }
  ]
}
```

- Assertions must be **verifiable** — leave tone & polish to human review

<!--
Explain why near-misses matter: in our library, boundary-value-analysis and equivalence-partitioning live side by side. Testing against unrelated prompts gives a fake 100%.
-->

---
class: dense
---

# Multi-LLM testing with `skill_eval.py`

Ships inside `skill-testing/scripts/skill_eval.py` (Python 3.9+, standard library only). Each run gets a **fresh project folder** so there is no leftover context.

```bash
S=skill-development/skills/skill-testing/scripts/skill_eval.py

# 1. Triggering on two vendors (one Copilot CLI login gives Claude, GPT & Gemini!)
python3 $S trigger <skill> \
  --agent copilot:claude-sonnet-5.5 \
  --agent copilot:gpt-6.2-sol \
  --with <sibling-skill> --runs 3

# 2. Output quality: with Skill vs without Skill (or --baseline <old-skill>)
python3 $S run <skill> --agent copilot:gpt-6.2-sol --iteration 1

# 3. Summarise grading.json files into benchmark.md
python3 $S report <skill>-workspace/iteration-1
```

Also supports `--agent claude[:model]` and `--agent codex[:model]`. No CLI? Test manually in **one fresh chat per prompt**.

<!--
Point out the Copilot CLI advantage: with a single Copilot login you can test Claude, GPT and Gemini models side by side. For the workshop, tell participants to start with --runs 1 so it stays fast and cheap, then use --runs 3 before a real PR.
-->

---
class: dense
---

# Exercise 3 · Test & improve your Skill (30 min)

Ask your agent to use **`skill-testing`**, or run the commands directly:

1. **Structure check (2 min)**
   ```bash
   python3 scripts/build_marketplaces.py
   ```
   Fix every `ERROR` until it prints cleanly.
2. **Triggering on 2 models (10 min)**
   Review `evals/trigger-queries.json` first (are the negatives genuine near-misses?). Run `skill_eval.py trigger` with `--runs 1` (fast for tonight) on two models + at least one competing Skill via `--with`.
3. **Output check on 1 test case (12 min)**
   Run `skill_eval.py run <skill> --ids 1` (with and without the Skill). Read both outputs and `transcript.jsonl`. Grade both into `grading.json` and run `report`.
4. **Fix one real thing (6 min)**
   Missed a trigger? Tighten `description`. Weak output or wasted steps in the transcript? Update `SKILL.md` (or add a Gotcha) and rerun that case.

<!--
Keep an eye on AI credit usage: 10–20 queries x 1 run x 2 models is fast and affordable for a workshop. If someone doesn't have a CLI, have them run 4 trigger prompts and 1 test case by hand in fresh chats on two web models (e.g. Claude + ChatGPT).
-->

---
class: dense
---

# Testing gotchas (learn from our scars)

- **An installed copy wins.** If your Skill is already installed as a plugin or personal Skill, the agent may load *that* old version. Disable it while testing.
- **Simple prompts don't trigger Skills.** *"What is BVA?"* won't load a Skill — agents handle trivial questions directly. Test with concrete, multi-step tasks.
- **One run is luck.** Models are nondeterministic. Use `--runs 3` before drawing conclusions on a real PR.
- **Read `transcript.jsonl`, not just the output.** It shows whether the agent followed your steps, skipped one, or wasted time.
- **The author is a lenient grader.** Grade in a fresh session, demand quoted evidence, and let a human look at the output.
- **Don't overfit.** Keep ~40% of your trigger queries aside as a validation set when tuning the description.

<!--
These six gotchas come straight from dogfooding skill-testing on itself. Especially the first and last ones: people often wonder why a Skill didn't change behaviour when an older installed plugin copy was silently winning.
-->

---
layout: section
---

# 4. Peer review & contribute

Swap Skills, check quality, open a PR

<!--
Last 15 minutes: fresh eyes from another pair, then get your Skill into a pull request so it doesn't die on your laptop.
-->

---
class: dense
---

# Exercise 4 · Swap, review & open a PR (15 min)

**1. Swap with another pair (7 min)**
- Read *only* their `SKILL.md` and `README.md` — try their Skill cold on one prompt
- Give **one concrete improvement**: unclear step, missing gotcha, or a description that overlaps with another Skill

**2. Open your pull request (8 min)**
- Fill in the **Tested on** table in your Skill's `README.md`
- Branch `skill/<skill-name>` (don't commit `<skill>-workspace/`)
- Not the first Skill in its category? Bump `version` in `<category>/plugin.json` (`0.1.0` → `0.1.1`), or clients won't deliver the update
- Regenerate catalogues and validate:
  ```bash
  python3 scripts/build_marketplaces.py
  python3 scripts/build_marketplaces.py --check --base origin/main
  ```
- Push and open a PR naming the **category, owner and discipline reviewer**

> No Git checkout tonight? Zip your Skill folder and attach it to an issue in `Sofius-NL/skill-library`.

<!--
Remind pairs about the plugin.json version bump! Claude Code caches plugins by version and ignores updates if the version didn't change. build_marketplaces.py --check --base origin/main catches this in CI too.
-->

---
class: dense
---

# Before you merge: the Sofius checklist

A Skill is ready for review when:

- [ ] **Structure check** passes (`build_marketplaces.py --check`)
- [ ] **Triggering** tested on at least two LLMs, misses explained
- [ ] **Test cases** in `evals/`, run with and without the Skill on ≥2 LLMs
- [ ] **Tested on** table filled in in `README.md`
- [ ] **No client data, personal data, secrets, or stored user settings**
- [ ] **Owner & discipline reviewer** named in the PR

### Keep going after tonight

- **Library & docs:** `Sofius-NL/skill-library` (`docs/01`–`08`, `CONTRIBUTING.md`)
- **Open standard:** [agentskills.io](https://agentskills.io/)
- **More on testing AI Skills:** [ghislain.dev/slides/keep-your-minions-in-line/](https://ghislain.dev/slides/keep-your-minions-in-line/)

<!--
Wrap up, thank everyone, and ask two pairs to share in 1 minute what Skill they built and one surprise they hit during testing.
-->

---
layout: end
hideInToc: true
---

# Thanks!

Questions, stuck on a PR, or want to pair on a Skill?

[ghislain.dev](https://ghislain.dev) · `Sofius-NL/skill-library`
