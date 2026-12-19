---
title: What shipping apps on my own taught me
date: 2026-11-28
description: Games in Jetpack Compose with no engine, levels that prove they can be solved, the Play Store's testing rules, and a build that won't let test ads reach production.
---

For most of my career I've built apps inside teams: product managers, designers, QA, a release train, someone who owns the Play Console. This year I started building and shipping apps on my own: a finance tracker, kids' apps, a cozy pen-pal game, and a handful of arcade and puzzle games, with more in the works.

When you do every job yourself, you notice things a team hides from you. Some of it is technical: how little you need to build a game, and how much care goes into making one feel fair. Some of it is process: the Play Store has opinions about new developers, and a build script can be the colleague who stops you from making an expensive mistake.

This is what I learned.

## You don't need a game engine for a small game

Two Thumbs, Torpedos and TraffiQ are all plain Jetpack Compose. There's no Unity, no libGDX, no Godot. That surprises people, but for small 2D games Compose already has everything you need: a frame clock, a `Canvas` to draw on, touch input, and the rest of the UI toolkit for menus, settings and shops.

The heart of an arcade game is its loop. In Torpedos it's a coroutine that waits for the next frame with [`withFrameNanos`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary), works out how much time has passed, moves the world forward by that much, and lets the `Canvas` draw what it sees:

```kotlin
LaunchedEffect(engine) {
    var last = -1L
    while (true) {
        withFrameNanos { now ->
            val dt = if (last < 0L) 0f else (now - last) / 1_000_000_000f
            last = now
            engine.update(dt)
        }
    }
}
```

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 680 200" role="img" aria-label="The game loop: withFrameNanos waits for a frame, engine.update(dt) moves the world, the Canvas draws it, then the loop repeats.">
<defs><marker id="l-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx-acc" x="20" y="30" width="190" height="82" rx="12"/>
<text class="t" x="115" y="64" text-anchor="middle">withFrameNanos</text>
<text class="s" x="115" y="88" text-anchor="middle">waits for the next frame</text>
<rect class="bx" x="245" y="30" width="190" height="82" rx="12"/>
<text class="t" x="340" y="64" text-anchor="middle">engine.update(dt)</text>
<text class="s" x="340" y="88" text-anchor="middle">move, collide, score</text>
<rect class="bx" x="470" y="30" width="190" height="82" rx="12"/>
<text class="t" x="565" y="64" text-anchor="middle">Canvas draw</text>
<text class="s" x="565" y="88" text-anchor="middle">render the current state</text>
<line class="ln" x1="210" y1="71" x2="242" y2="71" marker-end="url(#l-a)"/>
<line class="ln" x1="435" y1="71" x2="467" y2="71" marker-end="url(#l-a)"/>
<path class="ln" d="M565,112 V158 H115 V116" marker-end="url(#l-a)"/>
<text class="m" x="340" y="180" text-anchor="middle">EVERY FRAME, 60 OR 120 TIMES A SECOND</text>
</svg>
</div>
<figcaption>One frame of Torpedos. Because the world moves by the real time since the last frame (dt), the game runs at the same speed on a 60 Hz phone and a 120 Hz one.</figcaption>
</figure>

There are trade-offs. A variable time step like this is simple and smooth, but physics can behave slightly differently at different frame rates. Physics-heavy games often use a fixed time step instead, as Glenn Fiedler explains in [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/). For a dodge game, simple wins.

What you give up compared with an engine is the free stuff: collision, particles, a scene editor. For a small game that's a few hundred lines you'd want to understand anyway. What you gain is one toolkit for everything, a smaller app, and the fact that everything I know about Compose performance from my day job applies directly.

## Feel comes from a handful of numbers

Torpedos is a one-thumb game: homing torpedoes chase your boat, and you survive by turning at the last moment so they sail past. Whether that feels thrilling or unfair comes down to a few numbers.

Each torpedo is a tiny physics model. Thrust pushes it along its heading. Forward drag sets its top speed: thrust divided by drag. Lateral drag works like a keel, damping sideways drift; a low value makes it slide wide through turns. And a turn rate limits how hard its guidance can steer.

