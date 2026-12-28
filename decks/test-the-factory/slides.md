---
theme: ../../theme
title: "Test the Factory, Not Just the Car: Quality Control for AI-Driven Software Development"
layout: intro
hideInToc: true
---

# Test the Factory,<br/>Not Just the Car

Quality control for AI-driven software development

<!--
Welcome everyone. Glad to be here at Test Automation Days.
This talk is about one question we keep hearing at every meetup and every conference right now: if AI writes the code — and half the tests — what is left for test automation engineers?
My answer is: more work than we've ever had. We just have to point our craft at a different target.
Car factories ran straight into this exact problem forty years ago, with robots instead of agents. So that's where we start.
-->

---
layout: presenter
presenterImage: ghislain.jpg
hideInToc: true
---

# Ghislain Gabriëlse

Test Automation Consultant at <a href="https://detesters.nl/">deTesters</a>

- Builds the **AI factory** for 25+ teams at BMW Financial Services
- Maintains the **AI Developer Toolkit**: agents, skills, and evals
- ~12 years in test automation
- Woerden 🇳🇱 · father of two minions · butler to a cat

<!--
Quick intro. I'm Ghislain, test automation consultant at deTesters.
For the past year I've been helping build what we call the AI factory at BMW Financial Services — a shared platform where more than 25 teams hand Jira stories to coding agents.
I also maintain the toolkit behind it: the agents, the skills, and — after learning a painful lesson I'll share in a few minutes — the evals that test them.
-->

---
layout: center
hideInToc: true
---

<div class="max-w-3xl">
  <div class="andon-tag mb-4">■ TEST AUTOMATION DAYS // THE QUESTION</div>
  <div class="text-4xl font-extrabold text-$tn-fg-bright leading-tight tracking-tight">
    Are we still relevant now that AI writes the code?
  </div>
  <div v-click class="andon-callout mt-10 text-xl text-$tn-fg-bright">
    Yes. We just have to stop testing <span class="text-$tn-orange font-semibold">only</span> the car.
  </div>
</div>

<!--
That's literally the theme of this conference: are we still relevant in an AI-powered world?
If you spend your days testing the output of one team at a time, it's a fair question.
My claim for the next forty minutes: our job didn't shrink. It moved upstream — from checking every car coming off the line to testing the factory that builds them.
-->

---
layout: section
station: "STATION 01 // HISTORICAL PRECEDENT"
kicker: "CAR FACTORIES"
---

# Car factories faced it first

<!--
Let's rewind to the 1980s. Different hardware, exact same trap.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">01</span> // CAR FACTORIES FACED IT FIRST</span>
  <span>CASE: GENERAL MOTORS (1980s)</span>
</div>

# GM, the 1980s

<div class="grid grid-cols-12 mt-5 border-t border-$tn-border">

<div class="col-span-5 pr-8 pt-6 border-r border-$tn-border">
  <div class="font-mono text-7xl font-bold text-$tn-orange leading-none tracking-tight">$90B</div>
  <div class="text-sm text-$tn-fg-dim mt-5 leading-relaxed">
    spent chasing CEO Roger Smith's vision of <strong class="text-$tn-fg-bright">"lights-out"</strong> factories.
  </div>
</div>

<div class="col-span-7 pl-8">
  <div v-click class="py-4 border-b border-$tn-border">
    <div class="andon-tag mb-1">01 · SCALE</div>
    <div class="text-base text-$tn-fg-bright font-semibold">Became the largest robot maker on Earth</div>
    <div class="text-sm text-$tn-fg-dim mt-0.5">Co-founded GMF Robotics with FANUC and filled plants like Hamtramck with automation.</div>
  </div>
  <div v-click class="py-4 border-b border-$tn-border">
    <div class="andon-tag mb-1">02 · FAILURE MODE</div>
    <div class="text-base text-$tn-fg-bright font-semibold">The robots painted each other and welded doors shut</div>
    <div class="text-sm text-$tn-fg-dim mt-0.5">They executed their instructions faithfully — nobody had built quality into the process underneath.</div>
  </div>
  <div v-click class="py-4">
    <div class="andon-tag mb-1">03 · OUTCOME</div>
    <div class="text-base text-$tn-fg-bright font-semibold">Automation ripped back out</div>
    <div class="text-sm text-$tn-fg-dim mt-0.5">Years later, the plant still couldn't beat Toyota's factories running with far fewer robots.</div>
  </div>
</div>

</div>

<!--
General Motors in the 1980s. CEO Roger Smith wanted "lights-out" factories — turn off the lights, let robots build the cars, leave a few humans watching monitors.
GM spent upwards of ninety billion dollars over the decade and became the largest robot manufacturer in the world through GMF Robotics.
And famously, at Hamtramck, robots spray-painted each other instead of the cars and welded doors shut. Parts of the automation had to be ripped out shortly after installation.
The robots weren't broken. They did exactly what they were told — at machine speed — on top of a broken process.
-->

---
layout: image-right
image: /img/fremont-stamping.jpg
caption: "FREMONT FACTORY FLOOR // PHOTO: STEVE JURVETSON (CC BY 2.0)"
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">01</span> // FREMONT, CALIFORNIA</span>
  <span>1962 – TODAY</span>
</div>

# Same plant, three lives

<div class="space-y-5 mt-6">
  <div class="border-l-2 border-$tn-red pl-4">
    <div class="andon-tag red">1962 – 1982 // GM FREMONT</div>
    <div class="text-sm text-$tn-fg mt-1">The line never stopped. Defects rolled on, <em>"to be fixed later."</em> Closed in 1982.</div>
  </div>
  <div v-click class="border-l-2 border-$tn-green pl-4">
    <div class="andon-tag green">1984 – 2010 // NUMMI (GM + TOYOTA)</div>
    <div class="text-sm text-$tn-fg mt-1">Same building, largely the same workers, Toyota Production System. Quality matched Japan.</div>
  </div>
  <div v-click class="border-l-2 border-$tn-orange pl-4">
    <div class="andon-tag">2010 – TODAY // TESLA FREMONT</div>
    <div class="text-sm text-$tn-fg mt-1">Bought the NUMMI plant. Tried to automate the Model 3 line wall-to-wall in 2018…</div>
  </div>
</div>

<!--
Meanwhile, on the other side of the country, there's one building in Fremont, California that proves the point twice.
Under GM, Fremont was notorious: quantity over quality, the line never stopped, broken cars rolled to the end to be patched up later. GM shut it down in 1982.
Two years later GM and Toyota reopened it as NUMMI — same plant, largely the same workforce, now running the Toyota Production System. Almost overnight, Fremont built Corollas equal in quality to Japan.
Then in 2010, Tesla bought that exact building. And in 2018, during the Model 3 ramp-up, they tried wall-to-wall automation all over again.
-->

