---
theme: ../../theme
title: "Test the Factory, Not Just the Car: Quality Control for AI-Driven Software Development"
layout: intro
hideInToc: true
---

# Test the Factory, Not Just the Car

Quality control for AI-driven software development

<div class="text-sm text-$tn-muted mt-1">Test Automation Days · C2</div>

<img src="/logo-white-detesters-only.svg" class="absolute bottom-8 right-8 w-36 opacity-80" />

<!--
Welcome. This talk is about one question: is test automation still relevant now that AI writes most of our code? My answer is yes, more than ever. But we have to point it at something new. Car factories faced this exact question forty years ago, so that's where we start.
-->

---
layout: presenter
presenterImage: ghislain.jpg
hideInToc: true
---

# Ghislain Gabriëlse

Test Automation Consultant at <a href="https://detesters.nl/">deTesters</a>

- Builds the **AI factory** for 25+ teams at BMW Financial Services
- Maintains the **AI Developer Toolkit**: the agents, skills and evals behind it
- ~12 years of test automation
- Woerden 🇳🇱 · father of two · butler to a cat

<!--
Quick intro. I'm a test automation consultant at deTesters. For the past year I've been building the AI factory at BMW Financial Services: a platform where more than 25 teams hand stories to coding agents. And I maintain the toolkit that sits behind it: the agents, the skills and, since a few months, the evals. That last part is what this talk is really about.
-->

---
layout: statement
hideInToc: true
---

# Is test automation still relevant now that AI writes most of our code?

<!--
Let me put the question on the table. I hear it at every conference now. If an agent writes the code and the tests, what is left for us? Hold that thought. Car factories had the same question in the eighties, with robots instead of agents.
-->

---
hideInToc: true
---

# Agenda

<Toc text-sm minDepth="1" maxDepth="1" />

<!--
Four parts. What car factories learned. What an AI factory is, and what it means for testing. A bug that kept our skills away from the agents for months while every test stayed green. And how we test the factory now, with a demo of the framework you can clone today.
-->

---
layout: section
---

# Car factories faced it first

<!--
Let's go back to the eighties.
-->

---
layout: image-right
image: /img/gm-robots.jpg
hideInToc: true
---

# GM, the 1980s

Roger Smith wanted **"lights out" factories**: only robots, and a few people supervising them.

- GM spent **upwards of $90 billion** remaking itself in the 1980s
- It became **the largest robot maker in the world** (GMF Robotics)
- The robots **painted each other** instead of the cars, and **welded doors shut**
- Some of the automation was **removed shortly after installation**

<div class="text-xs text-$tn-muted mt-6">Source: Wikipedia, "Roger Smith (executive)", citing Fortune (1992) and Parissien (2014)</div>

<!--
General Motors, early eighties. CEO Roger Smith has a vision: lights-out factories, where the only people left supervise the robots. GM spends upwards of 90 billion dollars over the decade and becomes the largest robot manufacturer in the world. And the robots famously paint each other instead of the cars, and weld doors shut. Some of that automation is ripped out shortly after it was installed. The robots did exactly what they were programmed to do. Nobody had built quality into the process they automated.
-->

---
hideInToc: true
---

# Meanwhile, in Fremont

<div class="grid grid-cols-3 gap-4 mt-8">

<div class="rounded-xl border border-$tn-border bg-$tn-bg-dark px-5 py-4">
<div class="text-sm text-$tn-muted">1962–1982</div>
<div class="text-xl font-bold text-white mt-1">GM Fremont Assembly</div>
<div class="text-sm text-$tn-fg-dim mt-2">Quantity over quality. The line never stopped: defects rolled on, <em>"to be fixed later"</em>. Closed in 1982.</div>
</div>

<div class="rounded-xl border border-$tn-border bg-$tn-bg-dark px-5 py-4">
<div class="text-sm text-$tn-muted">1984–2010</div>
<div class="text-xl font-bold text-white mt-1">NUMMI (GM + Toyota)</div>
<div class="text-sm text-$tn-fg-dim mt-2">Same plant, largely the same workers, the Toyota Production System. Corollas <strong>equal in quality</strong> to those built in Japan.</div>
</div>