The default torpedo reaches a top speed of 216 against the starter boat's 150, so you can't outrun it. But it can only turn at 1.5 radians a second, while the boat turns at 3.5. A turning circle's radius is speed divided by turn rate, which works out to about 144 for the torpedo and about 43 for the boat.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 680 290" role="img" aria-label="Turning circles drawn to scale: the boat's circle has a radius of about 43, the torpedo's about 144.">
<defs><marker id="t-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<circle class="ln-dash" cx="200" cy="140" r="115"/>
<circle class="ln-acc" cx="200" cy="221" r="34"/>
<text class="s" x="200" y="226" text-anchor="middle">boat</text>
<text class="s" x="200" y="132" text-anchor="middle">torpedo</text>
<text class="m" x="200" y="150" text-anchor="middle">TURNS THIS WIDE</text>
<line class="ln" x1="200" y1="255" x2="296" y2="255" marker-end="url(#t-a)"/>
<circle class="dot" cx="200" cy="255" r="5"/>
<text class="m" x="304" y="259">SAME SPOT, SAME HEADING</text>
<line class="ln-acc" x1="380" y1="66" x2="408" y2="66"/>
<text class="t" x="420" y="71">Boat (Buddy)</text>
<text class="s" x="420" y="93">speed 150 · turn rate 3.5 rad/s</text>
<text class="m acc" x="420" y="115">TURNING RADIUS ≈ 43</text>
<line class="ln-dash" x1="380" y1="156" x2="408" y2="156"/>
<text class="t" x="420" y="161">Standard torpedo</text>
<text class="s" x="420" y="183">top speed 216 · turn rate 1.5 rad/s</text>
<text class="m" x="420" y="205">TURNING RADIUS ≈ 144</text>
<text class="m" x="380" y="34">RADIUS = SPEED ÷ TURN RATE</text>
</svg>
</div>
<figcaption>The two turning circles, drawn to scale. The torpedo is 44% faster, but its circle is more than three times wider, so a sharp turn at the last second always leaves it behind.</figcaption>
</figure>

That one ratio is the whole game. The other torpedoes are just different points on the same curve. The Seeker is slower but turns almost as tightly as you do, so it sticks to you. The Zippy is very fast with a weak keel, so it overshoots spectacularly. Each also carries a few seconds of fuel, so if you keep dodging long enough, the whole pack eventually fizzles out.

I didn't find these numbers on paper. I found them by playing, changing one value, and playing again, on a real phone, with my thumb, which is the only way to judge feel.

## Small details make a game feel fair

Players forgive a hard game. They don't forgive an unfair one. Two features taught me how much engineering goes into "fair".

**The same daily challenge for everyone.** Two Thumbs has a daily course that every player gets, so friends can compare scores. There's no server behind it. The course comes from a seed: the number of the day, rolling over at local midnight. Each lane gets its own random number generator from that seed, and the obstacle layout depends only on the seed and the distance travelled, never on the clock, the frame rate or speed boosts.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 225" role="img" aria-label="Today's date becomes a day number, which seeds one random generator per lane, which produces the same course for every player.">
<defs><marker id="d-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx" x="10" y="85" width="130" height="60" rx="12"/>
<text class="t" x="75" y="111" text-anchor="middle">Today</text>
<text class="s" x="75" y="131" text-anchor="middle">local date</text>
<rect class="bx-acc" x="175" y="85" width="130" height="60" rx="12"/>
<text class="t" x="240" y="111" text-anchor="middle">Day number</text>
<text class="s" x="240" y="131" text-anchor="middle">= the seed</text>
<rect class="bx" x="350" y="20" width="170" height="60" rx="12"/>
<text class="t" x="435" y="46" text-anchor="middle">Left lane</text>
<text class="m" x="435" y="66" text-anchor="middle">Random(seed·31 + 0)</text>
<rect class="bx" x="350" y="150" width="170" height="60" rx="12"/>
<text class="t" x="435" y="176" text-anchor="middle">Right lane</text>
<text class="m" x="435" y="196" text-anchor="middle">Random(seed·31 + 1)</text>
<rect class="bx-acc" x="560" y="85" width="130" height="60" rx="12"/>
<text class="t" x="625" y="111" text-anchor="middle">Same course</text>
<text class="s" x="625" y="131" text-anchor="middle">for every player</text>
<line class="ln" x1="140" y1="115" x2="172" y2="115" marker-end="url(#d-a)"/>
<path class="ln" d="M305,115 C330,115 322,50 347,50" marker-end="url(#d-a)"/>
<path class="ln" d="M305,115 C330,115 322,180 347,180" marker-end="url(#d-a)"/>
<path class="ln" d="M520,50 C545,50 533,115 557,115" marker-end="url(#d-a)"/>
<path class="ln" d="M520,180 C545,180 533,115 557,115" marker-end="url(#d-a)"/>
</svg>
</div>
<figcaption>Two Thumbs' daily challenge needs no server. Give two phones the same date and they build the same course, obstacle for obstacle.</figcaption>
</figure>