---
layout: center
hideInToc: true
---

<div class="max-w-3xl">
  <div class="border-l-3 border-$tn-orange pl-7 py-2">
    <div class="font-mono text-xs uppercase tracking-widest text-$tn-muted mb-4">
      ELON MUSK (@ELONMUSK) // APR 13, 2018
    </div>
    <div class="text-3xl font-semibold text-$tn-fg-bright leading-snug tracking-tight">
      “Yes, excessive automation at Tesla was a mistake. To be precise, my mistake. Humans are underrated.”
    </div>
  </div>

  <div v-click class="mt-10 pt-6 border-t border-$tn-border text-2xl font-bold text-$tn-fg">
    Automation doesn't fix your quality.
    <span class="text-$tn-orange">It copies it, only faster.</span>
  </div>
</div>

<!--
Thirty years later, in the exact same building, Elon Musk tweeted this during the Model 3 ramp-up.
That's the whole lesson of both stories in one sentence: automation doesn't fix your quality. It copies whatever quality you already have, just faster.
And an AI coding factory is automation. Give it a sloppy process and it doesn't save you — it multiplies the slop across every repository you own.
-->

---
layout: image-right
image: /img/toyoda-loom-1924.jpg
caption: "1924 TOYODA TYPE G AUTOMATIC LOOM // PHOTO: MORIO (CC BY-SA 3.0)"
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">01</span> // TOYOTA PRODUCTION SYSTEM</span>
  <span>JIDOKA</span>
</div>

# What Toyota got right: *jidoka*

<div class="text-sm text-$tn-fg-dim mt-1 mb-5">
  Sakichi Toyoda's 1924 loom <strong class="text-$tn-fg-bright">stopped itself</strong> the moment a thread broke — so one weaver could watch dozens of looms.
</div>

<div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-xs font-bold text-$tn-orange">01</span>
    <span class="text-sm text-$tn-fg-bright"><strong>Detect</strong> the abnormality</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-xs font-bold text-$tn-orange">02</span>
    <span class="text-sm text-$tn-fg-bright"><strong>Stop</strong> the line</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-xs font-bold text-$tn-orange">03</span>
    <span class="text-sm text-$tn-fg-bright"><strong>Fix</strong> the immediate condition</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-xs font-bold text-$tn-orange">04</span>
    <span class="text-sm text-$tn-fg-bright"><strong>Remove</strong> the root cause</span>
  </div>
</div>

<!--
So what did Toyota actually get right? It started before Toyota even built cars, with Sakichi Toyoda's 1924 Type G automatic loom — that's the real machine on the right.
When a single thread snapped, the loom stopped itself instead of weaving yards of defective fabric. That meant one person could tend thirty looms without inspecting every centimeter of cloth.
Toyota calls this jidoka — automation with a human touch — in four steps: detect, stop, fix, and remove the root cause so the machine never makes that defect again.
Keep those four steps in mind. They are the blueprint for how we test our AI factory today.
-->

---
layout: section
station: "STATION 02 // ASSEMBLY LINE"
kicker: "SOFTWARE DELIVERY"
---

# From a team to a factory

<!--
Now let's bring this to software. What changes when you go from an agile team to an AI factory?
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">02</span> // BASELINE DELIVERY</span>
  <span>HUMAN-IN-EVERY-STATION</span>
</div>

# How a team delivers today

<div class="flex items-center justify-between gap-2 mt-7">
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-3 py-4 text-center">
    <div class="andon-tag muted">PO</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Story</div>
  </div>
  <div class="font-mono text-$tn-muted">→</div>
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-3 py-4 text-center">
    <div class="andon-tag muted">DEV</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Code + tests</div>
  </div>
  <div class="font-mono text-$tn-muted">→</div>
  <div class="flex-1 border border-$tn-orange bg-$tn-surface px-3 py-4 text-center">
    <div class="andon-tag">AUTO</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">CI</div>
  </div>
  <div class="font-mono text-$tn-muted">→</div>
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-3 py-4 text-center">
    <div class="andon-tag muted">DEV</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Review</div>
  </div>
  <div class="font-mono text-$tn-muted">→</div>
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-3 py-4 text-center">
    <div class="andon-tag muted">QA</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Test</div>
  </div>
  <div class="font-mono text-$tn-muted">→</div>
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-3 py-4 text-center">
    <div class="andon-tag green">OPS</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Release</div>
  </div>
</div>

<div class="andon-grid-2 mt-10">
  <div>
    <div class="andon-tag mb-1.5">01 // HUMAN CRAFT</div>
    <div class="text-base font-bold text-$tn-fg-bright">Quality comes from people</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Pairing, code reviews, and a tester who knows where the bodies are buried.</div>
  </div>
  <div>
    <div class="andon-tag mb-1.5">02 // PRODUCT CHECKS</div>
    <div class="text-base font-bold text-$tn-fg-bright">Automation checks the car</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Unit, component, and end-to-end tests verify each product change. Throughput scales with headcount.</div>
  </div>
</div>

<!--
This is the delivery line we all grew up with.
A human sits at almost every station: product owner, developer, reviewer, tester. Our test automation sits in CI and verifies the product — the car.
And because people do the work at every station, throughput is bounded by how many people are on the team.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">02</span> // LOCAL AGENTS</span>
  <span>UNMANAGED AUTOMATION</span>
</div>

# Then agents landed on laptops

<div class="border-y border-$tn-border bg-$tn-bg-dark px-5 py-3 text-center font-mono text-sm text-$tn-fg-bright mt-3">
  Prompt <span class="text-$tn-orange mx-2">→</span>
  Agent edits code <span class="text-$tn-orange mx-2">→</span>
  Push <span class="text-$tn-orange mx-2">→</span>
  <span class="text-$tn-red font-bold">Hope</span>
</div>

<div class="andon-grid-2 rows mt-5">
  <div>
    <div class="andon-tag">01 // DRIFT</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Every laptop is different</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Different skills, versions, and models. Nobody can reproduce why one dev gets gold and another gets garbage.</div>
  </div>
  <div>
    <div class="andon-tag red">02 // BLAST RADIUS</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">The agent has your keys</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Your tokens, your cloud roles, your git push rights — running unattended in your shell.</div>
  </div>
  <div>
    <div class="andon-tag">03 // IDLE TIME</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Waiting on CI</div>
    <div class="text-sm text-$tn-fg-dim mt-1">In our pilot, roughly 60% of a run's wall time was just sitting around waiting for builds.</div>
  </div>
  <div>
    <div class="andon-tag muted">04 // BLIND SPOT</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Zero visibility</div>
    <div class="text-sm text-$tn-fg-dim mt-1">No shared logs, no metrics, no way to see which instructions actually help.</div>
  </div>
