---
title: How I build apps with AI agents
date: 2026-12-17
description: Instruction files the agent reads first, failures that become rules, reusable skills, a second model for the grunt work, and the guardrails that keep it all honest.
---

I build and ship Android apps on my own: games, kids' apps and a finance tracker, each taken from idea to Google Play without a team. That's only possible because AI agents do a lot of the typing. About half of the commits across my own apps were written together with Claude Code.

But "AI writes the code" isn't the interesting part. Anyone can get an agent to produce code. The interesting part is everything around it that keeps the code good: what the agent knows before it starts, what it's allowed to do, who checks its work, and how its mistakes turn into rules so they don't happen twice.

Here's how I work.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 720 330" role="img" aria-label="My workflow: I design, Claude Code plans and writes with project rules and skills as context, bulk work goes to Gemini through agy, guardrails check the result, failures go back to the agent, and I read the diff before committing.">
<defs>
<marker id="w-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="w-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah-bad" d="M0,0 L10,5 L0,10 z"/></marker>
</defs>
<rect class="bx" x="110" y="15" width="130" height="56" rx="12"/>
<text class="t" x="175" y="39" text-anchor="middle">CLAUDE.md</text>
<text class="s" x="175" y="58" text-anchor="middle">project rules</text>
<rect class="bx" x="250" y="15" width="130" height="56" rx="12"/>
<text class="t" x="315" y="39" text-anchor="middle">Skills</text>
<text class="s" x="315" y="58" text-anchor="middle">repeatable jobs</text>
<rect class="bx" x="10" y="130" width="120" height="70" rx="12"/>
<text class="t" x="70" y="160" text-anchor="middle">Me</text>
<text class="s" x="70" y="180" text-anchor="middle">idea &amp; design</text>
<rect class="bx-acc" x="170" y="130" width="150" height="70" rx="12"/>
<text class="t" x="245" y="160" text-anchor="middle">Claude Code</text>
<text class="s" x="245" y="180" text-anchor="middle">plans &amp; writes</text>
<rect class="bx" x="360" y="130" width="160" height="70" rx="12"/>
<text class="t" x="440" y="160" text-anchor="middle">Guardrails</text>
<text class="s" x="440" y="180" text-anchor="middle">build · tests · phone</text>
<rect class="bx-acc" x="560" y="130" width="150" height="70" rx="12"/>
<text class="t" x="635" y="160" text-anchor="middle">Me again</text>
<text class="s" x="635" y="180" text-anchor="middle">read the diff</text>
<text class="m acc" x="635" y="222" text-anchor="middle">THEN COMMIT</text>
<rect class="bx-dash" x="170" y="265" width="150" height="56" rx="12"/>
<text class="t" x="245" y="289" text-anchor="middle">Gemini via agy</text>
<text class="s" x="245" y="308" text-anchor="middle">bulk work</text>
<line class="ln" x1="175" y1="71" x2="228" y2="126" marker-end="url(#w-a)"/>
<line class="ln" x1="315" y1="71" x2="262" y2="126" marker-end="url(#w-a)"/>
<line class="ln" x1="130" y1="165" x2="167" y2="165" marker-end="url(#w-a)"/>
<line class="ln" x1="320" y1="165" x2="357" y2="165" marker-end="url(#w-a)"/>
<line class="ln" x1="520" y1="165" x2="557" y2="165" marker-end="url(#w-a)"/>
<line class="ln" x1="245" y1="204" x2="245" y2="261" marker-start="url(#w-a)" marker-end="url(#w-a)"/>
<path class="ln-bad" d="M440,200 V238 H292 V205" marker-end="url(#w-b)"/>
<text class="s bad" x="366" y="256" text-anchor="middle">fails? back it goes</text>
</svg>
</div>
<figcaption>The loop behind every change. The agent never decides on its own that its work is done: the build, the tests, a real phone and my review do.</figcaption>
</figure>

## 1. The agent reads the rules before it writes anything

An agent starting cold in a codebase makes the same mistakes a new hire would. It doesn't know your architecture, your naming, how releases work, or the thing that broke last month. So my projects carry instruction files that the agent reads at the start of every session.

