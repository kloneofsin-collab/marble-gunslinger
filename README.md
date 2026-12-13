# HYPERSPHERE: Pinball Siege

A mobile-first 3D action game in a single HTML file (Three.js). It's Marble Madness mixed with a shooter, crossed with a pinball machine, starring the same chrome-and-blue transforming marble robot: roll as a marble, then unfold into a six-legged gun-walker.

**Play:** https://kloneofsin-collab.github.io/marble-gunslinger/

## Latest update
- **Softer neon:** bloom and the glowing neon colours are toned down (bloom strength .55 -> .3, exposure 1.1 -> 1.0) so the city is easier on the eyes.
- **Bumper flash:** every pop bumper hit flashes bright, with a burst of light, an expanding shock ring and a little scale pop, then fades back.
- **Full-screen landscape:** the game fills the screen edge to edge. A fullscreen button sits next to pause, and tapping it goes fullscreen and locks landscape where the browser allows. Held upright, a phone shows a "Rotate for fullscreen landscape" prompt with a Continue anyway option.
- **More enemies:** 67 enemies (44 drones, 23 turrets), up from 32 (21 drones, 11 turrets), spread across the skyway, city, gauntlet and sub-level.
- **Drone glitch fixes:** drones now steer around buildings, rails and props, slide along surfaces and get pushed back out if they end up inside something. Their movement and turning are smoothed and guarded against invalid positions. Two city turrets were moved so they no longer sit inside the scenery.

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

## The run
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
| ![title](title.png) | ![pinball skyway](pinball-skyway.png) |
| ![flipper](flipper.png) | ![wrecking ball](wrecking-ball.png) |
| ![multiball](multiball.png) | ![marble](marble-mode.png) |
| ![city](city-destruction.png) | ![sub-level](under-layer.png) |
| ![robot](robot-aiming.png) | ![boss](boss-fight.png) |
| ![win](win.png) | |
| ![bumper flash](bumper-flash.png) | ![rotate prompt](rotate-prompt.png) |
| ![mobile landscape](mobile.png) | ![mobile portrait](mobile-portrait.png) |