The per-lane generators matter. With a single shared generator, anything that changed how often one lane asked for a random number would quietly shift the other lane's obstacles too, and two players would no longer be playing the same course.

**Coloring that never says "wrong".** Draw On Me fills whatever closed area a child taps, whether its edges come from the page's line art, their own crayon strokes, or both. The fill is stored as horizontal spans, one per row of the area, the classic scanline approach to [flood fill](https://en.wikipedia.org/wiki/Flood_fill). In paint-by-number mode, a wrong color doesn't fail: the area just flashes, so a four-year-old can try again without feeling told off.

Neither feature is hard to build. Both took far longer to get right than to get working.

## A puzzle should prove it can be solved

TraffiQ is a car-jam puzzle with 200 levels across five cities. I didn't draw 200 levels by hand, and I didn't want to ship one that couldn't be solved. So every level is generated, then proved.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 215" role="img" aria-label="TraffiQ level generation: tile the grid, point every car, prove the board with a solver, then add riders. If the solver gets stuck, the generator starts over with a new seed.">
<defs>
<marker id="q-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="q-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah-bad" d="M0,0 L10,5 L0,10 z"/></marker>
</defs>
<rect class="bx" x="10" y="30" width="152" height="92" rx="12"/>
<text class="m" x="86" y="52" text-anchor="middle">STEP 1</text>
<text class="t" x="86" y="76" text-anchor="middle">Tile the grid</text>
<text class="s" x="86" y="96" text-anchor="middle">cars 2–3 cells long,</text>
<text class="s" x="86" y="112" text-anchor="middle">no gaps</text>
<rect class="bx" x="187" y="30" width="152" height="92" rx="12"/>
<text class="m" x="263" y="52" text-anchor="middle">STEP 2</text>
<text class="t" x="263" y="76" text-anchor="middle">Point every car</text>
<text class="s" x="263" y="96" text-anchor="middle">simulate which car</text>
<text class="s" x="263" y="112" text-anchor="middle">can leave first</text>
<rect class="bx" x="364" y="30" width="152" height="92" rx="12"/>
<text class="m" x="440" y="52" text-anchor="middle">STEP 3</text>
<text class="t" x="440" y="76" text-anchor="middle">Prove it</text>
<text class="s" x="440" y="96" text-anchor="middle">a solver must</text>
<text class="s" x="440" y="112" text-anchor="middle">clear every car</text>
<rect class="bx-acc" x="541" y="30" width="152" height="92" rx="12"/>
<text class="m" x="617" y="52" text-anchor="middle">STEP 4</text>
<text class="t" x="617" y="76" text-anchor="middle">Add riders</text>
<text class="s" x="617" y="96" text-anchor="middle">one per seat,</text>
<text class="s" x="617" y="112" text-anchor="middle">in five colors</text>
<line class="ln" x1="162" y1="76" x2="184" y2="76" marker-end="url(#q-a)"/>
<line class="ln" x1="339" y1="76" x2="361" y2="76" marker-end="url(#q-a)"/>
<line class="ln" x1="516" y1="76" x2="538" y2="76" marker-end="url(#q-a)"/>
<path class="ln-bad" d="M440,122 V168 H86 V126" marker-end="url(#q-b)"/>
<text class="s bad" x="263" y="192" text-anchor="middle">stuck? throw the board away and try a new seed</text>
</svg>
</div>
<figcaption>How a TraffiQ level is made. The game never ships a level its own solver couldn't clear.</figcaption>
</figure>

