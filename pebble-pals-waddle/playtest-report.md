# Pebble Pals: Waddle — 20-tester playtest report

**Version tested:** "Drifting ice" (one penguin, auto-collect, auto-throw).
**Testers:** 20 AI agents, each with one focus.
**Volume:** roughly 30,000 simulated matches, plus about 300 screenshots of the real page on 6 phone sizes in light and dark mode.

## Headline

The core loop works. Two players on one phone get fair, close matches: in a third of them the loser is only 1–2 pebbles short. The game also never crashed in 1.4 million fuzzed steps.

Six things stand in the way of it being a good kids' game:

1. **The CPU never steals.** In over 4,000 matches it decided to steal more than 1,000 times and arrived 0 times. It re-plans every 0.35–1 s, which is shorter than the walk to your nest.
2. **Easy is too hard for 5–6 year olds.** Simulated 5-year-olds win 11% and 6-year-olds 37%.
3. **One trick wins everything.** Always filling your tower before banking wins about 98% of the time.
4. **Snowballs barely matter, until a bully uses them.** Over 90% of the pebbles a hit knocks off land back with the victim. In a two-player game, though, one kid can hit the other up to 45 times in a row.
5. **On small and landscape phones, your own side falls off the screen.** In-game text is about 8–11 px on phones.
6. **Buddy is overpowered.** Taking it from the start raises the win rate from 20% to 94%.

## Read this first: problems with the tests themselves

- **Wave pebbles never spawned in the fast-forward tests.** The wave uses a real-time `setTimeout`, which never fires while matches are stepped artificially. Waves are about 14% of the pebbles collected in a normal game. The same timer is a real bug: pausing within 0.7 s of "Waves!" loses those pebbles.
- **The reference player was broken.** It walked away after banking one pebble. Fixed, it beats Easy 97% of the time, not 26%. Any result that compares against "baseline" leans toward the CPU. That applies to testers 02, 06, 07, 12 and part of 09.
  - The young-kid tester (08), the difficulty tester's kid and expert players (09) and the stacking tester (01) used their own players, so their results stand.
- **The machine was overloaded** (load average up to 211). Most testers switched to a headless Node copy of the game's own code. Live frame-rate numbers were unusable; performance was timed per draw call instead.

**Consequence:** fix both test problems, then re-run the balance numbers before tuning to exact targets.

## Bugs

| Severity | Bug | Where | Fix |
|---|---|---|---|
| High | CPU never steals: a steal goal is replaced before it arrives | `botVec` ~`index.html:302-307` | Keep steal and go-home goals until done or the CPU is hit |
| High | Double toss spread (±0.11 rad) means both balls miss a still target at 155–180 px or more | `index.html:264` | Spread ±0.045, or keep a centre ball |
| Med | The frame keeps running after a hatch. The CPU can steal on the winning frame ("You 39"), both nests can show 40, a snowball can freeze in mid-air | `update` `index.html:357` | Stop the team loop and the ball loop once `state!=='play'` |
| Med | Wave pebbles are lost if you pause or switch apps within 0.7 s | `index.html:293` | Count the wave delay down on game time |
| Med | How far knocked-off pebbles slide depends on frame rate. A standing victim gets back 21% at 30 fps, 47% at 60 fps and 66% at 120 fps | `index.html:342` | `k=Math.pow(.9,dt*60)` |
| Med | The seal can land on a still penguin and trap it (about 7% of seals). That penguin hit 0/7, the opponent 4/4 | `startEvent` | Re-roll the spawn spot or push penguins out |
| Med | Drifting ice carries pebbles under the seal, where nobody can grab them for up to 12 s. The CPU then circles that pebble for about 9 s | `index.html:353`, `bestPebble` | Skip drift near the seal; the CPU ignores pebbles under it |
| Med | In two-player mode the end screen and pause menu aren't rotated for the top player | `#endov` | Rotate them for Blue, or show a copy for each player |
| Low | Both nests reaching 40 in the same frame: whoever updates first wins (2% of duels) | `update` | Tie rule, or stop banking after a hatch |
| Low | Earmuffs block only the first ball of a double toss | `index.html:270` | Short invincibility after a block |
| Low | Difficulty can be changed while paused; the pause button does nothing during the hatch | pause UI | Hide both |
| Low | Two buddies chase the same pebble (17% of frames) | `stepBuddy` | Pass the other buddy's target |
| Low | On Easy the CPU keeps chasing pebbles with a full tower; it U-turns about 4 times a minute | `botVec` | Re-plan when the tower reaches its bank threshold |

