---
name: satisfying-loop-physics
description: Production system for silent, seamless-loop 9:16 physics reels — ball, marble, and dice will-it-escape counters built from real rigid-body simulation, tuned outcomes, synthesized plink audio, and frame-exact loop verification for faceless India and USA audiences.
version: 1.0.0
format: vertical-short
aspect_ratio: "9:16"
resolution: "1080x1920"
frame_rate: 30
audio: synthesized-only
voice: optional-elevenlabs
loop: seamless-frame-exact
---

# Satisfying Loop Physics

A complete production skill for silent, seamless-loop, vertical physics reels.
One object. One closed system. One question the viewer cannot answer in the
first second: will it escape, will it land, will it win, will it stop in time?
The simulation answers it in 12 to 28 seconds, the counter proves progress,
the plinks make every impact feel earned, and the final frame hands the eye
back to the first frame so cleanly that the replay feels like continuation,
not restart. No face. No presenter. No dialogue dependency. No copyrighted
music, characters, logos, tracks, levels, or borrowed simulation footage.
Every arena, object, sound, caption, and thumbnail is original and built for
this channel, so the same reel reads instantly in India and in the USA
without translation, slang, currency, festival references, or local context.

This is not a "generate a pretty physics video" prompt. It is a simulation
discipline. The physics must be real, the outcome must be tuned without
faking physics, the loop must be verified frame to frame, and the counter
must never lie. A viewer forgives simple geometry. A viewer never forgives a
ball that clips through a wall, a counter that jumps by two, a dice result
that changes between cuts, or a loop seam that flashes. Retention in this
format comes from trust plus tension: trust that the system obeys rules,
tension that the next impact might be the last one.

## When to Use

Use this skill when the brief is any of the following:

- A silent or near-silent 9:16 reel built around a ball, marble, dice,
  domino chain, colour race, ring escape, funnel, maze, peg board, spiral,
  or rotating obstacle system.
- A "will it escape / will it fall / which colour wins / how many bounces"
  counter format where a large number, ring count, lap count, or remaining
  count is the main storytelling device.
- A faceless channel asset intended for India plus USA distribution, where
  language independence, replay rate, shares, and saves matter more than
  comments in any one language.
- A series that needs dozens of variations from one locked visual system:
  same arena language, same counter, same plink ladder, new seed, new
  geometry twist, new outcome.
- A loop-first asset: profile grid loop, pinned reel, ad-free evergreen
  short, compilation segment, or a test of hook strength before investing
  in voice, story, or characters.
- A remake or sequel where the previous episode's seed, parameters, and
  outcome must be reproduced, compared, or deliberately beaten.

Do not use this skill for narrated explainers, science lectures, gameplay
capture, sports highlights, product demos, ASMR with hands, slime or food
satisfying content, or any format where a human reaction is the payoff.
Do not use it to recreate a known viral simulation shot-for-shot, to copy
another creator's arena, counter placement, colour order, or sound ladder,
or to pass off AI-generated pseudo-physics as a real simulation. If the
object does not obey gravity, collision, friction, and restitution in a
solver, it does not belong in this format.

## Core Locked Rules

These rules are locked. A variation may change seed, geometry, colourway
within the approved palette, and outcome timing. It may not break a lock.

1. **Real simulation only.** Every moving body is solved by Blender rigid
   body, Bullet, Rapier, Matter.js, Planck/Box2D, Pymunk/Chipmunk, or an
   equivalent deterministic physics engine. Keyframed fake bounces, AI
   video physics, morphing, and hand-animated "looks physical" motion are
   forbidden for the hero object.
2. **Silent-first storytelling.** The reel must be fully understandable
   muted, at arm's length, on a cracked phone screen, in bright daylight.
   Audio rewards listening; it never carries required information.
3. **One question, visible in frame one.** Escape, land, win, survive, or
   count down. The arena, object, counter, and gap/exit/goal are all
   readable within the first 0.5 seconds. No logo intro, no fade from
   black, no empty arena establishing shot.
4. **Counter never lies.** The counter increments only on a defined event:
   ring passed, bounce above threshold, gate crossed, domino fallen, lap
   completed, dice face settled. It never anticipates, never double-counts
   a jitter contact, and never resets except across the verified loop seam.
5. **Outcome at 70-90 percent.** The decisive event — escape, final landing,
   winner crossing, last domino, counter reaching target — lands between
   70% and 90% of runtime. Earlier feels trivial; later feels padded.
6. **Replay ending.** The last 8-15% is not credits or stillness. It is a
   reset motion, a new drop, a colour flash, a counter rollover, or an
   object returning to its start pose so the loop seam is motivated.
7. **Frame-exact loop.** Frame N+1, if played after the final frame, must
   match frame 1 in object pose, counter value, camera, lighting, and
   background within the loop tolerance in this skill. Verified, not hoped.
8. **No copyrighted material.** No commercial music, sampled plinks from
   other creators, game assets, team logos, movie props, brand dice, or
   traced arenas. Synthesize audio, model geometry, draw type from licensed
   or open fonts.
9. **Faceless and placeless.** No hands, faces, reflections of a room,
   flags, currency, licence plates, readable brand text, or region-specific
   props. Numbers, arrows, colour, and motion carry meaning.
10. **One hero object per system** unless the format is explicitly a race.
    Races cap at 4-6 competitors; more becomes noise at 1080x1920.
11. **Readable at 25% size.** If the gap, counter, and hero object are not
    distinct in a 270x480 thumbnail preview, the design fails before render.
12. **Seed and parameters are logged.** Every published reel can be rebuilt
    from its seed file: engine, timestep, gravity, restitution, friction,
    geometry version, counter rule, audio ladder, and outcome timestamp.

## Reference / Style System — Measured Specs

Treat this section as the channel's measuring ruler. "Looks close" is not a
spec. Measure, sample, and compare against these numbers on every episode.

### Canvas and Safe Areas

- Master canvas: **1080x1920**, 9:16, 30 fps progressive, square pixels.
- Action safe: x 72-1008, y 180-1620. Keep hero motion inside it.
- Counter safe: top band y 96-330, centred, never under platform UI.
- Caption safe: y 1560-1760, maximum two lines, never over the goal/gap.
- Bottom exclusion: y 1760-1920 stays free of essential information;
  platform captions, progress bars, and buttons live there.
- Right exclusion: x 920-1080, y 980-1620 stays free of the counter and
  goal marker; action buttons overlay this column.
- Arena centre of mass: x 540 +/- 40, y 920 +/- 120. The eye should not
  hunt. Off-centre arenas are allowed only when the exit/gap is the
  deliberate focal point and the counter still anchors the top.

### Palette

Use one dark arena family and one saturated hero family per episode. Do not
rainbow everything; colour is information.

| Role | Hex | Use |
|---|---|---|
| Arena void | `#0B0F1A` | Background, vignette edge |
| Arena panel | `#141B2E` | Inner arena fill, subtle grid |
| Ring / wall | `#E8ECF5` | Primary walls at 92-100% opacity |
| Wall shadow edge | `#8A94AD` | Lower wall bevel, depth cue |
| Hero ball | `#FFD23F` | Default hero; warm, reads on dark and light |
| Hero alt 1 | `#FF5A5F` | Red competitor / danger state |
| Hero alt 2 | `#2EC4B6` | Teal competitor / safe state |
| Hero alt 3 | `#4D96FF` | Blue competitor |
| Hero alt 4 | `#B983FF` | Violet competitor |
| Goal / exit | `#7CFF6B` | Exit glow, success flash only |
| Counter text | `#FFFFFF` | Numerals, 100% opacity |
| Counter stroke | `#0B0F1A` | 10-14 px stroke at 1080 width |
| Warning | `#FF9F1C` | Final ring, last 3 counts, near-miss |