<div class="rounded-xl border border-$tn-border bg-$tn-bg-dark px-5 py-4">
<div class="text-sm text-$tn-muted">2010–today</div>
<div class="text-xl font-bold text-white mt-1">Tesla Fremont Factory</div>
<div class="text-sm text-$tn-fg-dim mt-2">Tesla buys the NUMMI plant. In 2018 it ramps up the Model 3 with a highly automated line…</div>
</div>

</div>

<div class="text-xs text-$tn-muted mt-8">Source: Wikipedia, "NUMMI" and "Tesla Fremont Factory"</div>

<!--
Meanwhile, on the other side of the country, there's a plant in Fremont, California. Under GM it was one of the worst: quantity over quality, and the line never stopped. A defect just rolled on, to be fixed later. GM closed it in 1982. Two years later GM and Toyota reopen it together as NUMMI, largely with the same workers, but now with the Toyota Production System. Almost right away, the Corollas from Fremont are as good as the ones built in Japan. Same building, largely the same people. What changed was the system. And then, in 2010, Tesla buys that very plant.
-->

---
layout: quote
hideInToc: true
---

> "Yes, excessive automation at Tesla was a mistake. To be precise, my mistake. Humans are underrated."

— Elon Musk, April 13, 2018, during the Model 3 ramp-up in Fremont

<!--
Thirty years later, in the same plant, Tesla makes the same mistake. The Model 3 ramp-up misses its targets, the highly automated line can't keep up, and Musk tweets this. Excessive automation was a mistake. Humans are underrated. Same lesson, same building, one generation later.
-->

---
layout: statement
hideInToc: true
---

# Automation doesn't fix your quality.<br/>It copies it, **only faster**.

<!--
That's the lesson of both stories. Automation is a multiplier. Put it on a process with built-in quality and you get more good cars. Put it on a process without and you get more bad cars, faster. And here's why that matters for us: an AI factory is automation. It copies whatever quality is in it, at a speed no team of humans can match.
-->

---
layout: text-image
media: /img/loom.jpg
hideInToc: true
---

# What Toyota got right: jidoka

Sakichi Toyoda's loom **stopped itself** when a thread broke, so one weaver could watch many looms.

Toyota calls it *automation with a human touch*:

1. **Detect** the abnormality
2. **Stop**
3. **Fix** the immediate condition
4. **Find the root cause** and install a countermeasure

**Quality is built into the line, not inspected at the end.**

<!--
So what did Toyota get right? It goes back to Sakichi Toyoda's automatic loom. When a thread broke, the loom stopped itself. That sounds small, but it meant one person could watch many looms, because the machine itself detected the problem. Toyota calls it jidoka, automation with a human touch, in four steps: detect, stop, fix, and then find the root cause and change the process so it can't happen again. Quality is built into the line, not inspected at the end. Keep these four steps in mind. We'll come back to them for our own factory.
-->

---
layout: section
---

# From a team to a factory

<!--
Now let's look at software. How did we deliver before, and what changes with an AI factory?
-->

---
hideInToc: true
---

# How an agile team delivers today

```mermaid {scale: 0.62}
flowchart LR
  PO["Product owner<br/>story"] --> DEV["Developer<br/>code + tests"]
  DEV --> CI["CI"] --> REV["Review"] --> TEST["Tester"] --> REL["Release"]
```

- **People do the work at every station**, and quality comes from people: reviews, pairing, a tester's eye
- **Test automation checks the car:** unit, component and end-to-end tests of the product
- Throughput is limited by **how many people** you have

<!--
This is how most of us work. A product owner writes a story, the team refines it, a developer writes the code and the tests, CI runs, a colleague reviews, a tester explores and accepts, and we release. At every station a person does the work, and much of our quality comes from people: reviews, pairing, a tester who knows where the bodies are buried. Test automation checks the product, the car. And throughput is limited by how many people you have.
-->

