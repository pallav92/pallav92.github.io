---
title: Eleven years of Android, five teams
date: 2026-09-14
description: What an agency, a travel app, a logistics platform, a consumer platform and a bank each taught me about building Android that keeps working as it grows.
---

I wrote my first production Android app in 2015. Eleven years and five teams later, almost every tool I started with has been replaced. Java gave way to Kotlin, XML layouts to Jetpack Compose, `AsyncTask` to coroutines, and hand-rolled singletons to dependency injection.

The lessons that lasted aren't about any of those tools. They're about how teams build software that keeps working as it grows: more users, more features, more engineers, more years. Each team I've worked with taught me one of those lessons more clearly than the others.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 720 185" role="img" aria-label="Career timeline from 2015 to 2026: Algoworks, Yatra, Blackbuck, Glance and Aspora, each with the lesson it taught: ship, scale, contracts, ownership and trust.">
<text class="t" x="121" y="58" text-anchor="middle">Algoworks</text>
<text class="t" x="214" y="58" text-anchor="middle">Yatra</text>
<text class="t" x="320" y="58" text-anchor="middle">Blackbuck</text>
<text class="t" x="522" y="58" text-anchor="middle">Glance</text>
<text class="t" x="664" y="58" text-anchor="middle">Aspora</text>
<rect class="bx-acc" x="62" y="70" width="117" height="34" rx="8"/>
<rect class="bx-acc" x="187" y="70" width="55" height="34" rx="8"/>
<rect class="bx-acc" x="245" y="70" width="150" height="34" rx="8"/>
<rect class="bx-acc" x="398" y="70" width="248" height="34" rx="8"/>
<rect class="bx-acc" x="649" y="70" width="11" height="34" rx="4"/>
<text class="m" x="121" y="126" text-anchor="middle">SHIP</text>
<text class="m" x="214" y="126" text-anchor="middle">SCALE</text>
<text class="m" x="320" y="126" text-anchor="middle">CONTRACTS</text>
<text class="m" x="522" y="126" text-anchor="middle">OWNERSHIP</text>
<text class="m" x="664" y="126" text-anchor="middle">TRUST</text>
<line class="ln" x1="40" y1="148" x2="680" y2="148"/>
<line class="ln" x1="40" y1="144" x2="40" y2="152"/>
<line class="ln" x1="147" y1="144" x2="147" y2="152"/>
<line class="ln" x1="253" y1="144" x2="253" y2="152"/>
<line class="ln" x1="360" y1="144" x2="360" y2="152"/>
<line class="ln" x1="467" y1="144" x2="467" y2="152"/>
<line class="ln" x1="573" y1="144" x2="573" y2="152"/>
<line class="ln" x1="680" y1="144" x2="680" y2="152"/>
<text class="m" x="40" y="170" text-anchor="middle">2015</text>
<text class="m" x="147" y="170" text-anchor="middle">2017</text>
<text class="m" x="253" y="170" text-anchor="middle">2019</text>
<text class="m" x="360" y="170" text-anchor="middle">2021</text>
<text class="m" x="467" y="170" text-anchor="middle">2023</text>
<text class="m" x="573" y="170" text-anchor="middle">2025</text>
<text class="m" x="680" y="170" text-anchor="middle">2027</text>
</svg>
</div>
<figcaption>Five teams, drawn to scale, and the one lesson each taught me best.</figcaption>
</figure>

## Algoworks (2015–2017): how to ship

My first job was at an agency, where I built and delivered six production Android apps for clients in very different domains. Each had its own users, its own deadline and its own idea of "done".

Agency work teaches you to ship, because shipping is the job. You learn to turn a vague brief into something buildable, to estimate honestly, and to scope down when the deadline doesn't move. You learn that the client doesn't care how elegant the code is if the app isn't in the store on the day it was promised. And because you start a new codebase every few months, you learn which early decisions you'll be grateful for later and which ones you'll regret.

The habit that stuck with me: get something real in front of people as early as possible. Every conversation gets better once there's an app on a phone instead of a document.

## Yatra (2017–2018): at scale, small things are big

At Yatra I owned the Flights and Hotels booking flows in an app with more than 10 million installs. At that scale, a small change in a booking flow is a big change in the business. A slightly confusing step loses bookings; a slightly clearer one gains them. We shipped UX changes that lifted engagement and referral conversions, and I learned to think about every screen as part of a funnel, not just a layout.