Rules: background-to-wall contrast ratio at least 7:1; hero-to-background at
least 4.5:1; never place a yellow hero on a white wall segment without a
dark outline of at least 6 px; colour-blind check every race palette so
red/green are never the only distinction — add shape, stripe, or icon.
Saturation stays high but not clipped: keep hero channels below 250 in
rendered sRGB except specular highlights. One accent flash colour per reel.

### Materials

- **Hero ball/marble:** glossy ceramic or polished stone. Roughness
  0.18-0.32, clearcoat feel, one soft specular highlight, subtle rim light
  from upper left. No mirror chrome; chrome disappears against dark arenas
  and creates unreadable reflections.
- **Dice:** matte ivory or matte colour body, roughness 0.45-0.60, pip
  cavities dark `#161616` or white on colour, bevelled edges radius
  4-8% of die size. Pips must be geometry or normal-mapped, never a flat
  sticker that slides during rotation.
- **Rings/walls:** matte painted metal or frosted acrylic. Roughness
  0.35-0.55, slight bevel, contact shadow under every wall segment.
  Transparent walls only if the hero remains the brightest object.
- **Dominoes:** matte polymer, roughness 0.5-0.65, rounded top edge,
  colour face with white pip/stripe. Falling dominoes must cast readable
  contact shadows; shadowless dominoes look pasted.
- **Floor/funnel:** dark matte, roughness 0.7+, faint radial or grid
  texture at 6-10% opacity to show speed without moiré. Texture scale must
  not alias at 1080 wide; test a still at 100% and at 25%.
- Lighting: one key area light upper left, one cool fill at 25-35% key
  intensity, one rim/back light for hero separation. No moving lights
  unless the system is explicitly a light race. Shadows soft, radius
  matched across episodes; hard black shadows read as dirt on mobile.

### Counter Typography and Position

The counter is a character. Lock it.

- Font: a heavy geometric sans with tabular numerals — Inter ExtraBold,
  Montserrat ExtraBold, Poppins Bold, or Archivo Black class. Open licence
  only. Never use a platform's UI font as a brand element.
- Primary counter size: **150-210 px** cap height at 1080 width for a
  1-2 digit count; 120-160 px for 3 digits. It must dominate the top band.
- Position: centred x=540, baseline y=300 +/- 20, top of numerals no
  higher than y=96. Same position every episode in a series.
- Label above counter, if used: 44-56 px, letter-spacing +8%, uppercase,
  e.g. `RINGS LEFT`, `BOUNCES`, `LAP`. Label never changes wording
  mid-reel.
- Stroke/shadow: 10-14 px dark stroke or 0 6 24 px soft shadow at 45%
  black. No glow behind numerals; glow is reserved for goal/success.
- Increment animation: scale 1.00 -> 1.12 -> 1.00 over 6 frames (200 ms),
  ease-out, plus a 2-frame colour tick to warning colour only in the
  final 3 counts. No spin, no bounce easing that delays readability.
- Countdown vs count-up: pick one per series and never mix. Escape formats
  usually count down (`12` rings left -> `0` escaped). Bounce formats
  count up. Races show position or lap, not both.
- Zero state: `0` holds for at least 12 frames with goal flash before the
  replay reset begins. The viewer must register completion.

### Loudness and Audio Balance

- Integrated loudness target: **-14 LUFS +/- 1** for the master, true peak
  ceiling **-1.0 dBTP**. Plink-only mixes often measure quiet; do not chase
  loudness with compression that squashes impact transients.
- Short-term peak of a single plink: -9 to -6 dBFS before limiting.
- Success chime / escape tone: no more than +2 dB above the loudest plink.
- Background bed, if any: synthesized pad or room tone at -38 to -32 LUFS,
  or silence. Silence between plinks is a feature; it makes impacts pop.
- No voice by default. Optional voice rules live in the ElevenLabs section.

### Loop Tolerance

- Object centre position, final frame vs frame 1: within **4 px** at 1080
  width for a hard loop, within 12 px for a motivated reset loop where
  motion direction and velocity clearly continue across the seam.
- Object rotation (dice/domino): within 3 degrees, or an exact symmetry
  rotation (90 degrees for a cube face, 180 for a striped ball) that is
  visually identical.
- Counter value and label: identical. Camera position/zoom: identical to
  the pixel. Background, lighting, vignette: identical.
- Audio seam: no click, pop, truncated reverb tail, or doubled plink at
  the loop point. Reverb tail either completes inside the reel or wraps
  by design with a crossfade measured in samples, not guessed.
- Motion continuity: velocity direction across the seam must not reverse
  unless an impact at the seam motivates it and a plink marks it.


## Asset / System Consistency, Series Bible, Rejection Rule

A single satisfying reel is luck. A series is a system the viewer recognises
in the grid before reading a word. Consistency is not sameness; it is a
stable grammar inside which one variable changes per episode.

### The Series Bible (write it once, obey it always)

Create `series-bible.md` beside the project and record, with measured values:

- Series name and one-line promise, e.g. "One ball. Twelve rings. One gap."
- Hero object: geometry, diameter in arena units, material, default colour,
  outline width, trail on/off and trail length in frames.
- Arena family: outer shape, wall thickness, gap width relative to hero
  diameter, background, grid, vignette strength, camera framing.
- Counter: font, size, position, label wording, count direction, increment
  event definition, final-three treatment, zero-state treatment.
- Audio: synth recipe, pitch ladder root and scale, velocity-to-volume map,
  reverb size, success tone, loudness target.
- Motion: gravity, restitution range, friction range, solver timestep,
  substeps, maximum hero speed, slow-motion policy (default: none).
- Episode variables allowed to change: seed, ring count 8-16, gap angle,
  colourway from palette, obstacle count within a stated range, outcome
  type (escape / near-miss reset / race winner).
- Episode variables never allowed to change without a new series: counter
  position, hero size class, background family, plink timbre, loop style.
- Cover template, caption template, hashtag set, pinned-comment template.
- Naming: `SLP-<series>-<episode>-<seed>-<outcome>s.mp4`, plus a seed JSON
  with the same stem. No file named `final2_REAL.mp4` ever reaches upload.

### Asset Consistency Checks

- Hero diameter relative to arena width stays within +/- 5% across a series.
  A suddenly larger ball reads as a different channel.
- Wall thickness, bevel, and shadow softness match the bible still. Keep a
  reference frame (`bible-frame.png`) and overlay-compare new episodes at
  50% opacity before render.
- Colour values sampled from the rendered frame, not the project file,
  must land within Delta E roughly 5 of palette hexes after colour
  management. If the render pipeline shifts yellow toward green, fix the
  pipeline once; do not re-pick colours per episode.
- Trail, particles, and flash effects use the same length, opacity curve,
  and blend mode. Effects are seasoning: if removing them changes the
  outcome readability, the simulation framing is wrong.
- Every reusable asset (arena, die, domino, funnel) is versioned. Changing
  a collision mesh increments the version and invalidates old seeds;
  record that in the bible instead of silently drifting.

### Rejection Rule

Reject and rebuild, do not patch in edit, when any of these occur:

- Hero clips, tunnels, or visibly penetrates a wall for even one frame.
- Counter event and visual event disagree by more than 2 frames.
- Outcome lands outside 65-93% even after tuning attempts; the episode
  concept is wrong, not the edit.
- Loop seam fails tolerance, or needs a fade/dissolve to hide.
- Two or more impacts in a row produce no readable motion change (dead
  energy) before the outcome window.
- The still frame at 25% size fails the readability test.
- Audio plink count does not match impact count above threshold.
- The episode copies a recognisable arena, colour order, or counter layout
  from another creator, even unintentionally. Change geometry and grammar.

Rejection is cheap at simulation stage and expensive after upload. A
rejected seed is logged with reason; patterns in rejections tune the next
batch better than any trend report.