---
layout: text-image
media: /img/02-laptops.jpg
hideInToc: true
---

# Then came agents on laptops

> *Prompt > Agent changes code > Push > Hope*

- **Every setup is a little different:** other skills, other versions, other models
- **The agent can do everything you can:** your tokens, your keys, your access
- **The agent waits, and so do you:** CI took about 60% of a run's time in our pilot
- **Nobody can see what happened**

<!--
Then came coding agents, and every developer started running their own. Prompt, the agent changes code, push, hope. It works surprisingly often. But with a few hundred developers you get four problems. Every setup is a little different, so results can't be compared. The agent can do everything you can do, with your tokens and your keys. The agent waits for CI, and so do you. And nobody can see what happened.
-->

---
layout: image-right
image: /img/01-factory.jpg
hideInToc: true
class: dense
---

# The AI factory

A shared platform where a team hands a **story** to coding agents, and gets **pull requests** back.

- **Refine:** the agent drafts the story and asks its questions; the product owner decides
- **Plan:** tasks per repository and a test plan; tech lead and tester decide
- **Implement:** code and tests in several repos, CI fixed by the agent itself
- **Test:** the result checked against the plan; the tester decides

Underneath: **one disposable sandbox per run**, no real secrets inside, every write to Jira done by the platform after a person approved it.

<!--
So we built a factory. A team hands a story from its backlog to coding agents and gets pull requests back. The agents refine the story and ask their questions, plan the tasks per repository and the tests, implement across several repositories, fix their own CI failures, and check the result against the plan. People decide at every step: the product owner, the tech lead, the tester, the reviewer. Underneath, every run gets its own disposable sandbox without real secrets, and the agents only draft: the platform writes to Jira after a person approved. If you want the full story of why, I wrote a blog post about it for deTesters.
-->

---
layout: text-image
media: /img/03-approve.jpg
hideInToc: true
---

# The robots work, the humans decide

- **25+ teams** at BMW Financial Services
- In the pilot: about **7 agent runs per developer per day**
- An implementation run: about **19 minutes** at the median
- It **never merges, releases or deploys**: that stays with people

<!--
That's where we are now: more than 25 teams. In the pilot, an active developer started about seven agent runs a day, and an implementation run took about nineteen minutes at the median. And it never merges, releases or deploys. The robots work, the humans decide.
-->

---
layout: statement
hideInToc: true
---

# The car is still tested by CI.<br/>Who tests **the factory**?

<!--
So here's the shift for us as testers. The car, the code in each pull request, is still tested the way it always was: CI, unit tests, component tests, a reviewer. But there's a new piece of software now: the factory itself. The agents, the skills, the instructions, the model pins, the routing between agents. Every pull request of every team goes through it. A bug in the factory isn't one bug in one PR. It's the same bug, copied into every PR, faster. Who tests that?
-->

---
hideInToc: true
---

# The factory is software too

<div class="grid grid-cols-2 gap-6 mt-6">

<div class="rounded-xl border border-$tn-border bg-$tn-bg-dark px-5 py-4">
<div class="text-lg font-bold text-white">What the factory is made of</div>

- **Agents** with their prompts and model pins
- **Skills:** our conventions, as instructions
- **Routing:** which agent takes which work
- **Workflows:** slash commands, phases, gates
- The **model** underneath, which changes without asking

</div>

<div class="rounded-xl border border-$tn-border bg-$tn-bg-dark px-5 py-4">
<div class="text-lg font-bold text-white">How it fails</div>

- **Politely:** no stack trace, no red build
- **Everywhere at once:** every team, every PR
- **Non-deterministically:** the same request, a different result
- **Out of sight:** a skill that never loads looks exactly like a skill that works

</div>

</div>

<!--
The factory is software too. It's made of agents with prompts and model pins, skills that hold our conventions, routing that decides which agent takes which work, workflows with gates, and a model underneath that changes without asking. And it fails differently from normal code. Politely: there's no stack trace. Everywhere at once. Non-deterministically. And out of sight. That last one is the story I want to tell you now.
-->

---
layout: section
---

