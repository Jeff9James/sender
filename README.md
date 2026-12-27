# SENDER

**One run, one line, no second takes.** A big-mountain freeride descent you play with your thumbs: pick a line down a red-rock ridge, commit to it, and get scored on difficulty, air, tricks and control. Crashing does not end the run — it costs you time and control points, and you get back on.

Play: **https://jeff9james.github.io/sender/**

## What it is

A single self-contained `index.html`. No build step, no libraries, no CDN, no network calls at runtime. Canvas 2D, hand-written physics, works offline, saves your best scores to `localStorage` under `sender.v1`. Add it to your home screen and it runs full screen.

## Controls

Thumb first. Everything is a big button at the bottom of the screen.

| Button | What it does |
| --- | --- |
| **LEAN BACK** | Rotate the bike nose-up. In the air this is how you flip. On the ground it is a wheelie and a brake for the front. |
| **NOSE DOWN** | Rotate the bike nose-down. Land level with the slope or you are off. |
| **PEDAL** | Drive the rear wheel. You need speed for the gaps — the HUD warns you when you are short. |
| **BRAKE** | Kill speed. Useful before a drop, fatal before a canyon gap. |

Keyboard, for testing on a desktop: `A`/`←` nose down, `D`/`→` lean back, `W`/`↑` pedal, `S`/`↓` brake, `R` restart, `M` mute.

## The three lines

1. **THE RIDGE** — the flow line. Ridge traverse, a 10 m drop, one canyon gap.
2. **THE CHUTE** — straight down the fall line. Steeper, faster, two big drops.
3. **THE CANYON** — the scoring line. Two canyon gaps and no room for a mistake.

## Scoring

Scored on four things, the way a big-mountain freeride run is judged:

- **Difficulty** — a multiplier per line (1.00 / 1.16 / 1.38).
- **Air** — airtime squared plus peak height off the deck.
- **Tricks** — rotation in the air, counted only if you land it.
- **Control** — starts at 1000, minus 240 a crash, minus 55 a sketchy landing.

Grades: D Rookie, C Weekend Sender, B Local Hero, A Podium, S Send It.

## How it works

- **Terrain** is a heightfield built per line from a small list of features (chute, drop, gap, rock garden). Cliff faces are excluded from collision, so a lip actually launches you.
- **The bike** is two wheel masses joined by a rigid wheelbase with suspension in compression. Contacts push the wheels out along the surface normal and project velocity onto the tangent, which is what makes a concave kicker throw you upward. Relative spin is damped when the wheels are down and capped in the air.
- **A gap** is sized from the speed it should ask for: `reachAt(v, launch, depth)` gives the horizontal reach of a projectile from the lip, and the landing ramp starts at 86% of it. The HUD's "HOLD SPEED" warning compares your current speed against that number.
- **A crash** hands the rider and the bike to a small verlet ragdoll, slows time to a third, and respawns you past the feature with a 2.2 s penalty.
- **Rendering** is all procedural: parallax buttes, sedimentary strata, a rock-grain pattern, erosion gullies, course flags and dust.

Everything lives in `index.html` between the `<script>` tags — about 1,800 lines, no dependencies.

## Notes

- Tested in headless Chrome at 390 × 844 with touch events; a scripted rider completes all three lines without crashing, which is the floor, not the ceiling.
- Rendering is capped at 1.75× device pixel ratio and a fixed 120 Hz physics step with an accumulator, so a slow phone drops frames instead of changing the handling.
- Inspired by big-mountain freeride runs in the Utah desert. Not affiliated with, endorsed by, or containing any footage from any event or brand.

## Licence

MIT. See `LICENSE`.