## Format Specs and System Catalogue

### Universal Format Spec

| Spec | Value |
|---|---|
| Aspect / resolution | 9:16, 1080x1920 master |
| Frame rate | 30 fps (simulate at 240 Hz+, render at 30) |
| Runtime | 12-28 s; sweet spot 15-22 s |
| Hook | Question readable by 0.5 s, first impact by 1.2 s |
| Outcome | 70-90% of runtime |
| Replay reset | Final 8-15%, motivated motion |
| Text | Counter + optional 2-5 word label/caption only |
| Audio | Synthesized plinks, -14 LUFS, -1 dBTP ceiling |
| Voice | None by default; optional ElevenLabs variant only |
| Loop | Frame-exact, verified by extraction and diff |

Runtime discipline: under 12 s rarely builds enough tension for a counter
above 8; over 28 s the middle sags unless a race or domino chain supplies
continuous novelty. If the simulation needs 35 s to finish, shrink the
arena, raise energy, or split into Part 1 / Part 2 with honest labelling.

### System 1 — Concentric Rings Escape (flagship)

The hero ball bounces inside 8-16 concentric rings, each with one gap.
Passing a gap deletes or opens that ring and decrements the counter.

- Arena: outer ring diameter 820-900 px in frame; ring spacing 34-52 px.
- Hero diameter: 46-64 px in frame; gap width 1.35-1.8x hero diameter.
  Below 1.35x escapes feel lucky; above 1.8x they feel guaranteed.
- Ring rotation: static, or 2-6 degrees/second alternating direction.
  Faster rotation makes gaps unreadable and outcomes feel rigged.
- Gravity: 9.8 m/s² scaled to arena, or zero-gravity constant-speed mode
  for pure bounce geometry. Pick per series; do not mix in one reel.
- Restitution: 0.82-0.95. Friction: 0.05-0.25. Linear damping: 0-0.02.
- Counter: rings left, counting down. Ring removal flash: 4 frames,
  goal-green edge, then fade ring to 0% over 8 frames. Never pop-delete.
- Tuning: gap angles seeded; reject seeds where two escapes occur within
  0.4 s (too easy) or no escape occurs for 4+ s in the first half (dead).
- Payoff: final ring opens, ball exits toward camera or through goal glow,
  counter hits 0, success tone, ball drops back to centre for loop reset.

### System 2 — Marble Race / Colour Race

Four to six marbles race through a track, funnel, spiral, or peg field.
First to the goal wins; a position counter or lap counter carries tension.

- Competitors: 4-6, distinct palette colours plus stripe/dot/shape marks.
- Track width: 2.2-3.0x marble diameter; choke points 1.4-1.7x.
- Start: simultaneous drop from a gate; no head starts hidden in physics.
  If a marble is favoured, say so in caption or do not favour it.
- Pegs: spacing 2.5-3.5x marble diameter, restitution 0.6-0.8, so paths
  diverge without pinball chaos.
- Counter options: laps remaining, gates passed by leader, or live
  position of a highlighted colour ("RED: 3rd"). One counter only.
- Lead changes: aim for 2-4 before the outcome window. Zero lead changes
  is a procession; eight is noise. Tune peg seed, not marble speed cheats.
- Finish: winner crosses goal line, others freeze or fade within 10
  frames, winner colour flash, then gate resets marbles for loop.

### System 3 — Dice Will-It-Land / Dice Tower

One or two dice tumble through a tower, funnel, or ring arena. The question
is the settled face, a target number, doubles, or survival on a platform.

- Die size in frame: 140-220 px; pips readable at 25% preview.
- Drop height: 2.5-4x die size; initial angular velocity seeded and logged.
- Restitution: 0.25-0.45 (dice should thud, not bounce like balls).
  Friction: 0.4-0.7. Angular damping: 0.05-0.15.
- Settle detection: linear speed below threshold and angular speed below
  threshold for 15 consecutive frames before the result is declared.
  Never declare a face while the die is still rocking.
- Counter: bounces, tower levels passed, or attempts remaining. For a
  target-face format, counter shows target vs current settled face only
  after settle; do not flash intermediate faces as if they counted.
- Fairness: if the format implies chance, the seed is chance. Tuning a
  dice outcome by re-rolling seeds until a desired face appears is allowed
  only when the caption does not claim a live/fair single roll. Honesty
  rule: entertainment tuning is fine, false claims are not.
- Audio: lower, woodier knock than ball plinks; pitch varies less, volume
  follows impact impulse.

### System 4 — Domino Chain / Domino Fall Counter

A chain of 40-160 dominoes falls through a pattern, spiral, or picture
reveal. Counter shows fallen count or remaining count.

- Domino size ratio: height 2.0x width, thickness 0.18-0.25x width.
- Spacing: 0.55-0.75x domino height. Tighter stalls; wider breaks chain.
- Trigger: one hero ball or one tipped domino, visible in frame one.
- Counter: fallen count up, or remaining down; increments on pass of
  45 degrees rotation, not on first wobble.
- Camera: locked wide for pattern reveals; slow push-in (max 8% scale)
  for spiral chains. Never chase the fall front with a pan that loses
  the counter or the unfallen pattern.
- Failure honesty: if the chain breaks, either reject the seed or make
  the break the episode ("it stopped at 87") with counter truth. Never
  invisibly nudge a domino in edit.
- Audio: soft tick per fall, pitch rising slowly across the chain; cap
  polyphony so 10 falls per second do not become distortion.

### System 5 — Funnel / Spiral / Peg Drop

A ball spirals a funnel, drops through pegs (plinko-style original layout),
or orbits a drain. Question: which slot, how many orbits, will it centre?

- Funnel: rim diameter 840-920 px, centre hole 1.2-1.6x ball diameter.
- Orbit decay must be gradual: at least 5 readable orbits before centre.
- Slots at base: 5-7, labelled by colour/shape/number, never brand text.
- Counter: orbits, peg hits, or slots remaining. Peg-hit counters need a
  debounce of 90 ms so one peg does not count twice.
- End state: ball centres, drops through, or lands in a slot with flash;
  reset drop from top motivates the loop.

### System 6 — Rotating Bar / Survival Arena (advanced)

A rotating bar, shrinking ring, or moving gap threatens the hero. Counter
shows seconds survived or rotations cleared. Use sparingly; survival
formats tempt fake difficulty. The threat speed is constant or ramps by a
stated rule, never secretly accelerates because the edit needs an ending.

## Idea Discovery

Generate ideas from variables, not vibes. Combine one system, one question,
one twist, one outcome type. Score before simulating.

| # | System | Question | Twist | Outcome | Hook caption (2-5 words) |
|---|---|---|---|---|---|
| 1 | Rings | Will it escape? | Gaps rotate slowly | Escape at 82% | 12 rings. One gap. |
| 2 | Rings | Will it escape? | Final ring is warning orange | Near-miss, then escape | Last ring is different |
| 3 | Rings | How fast? | Counter counts bounces too | Escape, bounce total reveal | Escape under 40 bounces? |
| 4 | Colour race | Which colour wins? | Teal starts last | Comeback win | Last place wins? |
| 5 | Colour race | Which colour wins? | One choke gate | Photo finish | One gate decides it |
| 6 | Dice | Will it land 6? | Three attempts counter | Lands on attempt 3 | Three rolls. Need a 6. |
| 7 | Dice | Doubles? | Tower with two funnels | Doubles after long tumble | Doubles or nothing |
| 8 | Domino | Will chain finish? | Spiral picture reveal | Full chain, reveal | 120 dominoes. No breaks. |
| 9 | Domino | Where does it stop? | One wider gap | Stops, counter truth | It stopped at... |
| 10 | Funnel | Which slot? | Centre slot is smallest | Centre landing | Centre or edge? |
| 11 | Peg drop | Which colour slot? | Ball changes colour on pegs | Matches final slot | Colour decides the slot |
| 12 | Rings | Will it escape? | Ball grows 2% per ring | Barely fits final gap | It grows every ring |
| 13 | Race | Who leads lap 2? | Lap counter, 3 laps | Lead change on final lap | Final lap decides |
| 14 | Survival | How long? | Bar speeds by rule | Survives to target | Survive 15 seconds? |
| 15 | Rings | Will it escape? | Zero gravity, pure angles | Geometric escape | No gravity. Just angles. |