Clean in a 400-match fuzz with checks every step: no NaN, no counts out of range, nothing out of bounds, no array growth, no audio leak. Memory is flat over 12 rematches.

## Balance

### Difficulty

Win rates over 300 matches per cell, current settings:

| Player | Easy | Normal | Hard |
|---|---|---|---|
| Casual kid | 53% | 21% | 25% |
| Expert | 97% | 94% | 91% |

Simulated young kids against the current Easy CPU:

| Kid | Win rate |
|---|---|
| Toddler | 3% |
| 5-year-old | 11% |
| 6-year-old | 37% |
| Sharp 7-year-old | 54% |

- **Hard is no harder than Normal.** It stands still to throw (`aggr .6`), and throwing hurts its own gathering. Turning CPU throws off made Hard 7 points tougher.
- **Proposed difficulty settings** (tester 09, verified over 300 matches per cell): casual kid wins 85% on Easy, 47% on Normal and 14% on Hard; the expert wins 100%, 99% and 77%.
  ```
  easy:  {react:1.1, aggr:.15, steal:.03, greed:3, aim:46, spd:.65, rate:1.8}
  normal:{react:.7,  aggr:.3,  steal:.06, greed:3, aim:24, spd:.85, rate:1.3}
  hard:  {react:.3,  aggr:.25, steal:.1,  greed:6, aim:14, spd:1.15, rate:1}
  ```
- **Easy-only catch-up** (tester 08): the CPU moves at 0.75× speed while it leads by 3 or more. With Easy speed at .60, 5–7 year olds win 40%, 72% and 84%, an average of 65%. Toddlers still win only 15%, so a separate "Tiny" mode would be needed for them.
- **Re-tune all of this after the steal fix.** Once the CPU actually steals, Hard gets stronger.

### Stacking, stealing and fighting

- **Filling to cap always wins.** Win rate climbs with every step of the bank threshold. Banking after 1 pebble wins 1–8%; banking at cap wins about 98%.
  - Hits cost about 2 net pebbles a match, because knocked-off pebbles land about 27 px away and the victim scoops 89–94% back.
  - Making a hit drop the whole tower changes nothing on its own.
  - What worked: scatter pebbles farther (speed about 200–320) with a 2–2.5 s pickup delay, and slow the carrier 5% per carried pebble. Then banking at about 4 beats filling to cap (88% vs 72% on Hard).
- **Nest camping is the one real exploit.**
  - Results: 74% vs Easy and 76% vs Normal. On Hard, 70% of matches are still undecided at 400 s, with about 260 hits each way.
  - Fixes: at most 2–3 steals per visit, no stealing while the owner guards nearby, steal interval 1.1 s → 1.6 s, the CPU defends its nest, and a time limit as a backstop.
- **Raiding beats gathering:** gather, then raid once the CPU reaches 20, wins 85%, 57% and 43% on Easy, Normal and Hard.
- **Snowballs:**
  - **Sideways movement makes you immune.** Aim doesn't lead the target, so a strafing penguin is hit 0% beyond 60 px, while a still one is hit 100%.
  - **Far throws rarely land:** standing to throw from range is worth about +2 points, which is noise. Close-range chasing wins 74% on Easy, mostly because it stops the CPU gathering.
  - **Stand-offs are rare:** both penguins are still and in range only 0–0.8% of match time.
  - **Suggested tuning:** snowball speed 320 → 380–400 and hit radius 17 → 20. That took the hit rate from 34% to 52% while gathering still won 54%. Alternatively, aim half-leads the target.
- **The bully problem (two-player mode):** one kid can be hit up to 14 times a minute, with up to 45 hits in a row. Hit protection (1 s) lasts longer than the 0.8 s reload, so attacks chain.
  - Fixes: protection grows with repeated hits, a short "panic waddle" escape, and hits on an empty tower do nothing but say "Brrr!".

### Upgrades

Win rates vs the Normal CPU. These use the broken reference player, so only the order is meaningful.

| Upgrade | Win rate | Verdict |
|---|---|---|
| Buddy (taken from the start) | 94% | Overpowered: buddies can't be hit, bank on their own and enter the CPU's half |
| Speedy waddle | 64% | Strong |
| Fish | 54% | Strong |
| Magnet | 49% | Strong |
| Tall tower | 30% | Middling. It does nothing for the CPU, which banks at 4–6 anyway |
| Double toss / Earmuffs / Sticky | 25–26% | Middling. Double toss is bugged |
| Quick flippers / Strong arm / Frost | 21–23% | Same as no upgrade (20%) |