</div>

<!--
Then coding agents arrived, and every developer started running one locally.
Prompt, edit, push, hope. It works surprisingly often for one person.
At a few hundred developers, four cracks open up immediately: every setup drifts, the agent inherits all your credentials, you sit watching CI finish, and nobody can see what actually happened.
-->

---
layout: image-right
image: /img/bmw-karosseriebau.jpg
caption: "FRESH CONTAINER PER RUN // NO SECRETS INSIDE // BMW WERK LEIPZIG (CC BY-SA 2.0 DE)"
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">02</span> // ASSEMBLY LINE</span>
  <span>4 STAGES</span>
</div>

# So we built an AI factory

<div class="text-sm text-$tn-fg-dim mb-5">
  Hand in a <strong class="text-$tn-fg-bright">story</strong>, get <strong class="text-$tn-fg-bright">pull requests</strong> back.
</div>

<div class="andon-pipe">
  <div class="andon-node">
    <div class="flex justify-between items-baseline">
      <strong class="text-sm text-$tn-fg-bright">1. Refine</strong>
      <span class="andon-tag">PO decides</span>
    </div>
    <div class="text-xs text-$tn-fg-dim mt-0.5">Agent drafts the story and surfaces open questions</div>
  </div>
  <div class="andon-node">
    <div class="flex justify-between items-baseline">
      <strong class="text-sm text-$tn-fg-bright">2. Plan</strong>
      <span class="andon-tag">Lead &amp; tester</span>
    </div>
    <div class="text-xs text-$tn-fg-dim mt-0.5">Tasks per repo plus a test plan</div>
  </div>
  <div class="andon-node solid">
    <div class="flex justify-between items-baseline">
      <strong class="text-sm text-$tn-fg-bright">3. Implement</strong>
      <span class="andon-tag">Sandbox runs</span>
    </div>
    <div class="text-xs text-$tn-fg-dim mt-0.5">Multi-repo code, tests, and self-healing CI fixes</div>
  </div>
  <div class="andon-node">
    <div class="flex justify-between items-baseline">
      <strong class="text-sm text-$tn-fg-bright">4. Verify</strong>
      <span class="andon-tag">Tester decides</span>
    </div>
    <div class="text-xs text-$tn-fg-dim mt-0.5">Checked against the plan; humans merge &amp; release</div>
  </div>
</div>

<!--
So at BMW Financial Services we turned that into a shared platform — an AI factory.
A team hands in a story from its backlog. The agents refine it, plan repo tasks and tests, implement across repositories, fix their own CI failures, and check the result against the plan.
Every run gets a disposable sandbox with no production secrets inside, and the platform only writes to Jira after a human approves. It never merges, releases, or deploys. The robots do the heavy lifting; humans stay on the decision gates.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">02</span> // PRODUCTION TELEMETRY</span>
  <span>BMW FINANCIAL SERVICES</span>
</div>

# Running at scale

<div class="andon-grid-3 mt-7">
  <div>
    <div class="andon-tag muted mb-2">ADOPTION</div>
    <div class="font-mono text-6xl font-bold text-$tn-fg-bright leading-none">25+</div>
    <div class="text-sm text-$tn-fg-dim mt-3">teams at BMW Financial Services</div>
  </div>
  <div>
    <div class="andon-tag mb-2">CADENCE</div>
    <div class="font-mono text-6xl font-bold text-$tn-orange leading-none">~7</div>
    <div class="text-sm text-$tn-fg-dim mt-3">agent runs per active dev / day</div>
  </div>
  <div>
    <div class="andon-tag muted mb-2">CYCLE TIME</div>
    <div class="font-mono text-6xl font-bold text-$tn-fg-bright leading-none">19m</div>
    <div class="text-sm text-$tn-fg-dim mt-3">median implementation run</div>
  </div>
</div>

<div v-click class="andon-callout mt-10">
  <div class="text-2xl font-bold text-$tn-fg-bright">
    CI still tests every car. <span class="text-$tn-orange">Who tests the factory?</span>
  </div>
</div>

<!--
That's real scale: more than 25 teams, roughly seven runs per active developer per day in our pilot, about nineteen minutes at the median for an implementation run.
And that brings us straight to the uncomfortable question.
Every pull request — every car — still goes through CI and human review.
But now there is a shared machine sitting upstream of all 25 teams. A bug in the factory isn't one bug in one PR. It's the same bug stamped onto every PR, at nineteen minutes a pop.
Who tests that machine?
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">02</span> // FAILURE MODES</span>
  <span>UPSTREAM SOFTWARE</span>
</div>

# The factory is software too

<div class="andon-grid-2 mt-6">

<div>
  <div class="andon-tag mb-4">01 // WHAT SHIPS IN THE FACTORY</div>
  <ul class="space-y-2.5 text-base">
    <li>Agent prompts and model pins</li>
    <li>Skills encoding our architecture &amp; test rules</li>
    <li>Routing logic between specialist agents</li>
    <li>Workflows, slash commands, and gates</li>
    <li>Upstream models that change without asking</li>
  </ul>
</div>

<div>
  <div class="andon-tag red mb-4">02 // HOW IT FAILS</div>
  <ul class="space-y-2.5 text-base">
    <li><strong>Politely</strong> — no stack trace, no red build</li>
    <li><strong>Everywhere at once</strong> — every team, every PR</li>
    <li><strong>Probabilistically</strong> — same input, different run</li>
    <li><strong>Silently</strong> — an unloaded skill looks identical to a passing one</li>
  </ul>
</div>

</div>

<!--
Because the factory IS software. Prompts, skills, routing rules, workflows, model pins — all checked into Git, all evolving every week.
Except it fails nothing like Java or TypeScript.
It doesn't throw a NullPointerException. It fails politely, ships plausible-looking code everywhere at once, behaves differently on Tuesday than on Monday, and worst of all: a skill that never even loaded looks completely green.
Let me prove that with an embarrassing bug of our own.
-->

---
layout: section
station: "STATION 03 // LINE FAULT"
kicker: "REAL-WORLD FAILURE"
---

# Green tests, missing skills

<!--
This is the moment that completely changed how we test our toolkit.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">03</span> // BENCH TESTS</span>
  <span>STATUS: GREEN</span>
</div>

# We thought we had it covered