Scoring rubric, 1-5 each: hook clarity in a still frame, tension curve,
outcome surprise, loop motivation, series fit, build cost (reverse).
Simulate only ideas scoring 20+ of 30. Keep a backlog sheet with seed,
score, outcome timestamp, and publish/reject decision so good rejected
seeds can return with a different twist instead of being rebuilt blindly.

Trend input, used legally: note formats, runtimes, and questions audiences
respond to; never copy arena art, counter placement, colour order, caption
wording, or sound design from a specific creator. If an idea cannot be
described without naming another channel's video, it is not an idea yet.

## Beat Formula and Timestamp Structure

Every episode follows the same beat skeleton. Timestamps scale with runtime;
percentages are the lock.

| Beat | Window | What happens | Viewer feeling |
|---|---|---|---|
| Hook frame | 0.0-0.5 s | Arena, hero, counter, gap/goal readable | "I get it. Will it?" |
| First impact | By 1.2 s | First plink, first counter-relevant motion | System is alive |
| Proof of rules | 5-20% | 1-2 counter events; rules demonstrated | "Okay, it counts down" |
| Escalation | 20-55% | Steady events, near-misses, lead changes | Commitment builds |
| Stall / tease | 55-70% | Longest gap between events, near-miss, final-3 warning colour | Doubt: maybe it fails |
| Outcome | 70-90% | Escape / landing / winner / final fall | Payoff |
| Celebration | Outcome +0-1.0 s | Flash, zero hold, success tone, winner highlight | Registration |
| Replay reset | Final 8-15% | Object returns/drops, counter rolls to start across seam | "Again" |

Worked example, 18-second rings episode: hook 0.0, first impact 0.7 s,
first ring passed 2.1 s, rings fall steadily to 4 left by 9.9 s, stall
with two near-misses 10.5-13.2 s, final ring passed 14.8 s (82%),
zero hold and flash to 15.8 s, ball drops to centre and counter resets
across the seam 15.8-18.0 s, frame 18.0 matches frame 0.0.

### Tuning the Outcome to 70-90%

Tune with honest levers, in this order:

1. **Seed selection.** Run 20-100 seeds headless, log outcome time, event
   gaps, near-miss count. Pick seeds already inside the window. This is
   the primary lever and the most honest.
2. **Geometry.** Gap width, ring count, peg spacing, track choke, domino
   spacing, funnel hole. Small changes, re-run seed batch.
3. **Energy.** Initial velocity, restitution within bible range, gravity
   scale. Never exceed bible ranges to rescue a bad concept.
4. **Runtime trim.** Trim dead head/tail only. Never cut mid-simulation
   time to move the outcome percentage; viewers feel time theft as
   unnatural acceleration even if they cannot name it.
5. **Counter target.** 12 rings to 10 rings is a legitimate format change
   if the caption and cover agree. Changing the target after seeing the
   outcome while claiming the original target is not.

Forbidden tuning: invisible forces, mid-flight velocity edits, deleting
frames inside motion, reversing a segment, compositing a second take's
ending onto a first take's start without disclosure in the seed log, or
slowing only the final approach to fake suspense. Slow motion is allowed
only as a declared series device, applied to a whole beat, with audio
pitch treatment to match, and never across the loop seam.

Near-miss design: the best stall is a visible almost — ball passes within
one hero radius of the gap, dice rocks on the target face then tips away,
leader is overtaken at the final gate. Aim for 1-3 near-misses. Zero
near-misses feels mechanical; five feels rigged.


## Storyboard / Simulation Spec

Storyboard a simulation differently from a film: you storyboard states and
events, not exact frames, because the solver decides the path.

For each episode write a one-page sim spec before building:

- **Frame-one still description:** arena, hero start pose, counter value,
  gap/goal position, caption. Sketch or render this still first; if it does
  not hook as a still, motion will not save it.
- **Event list:** expected counter events in order, target timestamp range
  for each, near-miss placement, outcome event, reset event.
- **State table:** counter value, ring/obstacle state, hero energy state
  (fast / settling / final approach) at 0%, 25%, 50%, 75%, 90%, 100%.
- **Failure states:** what a dead seed looks like (no event for 4 s, hero
  trapped in a corner, chain break) and the reject threshold.
- **Loop state:** exact start pose the reset must return to, and how the
  reset motion is motivated (drop, roll back, gate reload, reverse orbit
  by geometry, new ball entering as old ball exits).
- **Audio map:** which events plink, pitch ladder direction, success tone,
  silence gaps. Mark the loudest moment; it should be the outcome.
- **Cover frame candidate:** usually the near-miss or final-3 state, not
  the outcome. The cover sells the question, not the answer.

Example state table, rings: 0% counter 12, ball centre drop; 25% counter
9, steady escapes; 50% counter 5, one near-miss logged; 75% counter 2,
warning colour active; 82% counter 0, escape flash; 100% counter 12
across seam, ball at centre drop pose identical to 0%.

Keep the sim spec with the seed JSON. When an episode overperforms, the
spec plus seed explains why; when it underperforms, the spec prevents
superstitious changes to five variables at once.

## Visual Generation / Build Specs

### Preferred Route: Blender Rigid Body

Use Blender when the series needs 3D materials, dice, dominoes, funnels, or
a premium glossy look.

- Scene units: 1 unit = 1 metre. Arena outer diameter 2.2-2.6 units for
  rings; hero ball radius 0.07-0.10 units. Keep real-world scale so
  gravity and damping behave predictably.
- Rigid body world: steps per second 240 minimum, solver iterations 20-40.
  At 30 fps render, that is 8 substeps per frame. Tunnelling at high speed
  means raise substeps before raising restitution.
- Hero ball: Active, mass 0.2-1.0 kg, friction 0.05-0.25, bounciness
  (restitution) 0.82-0.95, collision shape Sphere, margin 0.001-0.004.
  Enable "animated" only for the reset segment if the reset is keyframed,
  and log that the reset is presentation, not simulation.
- Rings/walls: Passive, collision shape Mesh for gap geometry or Convex
  Hull for solid segments, friction matched to bible, bounciness matched
  so the pair restitution is the intended value. Test pair behaviour;
  engines combine material values differently.
- Dice: Active, Box collision shape with bevelled visual mesh, mass
  0.05-0.2 kg, friction 0.4-0.7, bounciness 0.25-0.45, angular damping
  0.05-0.15, linear damping 0.01-0.05.
- Dominoes: Active, Box shape, mass 0.02-0.08 kg, friction 0.3-0.5,
  bounciness 0.05-0.15. Start asleep ("start deactivated") to prevent
  pre-fall jitter; wake threshold low enough that the chain propagates.
- Cache: bake rigid body cache before render; never render an unbaked
  simulation that might solve differently on a second machine. Archive
  the `.blend`, cache, and seed JSON together.
- Render: Cycles for final quality at 1080x1920, samples 64-128 with
  denoiser, or Eevee for fast series iteration if materials hold up.
  Motion blur: shutter 0.35-0.5, matched across series. Too much blur
  hides gap passes; none looks stroboscopic at high speed.
- Colour management: AgX or Filmic, look None, exposure locked. Sample
  rendered hero colour against palette; adjust light, not palette, first.

### Preferred Route: Code Physics (2D)

