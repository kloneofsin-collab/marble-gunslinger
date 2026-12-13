# HYPERSPHERE: Pinball Siege

A mobile-first 3D action game in a single HTML file (Three.js). It's Marble Madness mixed with a shooter, crossed with a pinball machine, starring the same chrome-and-blue transforming marble robot: roll as a marble, then unfold into a six-legged gun-walker.

**Play:** https://kloneofsin-collab.github.io/marble-gunslinger/

## Latest update: 6 levels
The game now has **six full-length levels** (about 884 m each) with a **Level Select** on the title screen (tap a level to load it; you can also open `?level=N` directly). Every level has its own enemy types, its own boss, more jump pads and more flashing pop bumpers. Level 2 is a giant pinball machine. Best scores and cleared levels are saved on your device.

| # | Level | Enemies (count) | Bumpers | Flippers | Jump pads / boost strips | Boss |
|---|---|---|---|---|---|---|
| 1 | **Neon City Siege** | Drones (44), Turrets (23) = 67 | 42 | 6 | 2 / 0 | OVERSEER-9 |
| 2 | **Mega Pinball Table** | Rammer Spheres (25), Mag-Pulse Drones (26), Spinner Turrets (24) = 75 | 51 | 12 | 5 / 0 | TILT-CORE OVERLORD |
| 3 | **Skyway Jump Grid** | Shield Walkers (44), Laser Snipers (23) = 67 | 32 | 6 | 7 / 2 | SKY-CARRIER |
| 4 | **Foundry Reactor** | Saw Rollers (46), Mortar Crabs (22) = 68 | 36 | 6 | 6 / 0 | FOUNDRY JUGGERNAUT |
| 5 | **Cryo Spire** | Cryo Drones (51), Twin-Rail Turrets (22) = 73 | 33 | 6 | 6 / 3 | CRYO LEVIATHAN |
| 6 | **Orbital Citadel** | Heavy Siege Mechs (39), Blink Strikers (36) = 75 | 46 | 9 | 7 / 0 | CITADEL OVERLORD |

- **Level 2, Mega Pinball Table:** built like a real machine, with 51 pop bumpers, 12 flippers, 10 slingshots, 6 drop-target banks and 8 spinners. The boss spawns rammer balls.
- **Boss tricks:** SKY-CARRIER fires a tracking laser, FOUNDRY JUGGERNAUT lobs mortar volleys, CRYO LEVIATHAN sends out frost-orb rings, and CITADEL OVERLORD teleports and fires a ring of bolts.
- **Earlier updates (still in):** softer neon, flashing pop bumpers (light burst, shock ring and scale pop), full-screen landscape with a rotate prompt and a fullscreen button, and drones that steer around scenery.

### Tests
`tests/levels.mjs` (Playwright) checks the Level Select, loads all 6 levels with zero console errors, checks length, enemy counts and unique enemy types, bumper flash, no NaN or solid-clipping enemies, and Pixel 7 landscape and portrait behaviour.

## The city
The skyline is made of concrete-grey buildings with shiny, reflective glass windows. Buildings, cars, crates and walls are solid. Shooting, blasting or boost-ramming them breaks them apart: towers crumble one floor at a time, throwing off concrete chunks and glass shards.

## Edges and the sub-level
- **No background buildings:** the decorative skyline is gone, so the view is open sky, stars and the table itself.
- **Guardrails:** glowing pinball-style guardrails line nearly every free edge of the table, so it's hard to fall off.
- **Open drop-offs:** only a few places are left unguarded: the kicker gap, the moving-platform pits and an open beam edge.
- **Playable lower sub-level:** falling through an open drop-off doesn't cost a life or your checkpoint. You land on a lower deck under the table with its own bumpers and drones. Follow the glowing chevron ramps to climb back up and rejoin the upper track.

## Pinball mechanics
- **Plunger launch:** start in the plunger lane. Hold PULL (touch) or Space/Shift (desktop) to draw the plunger, then release to launch. Full power through the spinner is a **SKILL SHOT**.
- **Pop bumpers** kick the marble around, **slingshots** snap it back, and **spinners** rack up points.
- **Rollover lanes:** light all 3 lanes to raise the score **MULTIPLIER**.
- **Drop-target banks:** knock them down for multipliers and **JACKPOT MULTIBALL**.
- **Flippers:** step on a glowing FLIPPER pad and FLIP to fly over gaps, or smash straight through towers like a **WRECKING BALL**.
- **Combos:** chain hits for combo multipliers.
- **Overdrive:** fill the OVERDRIVE meter for **MULTIBALL**, which releases 3 energy pinballs that ricochet and score on their own.
- Pinball scoring pop-ups (BUMPER, ROLLOVER, DRONE x5, JACKPOT) and a score/multiplier counter.

## Two forms
- **Marble:** fast and armored (takes half damage). Boost off ramps, smash the Speed Gate and ram anything.
- **Robot:** six legs, twin pulse gatlings and a shoulder blaster. You aim yourself with a crosshair that turns red over enemies, and can shoot drones, turrets and the city itself.

## The run (Level 1)
1. **Skyway Run:** plunger start, bumpers, lanes, drop targets and flippers over the gaps.
2. **Neon District:** the grey glass city you can destroy. Flippers launch you through towers. Destroy the 2 power cores to drop the city gate.
3. **Maglev Gauntlet:** turret islands, a speed gate that only a boosting marble can smash, and a barrier wall.
4. **Core Arena:** the boss OVERSEER-9. When its shield is up, boost-ram it as a marble, then aim and fire as the robot. Jump its shockwaves.

Checkpoints are placed along the way.

## Controls
**Desktop**
- **Start:** hold Space or Shift to draw the plunger, release to launch.
- **WASD / arrows:** move.
- **Mouse:** aim and camera. Click to lock the mouse, Esc to release.
- **Left click or J (hold):** fire where the crosshair points, in robot mode.
- **Shift (or click as marble):** boost.
- **F or right-click:** transform between marble and robot.
- **K or middle-click:** shoulder blaster.
- **Space:** jump, or FLIP on a flipper pad.
- **Q/E:** turn the camera.
- **P:** pause.

**Touch (Android/iOS)**
- **Start:** hold PULL to draw the plunger, release to launch.
- **Left thumb:** joystick to move.
- **Right side:** drag to turn the camera or aim.
- **FIRE (robot):** hold to shoot where the crosshair points, and slide your thumb to aim while firing. As a marble, the same big button is BOOST.
- **TRANSFORM:** switch between marble and robot.
- **BLAST:** shoulder cannon, in robot mode.
- **JUMP / FLIP:** hop, or fire a flipper when you're on a flipper pad.

## Screenshots
| | |
|---|---|
| ![level select](level-select.png) | ![level 2 mega pinball table](level2-pinball.png) |
| ![level 3 skyway jump grid](level3-skyway.png) | ![mobile Pixel 7 landscape, level 2](mobile-v6.png) |
| ![title](title.png) | ![pinball skyway](pinball-skyway.png) |
| ![flipper](flipper.png) | ![wrecking ball](wrecking-ball.png) |
| ![multiball](multiball.png) | ![marble](marble-mode.png) |
| ![city](city-destruction.png) | ![sub-level](under-layer.png) |
| ![robot](robot-aiming.png) | ![boss](boss-fight.png) |
| ![win](win.png) | |
| ![bumper flash](bumper-flash.png) | ![rotate prompt](rotate-prompt.png) |
| ![mobile landscape](mobile.png) | ![mobile portrait](mobile-portrait.png) |