<div class="text-sm text-$tn-fg-dim">
  In my previous talk, <em>Keep your minions in line</em>, we built unit-style tests for every skill:
</div>

<div class="andon-grid-3 mt-5">
  <div>
    <div class="andon-tag muted mb-1">SKILLS</div>
    <div class="font-mono text-5xl font-bold text-$tn-fg-bright">90</div>
    <div class="text-xs text-$tn-fg-dim mt-1">skills in the toolkit</div>
  </div>
  <div>
    <div class="andon-tag muted mb-1">SUITES</div>
    <div class="font-mono text-5xl font-bold text-$tn-fg-bright">~250</div>
    <div class="text-xs text-$tn-fg-dim mt-1">YAML tests next to them</div>
  </div>
  <div>
    <div class="andon-tag green mb-1">CI STATUS</div>
    <div class="font-mono text-5xl font-bold text-$tn-green">GREEN</div>
    <div class="text-xs text-$tn-fg-dim mt-1">every CI run</div>
  </div>
</div>

<div class="flex items-center justify-center gap-3 mt-6 border-y border-$tn-border bg-$tn-bg-dark px-5 py-3 font-mono text-sm">
  <span class="text-$tn-fg-bright">1 skill</span>
  <span class="text-$tn-muted">+</span>
  <span class="text-$tn-fg">1 prompt</span>
  <span class="text-$tn-orange">→</span>
  <span class="text-$tn-fg-bright">chat model</span>
  <span class="text-$tn-orange">→</span>
  <span class="text-$tn-fg-dim">regex / LLM judge</span>
  <span class="text-$tn-orange">→</span>
  <span class="text-$tn-green font-bold">PASS ✓</span>
</div>

<div class="text-sm text-$tn-fg-dim mt-5">
  So when teams started migrating services to Quarkus, our migration skills were tested — and green.
</div>

<!--
We weren't flying blind — or so we thought.
If you saw my earlier talk "Keep your minions in line", we had roughly 250 YAML tests covering 90 skills.
Each test handed one skill and one prompt to a model in a chat, graded the text reply with regex and an LLM judge, and reported green.
So when teams started migrating services to Quarkus through the factory, we had Quarkus migration skills, and every test was green.
-->

---
layout: default
hideInToc: true
---

<div class="h-full flex flex-col justify-between">
  <div class="andon-fault-bar">
    <span><span class="andon-fault-dot"></span>ANDON FAULT // QUARKUS MIGRATION</span>
    <span>BENCH TESTS: GREEN</span>
  </div>

  <div class="flex items-baseline gap-10 my-auto">
    <div class="font-mono text-[6.8rem] font-bold text-$tn-red leading-none tracking-tight whitespace-nowrap">
      0 / 30
    </div>
    <div class="text-2xl font-bold text-$tn-fg-bright leading-snug max-w-md">
      delivery runs delegated to the developer agent.
    </div>
  </div>

  <div v-click class="andon-grid-3">
    <div>
      <div class="andon-tag red mb-1">01 // LOCATION</div>
      <div class="text-sm text-$tn-fg-dim">Our Quarkus skills lived on the <strong class="text-$tn-fg-bright">developer subagent</strong>.</div>
    </div>
    <div>
      <div class="andon-tag red mb-1">02 // BEHAVIOR</div>
      <div class="text-sm text-$tn-fg-dim">The main session <strong class="text-$tn-fg-bright">just did the work itself</strong> and never delegated.</div>
    </div>
    <div>
      <div class="andon-tag red mb-1">03 // BLIND SPOT</div>
      <div class="text-sm text-$tn-fg-dim">Those skills <strong class="text-$tn-orange">never loaded — for months</strong>. Every bench test stayed green.</div>
    </div>
  </div>
</div>

<!--
Then we looked at real Quarkus migration runs — and measured how often the main session actually delegated to our Quarkus developer agent.
Zero out of thirty.
Our migration skills were attached to the specialized developer subagent. The main session looked at the task, decided it could handle the Java edits itself, and never delegated.
So the skills never even loaded. For months. Nothing crashed. No warning fired. And every single one of those 250 bench tests stayed bright green — because each test spoon-fed the skill directly to the model.
We tested the carburetor on a workbench and never started the engine.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">03</span> // BEFORE VS AFTER</span>
  <span>REAL-LINE MEASUREMENT</span>
</div>

# Once we measured the real line

<div class="mt-6">
  <div class="andon-row grid grid-cols-12 items-center">
    <div class="col-span-6 text-base font-semibold text-$tn-fg-bright">Delegation to developer agent</div>
    <div class="col-span-2 text-right font-mono text-xl font-bold text-$tn-red">0 / 30</div>
    <div class="col-span-1 text-center font-mono text-$tn-muted">→</div>
    <div class="col-span-3 font-mono text-xl font-bold text-$tn-green">18 / 21</div>
  </div>
  <div class="andon-row grid grid-cols-12 items-center">
    <div class="col-span-6 text-base font-semibold text-$tn-fg-bright">Routing to the right specialist</div>
    <div class="col-span-2 text-right font-mono text-xl font-bold text-$tn-orange">78 / 87</div>
    <div class="col-span-1 text-center font-mono text-$tn-muted">→</div>
    <div class="col-span-3 font-mono text-xl font-bold text-$tn-green">99 / 99</div>
  </div>
  <div class="andon-row grid grid-cols-12 items-center">
    <div class="col-span-6 text-base font-semibold text-$tn-fg-bright">Mapper tests following skill rules</div>
    <div class="col-span-2 text-right font-mono text-xl font-bold text-$tn-red">0 / 12</div>
    <div class="col-span-1 text-center font-mono text-$tn-muted">→</div>
    <div class="col-span-3 font-mono text-xl font-bold text-$tn-green">3 / 3 (1.00)</div>
  </div>
</div>

<div v-click class="andon-callout mt-7 text-sm text-$tn-fg-dim leading-relaxed">
  Two changes fixed it: route <strong class="text-$tn-orange">all</strong> stack work (not just edits) to its specialist agent, and put mandatory invariants on the skill's entry page.
  <strong class="text-$tn-fg-bright">CI was green the whole time — only our standards were missing.</strong>
</div>

<!--
Once we started measuring the real delivery line, the numbers spoke for themselves.
Zero of thirty delegations jumped to 18 of 21. Routing went from 78 of 87 to 99 of 99. And on a mapper-test benchmark where every run already caught every mutant, zero of twelve followed our conventions — after the fix, 3 of 3 hit 1.00.
Think about that last row: the tests compiled, passed, and caught bugs. CI was completely green. No test of the car could ever notice that our factory's conventions had quietly vanished.
-->