Use Rapier, Matter.js, Planck, or Pymunk when the series is flat, graphic,
high-volume, or needs 100-seed batch tuning. Code physics is the best
tuning tool even when Blender renders the final: prototype seeds in 2D,
then rebuild the winning geometry in 3D if needed.

Reference parameters, 2D rings prototype:

```text
timestep:        1/240 s fixed, accumulator, max 12 substeps/frame
gravity:         9.8 m/s^2 downward, or 0 for zero-g mode
hero radius:     0.085 m in a 2.4 m arena
hero density:    1.0, friction 0.12, restitution 0.90
wall friction:   0.08, restitution 0.90 (pair target ~0.90)
linear damping:  0.01, angular damping: 0.05
max hero speed:  clamp events logged; clamp itself off unless tunnelling
contact event:   impulse > threshold -> plink + possible counter event
counter debounce: 90 ms per ring/gate; ring removal on gap crossing
seed:            integer, drives gap angles + initial velocity angle
```

Determinism: fixed timestep, seeded RNG, no wall-clock inputs, sorted
contact processing where the engine allows. A seed that cannot reproduce
its outcome on re-run is not a seed; it is an anecdote. Log engine version.

Batch tuning script output per seed: outcome time, outcome percent, event
timestamps, longest event gap, near-miss count, max speed, tunnel/clip
flags, final pose error vs start pose. Rank seeds by outcome window first,
near-misses second, event rhythm third. Human picks from top 5; script
never auto-publishes.

### AI Plates: Allowed and Forbidden Uses

AI image generation may be used only for static, non-physics plates:
background texture, arena backdrop art, cover background, or concept
reference. It may never generate the hero motion, the arena collision
geometry as a picture, dice faces in motion, or a "physics-looking" clip.

If an AI plate is used, prompt for a clean plate with empty centre:

```text
Static background plate, vertical 9:16, deep navy void #0B0F1A,
subtle radial vignette, faint geometric grid at low opacity,
empty centre, no objects, no text, no characters, no logos,
flat graphic style, high contrast edges, mobile wallpaper clean
```

```text
Cover background plate, vertical 9:16, dark arena glow,
concentric ring motif abstract, centre empty for counter text,
no ball, no dice, no words, no watermark, saturated rim light,
original geometric design
```

Check AI plates for hidden text, watermark-like marks, warped geometry,
and resemblance to known game art. Reject on any doubt. Composite plates
behind real simulation; the plate never moves in a way that implies physics.

### Geometry Build Rules

- Gap edges rounded or bevelled; knife-edge gaps cause solver snags and
  visual clipping arguments.
- Wall segments overlap at joints by at least 10% thickness so no invisible
  seam leaks the hero.
- Collision mesh simpler than visual mesh, but never smaller than visual
  where the hero touches. Visual-only protrusions the hero passes through
  destroy trust faster than any other flaw.
- Test geometry with a slow, high-substep drop before batch seeds. Fix
  snags in geometry, not with stronger forces.

## Animation and Camera

- **Camera locked** for rings, funnel, peg drop, and domino pattern
  reveals. Locked camera is what makes the loop seam invisible and the
  counter trustworthy.
- **Slow push-in** allowed for dice tower and domino spiral: maximum 8%
  scale change over the whole reel, ease in-out, returns to start scale
  during reset so frame 1 matches. Push-in must not crop counter or goal.
- **Follow camera** only for long marble tracks that cannot fit 9:16;
  then the counter stays screen-fixed, the track scrolls in one direction,
  and the loop reset is a gate reload at the start, not a camera rewind
  the viewer must endure. Prefer redesigning the track to fit over
  following; fit beats follow for replay.
- No shake. Impact shake, even 2 px, breaks loop tolerance and reads as
  cheap. Sell impact with plink, flash, and counter tick instead.
- Hero trail: 6-12 frame fading trail, hero colour at 35% -> 0% opacity,
  width 60-80% hero diameter. Trail must reset cleanly at the seam; a
  trail ghost in frame 1 that was not earned is a seam tell.
- Particles: only on outcome and counter events, 8-20 particles, life
  0.3-0.6 s, gravity light. Particles never obscure the gap or goal.
- Ring removal, gate opening, slot flash: 4-frame anticipation glow,
  8-frame transition, no pop. The eye needs cause before effect.
- Reset animation: same speed language as simulation. A reset that is
  suddenly 3x faster announces the loop; a motivated drop at natural
  speed hides it.

## Text and Counter Spec

- On-screen words budget: counter label (1-2 words) plus optional caption
  (2-5 words) plus optional final word (`ESCAPED`, `CENTRE`, colour name).
  Total distinct words on screen at once: maximum 7. This is a silent
  format; text is signage, not narration.
- Caption position: y 1560-1680, centred, 54-72 px, heavy sans, white
  with dark stroke. Caption appears in frame 1; late captions miss the
  muted scroll decision.
- Caption wording: question or stakes, never answer. "12 rings. One gap."
  not "It escapes at the end." Numbers in captions must match counter
  start value exactly.
- Final word timing: appears with outcome, holds through zero hold,
  disappears during reset so frame 1 is clean.
- No subtitles, no lyrics, no explanatory paragraphs, no arrows pointing
  at the gap after frame 1. A small pulsing goal marker in the first
  second is allowed if the goal is not self-evident; remove it once the
  first counter event teaches the rule.
- Numerals tabular, always. A counter that changes width between 11 and
  10 wobbles the whole top band and looks broken.
- Accessibility: counter and caption contrast at least 7:1 against their
  immediate background; never place white text over a white ring segment.

## Audio: Synthesized Plinks and Pitch Ladder

No copyrighted music. No sampled loops. No trending audio. Every sound is
synthesized or recorded from original objects with rights logged. The plink
ladder is the channel's audio logo; keep it stable across a series.

### Plink Synth Recipe

- Voice: sine/triangle fundamental plus one harmonic at 2.76x (marimba/
  glass character) or 3.9x (bright ceramic), harmonic level -12 to -18 dB
  under fundamental.
- Envelope: attack 2-5 ms, decay exponential to -60 dB in 180-420 ms
  depending on object size. Ball plinks ring longer; dice knocks decay in
  90-160 ms with a noise burst of 15-30 ms at low level for wood/matte feel.
- Velocity map: impact impulse -> gain -18 dB (soft) to -6 dB (hard),
  and -> brightness (harmonic level +0 to +6 dB). Soft impacts must not
  trigger counter events or full plinks; use a muted tick at -24 dB.
- Pitch ladder: assign pitch by event progress, not random. Example root
  C5 (523.25 Hz), major pentatonic ladder ascending as rings remaining
  falls: C5 D5 E5 G5 A5 C6 D6 E6... Final escape tone: root octave plus
  fifth, longer decay 800-1200 ms, gentle stereo width.
- Race formats: pitch by leader gate progress; overtakes get a two-note
  figure (step up). Domino: pitch rises slowly across the chain within
  one octave; cap simultaneous voices at 8 with oldest-voice stealing.
- Random detune: +/- 4 cents maximum for organic feel. More detune reads
  as out-of-tune on phone speakers.
- Reverb: small room/plate, decay 0.6-1.1 s, wet -22 to -16 dB under dry.
  Reverb tail must respect the loop seam rule.
- Phone-speaker check: fundamental energy must survive a 300 Hz high-pass
  on small speakers. If the plink disappears on a phone, raise harmonic
  content; do not just raise volume.

### Audio Event Rules

- One plink per qualifying impact. Qualifying = impulse above threshold
  set in sim spec. Wall grazes below threshold are silent or tick-only.
- Plink timestamp aligned to impact frame within 1 frame (33 ms). Early
  audio feels dubbed; late audio feels laggy.
- Counter events get the ladder pitch; non-counter impacts get root or
  nearest ladder note at lower gain, so the ear learns progress.