It was also my first large architecture migration: moving the app from MVP (Model–View–Presenter) to MVVM (Model–View–ViewModel). The reasons were practical. ViewModels survive configuration changes like screen rotation, which presenters handled awkwardly, and exposing state for the view to observe made screens easier to reason about and to test. Today that's simply [Android's recommended architecture](https://developer.android.com/topic/architecture); back then it was a bet.

The hard part wasn't the pattern. It was that the app couldn't stop shipping while we changed its foundations. So the migration happened in place: one screen at a time, each release moving a few more, until the old pattern was gone.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 225" role="img" aria-label="Migrating in place: over four releases, screens move one by one from MVP to MVVM while features keep shipping.">
<defs><marker id="g-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<text class="m" x="152" y="26" text-anchor="middle">SEARCH</text>
<text class="m" x="267" y="26" text-anchor="middle">RESULTS</text>
<text class="m" x="382" y="26" text-anchor="middle">DETAILS</text>
<text class="m" x="497" y="26" text-anchor="middle">BOOKING</text>
<text class="m" x="10" y="62">RELEASE 1</text>
<text class="m" x="10" y="107">RELEASE 2</text>
<text class="m" x="10" y="152">RELEASE 3</text>
<text class="m" x="10" y="197">RELEASE 4</text>
<rect class="bx" x="100" y="40" width="105" height="34" rx="8"/><text class="s" x="152" y="62" text-anchor="middle">MVP</text>
<rect class="bx" x="215" y="40" width="105" height="34" rx="8"/><text class="s" x="267" y="62" text-anchor="middle">MVP</text>
<rect class="bx" x="330" y="40" width="105" height="34" rx="8"/><text class="s" x="382" y="62" text-anchor="middle">MVP</text>
<rect class="bx" x="445" y="40" width="105" height="34" rx="8"/><text class="s" x="497" y="62" text-anchor="middle">MVP</text>
<rect class="bx-acc" x="100" y="85" width="105" height="34" rx="8"/><text class="s" x="152" y="107" text-anchor="middle">MVVM</text>
<rect class="bx" x="215" y="85" width="105" height="34" rx="8"/><text class="s" x="267" y="107" text-anchor="middle">MVP</text>
<rect class="bx" x="330" y="85" width="105" height="34" rx="8"/><text class="s" x="382" y="107" text-anchor="middle">MVP</text>
<rect class="bx" x="445" y="85" width="105" height="34" rx="8"/><text class="s" x="497" y="107" text-anchor="middle">MVP</text>
<rect class="bx-acc" x="100" y="130" width="105" height="34" rx="8"/><text class="s" x="152" y="152" text-anchor="middle">MVVM</text>
<rect class="bx-acc" x="215" y="130" width="105" height="34" rx="8"/><text class="s" x="267" y="152" text-anchor="middle">MVVM</text>
<rect class="bx-acc" x="330" y="130" width="105" height="34" rx="8"/><text class="s" x="382" y="152" text-anchor="middle">MVVM</text>
<rect class="bx" x="445" y="130" width="105" height="34" rx="8"/><text class="s" x="497" y="152" text-anchor="middle">MVP</text>
<rect class="bx-acc" x="100" y="175" width="105" height="34" rx="8"/><text class="s" x="152" y="197" text-anchor="middle">MVVM</text>
<rect class="bx-acc" x="215" y="175" width="105" height="34" rx="8"/><text class="s" x="267" y="197" text-anchor="middle">MVVM</text>
<rect class="bx-acc" x="330" y="175" width="105" height="34" rx="8"/><text class="s" x="382" y="197" text-anchor="middle">MVVM</text>
<rect class="bx-acc" x="445" y="175" width="105" height="34" rx="8"/><text class="s" x="497" y="197" text-anchor="middle">MVVM</text>
<line class="ln" x1="575" y1="42" x2="575" y2="205" marker-end="url(#g-a)"/>
<text class="s" x="590" y="110">features keep</text>
<text class="s" x="590" y="128">shipping every</text>
<text class="s" x="590" y="146">release</text>
</svg>
</div>
<figcaption>Migrating in place, illustrated. No big-bang rewrite and no feature freeze: each release moves a few more screens to the new pattern.</figcaption>
</figure>

Martin Fowler calls this the [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) approach: grow the new design around the old one until the old one can be removed. There's even a write-up on [applying it to mobile apps](https://martinfowler.com/articles/strangler-fig-mobile-apps.html). Every successful large migration I've been part of since has looked like this one.

## Blackbuck (2018–2021): SDKs are products too

Blackbuck was digitizing India's trucking network, and its apps grew past 5 million installs. Two pieces of work there shaped how I think about code that other people depend on.

The first was a Truecaller-style verification SDK, so the platform could trust who was on the other end of a transaction. The second was folding a standalone app into a modular SDK that other apps could embed, removing a lot of duplicated code.

Building SDKs taught me to design for people I'll never meet: other teams, other apps, other release schedules. Inside an app, you can change any function and fix every caller in the same commit. Across an SDK boundary, you can't. Whatever you expose becomes a promise.

There's a name for the uncomfortable part of that promise: [Hyrum's Law](https://www.hyrumslaw.com/). With enough users of an API, every observable behavior will be depended on by somebody, whether or not you documented it. The practical lessons:

- **Keep the public surface small.** Every public class is something you can't change freely.
- **Make the right thing the easy thing.** The best APIs are hard to use incorrectly.
- **Treat behavior as part of the contract**, not just signatures: timing, threading, error cases.

## Glance, InMobi (2021–2026): from engineer to platform owner

Glance was my longest chapter, and the one where my role changed most. I joined as a technical lead and left owning the technical strategy and roadmap for GlanceAI, leading the Android team behind it.

**One product, every screen.** The early years were about reach. I led OEM integrations that launched Glance on mobile, TV and tablet, and built flavor-based build environments that powered more than sixteen live demos around the world, including showcases at MWC, NAB and Waves. Along the way we moved the team to MVVM, Jetpack Compose and modern dependency injection, which laid the groundwork for what came next.

**From monolith to platform.** The biggest piece of work was turning a single large app module into a multi-module platform on a Gradle build graph.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 720 300" role="img" aria-label="Before: one app module with tangled features inside. After: an app module on top, feature modules in the middle, and shared core modules at the bottom, with dependencies pointing down.">
<defs><marker id="o-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx" x="10" y="30" width="230" height="240" rx="14"/>
<text class="t" x="125" y="56" text-anchor="middle">:app</text>
<text class="m" x="125" y="76" text-anchor="middle">ONE MODULE, EVERYTHING IN IT</text>
<line class="ln-dash" x1="75" y1="112" x2="175" y2="167"/>
<line class="ln-dash" x1="175" y1="112" x2="75" y2="167"/>
<line class="ln-dash" x1="75" y1="112" x2="175" y2="222"/>
<line class="ln-dash" x1="75" y1="222" x2="175" y2="112"/>
<line class="ln-dash" x1="75" y1="167" x2="175" y2="222"/>
<line class="ln-dash" x1="175" y1="167" x2="75" y2="222"/>
<rect class="bx" x="30" y="95" width="90" height="34" rx="8"/><text class="s" x="75" y="117" text-anchor="middle">feed</text>
<rect class="bx" x="130" y="95" width="90" height="34" rx="8"/><text class="s" x="175" y="117" text-anchor="middle">ads</text>
<rect class="bx" x="30" y="150" width="90" height="34" rx="8"/><text class="s" x="75" y="172" text-anchor="middle">player</text>
<rect class="bx" x="130" y="150" width="90" height="34" rx="8"/><text class="s" x="175" y="172" text-anchor="middle">settings</text>
<rect class="bx" x="30" y="205" width="90" height="34" rx="8"/><text class="s" x="75" y="227" text-anchor="middle">network</text>
<rect class="bx" x="130" y="205" width="90" height="34" rx="8"/><text class="s" x="175" y="227" text-anchor="middle">storage</text>
<line class="ln" x1="252" y1="150" x2="296" y2="150" marker-end="url(#o-a)"/>
<rect class="bx-acc" x="440" y="20" width="150" height="46" rx="10"/>
<text class="t" x="515" y="48" text-anchor="middle">:app</text>
<rect class="bx" x="310" y="110" width="125" height="46" rx="10"/><text class="s" x="372" y="138" text-anchor="middle">:feature:feed</text>
<rect class="bx" x="452" y="110" width="125" height="46" rx="10"/><text class="s" x="514" y="138" text-anchor="middle">:feature:ads</text>
<rect class="bx" x="594" y="110" width="120" height="46" rx="10"/><text class="s" x="654" y="138" text-anchor="middle">:feature:player</text>
<rect class="bx" x="330" y="210" width="110" height="46" rx="10"/><text class="s" x="385" y="238" text-anchor="middle">:core:data</text>
<rect class="bx" x="470" y="210" width="100" height="46" rx="10"/><text class="s" x="520" y="238" text-anchor="middle">:core:ui</text>
<rect class="bx" x="600" y="210" width="114" height="46" rx="10"/><text class="s" x="657" y="238" text-anchor="middle">:core:network</text>
<line class="ln" x1="490" y1="66" x2="385" y2="107" marker-end="url(#o-a)"/>
<line class="ln" x1="515" y1="66" x2="514" y2="107" marker-end="url(#o-a)"/>
<line class="ln" x1="540" y1="66" x2="645" y2="107" marker-end="url(#o-a)"/>
<line class="ln" x1="360" y1="156" x2="378" y2="207" marker-end="url(#o-a)"/>
<line class="ln" x1="395" y1="156" x2="500" y2="207" marker-end="url(#o-a)"/>
<line class="ln" x1="514" y1="156" x2="520" y2="207" marker-end="url(#o-a)"/>
<line class="ln" x1="540" y1="156" x2="640" y2="207" marker-end="url(#o-a)"/>
<line class="ln" x1="630" y1="156" x2="545" y2="207" marker-end="url(#o-a)"/>
<line class="ln" x1="665" y1="156" x2="665" y2="207" marker-end="url(#o-a)"/>
<text class="m" x="512" y="285" text-anchor="middle">FEATURES DEPEND DOWN, NEVER SIDEWAYS</text>
</svg>
</div>
<figcaption>The shape of a modularization, illustrated with generic module names. Each feature module can be built, tested and owned on its own; shared code lives in core modules at the bottom.</figcaption>
</figure>

Modules sound like a build optimization, and they are one: Gradle can skip and cache work for modules that didn't change, and build independent modules in parallel. But the bigger win is ownership. Android's own [modularization guide](https://developer.android.com/topic/modularization/patterns) talks about high cohesion and low coupling. In practice that means each team owns a part of the app, with clear boundaries, and can move without stepping on everyone else. [Conway's law](https://www.melconway.com/Home/Conways_Law.html) says systems end up mirroring the communication structure of the organizations that build them. Modularization lets you choose that structure deliberately instead of inheriting it.

**Monetization as infrastructure.** I also designed the app's ads infrastructure on two industry standards: [VAST](https://iabtechlab.com/standards/vast/), which describes video ads, and [OpenRTB](https://iabtechlab.com/standards/openrtb/), the protocol for real-time bidding. Building on standards rather than a single vendor's SDK opened up new revenue channels, and taught me that infrastructure decisions are often business decisions in disguise.

**Performance is a budget, not a project.** We cut the app's memory footprint and APK size substantially, which matters most on the low-end phones many of our users had. The lesson wasn't the techniques. It was that both numbers crept back up with every feature unless someone owned them. So we treated them as budgets to defend, checked on every release, not one-off clean-ups.

**Partnerships.** I drove SDK-level integrations with Google and Airtel, which brought the Blackbuck lesson back: when another company builds on your code, the contract is everything.

**Leading people.** The biggest change, though, was personal. Leading the Android team meant my job shifted from writing most of the code to making it possible for others to write great code: setting architecture and standards, hiring, mentoring, and deciding what not to build.

## Aspora (2026): fintech raises the bar

At Aspora I led Android engineering for NRE/NRO banking for the global Indian community. In fintech, correctness and trust come before everything: a wrong number on a screen isn't a bug, it's a broken promise.

I also spent time on unglamorous work that pays off every single day. Faster builds give every engineer back minutes, many times a day, and [Android's build optimization guide](https://developer.android.com/build/optimize-your-build) is a good place to start. A faster cold start gives every user a better first impression, and [app startup time](https://developer.android.com/topic/performance/vitals/launch-time) is one of the few metrics every single user feels.

## What lasted

Looking back across all five teams, a few lessons held true everywhere:

- **Ship early, then improve.** Real feedback beats perfect plans.
- **Architecture is about people.** Good boundaries let teams work without blocking each other.
- **Migrate in place.** Every big change I've seen succeed was done a piece at a time, while still shipping.
- **Everything observable is a contract.** Design APIs and SDKs as if strangers will depend on every detail, because they will.
- **Treat performance as a budget.** It erodes quietly unless someone owns it.
- **Make the right thing the easy thing.** In APIs, in modules, in build scripts and in processes.

### Further reading

<ul class="further">
<li><a href="https://developer.android.com/topic/architecture">Guide to app architecture</a>, Android Developers</li>
<li><a href="https://martinfowler.com/bliki/StranglerFigApplication.html">Strangler Fig</a> and <a href="https://martinfowler.com/articles/strangler-fig-mobile-apps.html">using the Strangler Fig with mobile apps</a>, martinfowler.com</li>
<li><a href="https://www.hyrumslaw.com/">Hyrum's Law</a></li>
<li><a href="https://developer.android.com/topic/modularization/patterns">Common modularization patterns</a>, Android Developers</li>
<li><a href="https://www.melconway.com/Home/Conways_Law.html">Conway's Law</a>, Melvin Conway</li>
<li><a href="https://iabtechlab.com/standards/vast/">VAST</a> and <a href="https://iabtechlab.com/standards/openrtb/">OpenRTB</a>, IAB Tech Lab</li>
<li><a href="https://developer.android.com/build/optimize-your-build">Optimize your build speed</a> and <a href="https://developer.android.com/topic/performance/vitals/launch-time">app startup time</a>, Android Developers</li>
</ul>