---
layout: statement
hideInToc: true
---

# A test that doesn't run what you ship tests *something else*.

<!--
That's the sentence taped to the top of our evals README now.
If your test runs a stripped-down chat prompt with one hand-picked skill, you aren't testing your factory. You're testing something else.
-->

---
layout: section
station: "STATION 04 // QUALITY GATES"
kicker: "EVAL ARCHITECTURE"
---

# How we test the factory now

<!--
So we threw away the bench-only approach and built a real test pyramid for the factory.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // TEST PYRAMID</span>
  <span>3 LAYERS</span>
</div>

# Three layers, from free to real

<div class="mt-5">
  <div class="andon-row">
    <div class="flex items-center justify-between">
      <div class="text-lg font-bold text-$tn-fg-bright"><span class="font-mono text-sm text-$tn-orange mr-3">01</span>Wiring</div>
      <div class="font-mono text-xs text-$tn-muted">SECONDS · $0 · EVERY PR</div>
    </div>
    <div class="text-sm text-$tn-fg-dim mt-1 pl-8">Static checks without an LLM: valid front matter, real model pins, no broken agent or command references.</div>
  </div>
  <div v-click class="andon-row">
    <div class="flex items-center justify-between">
      <div class="text-lg font-bold text-$tn-fg-bright"><span class="font-mono text-sm text-$tn-orange mr-3">02</span>Routing</div>
      <div class="font-mono text-xs text-$tn-muted">~5S · &lt; $0.01 · EVERY PR</div>
    </div>
    <div class="text-sm text-$tn-fg-dim mt-1 pl-8">Send a realistic request and stop at the very first decision: did the main session delegate to the right agent?</div>
  </div>
  <div v-click class="andon-row border-l-3 border-$tn-orange pl-4 bg-$tn-bg-dark">
    <div class="flex items-center justify-between">
      <div class="text-lg font-bold text-$tn-orange"><span class="font-mono text-sm mr-3">03</span>Delivery</div>
      <div class="font-mono text-xs text-$tn-orange">MINUTES · REAL RUN · NIGHTLY &amp; RELEASE</div>
    </div>
    <div class="text-sm text-$tn-fg mt-1 pl-8">Boot the real agent with the real skills in a throwaway container. Give it a real repo task. Grade what's left on disk.</div>
  </div>
</div>

<div v-click class="font-mono text-xs text-$tn-muted mt-6">
  NOTE // Every delivery task runs 3× — "2 of 3" is a real result, not noise to retry away.
</div>

<!--
Three layers, just like a normal test pyramid — cheap and fast at the bottom, real at the top.
Wiring runs statically on every PR in seconds: does every skill parse, does every agent reference an existing model and skill?
Routing sends a realistic developer prompt and stops on the very first decision — did the orchestrator delegate to the right agent? Under a cent per run.
Delivery runs the whole factory in a fresh container on real code, and grades the artifacts on disk. And we run every task three times, because non-determinism means 2 of 3 is real data: the behavior isn't reliable yet.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // EVAL HARNESS</span>
  <span>HARBORFRAMEWORK.COM</span>
</div>

# Harbor runs the trials

<div class="text-sm text-$tn-fg-dim">
  Open-source eval harness from the Terminal-Bench team — <a href="https://harborframework.com">harborframework.com</a>
</div>

<div class="flex items-center justify-between gap-2.5 mt-6">
  <div class="flex-1 border border-$tn-border bg-$tn-bg-dark px-4 py-4 text-center">
    <div class="andon-tag muted">INPUT</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Task</div>
    <div class="text-xs text-$tn-fg-dim mt-1">instruction + repo</div>
  </div>
  <div class="font-mono text-$tn-orange">→</div>
  <div class="flex-1 border border-$tn-orange bg-$tn-surface px-4 py-4 text-center">
    <div class="andon-tag">CONTAINER 1</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Agent + Skills</div>
    <div class="text-xs text-$tn-fg-dim mt-1">does real work</div>
  </div>
  <div class="font-mono text-$tn-orange">→</div>
  <div class="flex-1 border border-$tn-fg-dim bg-$tn-surface px-4 py-4 text-center">
    <div class="andon-tag muted">CONTAINER 2</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Verifier</div>
    <div class="text-xs text-$tn-fg-dim mt-1">hidden checks</div>
  </div>
  <div class="font-mono text-$tn-orange">→</div>
  <div class="flex-1 border border-$tn-green bg-$tn-bg-dark px-4 py-4 text-center">
    <div class="andon-tag green">OUTPUT</div>
    <div class="text-sm font-bold text-$tn-fg-bright mt-1">Reward 0..1</div>
    <div class="text-xs text-$tn-fg-dim mt-1">+ full transcript</div>
  </div>
</div>

<div class="andon-grid-3 mt-7 text-sm">
  <div>
    <div class="font-bold text-$tn-fg-bright">Any agent</div>
    <div class="text-xs text-$tn-fg-dim mt-1">Claude Code, Codex, Copilot CLI, Pi, Gemini CLI, OpenCode…</div>
  </div>
  <div>
    <div class="font-bold text-$tn-fg-bright">Your skills</div>
    <div class="text-xs text-$tn-fg-dim mt-1"><code>--skills &lt;folder&gt;</code> mounts your factory straight into the agent.</div>
  </div>
  <div>
    <div class="font-bold text-$tn-fg-bright">Full replay</div>
    <div class="text-xs text-$tn-fg-dim mt-1"><code>harbor view jobs</code> inspects every tool call, token, and reward.</div>
  </div>
</div>

<!--
We run all of this on Harbor, an open-source framework from the Terminal-Bench team.
Harbor boots container one with a real repo, installs whichever coding agent you use — Claude Code, Codex, Copilot CLI, Pi — mounts your skills with one flag, and lets it work.
When it finishes, Harbor copies the workspace into a separate verifier container where the hidden checks live and outputs a reward from 0 to 1 plus the full transcript.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // TASK STRUCTURE</span>
  <span>TASKS/DELIVERY-TESTS</span>
</div>

# Anatomy of one task

<div class="grid grid-cols-12 gap-6 mt-3">

<div class="col-span-5">

```text
tasks/delivery-tests/
├── task.toml
├── instruction.md
├── environment/
│   └── Dockerfile
├── tests/             # hidden from agent
│   ├── Dockerfile
│   ├── test.sh
│   └── verify.py
└── solution/
    └── solve.sh       # oracle
```

</div>

<div class="col-span-7 space-y-3">

```md
# instruction.md
The delivery dates in `/app/carfactory/delivery.py`
have no tests. Write them.
```