- Silence design: at least one 0.8 s+ near-silence gap in the stall beat
  makes the outcome plink feel larger. Do not fill every gap with bed.
- Master chain: gentle high-pass 60 Hz, limiter ceiling -1.0 dBTP,
  loudness -14 LUFS +/- 1. No pumping compression; transients are the show.

## ElevenLabs Voice (Optional Variant Only)

This format is silent by design. Voice is an optional variant for a
commentary cut, a series recap, a pinned explainer, or an accessibility
version. The silent master is always produced and quality-gated first;
voice never rescues a weak simulation.

- **Credential handling:** read the API key only from the environment
  variable `ELEVENLABS_API_KEY`. Never print it, echo it, log it, paste
  it into a script, commit it to a repository, include it in a seed JSON,
  or show it in a screenshot or report. Reference it by variable name
  only. If a command would expose the key in process arguments visible to
  logs, pass it via environment or header file with restricted permissions
  instead, and clean up temporary files.
- **When to skip voice:** skip for the flagship silent loop, for race and
  rings formats where plinks carry rhythm, and whenever the caption plus
  counter already tell the full story. Most episodes should skip. A voice
  that narrates obvious physics ("the ball bounces... it bounces again")
  lowers replay and dates the asset.
- **When voice helps:** a 6-10 word hook variant ("Twelve rings. One gap.
  Watch the last one."), a series trailer, a results recap naming the
  winning colour, or a version for a platform placement that rewards
  spoken hooks. Script stays under 18 words for a loop-length reel and
  never talks over the outcome plink or success tone; duck voice -6 dB
  under outcome, or end voice before 65% runtime.
- **Voice selection for this format:** calm, clear, neutral-accent adult
  voice, medium pitch, unhurried pace, low theatricality. It must read
  numbers crisply and sound identical across episodes; lock one voice ID
  in the series bible (ID only, never the key). Avoid celebrity-like,
  character, child, or heavily regional voices; the asset must travel
  between India and USA without friction. Test the locked voice on the
  exact hook script, not a demo sentence.
- **Generation settings:** stability high enough for series consistency,
  similarity matched to the locked voice, style exaggeration low, speaker
  boost only if phone intelligibility fails. Generate at the highest
  available quality, then loudness-match voice to sit above plinks by
  4-6 dB in speech bands without exceeding the -1.0 dBTP ceiling.
- **Rights and disclosure:** use only voices the account licence permits
  for commercial short-form use; do not clone a real person without
  documented consent; follow platform AI-voice disclosure rules where
  they apply. Keep generation receipts (date, voice ID, script) in the
  episode folder, without any credential material.
- **Fallback if the API fails:** stop and report the failure plainly;
  do not silently substitute a different voice, do not retry in a loop
  that burns quota, and never fall back to printing or hunting for the
  key. Approved fallbacks, in order: (1) publish the silent master,
  which is the flagship anyway; (2) use a user-supplied voice file the
  user recorded or provided with rights; (3) use another approved TTS
  the user has explicitly authorised for this series, matched as closely
  as possible to the locked voice and disclosed in the episode log.
  If none is available, the episode ships silent or waits. It never
  ships with a mystery voice.


## Editing and Seamless Loop Verification (Frame to Frame)

Edit for truth and seam, not for rescue. The simulation timeline is the
edit timeline; cuts inside motion are forbidden except a declared reset
segment that begins and ends on matched poses.

### Assembly Rules

- Assemble at 30 fps on frame boundaries. No sub-frame nudges that smear
  impact alignment between picture, counter, and plink.
- Head trim: first frame is the hook frame with hero already visible and
  counter at start value. No black frames, no fade-in, no logo.
- Tail trim: final frame is the frame immediately before frame 1 in loop
  logic. The most common loop bug is including frame 1 twice, causing a
  one-frame hitch every replay. If frame 1 pose appears at both ends,
  delete the duplicate from the tail.
- Counter graphics rendered as an overlay sequence from the event log,
  not hand-typed per frame. Event log is source of truth; overlay,
  audio, and caption numbers all derive from it.
- Colour/flash effects aligned to event frames from the same log.
- Any speed change applies to a whole declared beat, is logged, and is
  absent from the seam region (first and last 15 frames at natural speed).

### Verification Procedure (mandatory, every episode)

1. Export a loop-test file with the reel repeated 3 times back to back,
   no gaps. Watch at full speed, then at 25% speed, eyes on hero and
   counter only. Any hitch, flash, or counter flicker fails the test.
2. Extract frame 1 and the final frame as PNGs. Overlay at 50% opacity
   and difference-blend. Hero centre delta, counter, camera, background
   must meet loop tolerance. Save the diff image in the episode folder.
3. Extract frames at outcome -2, outcome, outcome +2 and at each counter
   event. Confirm counter value changes on the visual event frame or
   within 2 frames after, never before.
4. Step through the seam frame by frame: last 10 frames, then first 10
   frames as if continuous. Velocity direction, trail, particles, ring
   state, and lighting must continue without a pop.
5. Check audio seam in a waveform editor: no click, no truncated tail,
   no doubled plink, loudness of seam region consistent with design.
   Listen to the 3x loop on phone speaker and headphones.
6. Check the whole reel muted at 25% size. Question, counter, outcome,
   and reset must read without sound and without zooming.
7. Check the whole reel audio-only. Plink rhythm alone should suggest
   escalation, stall, outcome. If audio-only sounds random, the event
   rhythm is random; return to seed selection.

Frame extraction reference:

```bash
ffmpeg -i master.mp4 -vf "select='eq(n\,0)'" -vframes 1 frame_first.png
ffmpeg -i master.mp4 -vf "select='eq(n\,LAST)'" -vframes 1 frame_last.png
ffmpeg -i master.mp4 -filter_complex "[0]loop=2:SIZE:0[v]" -map "[v]" loop3x.mp4
```

Replace `LAST` and `SIZE` with the actual final frame index and frame
count from `ffprobe`; never guess them. Record frame count, duration,
and diff result in the episode log. A loop that was not verified with
extracted frames is an unverified loop, however smooth it looked once.

## Render: 1080x1920 with ffmpeg

Master render settings, locked unless a platform spec change is logged:

```bash
ffmpeg -i sim_frames_or_prores.mov -i plinks.wav \
  -vf "scale=1080:1920:flags=lanczos,fps=30,format=yuv420p" \
  -c:v libx264 -profile:v high -level 4.2 -pix_fmt yuv420p \
  -crf 16 -preset slow -maxrate 16M -bufsize 32M \
  -c:a aac -b:a 192k -ar 48000 -ac 2 \
  -movflags +faststart -video_track_timescale 30 \
  SLP-series-episode-seed-outcome.mp4
```

- Source intermediate: ProRes 422 HQ, DNxHR HQX, or PNG sequence from
  Blender/code renderer. Never re-encode a platform download as master.
- CRF 14-18 for master; gradients and dark arenas band easily, so check
  the void background for banding and add fine dither/grain at 1-2% if
  needed rather than raising bitrate blindly.
- Colour: BT.709 primaries/transfer/matrix tagged explicitly. Untagged
  vertical video shifts colour on some players; tag it:
  `-color_primaries bt709 -color_trc bt709 -colorspace bt709`.
- Audio: AAC 192 kbps stereo 48 kHz minimum; plink transients smear at
  low bitrates. Keep a WAV master beside the MP4.
- Duration/frame count: confirm with `ffprobe` that frame count equals
  planned frames exactly. Off-by-one frame counts break loops and are
  the first thing to check when a seam hitches.
- File size sanity: a 18 s master at these settings is typically
  8-25 MB. A 2 MB file signals over-compression; a 90 MB file signals a
  settings error. Investigate either before upload.
- Upload the master, not a messaging-app-forwarded copy. Keep masters,
  seed JSON, event log, diff image, and cover in one episode folder.

## Cover / Thumbnail

The cover sells the question in the grid, where the reel competes as a
still among stills.

- Source frame: near-miss, final-3 counter state, or hook frame with a
  twist visible. Never the outcome frame; never a frame that does not
  occur in the reel (no bait geometry, no fake counter value).
- Composition: hero large, counter or big number dominant, gap/goal
  visible, maximum 3 words of cover text if any. Cover text must not
  duplicate the caption word for word; together they should complete
  the question.
- Size test: readable at 180x320 grid size. If the number cannot be read
  there, enlarge number, simplify arena, or choose a closer frame.
- Colour: hero colour pops against arena void; avoid cover frames where
  the hero overlaps a same-colour wall. One warning-orange element max.
- Series recognition: same counter position and typography as the reel,
  same background family. A viewer should spot the series in the grid
  before reading. Episode variation comes from number, colourway, and
  hero pose, not from redesigning the cover each time.
- Export cover at 1080x1920 PNG/JPG, sRGB, no platform UI mock elements,
  no fake play button, no arrows that are not in the reel.

## SEO Kit

Silent physics travels by visual hook first and metadata second. Metadata
must be honest, searchable, and language-light for India plus USA.

### Title / Caption Formula

`[Number] [objects]. [One gap / One winner / One question].`
Examples: "12 rings. One gap. Will it escape?" / "4 colours. One gate.
Which wins?" / "120 dominoes. Zero breaks?" Keep under 60 characters
where the platform truncates; put the number first; never claim a live,
fair, or world-record event that the seed log does not support.

### Description Template

```text
One ball. [N] rings. One gap each.
Counter counts down every escape. Outcome at [approx %] — no cuts
inside the simulation.
New loop every [cadence]. Which colour/system should be next?
#physics #satisfying #loop #marble #simulation
```

Adapt object/system words per episode; keep the no-cuts claim only when
true for that episode. Two to four lines maximum; the reel is the content.

### Hashtags and Keywords

- Core set, 5-8 tags: satisfying, physics simulation, seamless loop,
  marble/ball/dice/domino as applicable, will it escape, oddly satisfying.
- Rotate 2-3 episode tags (colour names, ring count, system name) so
  every post is not metadata-identical.
- Keywords in description natural language: "ball escape rings",
  "marble race", "dice roll", "domino chain", "satisfying loop".
  Write for humans first; keyword stuffing reads as spam in both markets.
- No trending-audio tags (there is no trending audio), no unrelated
  celebrity, sport, festival, or news tags, no misleading "live" tags.

### Pinned Comment and Engagement

Pin one question the reel genuinely leaves open: "Which colour next?",
"More rings or faster ball?", "Did you spot the near-miss at 0:11?"
Answer early comments with seed/system facts, not hype. Never pin a
comment claiming the outcome was luck if the seed was selected, or
claiming it was tuned if the format promised a fair single roll. The
honesty rule covers comments, captions, and covers equally.

### Posting Package Checklist

Master MP4, cover, caption, description, hashtags, pinned comment,
seed JSON, event log, loop diff image, loudness report. If any item is
missing, the episode is not ready, however good the simulation feels.

## Quality Gate

All items must pass. One fail returns the episode to the named stage.

| Gate | Pass standard | Return to |
|---|---|---|
| Hook still | Question readable in frame 1 at 25% size | Storyboard |
| Physics truth | No clip/tunnel/fake motion in any frame | Simulation |
| Counter truth | Every increment matches event log within 2 frames | Overlay |
| Outcome window | Decisive event at 70-90% | Seed tuning |
| Near-miss | 1-3 visible near-misses, no rigged feel | Seed tuning |
| Loop seam | Extracted-frame diff within tolerance, 3x loop clean | Edit |
| Audio match | Plink count = qualifying impacts, aligned within 1 frame | Audio |
| Loudness | -14 LUFS +/- 1, true peak at or below -1.0 dBTP | Master |
| Text budget | Max 7 words on screen, numbers match counter | Overlay |
| Colour | Palette sampled from render, contrast rules met | Build |
| Cover honesty | Cover frame occurs in reel, question not answer | Cover |
| Metadata honesty | No false live/fair/record claims | SEO kit |
| Rights | All geometry, audio, fonts, plates original/licensed | Build |
| Archive | Seed, spec, logs, diff, masters in episode folder | Workflow |

Sign-off is recorded with date, episode ID, frame count, outcome percent,
and loudness values. "Looked fine" is not a sign-off.

## Failure Fixes

| Failure | Likely cause | Fix |
|---|---|---|
| Ball tunnels through ring | Timestep too large, speed too high | Raise substeps to 240 Hz+, thicken collision wall, cap initial energy |
| Ball clips gap edge visually | Collision mesh smaller than visual | Match collision to visual at contact surfaces, bevel gap edges |
| Counter jumps by two | Jitter contact double-counted | 90 ms debounce, count gap crossing not contact |
| Counter changes before visual | Overlay from hand timing | Regenerate overlay from event log timestamps |
| Outcome at 45% | Seed too easy, gap too wide | New seed batch, gap toward 1.35x hero, add rings |
| Outcome at 96% | Dead middle, energy decayed | Raise restitution in bible range, reduce ring count, pick livelier seed |
| Long dead stall mid-reel | Hero trapped in orbit/corner | Reject seed; add slight geometry asymmetry in next batch |
| Dice face declared while rocking | Settle threshold too loose | Require 15 still frames, lower angular threshold |
| Domino chain breaks | Spacing too wide, sleep threshold | Spacing 0.55-0.75x height, tune wake threshold, reject or own the break |
| Race is a procession | Track too wide, pegs too sparse | Choke gate 1.4-1.7x, peg spacing 2.5-3.5x, new seed |
| Loop hitch every replay | Duplicate frame 1 at tail | Delete duplicate, verify frame count with ffprobe |
| Loop flash at seam | Trail/particle/flash state mismatch | Clear effects state at seam, match final pose to start pose |
| Plinks sound random | Pitch assigned per impact, not progress | Ladder pitch by counter progress, root for non-events |
| Plinks distort in chain | Too many voices | Cap polyphony at 8, oldest-voice stealing, lower tick gain |
| Audio click at loop | Truncated reverb tail | Complete tail inside reel or wrap with sample crossfade |
| Dark arena bands | Over-compression, clean gradients | CRF 14-18, add 1-2% fine grain/dither, tag BT.709 |
| Hero disappears on wall | Colour/contrast collision | Dark outline 6 px+, change colourway, check 25% preview |
| Cover gets clicks, reel drops | Cover promises different question | Cover from real frame, caption matches counter, no bait |
| Voice variant buries plinks | Voice too long/loud | Under 18 words, end by 65%, duck under outcome |
| API voice fails | Quota, network, auth | Stop/report, ship silent master or approved fallback |


## Workflow 1-8

### 1. Pick and Score the Idea

Choose system, question, twist, outcome type from the discovery table or
backlog. Score with the rubric; simulate only 20+ of 30. Write the hook
caption and cover concept now, before simulation, so the episode has a
promise to fulfil. Confirm series fit against the bible: one variable
changes, locks stay locked.

### 2. Write the Sim Spec and Frame-One Still

One page: frame-one description, event list, state table, failure states,
loop state, audio map, cover candidate. Render or sketch the frame-one
still and pass the 25% readability test before any batch simulation.
If the still fails, redesign geometry or counter; do not simulate hope.

### 3. Build Geometry and Prove the Solver

Build arena, hero, collision meshes to bible measurements. Run slow
proof drops at high substeps: gap pass, wall bounce, dice settle, domino
propagation, race choke. Fix snags in geometry. Confirm pair restitution
and friction behave as intended in the chosen engine; log engine version,
timestep, and material values in the seed JSON template.

### 4. Batch Seeds and Tune the Outcome

Run 20-100 seeds headless where possible. Rank by outcome window
70-90%, near-miss count 1-3, longest event gap, rhythm. Human selects
from top 5. Tune only with honest levers in order: seed, geometry,
energy within bible range, runtime trim at head/tail, counter target with
matching caption. Log rejected seeds and reasons.

### 5. Simulate Final and Export Event Log

Bake/cache the chosen simulation. Export event log: every qualifying
impact, counter event, near-miss marker, outcome, reset, with frame
numbers and timestamps. This log drives overlay, audio, caption numbers,
and quality checks. If a number appears on screen or in metadata, it
traces to this log or the sim spec.

### 6. Build Counter, Text, Effects, and Audio

Render counter overlay from the event log at locked position/typography.
Add caption, final word, ring/gate flashes, trail, particles within spec.
Synthesize plinks on the pitch ladder from impact impulses; align within
1 frame; design the stall silence; master to -14 LUFS, -1.0 dBTP.
Optional ElevenLabs voice variant only after silent master passes, using
`ELEVENLABS_API_KEY` from environment, never printed or committed, with
the fallback path ready. Most episodes ship silent.

### 7. Assemble, Verify Loop, Render Master

Assemble on frame boundaries, delete any duplicate seam frame, export
3x loop test, extract first/last frames, diff against tolerance, step
the seam, check muted 25% and audio-only passes. Render 1080x1920
master with locked ffmpeg settings, BT.709 tags, faststart. Confirm
frame count and duration with `ffprobe`; record both in the log.

### 8. Package, Gate, Publish, Archive

Build cover from a real frame, write caption/description/hashtags/pinned
comment from the SEO kit with honest claims, run the full Quality Gate
table, record sign-off values. Publish master file, pin the question
comment, reply early with system facts. Archive episode folder: master,
WAV, cover, seed JSON, sim spec, event log, diff image, loudness report,
metadata text. Note performance after 48 hours against outcome percent,
near-miss count, and hook still; change one variable next episode.

## Do / Don't

**Do**

- Do make frame one a complete poster: arena, hero, counter, goal.
- Do run many seeds and let honest selection create suspense.
- Do keep the counter huge, tabular, locked in position, and truthful.
- Do synthesize a recognisable plink ladder and protect its consistency.
- Do design the stall and near-miss; tension needs doubt.
- Do verify the loop with extracted frames and a 3x repeat, every time.
- Do keep geometry, colour, and typography inside the series bible.
- Do log seeds, parameters, rejections, and sign-off values.
- Do write captions as questions with numbers that match the counter.
- Do ship the silent master proudly; voice is a variant, not a crutch.

**Don't**

- Don't fake physics with keyframes, AI motion, or invisible forces.
- Don't cut inside motion to move the outcome into the window.
- Don't copy another creator's arena, counter layout, colour order, or
  sound ladder, even with colours swapped.
- Don't use copyrighted music, sampled plinks, game assets, or brand props.
- Don't let text explain what motion should show; signage, not narration.
- Don't add camera shake, random zooms, or effects that break the seam.
- Don't claim live, fair, single-roll, or record status the log cannot prove.
- Don't print, commit, or share the `ELEVENLABS_API_KEY` value anywhere.
- Don't publish from a forwarded, re-compressed copy when a master exists.
- Don't change five variables after one weak episode; change one, measure.

## Gotchas

- **Restitution pairs combine differently per engine.** A ball at 0.9 on a
  wall at 0.9 is not always a 0.9 bounce. Measure actual rebound height in
  a proof drop and record the pair result in the bible.
- **Sleeping bodies lie.** Dominoes and dice that start asleep can wake
  late or never. Proof-test propagation and settle detection at final
  scale, not in a tiny test scene.
- **Gap width is relative, not absolute.** 1.5x hero diameter is the
  language. Changing hero size without changing gaps silently changes
  difficulty and breaks series comparability.
- **Counter events need crossing logic.** Contact-based counting double
  counts jitter; crossing-based counting with debounce tells the truth.
- **The duplicate seam frame is invisible in a single play** and obvious
  on replay, which is exactly where this format lives. Frame count is a
  quality metric; check it with `ffprobe`, not by eye.
- **Dark arenas band on upload.** What looks clean in ProRes can stripe
  after platform compression. Fine grain, CRF discipline, and BT.709
  tags are cheaper than a re-upload.
- **Phone speakers delete low plinks.** Test on a real phone at half
  volume in a noisy room. Harmonic content saves intelligibility; raw
  volume only saves distortion.
- **Colour names in captions must match rendered colour.** Colour
  management can turn teal toward blue and violet toward pink. Sample
  the render before writing "teal wins" anywhere.
- **A great seed in 2D may die in 3D.** Friction, angular effects, and
  collision margins differ. Treat 2D as tuning evidence, then re-prove
  in the render engine before committing to cover and caption.
- **Near-misses can look rigged if they repeat identically.** Vary gap
  angle, approach speed, and stall length across episodes; keep a
  near-miss log so the series does not develop a tell.
- **Platform UI moves.** Safe areas in this skill are conservative for a
  reason. Recheck counter and caption against current app overlays
  quarterly; move the bible once, deliberately, if UI encroaches.
- **Voice variants age faster than silent loops.** A hook voice that
  feels current now can date an evergreen asset. Keep silent master as
  the archival version of record.

## Copyright-Safe, Original-Only Policy

- All arenas, tracks, rings, funnels, dice, dominoes, and colourways are
  original geometry built for this series. Inspiration at format level
  ("a ball escaping rings") is fine; copying a specific creator's arena
  proportions, gap sequence, counter placement, typography, colour order,
  caption, or plink ladder is not.
- All audio is synthesized from recipes in this skill or recorded from
  original objects with rights notes. No commercial music, no trending
  audio, no samples from other videos, games, or sample packs whose
  licence does not clearly permit this use.
- Fonts are open-licence or properly licensed for commercial video and
  cover use; licence files live with the series bible.
- AI plates, if used, are static backgrounds only, checked for hidden
  text, marks, and resemblance to known art, and never presented as
  simulation. Hero motion is always solver output.
- No logos, team marks, movie props, game levels, character likenesses,
  or brand dice/domino designs. Numbers, colours, shapes, and original
  geometry carry the show.
- Voice, if used, follows the ElevenLabs section: licensed voice, no
  unconsented cloning, disclosure where platforms require it, credential
  kept in `ELEVENLABS_API_KEY` environment variable only.
- Honesty is part of rights safety: do not claim live, fair, or record
  status without log evidence, and do not present tuned entertainment as
  a scientific result. The format is a game with real physics, and that
  is enough.

## Final Pre-Publish Checklist

- [ ] Frame one hooks as a still at 25% size, muted.
- [ ] Simulation real, baked, seed and parameters logged.
- [ ] Counter truthful, tabular, locked position, numbers match caption.
- [ ] Outcome at 70-90%, 1-3 near-misses, stall silence designed.
- [ ] Plinks synthesized, ladder pitch by progress, aligned within 1 frame.
- [ ] Loudness -14 LUFS +/- 1, true peak at or below -1.0 dBTP.
- [ ] Loop verified: 3x repeat clean, first/last frame diff within tolerance.
- [ ] Render 1080x1920, 30 fps, BT.709 tagged, frame count confirmed.
- [ ] Cover from a real frame, sells question, readable at grid size.
- [ ] SEO kit honest, language-light, India plus USA ready.
- [ ] Voice skipped, or ElevenLabs variant licensed, logged, key never exposed.
- [ ] Episode folder archived complete; one variable noted for next episode.

Build the system once. Tune seeds honestly. Let the counter tell the truth,
let the plinks climb the ladder, and let the final frame hand the viewer
back to the first without a seam. That is the whole show — and it replays.