The solver can be simple because of one property of the game: driving a car off the board never traps another car. Clearing only ever opens space. So a greedy solver, which repeatedly removes any car that has a clear path out, is enough. If it ever gets stuck with cars left, no order of taps could have cleared that board, and the generator starts again with a new seed. Seeding each level also means level 37 is the same level 37 on every phone.

The last step counts the seats in each color and puts exactly that many riders on the platform, in a jumbled order. The challenge is choosing which car to move next, not wondering whether the level is broken.

## Getting through the Play Store is its own project

The first time you publish from a new personal developer account, you can't go straight to production. Google requires a [closed test with at least 12 testers](https://support.google.com/googleplay/android-developer/answer/14151465) who stay opted in for 14 days in a row. Then you apply for production access by answering questions about your test, and a person at Google reads the answers.

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 165" role="img" aria-label="The path to production for a new personal developer account: internal test, closed test with 12 or more testers for 14 days, apply for production, then production.">
<defs><marker id="p-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="bx" x="10" y="30" width="150" height="84" rx="12"/>
<text class="t" x="85" y="64" text-anchor="middle">Internal test</text>
<text class="s" x="85" y="86" text-anchor="middle">a quick check</text>
<rect class="bx-acc" x="185" y="30" width="150" height="84" rx="12"/>
<text class="t" x="260" y="64" text-anchor="middle">Closed test</text>
<text class="s" x="260" y="86" text-anchor="middle">12+ testers</text>
<text class="s" x="260" y="104" text-anchor="middle">for 14 days straight</text>
<rect class="bx" x="360" y="30" width="150" height="84" rx="12"/>
<text class="t" x="435" y="64" text-anchor="middle">Apply</text>
<text class="s" x="435" y="86" text-anchor="middle">questions about</text>
<text class="s" x="435" y="104" text-anchor="middle">your test</text>
<rect class="bx-acc" x="535" y="30" width="150" height="84" rx="12"/>
<text class="t" x="610" y="64" text-anchor="middle">Production</text>
<text class="s" x="610" y="86" text-anchor="middle">live on Google Play</text>
<line class="ln" x1="160" y1="72" x2="182" y2="72" marker-end="url(#p-a)"/>
<line class="ln" x1="335" y1="72" x2="357" y2="72" marker-end="url(#p-a)"/>
<line class="ln" x1="510" y1="72" x2="532" y2="72" marker-end="url(#p-a)"/>
<text class="m" x="260" y="140" text-anchor="middle">TESTERS MUST STAY OPTED IN</text>
<text class="m" x="435" y="140" text-anchor="middle">A PERSON READS IT</text>
</svg>
</div>
<figcaption>The path to production for a new personal developer account. Budget at least two weeks for it, more if you need to find testers.</figcaption>
</figure>

Treat it as part of the product, not paperwork:

- **Recruit testers before the build is ready.** Twelve people who will actually install and keep your app for two weeks are harder to find than you'd think.
- **Give them something specific to try.** "Play three levels and tell me where you got stuck" gets real feedback. "Let me know what you think" gets silence.
- **Keep notes during the test.** The production questions ask how you recruited testers, how engaged they were and what you changed. Vague or generic answers are a common reason to be turned down.

I liked this enough to automate the paperwork: I keep a reusable set of instructions that drafts those answers from an app's real testing history, which I then edit and submit.

## Make the build refuse the expensive mistake