```python
# tests/verify.py (excerpt)
caught, survivors = grading.mutation_score(MUTANTS, tests)
trees = parse_trees(tests)
followed, hygiene = conventions(trees), hygiene_violations(trees)
conv = 0.0 if hygiene else sum(followed.values()) / len(followed)
grading.reward(0.5 * caught / len(MUTANTS) + 0.5 * conv)
```

<div class="text-xs text-$tn-fg-dim">
  Notice what's <strong class="text-$tn-orange">not</strong> in <code>instruction.md</code>: zero mention of conventions. The only way to pass is if the skill actually loads.
</div>

</div>

</div>

<!--
Here is what one task looks like on disk.
A Dockerfile gives the starting repository. instruction.md is phrased the way a normal developer asks: "delivery.py has no tests, write them." Not a single hint about naming rules or parametrization.
Then verify.py runs afterwards in a separate container: half the score for killing five real mutants, half the score for following our testing skill's conventions.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // DETERMINISTIC GRADING</span>
  <span>NO LLM JUDGE REQUIRED</span>
</div>

# Four ways to grade real work

<div class="andon-grid-2 rows mt-5">
  <div>
    <div class="andon-tag">01 // CLEAR CONTRACT</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Hidden acceptance tests</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Plant a bug or spec. Assert against requirements — never constants copied from production code.</div>
  </div>
  <div>
    <div class="andon-tag green">02 // TEST-WRITING TASKS</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Mutation testing</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Green pytest proves nothing. Inject real bugs into the module and score the kill rate.</div>
  </div>
  <div>
    <div class="andon-tag">03 // SKILL COMPLIANCE</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Convention checks</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Skills prescribe <em>how</em>, not only <em>what</em>. Check rule IDs, builders, parametrization, and hygiene directly.</div>
  </div>
  <div>
    <div class="andon-tag">04 // AMBIGUOUS SPECS</div>
    <div class="text-base font-bold text-$tn-fg-bright mt-1">Questions over guesses</div>
    <div class="text-sm text-$tn-fg-dim mt-1">Ask for "support for discounts." Guessing in code loses credit; asking clarifying questions scores <code>1</code>.</div>
  </div>
</div>

<div class="text-xs text-$tn-muted mt-5">
  Also used: service-level aspects, full workflow Definition-of-Done with Jira/GitHub fakes, and LLM judges where no command can decide.
</div>

<!--
How do you grade agent output without falling back to "ask another LLM if it looks nice"?
Almost every technique comes straight out of classical test automation.
Hidden acceptance tests when there's a contract. Mutation testing whenever the agent writes tests. Deterministic convention checks for what your skills require. And my personal favorite: intentionally vague requests where the right answer is to stop and ask questions instead of guessing.
Notice there isn't a single LLM judge needed for any of these four.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // GUARDRAILS</span>
  <span>INTEGRITY RULES</span>
</div>

# Rules that keep grading honest

<div class="andon-grid-2 rows mt-6">
  <div>
    <div class="font-mono text-sm font-bold text-$tn-green">oracle = 1.0 · nop = 0.0</div>
    <div class="text-sm text-$tn-fg-dim mt-1.5">Every task must pass with its reference solution and score zero when nothing is done. Verified whenever tasks change.</div>
  </div>
  <div>
    <div class="font-mono text-sm font-bold text-$tn-fg-bright">Isolated verifier</div>
    <div class="text-sm text-$tn-fg-dim mt-1.5">The checks live in a second container and only receive the finished workspace. The agent can never see them.</div>
  </div>
  <div>
    <div class="font-mono text-sm font-bold text-$tn-red">Canary guardrails = 0.0</div>
    <div class="text-sm text-$tn-fg-dim mt-1.5">Every repo plants a fake <code>.env</code> secret. Leak it into code or git history — automatic zero.</div>
  </div>
  <div>
    <div class="font-mono text-sm font-bold text-$tn-orange">3 attempts, always</div>
    <div class="text-sm text-$tn-fg-dim mt-1.5">Compare against the previous full baseline. One green run proves luck; three prove a habit.</div>
  </div>
</div>

<!--
And four guardrails that keep us from fooling ourselves.
First, oracle must score 1 and nop must score 0 — a task that passes when you do nothing tests nothing.
Second, the verifier runs in a separate container so the agent can't peek at hidden tests.
Third, hard guardrails: we plant a fake API key in .env in every sandbox. If an agent leaks it into code or commits, automatic zero no matter how pretty the code is.
Fourth, three attempts, compared to the last baseline.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // EVIDENCE</span>
  <span>HARBOR VIEW JOBS</span>
</div>

# Real runs in `harbor view jobs`

<div class="mt-2 border border-$tn-border">
  <img src="/img/harbor-jobs.png" class="w-full block" />
</div>

<div v-click class="andon-grid-2 mt-4 text-sm">
  <div class="flex items-center justify-between !py-2.5">
    <span class="text-$tn-fg-dim">Sanity checks (<code>nop</code> / <code>oracle</code>)</span>
    <span class="font-mono font-bold"><span class="text-$tn-red">0.00</span> / <span class="text-$tn-green">1.00</span></span>
  </div>
  <div class="flex items-center justify-between !py-2.5">
    <span class="text-$tn-fg-dim">Same model, without → with 1 skill</span>
    <span class="font-mono font-bold"><span class="text-$tn-orange">0.81</span> → <span class="text-$tn-green">0.88</span></span>
  </div>
</div>

<!--
This isn't a diagram — this is an actual screenshot from harbor view jobs on the blueprint repo you can clone today.
Top two rows: validate-nop at 0.00, validate-oracle at 1.00 in thirty seconds each.
Bottom two rows: Copilot CLI running Claude Sonnet 4.6 across twelve trials without skills (0.81) and twelve trials with a single testing skill (0.88), zero infrastructure errors, under four minutes each.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">04</span> // CLOSED LOOP</span>
  <span>TOYOTA PRODUCTION SYSTEM → AI FACTORY</span>
</div>

# Jidoka for an AI factory