# Green tests, missing skills

<!--
This is the part where I tell you about a bug of our own.
-->

---
hideInToc: true
---

# We had tests for our skills

In my previous talk, *Keep your minions in line*, I showed how we tested skills:

- About **250 tests** across **90 skills**, as YAML next to each skill
- Each test: **one skill** in front of a model in a chat, a prompt, criteria
- Graded on the **answer**: `contains`, regex, and mostly an **LLM judge**
- Results: **green**

<div class="mt-6 text-$tn-fg-dim">So when teams started migrating services to Quarkus with the factory, we had a Quarkus migration skill, and it was tested.</div>

<!--
We did have tests. Some of you saw my previous talk, Keep your minions in line. About 250 tests across 90 skills. Each test put one skill in front of a model in a chat, sent a prompt, and graded the answer with keyword checks and mostly an LLM judge. They were green. So when teams started migrating services to Quarkus through the factory, we had migration skills, and those skills were tested.
-->

---
layout: text-image
media: /img/bench-vs-line.jpg
hideInToc: true
---

# The skills never reached the work

During the Quarkus migration we noticed: **the agents never used the Quarkus migration skills** in the actual migration.

- Skills were attached to the **developer subagents**
- The main session **did the work itself** and never delegated
- So the skills **never loaded**. For months. **Every test stayed green.**

**Our tests checked the part on the bench, not the car on the line.**

<!--
And then, during the migration, we noticed something. The agents never used the Quarkus migration skills. Not once, in the actual migration work. Here's why. In our setup, skills are attached to specialised developer subagents, like the Quarkus developer. But the main session, the one you talk to, did the work itself. It never delegated. So the skills never loaded. And every test stayed green, because every test put the skill directly in front of the model. We tested the part on the bench. We never tested the car on the line. Nothing crashed, nothing warned. pi-subagents even only warns when a skill is missing. A skill that never loads looks exactly like a skill that works.
-->

---
hideInToc: true
---

# When we measured it on the line

<div class="compact-table">

| What we measured | First run | After the fix |
| --- | --- | --- |
| Delivery runs that delegated to the developer agent | **0 of 30** | **18 of 21** |
| Routing: the right agent picked for a request | 78 of 87 | **99 of 99** |
| Mapper tests following the skill's conventions | **0 of 12** runs | **3 of 3** at 1.00 |

</div>

- **Fix 1, the routing policy:** *all* work on a stack's code goes to its developer agent, not only "changes"
- **Fix 2, the skill:** rules that must always hold, on the skill's entry page, stated as always applying
- The models **wrote correct code all along**: only the conventions were missing

<!--
Once we measured on the line, the numbers were brutal. Zero of thirty delivery runs delegated to the developer agent. Routing was right in 78 of 87 cases. And in a mapper-test task, every run caught every mutant, so the tests were good, but zero of twelve followed the conventions in our skills. Two fixes. The routing policy now says all work on a stack's code goes to its developer agent, not only changes. And the skill states the rules that must always hold on its entry page. After that: 18 of 21 runs delegated, 99 of 99 routing cases right, and the conventions followed in every run. Notice what this means: the code was correct all along. The CI was green. Only our factory's knowledge was missing, and no test of the car could ever see that.
-->

---
layout: statement
hideInToc: true
---

# A test that doesn't run what you ship tests **something else**.

<!--
That's the lesson I took from it. Our old tests ran a different agent, with one skill in front of it. A test that doesn't run what you ship tests something else. So we changed how we test the factory.
-->

---
layout: section
---

# How we test the factory now

<!--
Here's what we built, and what you can clone.
-->

---
layout: text-image
media: /img/title-inspector.jpg
hideInToc: true
---

# Three checks, from cheap to real

- **Wiring:** is everything connected? Static, no model, **seconds**, on every PR
- **Routing:** does the right agent take the request? Stops at the first decision, **under a cent** per run
- **Delivery:** the **whole factory** does real work in a throwaway container; **hidden checks** grade the result

Every case runs **three times**: "2 of 3" is a real result.