- **Quick flippers adds 0 hits**, because 1 s protection outlasts the faster reload.
- **Sneaky beak** matters only for nest campers (64% → 84%).
- **CPU picks swing results:** without its picks the player's win rate goes from 20% to 33%.

### Pacing

- **Matches are about 1 minute:** 61–75 s of play, 80–86 s on the clock.
- **CPU matches are decided early:** whoever leads at 20 wins 80–87%.
- **Cheer doesn't work:** from 8 behind you win about 7% with or without it, even at +30% speed. It also flickers on and off.
- **Too many level-up pauses:** about 6 card screens a match, about 7 s apart.
- **Recommendations:**
  - **Match length:** GOAL 60 with milestones 15/30/45 gives about 110–120 s on the clock. GOAL 70 gives about 2 minutes plus.
  - **Cheer:** make it about more than speed (more carry cap, or less lost when hit). Switch it on at 6 behind and off at 3 behind.
  - **Level-up pauses:** 5 s card timer, and open both players' cards together.
- **Keep the pebble spawn rate.** Supply is not the bottleneck: walking is. A slower spawn left the beach empty 22% of the time.

### Map and events

- **Ice is decoration.**
  - Seeking ice won 17% vs 22% for ignoring it, which is within noise. Crossing a whole floe saves at most 0.45 s.
  - Fixes: speed multiplier 1.5 → 1.8–2.0, longer floes on the natural lanes, and keep twin floes from overlapping (35% of the time now).
- **Mirrored spawns are fair:** nearest-pebble distance is 104.9 vs 104.5 px. But 96% of pickups come from your own half, so players rarely race for the same pebble.
- **Events:** about 2.5 per match, 57% of them waves.
  - Melt is mostly flavour.
  - Waves may favour the CPU (38% win with events off vs 14% on). The samples were small, so re-test once waves work in the harness.

## Kids, readability and accessibility

- **Text is too small:**
  - Upgrade-card text is about 8.4 px on an iPhone SE and about 9–11 px on a 390-wide phone.
  - Target: nothing under about 12 CSS px.
  - Fix: scale canvas fonts with the stage size, or draw cards in HTML.
- **The stage doesn't fit:**
  - On SE-size phones the player's own score bar is cut off.
  - On a landscape phone (844×390) your penguin, nest and score are off-screen.
  - Cause: the `max(280px, …)` floor in `.stage` (`index.html:24`).
  - Fix: fit to `100svh` and add a "turn your phone" card in landscape.
- **Which penguin is me?** The bigger penguin sitting on the nest reads as the player. Make it smaller and add a "You" marker.
- **Kids can't read the cards.** Add a picture icon to each card and drop % and seconds ("Throw faster!", "Run faster!"). Show a ghost-finger drag during the countdown.
- **The hatch is hidden** behind your penguin and then the end card. Make it a 3 s zoom with a big chick.
- **Dark mode:**
  - Penguin backs (contrast 1.13) and pebbles on ice (1.23) nearly vanish.
  - The header and frame stay bright white.
  - Fix: a light rim on penguins and a lighter outline on pebbles.
- **Light mode contrast fails:** menu buttons 3.9, "Real penguin fact" heading 1.84, "Carrying" label 3.38. Suggested: buttons #1f66d6 and #d42a3a, heading #b35c00.
- **Reduced motion:** shake is off, but the 5 Hz hit blink and the wobbles still run.
- **Colour blindness:** fine. Red vs blue and gold vs grey stay distinguishable.
- **Facts:** the Emperor huddle fact is the wrong species for this Adélie game, and the edge-nest fact couldn't be verified. Fix the first and soften or drop the second.
- **Tone:** gentle. Suggested: "So close! Blue's egg hatched first." for losses, and squint eyes instead of X-eyes when stunned.
- **Events need to read better.** Waves don't look like waves, the storm is faint in light mode, and the event banner covers the seal.

## Controls

- **The stick is sized in game units, so it is tiny on phones.** On an iPhone 13 the dead zone is 4.3 px, full speed 27 px and the follow distance 33 px.
  - A still finger trembling 5 px moves the penguin in 33% of frames, and moving blocks throws.
  - Fix, in CSS px: dead zone 10, full speed 40, follow 56.