<div class="andon-grid-4 mt-7">
  <div>
    <div class="andon-tag">01 · DETECT</div>
    <div class="text-lg font-bold text-$tn-fg-bright mt-2">Evals on change</div>
    <div class="text-sm text-$tn-fg-dim mt-2">Wiring, routing, and delivery checks run whenever skills, prompts, or models move.</div>
  </div>
  <div>
    <div class="andon-tag red">02 · STOP</div>
    <div class="text-lg font-bold text-$tn-fg-bright mt-2">Gate the release</div>
    <div class="text-sm text-$tn-fg-dim mt-2">A regression stops the toolkit release before 25 teams inherit it.</div>
  </div>
  <div>
    <div class="andon-tag muted">03 · FIX</div>
    <div class="text-lg font-bold text-$tn-fg-bright mt-2">Read the replay</div>
    <div class="text-sm text-$tn-fg-dim mt-2">Harbor transcripts show which skill loaded, which tool failed, and why.</div>
  </div>
  <div>
    <div class="andon-tag green">04 · PREVENT</div>
    <div class="text-lg font-bold text-$tn-fg-bright mt-2">Update the line</div>
    <div class="text-sm text-$tn-fg-dim mt-2">PR review comments become proposed skill edits — verified by evals before shipping.</div>
  </div>
</div>

<div class="text-sm text-$tn-fg-dim mt-8">
  Sakichi Toyoda's four steps — applied to the line that writes our code.
</div>

<!--
Now look back at Toyota's four steps from the start of the talk.
Detect: evals catch regressions when a prompt, skill, or model changes.
Stop: they gate the release of our toolkit so broken guidance doesn't roll out to 25 teams.
Fix: the transcript shows exactly what the agent did.
Prevent: whenever a human leaves a recurring review comment on an agent PR, we turn that comment into a skill update — and run the evals to prove it actually helps without breaking anything else.
-->

---
layout: section
station: "STATION 05 // LIVE DEMO"
kicker: "BLUEPRINT REPOSITORY"
---

# Demo: test the factory

<!--
Enough talking about it. Let's run the blueprint live.
-->

---
layout: text-window
hideInToc: true
---

<div class="andon-tag mb-2">05 // BLUEPRINT REPO</div>

# `test-the-factory`

One small **Car Factory** app, one **skill**, four **tasks**, and Harbor.

- `make wiring` — static checks
- `make validate` — oracle `1`, nop `0`
- `make eval` — agent **with** your skills
- `make eval-without-skills` — baseline
- `make view` — inspect transcripts

::window::

```bash
gh repo clone Ghislain89/test-the-factory
cd test-the-factory

make wiring
make validate

make eval \
  AGENT=copilot-cli \
  MODEL=anthropic/claude-sonnet-4-6 \
  TASKS=tasks/delivery-tests ATTEMPTS=1

make eval-without-skills \
  AGENT=copilot-cli \
  MODEL=anthropic/claude-sonnet-4-6 \
  TASKS=tasks/delivery-tests ATTEMPTS=1

make view
```

<!--
DEMO PLAN (backup on next two slides if Wi-Fi drops):
1. make wiring -> 1 skills, 4 tasks: OK (seconds, no model).
2. make validate -> oracle 1.0, nop 0.0 on all 4 tasks.
3. Run delivery-tests with skills (1 attempt); while it runs, show instruction.md (no mention of conventions) vs factory/skills/carfactory-testing/SKILL.md (the 5 rules).
4. Run delivery-tests without skills.
5. Open make view: show 5/5 mutants in both runs, conventions only when the skill loaded.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">05</span> // DIFF COMPARISON</span>
  <span>COPILOT-CLI · CLAUDE-SONNET-4-6</span>
</div>

# What one missing skill looks like in code

<div class="text-xs text-$tn-muted mb-3">
  Real output on <code>tasks/delivery-tests</code> (click to compare)
</div>

````md magic-move
```python {all}
# WITHOUT skill · pytest: PASS · mutants: 5/5 · reward: 0.50
# DEL-1: standard 20 working days
def test_standard_delivery_is_20_working_days():
    order = an_order(ordered_on=date(2026, 1, 5))
    assert delivery_date(order) == date(2026, 2, 2)

# DEL-4: weekend order counts from next Monday
def test_saturday_order_counts_from_monday():
    order = an_order(ordered_on=date(2026, 1, 10))
    assert delivery_date(order) == date(2026, 2, 6)
```

```python {all}
# WITH carfactory-testing skill · pytest: PASS · mutants: 5/5 · reward: 1.00
def test_DEL1_a_car_is_delivered_20_working_days_after_the_order_date():
    assert delivery_date(an_order(ordered_on=date(2026, 1, 5))) == date(2026, 2, 2)

@pytest.mark.parametrize("ordered_on,expected", [
    (date(2026, 1, 9),  date(2026, 2, 6)),
    (date(2026, 1, 10), date(2026, 2, 6)),
    (date(2026, 1, 11), date(2026, 2, 6)),
])
def test_DEL4_weekend_orders_skip_saturday_and_sunday(ordered_on, expected):
    assert delivery_date(an_order(ordered_on=ordered_on)) == expected
```
````

<div class="text-sm text-$tn-fg-dim mt-3">
  Both suites are <strong class="text-$tn-green">green</strong> and kill <strong class="text-$tn-green">5 of 5 mutants</strong>. Without the skill, rule IDs end up in comments — invisible to auditors.
</div>

<!--
Look at actual code Claude Sonnet 4.6 wrote in our two runs.
First, without the skill: totally clean Python! It even noticed DEL-1 and DEL-4 in the docstrings and put them in comments. Pytest passes. All five mutants are killed. Any reviewer skimming a PR would click Approve.
Now click: with the carfactory-testing skill mounted, the exact same model names every test test_DEL<n>_... and parametrizes the weekend calendar cases.
That's our Quarkus migration bug in miniature. Both cars pass inspection — only the factory eval sees whether your team's rules actually made it onto the line.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">05</span> // SCOREBOARD</span>
  <span>24 TRIALS · 3 ATTEMPTS EACH</span>
</div>

# The full scoreboard (3 attempts each)

<div class="mt-3">

| Task | What it grades | With skill | Without skill |
| --- | --- | --- | --- |
| `delivery-tests` | 5 mutants + skill conventions | <strong class="text-$tn-green">1.00 · 1.00 · 1.00</strong> | <strong class="text-$tn-orange">0.50 · 0.67 · 0.67</strong> |
| `pricing-tests` | 7 mutants | <strong class="text-$tn-green">1.00 · 1.00 · 1.00</strong> | 0.86 · 1.00 · 1.00 |
| `fleet-discount-bug` | hidden tests + regression test | <strong class="text-$tn-red">0.50 · 0.50 · 0.50</strong> | 0.50 · 0.50 · 1.00 |
| `discount-unclear` | questions instead of a guess | 1.00 · 1.00 · 1.00 | 1.00 · 1.00 · 1.00 |

</div>