Each tool has its own. Claude Code reads [`CLAUDE.md`](https://code.claude.com/docs/en/memory). Many other agents read [`AGENTS.md`](https://agents.md/), an open format that's become a kind of README for coding agents. Gemini reads `GEMINI.md`. The idea is the same in all of them: plain Markdown that tells the agent how this project works.

What goes in them surprised me. It isn't only code conventions:

- **Design language.** Toddlearn, my kids' math game, has a chunky, gamified look. Its instruction file says, in effect: every UI change must keep the game's own components; never swap them for generic, flat Material components. Without that rule, an agent will happily "clean up" a playful screen into a settings page.
- **How to test.** One global rule applies to every project: never use an emulator; test on a real phone, and if there's no phone, say what wasn't verified.
- **History.** Anything that went wrong once, so it can't go wrong the same way again. More on that next.

The docs make an important point: these files are context, not enforced configuration. The agent reads them and usually follows them, but nothing forces it to. So instruction files are where I put what the agent should know. What it must never get wrong goes into code and checks, which I'll come back to.

Writing these files turns out to be the same skill as onboarding an engineer. The clearer and shorter the document, the better the work.

## 2. Every failure becomes a rule

This month, the first release build of Room One, a puzzle game I'm working on, crashed on startup on several phones. Every debug test had passed.

The cause was the release build's code shrinker, [R8](https://developer.android.com/studio/build/shrink-code). It removes code that nothing seems to use. Android's WorkManager library stores its data with Room, and Room creates its generated database class by reflection, by name, at startup. Nothing in the code calls that class's constructor directly, so R8 decided it was unused and removed it. Debug builds don't run R8, so the bug was invisible until the release build.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 185" role="img" aria-label="Room One's first release crashed on startup, because R8 removed a constructor only called by reflection. The fix was a targeted keep rule, and the lesson became a rule in AGENTS.md.">
<defs><marker id="c-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx-bad" x="10" y="30" width="152" height="100" rx="12"/>
<text class="m bad" x="86" y="52" text-anchor="middle">RELEASE 0.1.0</text>
<text class="t" x="86" y="76" text-anchor="middle">Crash on start</text>
<text class="s" x="86" y="96" text-anchor="middle">on several phones,</text>
<text class="s" x="86" y="113" text-anchor="middle">debug tests green</text>
<rect class="bx" x="187" y="30" width="152" height="100" rx="12"/>
<text class="m" x="263" y="52" text-anchor="middle">CAUSE</text>
<text class="t" x="263" y="76" text-anchor="middle">R8 removed it</text>
<text class="s" x="263" y="96" text-anchor="middle">a constructor only</text>
<text class="s" x="263" y="113" text-anchor="middle">called by reflection</text>
<rect class="bx" x="364" y="30" width="152" height="100" rx="12"/>
<text class="m" x="440" y="52" text-anchor="middle">FIX</text>
<text class="t" x="440" y="76" text-anchor="middle">A keep rule</text>
<text class="s" x="440" y="96" text-anchor="middle">one targeted line,</text>
<text class="s" x="440" y="113" text-anchor="middle">not a broad one</text>
<rect class="bx-acc" x="541" y="30" width="152" height="100" rx="12"/>
<text class="m" x="617" y="52" text-anchor="middle">RULE</text>
<text class="t" x="617" y="76" text-anchor="middle">AGENTS.md</text>
<text class="s" x="617" y="96" text-anchor="middle">check the signed AAB,</text>
<text class="s" x="617" y="113" text-anchor="middle">cold-start on a phone</text>
<line class="ln" x1="162" y1="80" x2="184" y2="80" marker-end="url(#c-a)"/>
<line class="ln" x1="339" y1="80" x2="361" y2="80" marker-end="url(#c-a)"/>
<line class="ln" x1="516" y1="80" x2="538" y2="80" marker-end="url(#c-a)"/>
<text class="m" x="350" y="165" text-anchor="middle">NOW EVERY AGENT READS IT BEFORE EVERY RELEASE</text>
</svg>
</div>
<figcaption>From incident to rule in four steps. The fix is one line; the rule is what stops the next crash.</figcaption>
</figure>

The fix was one targeted keep rule. It was tempting to keep a whole package and move on, but Android's guidance warns against broad keep rules for good reason: they quietly undo the shrinking you turned R8 on for. A [narrow rule](https://developer.android.com/topic/performance/app-optimization/keep-rule-examples) that names exactly what's reached by reflection is better.

The more important change went into the project's `AGENTS.md`, in plain words: what crashed, why, which rule fixes it, and what to do before any future upload. Run the release check script on the signed bundle. Cold-start a minified release build on a physical phone. Report any device coverage that's missing. And never wipe a phone's app data to test a clean install without asking.

Now every agent that touches that project knows the story before it builds a release. That's the real value of instruction files: they're where an incident turns into institutional memory, even when the institution is one person.

## 3. Repeated work becomes a skill

When I find myself explaining the same task to an agent twice, I turn it into a [skill](https://code.claude.com/docs/en/skills): a short Markdown file with instructions the agent loads only when the task comes up. A rule of thumb from the Claude Code docs captures it well: if the agent gets a convention wrong twice, it belongs in `CLAUDE.md`; if you keep typing the same prompt, it belongs in a skill.

My favorite example is the Play Store's production-access questionnaire. New personal developer accounts must run a [closed test with at least 12 testers for 14 days](https://support.google.com/googleplay/android-developer/answer/14151465), then answer questions about it before Google lets the app go live. A person reads the answers, and vague or generic ones are a common reason to be turned down.

The skill knows every question, the 300-character limit on each answer, and one rule above all: every answer must be specific to this app and true. It drafts answers from the project's real history (the test track, the feedback, what changed because of it), then I edit and submit them myself.

## 4. The right model for the job

Not every task needs the most capable model. Some work is bulky but well defined: boilerplate, renaming something across many files, writing tests for code that already exists, documentation, or reading a large codebase and summarizing it. For that, I hand the job to a second agent running Gemini, through Google's [Antigravity CLI](https://codelabs.developers.google.com/antigravity-cli-hands-on), `agy`, which can run a single task headless and exit.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 250" role="img" aria-label="Routing a task: well-specified bulky work goes to Gemini through agy and Claude reviews the diff; work that needs judgment stays with Claude Code and me.">
<defs><marker id="m-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx" x="10" y="95" width="140" height="60" rx="12"/>
<text class="t" x="80" y="121" text-anchor="middle">A task</text>
<text class="s" x="80" y="141" text-anchor="middle">what kind is it?</text>
<rect class="bx" x="220" y="10" width="230" height="100" rx="12"/>
<text class="m" x="335" y="38" text-anchor="middle">WELL-SPECIFIED, BULKY</text>
<text class="s" x="335" y="62" text-anchor="middle">boilerplate, renames,</text>
<text class="s" x="335" y="82" text-anchor="middle">tests, docs, summaries</text>
<rect class="bx" x="220" y="140" width="230" height="100" rx="12"/>
<text class="m" x="335" y="168" text-anchor="middle">NEEDS JUDGMENT</text>
<text class="s" x="335" y="192" text-anchor="middle">design, subtle bugs,</text>
<text class="s" x="335" y="212" text-anchor="middle">security, nuance</text>
<rect class="bx-dash" x="500" y="20" width="190" height="80" rx="12"/>
<text class="t" x="595" y="48" text-anchor="middle">Gemini via agy</text>
<text class="s" x="595" y="68" text-anchor="middle">Claude reviews the</text>
<text class="s" x="595" y="85" text-anchor="middle">diff and the tests</text>
<rect class="bx-acc" x="500" y="150" width="190" height="80" rx="12"/>
<text class="t" x="595" y="178" text-anchor="middle">Claude Code + me</text>
<text class="s" x="595" y="198" text-anchor="middle">the stronger model,</text>
<text class="s" x="595" y="215" text-anchor="middle">then my review</text>
<path class="ln" d="M150,125 C185,125 185,60 217,60" marker-end="url(#m-a)"/>
<path class="ln" d="M150,125 C185,125 185,190 217,190" marker-end="url(#m-a)"/>
<line class="ln" x1="450" y1="60" x2="497" y2="60" marker-end="url(#m-a)"/>
<line class="ln" x1="450" y1="190" x2="497" y2="190" marker-end="url(#m-a)"/>
</svg>
</div>
<figcaption>Two kinds of work, two models. The question isn't "which model is smarter" but "how much judgment does this task need?"</figcaption>
</figure>

The hand-off is itself a skill. Claude writes a tight brief, runs `agy` in a mode that lets it edit files without prompting me (but never with its permission checks switched off), and then checks the result cheaply, by reading the diff and running the tests, instead of redoing the work. Design decisions, subtle debugging, anything security-sensitive, and anything that depends on the nuance of the current conversation stay with the stronger model, and with me.

## 5. Guardrails, not trust

An agent can be confidently wrong. It can report that tests pass when they didn't run, or that a fix works when it only compiled. So I don't rely on what an agent says about its own work. I make the expensive mistakes impossible, and I let the tools be the judges.

The clearest example is ads. Testers must only see Google's test ads and real players must only see real ones, or the AdMob account is at risk. So my release builds [refuse to run until I name the Play track](/blog/shipping-apps-on-my-own/):

```bash
./gradlew :app:bundleRelease -PreleaseTrack=production
```

Leave the track out, or mix production with test ads, and the build stops. No agent, and no tired version of me at midnight, can get past it by accident.

The same idea runs through everything:

- **The build and the tests decide**, not the agent's summary.
- **A real phone decides** whether something feels right, or starts at all.
- **I read every diff** before it's committed. If I can't explain a change, it doesn't go in.

## What I still do myself

- **Decide what to build.** Product sense, scope and taste don't come from a prompt.
- **Design the architecture.** Agents follow a good structure well. They rarely invent one.
- **Own the rules.** Every instruction file and skill is written or approved by me.
- **Review everything.** It's still my name on the release.

The result isn't that AI replaced the engineering. It's that I can now cover the ground of a small team, as long as I spend my own time on the parts that need judgment, and build guardrails for the rest.

### Further reading

<ul class="further">
<li><a href="https://code.claude.com/docs/en/memory">How Claude remembers your project</a> (<code>CLAUDE.md</code>), Claude Code docs</li>
<li><a href="https://code.claude.com/docs/en/skills">Skills</a>, Claude Code docs</li>
<li><a href="https://agents.md/">AGENTS.md</a>, the open format for agent instructions</li>
<li><a href="https://codelabs.developers.google.com/antigravity-cli-hands-on">Hands-on with Antigravity CLI</a>, Google codelab</li>
<li><a href="https://developer.android.com/studio/build/shrink-code">Enable app optimization with R8</a> and <a href="https://developer.android.com/topic/performance/app-optimization/keep-rule-examples">keep rule examples</a>, Android Developers</li>
<li><a href="https://support.google.com/googleplay/android-developer/answer/14151465">App testing requirements for new personal developer accounts</a>, Play Console Help</li>
</ul>