- **Holding still with the thumb down never throws.** Only lifting the finger does. Optionally re-centre the stick after about 250 ms of stillness.
- **Upgrade cards are picked on touch-down, under the thumb**, and cover 21% of the player's half. A reflex touch picked a card by accident.
  - Fix: pick on release only, ignore touches for the first 0.35 s, and move the cards up.
- **Lifting the first finger while a second is down stops the penguin.** Fix: hand control to the second finger.
- **Two-player touches work:** two simultaneous fingers each drive their own penguin, and card taps work in both halves.
- **Keyboard:** add Esc/P to pause and show 1/2/3 on the cards. In two-player mode, limit haptics to hits and level-ups.

## Performance

- **Game logic is cheap:** about 0.05 ms a frame. Nearly all the cost is painting.
- **Frame cost:** 5–8 ms unthrottled, 24–48 ms at 6× CPU throttle (worst case about 20 fps).

| Cost | Now | Fix | After |
|---|---|---|---|
| Full-screen ground gradient | 11.5 ms | Cache it in an offscreen canvas | 1.96 ms |
| Sea gradient | ~5 ms | Solid fill or cached image | — |
| 500 round particles | 6.7 ms | Squares or pre-drawn dots | 0.36 ms |
| Pebbles and towers | ~15 ms worst case | Pre-render sprites | about 3–5× cheaper (estimated) |

- **Below 30 fps the game runs in slow motion** because of the dt cap of 0.033. Fix: allow up to about 0.05 s, or run 2–3 fixed steps per frame.
- **Menus, pause and the end screen redraw at full rate.** Throttle them to save battery.
- **The 2× resolution cap is right.** 3× iPhones would cost 2.25× the pixels for no visible gain.

## What already works

- Two players get fair, close matches, and the mirrored map is fair.
- Flipped HUD, cards and banners face the top player correctly.
- No crashes, leaks or invalid state in heavy fuzzing.
- The pebble supply is about right.
- The tone is gentle and the colours are colour-blind safe.
- Auto-gather and auto-throw make it playable for non-readers.
- Dodging, hiding behind the seal and hugging the edges are harmless, not exploits.

## Fix plan

1. **Fix the tests:** waves on game time (also fixes the pause bug), and a working reference player. Re-run baselines.
2. **Bugs:** CPU commits to steals and trips home, stop the frame after a hatch, Double toss spread, frame-rate-independent scatter, safe seal spawn, no drift under the seal, rotated two-player end screen and pause, tie rule.
3. **Balance:**
   1. New difficulty settings plus the Easy catch-up.
   2. Anti-camping steal rules.
   3. Hits matter: farther scatter, some pebbles toward the thrower, a carry slowdown.
   4. Anti-bully protection.
   5. Snowball speed and hit radius.
   6. Nerf Buddy; fix Earmuffs; rework Quick flippers, Strong arm and Frost.
   7. Match length, plus a Cheer that works.
   8. Faster ice.
4. **Kids and visuals:**
   1. Stage fits every screen.
   2. Minimum text size.
   3. "You" marker.
   4. Card icons.
   5. Hatch moment.
   6. Dark mode.
   7. Reduced motion.
   8. Facts.
   9. Event readability.
5. **Controls:**
   1. Stick in CSS px.
   2. Cards pick on release.
   3. Second-finger handoff.
   4. Pause key.
6. **Performance:**
   1. Cached ground.
   2. Sprite pebbles and particles.
   3. Frame pacing.
   4. Idle throttling.
7. **Check:** re-run the testers' strategies against the targets, check screens at 3 sizes, then publish.

### Decisions needed

1. **Match length:** about 1 minute (as now), or about 2 minutes (GOAL 60)?
2. **Easy target:** 5–7 year olds win about two-thirds of the time (recommended), or most of the time? Add a "Tiny" mode for toddlers?
3. **Stealing:** a main strategy kept in check, or a sneaky side option?

## Testers

| # | Focus | # | Focus |
|---|---|---|---|
| 01 | Stacking (bank threshold) | 11 | Two-player duel |
| 02 | Is throwing worth it | 12 | Pacing and comebacks |
| 03 | Aggressive hunter | 13 | Nature events |
| 04 | Nest thief | 14 | State bug hunt |
| 05 | Drifting ice | 15 | Exploits |
| 06 | Pebble economy | 16 | Touch controls |
| 07 | Upgrade ranking | 17 | Visual layout |
| 08 | Young kids vs Easy | 18 | Performance |
| 09 | Difficulty ladder | 19 | Kid-fit and accessibility |
| 10 | CPU behaviour | 20 | Snowball tuning |