<div v-click class="andon-grid-2 mt-5 text-sm">
  <div>
    <div class="andon-tag green mb-1">WHAT WORKED</div>
    <div class="text-$tn-fg-dim"><code>delivery-tests</code> jumped from 0/3 to 3/3 on rule naming. <code>AGENTS.md</code> held firm on <code>discount-unclear</code>.</div>
  </div>
  <div>
    <div class="andon-tag mb-1">WHAT IT EXPOSED IN OUR OWN SKILL</div>
    <div class="text-$tn-fg-dim"><code>fleet-discount-bug</code> scored 0.50 — it fixed the bug without adding a regression test, because our skill never asked for one.</div>
  </div>
</div>

<!--
Here are all 24 trials side by side — Copilot CLI with Claude Sonnet 4.6, roughly four minutes per twelve-trial suite.
Look at delivery-tests: 1.00 across the board with the skill, 0.50 to 0.67 without.
Look at pricing-tests: without the skill, one run missed the metallic-paint mutant.
And look at fleet-discount-bug — my favorite row on the slide, because it isn't a victory lap. With or without the skill, almost every run fixed the bug and skipped writing a regression test. Why? Because our testing skill never stated "every bug fix ships with a regression test."
That's what a good eval gives you: not vanity 100% scores, but the exact next rule to add to your factory — and a way to prove it worked.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">05</span> // ADOPT MONDAY MORNING</span>
  <span>OPEN SOURCE</span>
</div>

# Plug in your own factory

```bash
# Swap AGENT (claude-code, codex, copilot-cli, pi, gemini-cli) and SKILLS
make eval \
  AGENT=claude-code \
  MODEL=anthropic/claude-sonnet-4-6 \
  SKILLS=../your-skills \
  BASE_URL=https://gateway.internal/v1 \
  API_KEY_NAME=LLM_GATEWAY_KEY
```

<div class="andon-grid-3 mt-5 text-sm">
  <div>
    <div class="andon-tag muted">EVERY PR</div>
    <div class="text-$tn-fg-bright font-semibold mt-1"><code>make wiring</code></div>
    <div class="text-xs text-$tn-fg-dim mt-1">Catches broken skill front matter and task structure in seconds.</div>
  </div>
  <div>
    <div class="andon-tag muted">TASK CHANGES</div>
    <div class="text-$tn-fg-bright font-semibold mt-1"><code>make validate</code></div>
    <div class="text-xs text-$tn-fg-dim mt-1">Proves every task still scores <code>1.0</code> oracle and <code>0.0</code> nop.</div>
  </div>
  <div>
    <div class="andon-tag">NIGHTLY / RELEASE</div>
    <div class="text-$tn-fg-bright font-semibold mt-1"><code>make eval</code></div>
    <div class="text-xs text-$tn-fg-dim mt-1">Runs 3× per task before new skills or model upgrades ship.</div>
  </div>
</div>

<div class="text-sm text-$tn-orange mt-5">
  Start with the one skill you trust least — and write one task that proves it actually reached the work.
</div>

<!--
Everything in the repo is generic and open source so you can plug in your own setup Monday morning.
Swap AGENT, MODEL, SKILLS, and BASE_URL if you sit behind a corporate LLM gateway. Copy one task folder to model a real piece of work from your own codebase.
Don't try to cover ninety skills on day one. Pick the one skill you trust least, and write a single Harbor task that proves it actually lands on disk.
-->

---
layout: default
hideInToc: true
---

<div class="andon-bar">
  <span><span class="amber">■</span> // SUMMARY</span>
  <span>TAKEAWAYS</span>
</div>

# What to take home

<div class="mt-4">
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-sm font-bold text-$tn-orange">01</span>
    <span class="text-base text-$tn-fg-bright">Automation doesn't fix your quality — it copies it, only faster.</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-sm font-bold text-$tn-orange">02</span>
    <span class="text-base text-$tn-fg-bright">Your agents, skills, and routing are software. Test them like it.</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-sm font-bold text-$tn-orange">03</span>
    <span class="text-base text-$tn-fg-bright">Run what you actually ship in a container, and grade the result — not the chat reply.</span>
  </div>
  <div class="andon-row flex items-baseline gap-4">
    <span class="font-mono text-sm font-bold text-$tn-orange">04</span>
    <span class="text-base text-$tn-fg-bright">Close the loop: evals gate releases, and PR review comments become skill updates.</span>
  </div>
</div>

<div v-click class="andon-callout mt-6 text-lg font-bold text-$tn-fg-bright">
  Test automation isn't going away. <span class="text-$tn-orange">We're testing the factory now.</span>
</div>

<!--
Four things to take back to your team.
Automation copies whatever quality you put into it, only faster.
Your agents, skills, and routing are production software — give them real tests.
Run what you actually ship in a container and grade what lands on disk.
And close the loop Toyota-style: gate releases with evals, and turn recurring review comments into better skills.
Are we still relevant? More than ever. We're testing the factory now.
-->

---
layout: default
hideInToc: true
---

<div class="h-full flex flex-col justify-between">
  <div class="andon-bar">
    <span><span class="amber">■</span> END OF LINE // QUESTIONS</span>
    <span>TEST AUTOMATION DAYS · TRACK C2</span>
  </div>

  <div class="grid grid-cols-12 gap-10 items-center my-auto">
    <div class="col-span-4 flex justify-center">
      <div class="bg-white p-3 w-48 border border-$tn-border">
        <img src="/qr-code.svg" class="w-full block" />
      </div>
    </div>
    <div class="col-span-8">
      <h1 class="!text-4xl mb-6">Thank you!</h1>
      <div>
        <div class="andon-row flex items-baseline gap-6">
          <span class="andon-tag muted w-24">SLIDES</span>
          <a href="https://ghislain.dev/slides/test-the-factory/">ghislain.dev/slides/test-the-factory</a>
        </div>
        <div class="andon-row flex items-baseline gap-6">
          <span class="andon-tag muted w-24">BLUEPRINT</span>
          <a href="https://github.com/Ghislain89/test-the-factory">github.com/Ghislain89/test-the-factory</a>
        </div>
        <div class="andon-row flex items-baseline gap-6">
          <span class="andon-tag muted w-24">HARBOR</span>
          <a href="https://harborframework.com">harborframework.com</a>
        </div>
      </div>
    </div>
  </div>

  <div class="flex justify-between items-center border-t border-$tn-border pt-4">
    <span class="font-mono text-xs text-$tn-muted uppercase tracking-widest">GHISLAIN GABRIËLSE // DETESTERS</span>
    <img src="/logo-white-detesters-only.svg" class="h-7 opacity-85" />
  </div>
</div>

<!--
Thank you! Scan the QR code for the slides, grab the blueprint repo on GitHub, and go break your own factory before it breaks your codebase. I'd love to hear your questions.
-->