My games show ads. Testers must only ever see Google's test ads, and real players must only ever see real ones. Google's own guide is blunt that developers should [use test ads while building and testing](https://developers.google.com/admob/android/test-ads), and that failing to can get your AdMob account suspended.

At a company, a release checklist and a second pair of eyes catch this. On your own, the build has to be that second pair of eyes. So `bundleRelease` refuses to run until I name the Play track it's for:

```bash
./gradlew :app:bundleRelease -PreleaseTrack=production         # real ads
./gradlew :app:bundleRelease -PreleaseTrack=testing -PtestAds  # Google test ads
```

<figure class="diagram">
<div class="scroll">
<svg class="dg" viewBox="0 0 700 270" role="img" aria-label="bundleRelease always runs checkReleaseTrack first. Production with real ads goes to the production track, testing with test ads goes to closed testing, and anything else stops the build.">
<defs>
<marker id="r-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="r-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah-bad" d="M0,0 L10,5 L0,10 z"/></marker>
</defs>
<rect class="bx" x="10" y="105" width="160" height="60" rx="12"/>
<text class="t" x="90" y="131" text-anchor="middle">bundleRelease</text>
<text class="m" x="90" y="151" text-anchor="middle">./gradlew …</text>
<rect class="bx-acc" x="205" y="105" width="170" height="60" rx="12"/>
<text class="t" x="290" y="131" text-anchor="middle">checkReleaseTrack</text>
<text class="s" x="290" y="151" text-anchor="middle">always runs first</text>
<rect class="bx" x="420" y="10" width="270" height="64" rx="12"/>
<text class="t" x="555" y="37" text-anchor="middle">Production</text>
<text class="s" x="555" y="58" text-anchor="middle">real ads · track=production</text>
<rect class="bx" x="420" y="103" width="270" height="64" rx="12"/>
<text class="t" x="555" y="130" text-anchor="middle">Closed testing</text>
<text class="s" x="555" y="151" text-anchor="middle">test ads · version ends in -testads</text>
<rect class="bx-bad" x="420" y="196" width="270" height="64" rx="12"/>
<text class="t bad" x="555" y="223" text-anchor="middle">RELEASE BUNDLE BLOCKED</text>
<text class="s" x="555" y="244" text-anchor="middle">no track, or the ads don't match</text>
<line class="ln" x1="170" y1="135" x2="202" y2="135" marker-end="url(#r-a)"/>
<path class="ln" d="M375,135 C400,135 394,42 417,42" marker-end="url(#r-a)"/>
<line class="ln" x1="375" y1="135" x2="417" y2="135" marker-end="url(#r-a)"/>
<path class="ln-bad" d="M375,135 C400,135 394,228 417,228" marker-end="url(#r-b)"/>
</svg>
</div>
<figcaption>Every release bundle passes through one small Gradle task. There's no way to build a bundle without saying where it's going.</figcaption>
</figure>

The check itself is a few lines of Gradle. A task reads two properties, and if they don't add up, the build stops with a message that says exactly what to do:

```kotlin
val checkReleaseTrack = tasks.register("checkReleaseTrack") {
    val track = providers.gradleProperty("releaseTrack").orNull?.trim()
    val testAds = providers.gradleProperty("testAds").isPresent
    doLast {
        val problem = when (track) {
            null, "" -> "No release track given."
            "production" -> if (testAds) "Production must carry real ads." else null
            "testing" -> if (!testAds) "Testers must only see test ads." else null
            else -> "Unknown release track '$track'."
        }
        if (problem != null) throw GradleException("RELEASE BUNDLE BLOCKED: $problem")
    }
}
tasks.matching { it.name == "bundleRelease" }.configureEach { dependsOn(checkReleaseTrack) }
```

Testing builds also get `-testads` added to their version name, so I can tell them apart in Play Console at a glance. And I never promote a testing build to production: production always gets a fresh bundle.

## What I'd tell myself at the start

- **Ship small, then grow.** Every app went out smaller than I planned, and was better for it.
- **Tune feel on a real device.** Numbers on paper don't tell you whether a dodge feels earned.
- **Make "fair" an engineering requirement.** Deterministic seeds, solvable levels and gentle failure states are features, not polish.
- **Store listings are product work.** Screenshots, the short description and the first line of the long description decide whether anyone installs.
- **Automate the mistakes you can't afford.** A build that refuses is better than a checklist you might skip.

### Further reading

<ul class="further">
<li><a href="https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary"><code>withFrameNanos</code></a>, Compose runtime API reference</li>
<li><a href="https://gafferongames.com/post/fix_your_timestep/">Fix Your Timestep!</a>, Glenn Fiedler, on fixed and variable time steps</li>
<li><a href="https://en.wikipedia.org/wiki/Flood_fill">Flood fill</a>, including the scanline approach</li>
<li><a href="https://support.google.com/googleplay/android-developer/answer/14151465">App testing requirements for new personal developer accounts</a>, Play Console Help</li>
<li><a href="https://developers.google.com/admob/android/test-ads">Enable test ads</a>, Google AdMob for Android</li>
</ul>
