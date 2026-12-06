# Dog vs Human: handoff

The state of the game as of 6 December 2026, so work can continue somewhere else.

## The idea

A 3D game set in a house. One player is the **human**, who hides treats and tries to keep them away from the dog. The other player is the **dog**, who sniffs them out.

- The main mode is **ghost mode**. The human hides treats whenever they like, leaving a smell trail behind, and then leaves. Later, someone plays the dog against that saved hide, and the hider can watch a replay afterwards.
- It's aimed at families. A parent hides at night and the kid sniffs in the morning, or they pass the phone between them.

## Where things are

| What | Where |
|---|---|
| The game (ghost mode) | `dog-vs-human/index.html` (one file, Three.js from the jsDelivr CDN) |
| The older live version for two phones | `dog-vs-human/classic.html` |
| The playable page | https://claude.ai/artifact/H5hh1DGCfRjD1KJGmRvK3N (claude.ai artifact, slug `823a4502-8211-455c-ab5c-27096a48ca99`) |
| Repository and branch | `kevhenry/personal`, branch `claude/brave-bohr-61pj5l` |

The artifact declares the `db`, `user` (with the `profile` scope) and `room` capabilities. Hides and plays are saved in the artifact's database. Anyone the page is shared with as a **Contributor** or higher can save, and the owner can play on their own phone and pass it around.

## What works now (ghost mode, first version)

### The human (hiding)
- **View:** first person at eye height 1.55 m.
- **Placing a treat:** the human looks at a spot (a ray from the centre dot lands on the floor or the top of something) and taps **Hide treat here**.
- **Reachability:** a treat may only go where the dog can reach. The check walks up from the floor across surfaces that are no more than the jump height (0.62 m) higher and no more than 0.55 m apart. The human can push chairs, which changes what is reachable.
- **Covers:** a blanket, pillow, laundry basket and box. A treat can be hidden under one, and covers can be carried and put down. An empty cover makes a decoy. A blanket or pillow shows a lump when a treat is under it.
- **Smell left behind:**
  - a step every 0.5 m walked
  - a touch for every action (hide, pick up, put down, fake hide)
  - smells weaken with age, so the latest ones are the strongest
- **Fake hide:** leaves a touch with no treat.
- **Leave the house:** saves the hide and shows a map of what the dog will smell.

### The dog (sniffing)
- **View:** first person at eye height 0.42 m, field of view 80.
- **Time:** 1:30 to find 5 treats.
- **Sniff:** lasts 4 s, then a 6.5 s cooldown, and slows the dog to 60% speed. It shows:
  - the human's steps in lime green, faded by age and distance
  - touches as glowing puffs with a light column
  - wisps from real treats within 3.6 m, even under covers
- **Jump:** reaches 0.62 m. The dog can push chairs.
- **Pull (Woof):** knocks a cover off.
- **Eating:** walk into a treat that isn't covered.
- **Reveal:** a top-down map replays the dog's path, the treats found and missed, and the human's trail and touches.

### Other
- **Hide list:** a computer-made "Surprise hide" (a random walk route with 1 or 2 fakes), plus saved hides with who made each one, the number of plays, the best score, **Watch plays** and **Delete** for your own.
- **Controls:**
  - **Phone:** the joystick on the left half walks (stick up goes forward, sideways turns); dragging on the right half looks around.
  - **Keyboard:** WASD or the arrow keys, Space, E, C, F and Q.
- **Sound:** synthesized effects, plus vibration where the phone supports it.

### Data saved
Arrays are kept flat for safety.
- **`hides/{id}`:** `{v:2, by, at, dur, treats[x,y,z…], covers[x,y,z…], chairs[x,z…], trail[x,z,age…], marks[x,y,z,age…]}`
- **`runs/{id}`:** `{hide, by, at, found, time, path[x,z… every 0.5 s], eats[treatIndex,time…], pulls[time…]}`

## Decisions made with the user
- Ghost mode comes first. **Swap hides is a must-have for later**: both players hide at the same time in their own copy of the house, then each plays the dog in the other's house at once, and the most treats fastest wins.
- First person for both sides.
- Hiding works on any spot the dog can reach plus movable covers, not a fixed list of spots.
- The house only for now, with no backyard. The classic version still has the yard.
- Earlier game ideas in this repo (Sky Splash, Pebble Pals, Pebble Pals Waddle) are on hold. Waddle "did not go the way I was thinking" and is kept for reference.

## Next, in the agreed order
1. **Traps the human sets while hiding.** These give the absent owner some agency: a squeaky duck that goes off when the dog passes, a door that swings shut after a set time, a stinky sock that smells like a treat.
2. **Hearing and sneaking.** This matters for swap hides and the live mode: the dog hears footsteps from their direction, so walking slowly is quiet.
3. **The stinky-sock decoy.** If the dog eats it: "Yuck!" and a slowdown.
4. **Swap hides** (must-have).
5. Later ideas:
   - mess meter
   - puppy eyes (the human must look away)
   - treat types (a big bone worth 3, kibble worth 1)
   - the live hide (the dog watches through the glass door)
   - several dogs against one human
   - more houses or layouts
   - built-in puzzle hides

## Known risks and open questions
- **Not tried on a real phone.** It was tested headless (Playwright with SwiftShader) only, so performance, the feel of the controls and motion sickness need a real-device check.
- **Readability of smell** is the core design problem and needs tuning by playtest: step and touch strength (`stepStr`, `markStr`), sniff timing, and the wisp radius.
- **Is 1:30 the right length**, and are computer hides too easy or too hard? Treats left in the open are visible from far away.
- **Shared play needs accounts.** It works only for people the artifact is shared with (Contributor or higher to save). Passing the phone is the fallback.
- **Orphaned plays:** deleting a hide leaves its plays in `runs`.
- **Not a native iOS game.** This is a web prototype to find out whether it's fun. A real App Store game would be rebuilt in an engine, using this as the tested design.

## Similar games (from research)
No game found does "the human hides treats and the dog finds them by smell".

- **Hide or Seek: Container Island:** a cat hides and a dog seeks.
- **Hyde's Haunt & Seek:** the seeker is locked away while the others hide an object.
- **Hide N Seek Adventure:** reviewed poorly; the reviewer found seeking more fun than hiding. That's a warning to keep the hider's side fun, which is why there are replays and traps.

## Testing approach used
- **Setup:** headless Chromium via Playwright with `--use-gl=swiftshader --enable-webgl --ignore-gpu-blocklist`.
- **Offline workarounds:** the Three.js CDN is routed to a local `npm pack three@0.180.0`, and Google Fonts to an empty response.
- **Test hook:** the page exposes `window.__dvh`:
  - `dbg.sub` runs extra steps per frame
  - `dbg.mv` forces a movement vector
  - also `P`, `H`, `Gm`, `ctx`, `startHide`, `startDog`, `makePractice`, `doTreat`, `doCover`, `doFake`, `doSniff`, `doWoof`, `leaveHouse` and `spotInfo`
- **Saving:** tested with an in-memory stand-in for `window.claude.use('db'|'user')`.