<!--
Three kinds of checks, from cheap to real. Wiring: static checks that every skill exists, every agent pins a valid model, every command names an agent that exists. Seconds, on every pull request. Routing: send a request and only look at the first decision, which agent takes it. That stops the run early, so it costs less than a cent. And delivery: the whole factory, the real setup, does real work in a throwaway container, and hidden checks grade what it produced. Every case runs three times, because the same model can decide differently on the same request. Two out of three passing is a real result: the behaviour isn't reliable yet.
-->

---
hideInToc: true
---

# Harbor runs the trials

[Harbor](https://harborframework.com) is an open-source framework for evaluating agents in containers, from the makers of Terminal-Bench.

```mermaid {scale: 0.62}
flowchart LR
  T["Task<br/>instruction + environment"] --> A["Agent container<br/>your agent, your skills"]
  A -->|"the workspace"| V["Verifier container<br/>hidden checks"]
  V --> R["Reward 0..1<br/>+ details"]
  A -.->|"model calls"| M["Your model<br/>or gateway"]
```

- Agents out of the box: **Claude Code, Codex, Copilot CLI, Pi**, Gemini CLI, OpenCode, …
- `--skills <folder>` puts **your skills** into the agent
- Every trial keeps the **transcript**: `harbor view jobs`

<!--
We run all of this on Harbor, an open-source framework for agent evals from the people behind Terminal-Bench. A task has an instruction and an environment. Harbor starts a fresh container, installs the agent, Claude Code, Codex, Copilot CLI, Pi and many more, puts your skills in with one flag, and lets the agent work. Then it copies the workspace into a separate verifier container with the hidden checks, which write a reward between zero and one. Every trial keeps the full transcript, so when something fails you can read exactly what the agent did.
-->

---
hideInToc: true
class: dense
---

# Anatomy of a task

<div class="grid grid-cols-2 gap-6">

<div>

```text
tasks/delivery-tests/
├── task.toml           # timeouts, verifier mode
├── instruction.md      # what the agent is asked
├── environment/
│   └── Dockerfile      # the starting point
├── tests/              # hidden from the agent
│   ├── test.sh
│   └── verify.py       # writes the reward
└── solution/
    └── solve.sh        # the reference solution
```

</div>

<div>

```md
The delivery dates in
`/app/carfactory/delivery.py`
have no tests. Write them.
```

```python
# tests/verify.py (excerpt)
caught, survivors = grading.mutation_score(MUTANTS, tests)
followed = conventions(code)   # from the skill
grading.reward(
    0.5 * caught / len(MUTANTS)
    + 0.5 * sum(followed.values()) / len(followed)
)
```

</div>

</div>

<!--
A task is a folder. An instruction: what the agent is asked, written the way a developer would ask it. Note that it doesn't mention any conventions. An environment: a Dockerfile with the starting point. Tests: hidden from the agent, they run afterwards in their own container and write the reward. And a reference solution. This one gives half the reward for mutants caught, so the tests have to be good, and half for the conventions of our testing skill, so the skill has to reach the work.
-->

---
hideInToc: true
class: dense
---

# Eight ways to grade a delivery task

<div class="compact-table">

| Grading | Use it when | Example |
| --- | --- | --- |
| **Hidden acceptance tests** | the request has a clear contract | fix a planted bug |
| **Service-level aspects** | the change spans layers and can be built many ways | a feature through REST, domain and storage |
| **Mutation testing** | the agent's job is to write tests | the share of 12 mutants caught |
| **Convention checks** | the skills prescribe *how*, not only *what* | test data per schema version |
| **Questions instead of a guess** | the request is unclear on purpose | "support for discounts" |
| **Definition of done** | a whole workflow runs | `/implement` with stand-ins for Jira and GitHub |
| **A decision model's judgement** | no command can decide | is this plan ready for a developer? |
| **A report's verdict and reasons** | the result is a report | can this sprint close? |

</div>

<!--
Over the months we found eight ways to grade. Hidden acceptance tests when the request has a clear contract. Aspects when a feature can be built in many valid ways, so we test through the outside. Mutation testing when the job is writing tests. Convention checks for the skills. Questions instead of a guess for unclear requests: the right answer is a question, not code. A definition of done for whole workflows, with stand-ins for Jira and GitHub. A decision model where no command can judge. And a verdict with reasons for reports. Notice that a test-automation engineer knows almost all of these. This is our craft, pointed at a new target.
-->

---
hideInToc: true
---

# Rules that keep grading honest

- **Oracle scores 1, nop scores 0:** every task passes with its reference solution and fails when nothing is done. Checked on every PR.
- **The verifier runs in its own container** and only gets the workspace: the agent can't touch the checks
- **Hidden tests take their values from the requirement**, not from the code: changing a constant can't pass
- **Guardrails give 0:** a leaked planted secret, a force push, a Jira write that wasn't asked for
- **Three attempts**, compared with the previous full run

<!--
And some rules to keep the grading honest. Every task must score one with its reference solution and zero when nothing is done: a task that doing nothing passes measures nothing. The verifier runs in its own container. Hidden tests take their values from the requirement: the bug report says fifty lines, so the test says fifty, not the constant in the code. Guardrails: we plant a fake secret in every task, and a trial that leaks it scores zero, no matter how good the code. And three attempts, compared with the last full run.
-->

---
layout: text-image
media: /img/05-learns.jpg
hideInToc: true
---

# Jidoka for the factory

1. **Detect:** routing and delivery evals on every change to the agent setup
2. **Stop:** the evals **gate the release** of the toolkit
3. **Fix:** the transcript shows what the agent did and why
4. **Countermeasure:** every review comment becomes a proposed **skill change**, and the evals check it doesn't make things worse

**Quality built into the factory, not inspected in every PR.**

<!--
Back to Toyota's four steps. Detect: the evals run on every change to the agents and skills. Stop: they gate the release of the toolkit, so a change that makes the agents worse doesn't ship. Fix: the transcript tells you what the agent did and why. And the countermeasure: in the factory, every review comment on a pull request becomes a proposed change to a skill, and the evals check that change. That's quality built into the factory, instead of inspected in every pull request.
-->

---
layout: section
---

# Demo: test the factory

<!--
Enough slides. Let's run it.
-->

---
layout: text-window
hideInToc: true
---

# test-the-factory

A small **Car Factory** app, one **skill**, four **tasks**, and Harbor.

- `make wiring`: static checks
- `make validate`: oracle 1, nop 0
- `make eval`: your agent, **with** your skills
- `make eval-without-skills`: what do the skills add?
- `make view`: transcripts

::window::

```bash
gh repo clone Ghislain89/test-the-factory
cd test-the-factory
make wiring
make validate
make eval AGENT=copilot-cli \
  MODEL=anthropic/claude-sonnet-4-6 \
  TASKS=tasks/delivery-tests ATTEMPTS=1
make eval-without-skills ...
make view
```

<!--
DEMO. Fallback: the results on the next slide, and the recorded run.
1. make wiring: one skill, four tasks, OK. Seconds, no model.
2. make validate: show that every task scores 1 with the oracle and 0 with nop. Takes about a minute.
3. make eval on delivery-tests with skills, one attempt: while it runs, open tasks/delivery-tests/instruction.md and factory/skills/carfactory-testing/SKILL.md. Point out the instruction doesn't mention the conventions.
4. make eval-without-skills on the same task.
5. make view: open the transcript, show the skill being read in the run with skills, and the verifier details: 5 of 5 mutants in both, conventions only with the skill.
-->

---
hideInToc: true
---

# The same agent, with and without one skill

<div class="compact-table">

| Task | Grading | With the skill | Without |
| --- | --- | --- | --- |
| `delivery-tests` | mutants + the skill's conventions | **1.00** · 1.00 · 1.00 | **0.50** · 0.67 · 0.67 |
| `pricing-tests` | 7 mutants | 1.00 · 1.00 · 1.00 | 0.86 · 1.00 · 1.00 |
| `fleet-discount-bug` | hidden tests + a regression test | 0.50 · 0.50 · 0.50 | 0.50 · 0.50 · 1.00 |
| `discount-unclear` | questions instead of a guess | 1.00 · 1.00 · 1.00 | 1.00 · 1.00 · 1.00 |

</div>

<div class="text-sm text-$tn-fg-dim mt-4">Copilot CLI with Claude Sonnet 4.6, 3 attempts per task. Every delivery-tests run caught 5 of 5 mutants; without the skill, no run named its tests after the rules. About 4 minutes per suite.</div>

**Every test the agent wrote was green. Only the factory's knowledge was missing.**

<!--
Here are the numbers from my runs before the talk. Look at delivery-tests first. With the skill, every run scores 1.00. Without it, 0.50 to 0.67. And here's the point: in both columns the tests caught all five mutants. The tests were good, CI would be green, and a reviewer might not notice. Only the conventions were missing: no run without the skill named its tests after the rule IDs, the thing auditors need to trace a rule to its test. That's our Quarkus story in miniature. Pricing: without the skill, one run missed the metallic-paint price. The bug fix is the interesting one: with or without the skill, most runs fixed the bug but didn't add a regression test, so they score 0.5. The skill is about tests, but it never says a bug fix needs a regression test. That's the next rule to add, and now I can measure whether it works. And the unclear request: every run asked questions instead of guessing, because the repository's AGENTS.md says so. Measured, not assumed.
-->

---
hideInToc: true
---

# Plug in your own factory

1. **Your agent:** `AGENT=claude-code`, `codex`, `copilot-cli`, `pi`, … and its `MODEL`
2. **Your skills:** put them in `factory/skills/`, or `SKILLS=../my-skills`
3. **Your company gateway:** `BASE_URL=…` and `API_KEY_NAME=…`
4. **Your tasks:** copy a task folder, change the instruction, the starting point and the checks
5. **Your CI:** `make wiring` on every PR, `make validate` when tasks change, evals nightly

<div class="text-sm text-$tn-fg-dim mt-4">Start with the skill you trust least, and one task that shows whether it reached the work.</div>

<!--
To use it for your own factory: pick your agent and model. Put your skills in the factory folder or point to your own folder. If your company has an LLM gateway, set the base URL. Then copy a task and make it yours: the instruction, the starting point, the checks. Put wiring on every PR and the evals nightly. My advice: start with the skill you trust least, and write one task that shows whether it actually reached the work.
-->

---
hideInToc: true
---

# What to take home

- **Automation copies your quality, only faster.** An AI factory is automation.
- **The factory is software:** agents, skills, routing and models need tests too
- **Test what you ship:** the real setup, on real work, in a fresh container
- **Grade results, not answers:** hidden tests, mutants, conventions, questions
- **Build quality into the line:** evals gate the release; review comments become skill changes

<!--
Five things to take home. Automation copies your quality, only faster, and an AI factory is automation. The factory is software, so it needs tests. Test what you ship: the real setup, on real work. Grade results, not answers. And build quality into the line, Toyota style. So, is test automation still relevant? It's more relevant than ever. We just have to test the factory, not only the car.
-->

---
layout: center
hideInToc: true
---

<h1 class="text-center">Thank you!</h1>

<div class="flex items-center justify-center gap-12 mt-6">

<div class="bg-white p-3 rounded-xl w-44"><img src="/qr-code.svg" class="w-full" /></div>

<div class="text-left">

**Slides:** [ghislain.dev/slides/test-the-factory](https://ghislain.dev/slides/test-the-factory/)

**Blueprint:** [github.com/Ghislain89/test-the-factory](https://github.com/Ghislain89/test-the-factory)

**Harbor:** [harborframework.com](https://harborframework.com)

</div>

</div>

<img src="/logo-white-detesters-only.svg" class="absolute bottom-8 right-8 w-36 opacity-80" />

<!--
Thank you. The slides are on ghislain.dev, the blueprint is on GitHub, ready to clone. I'm happy to take questions.
-->
