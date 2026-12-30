# money.blood

money.blood is an over-the-shoulder low-poly third-person shooter written in [Blood](https://github.com/anomalyco/blood) and compiled to WebAssembly.

## Play

Open `play.html` in a current Chrome, Edge, Firefox or Safari with WebGL2. Choose **Shooting Range**, **PvE Arena**, or **Heist** on the start screen, then click to play. Nothing to install.

The world is rendered in **HDR at a deliberately low internal resolution** and scaled up with chunky nearest-neighbour pixels, while the HUD stays sharp at native resolution. Rendering includes a sun shadow map, procedural material detail, local lights, fog, bloom, ACES tonemapping, a lens finish (distortion, edge chromatic fringing, vignette and grain) and mode-specific colour grading. Characters, weapons and the world use faceted low-poly models: shaped bodies and backpacks, readable low-poly weapons, helmeted bots with emissive visors, bevelled cover, low-poly vehicles, window joinery, hanging light fixtures and painted ground markings. Add `?res=low` or `?res=high` to change the world pixel size. WebGL1 is no longer supported.

The start/pause overlay shows the controls and the three mode buttons. After a game has started, clicking the overlay background resumes without resetting; Esc pauses and shows the overlay again. Add `?mode=pve` or `?mode=heist` to start in that mode, or `?demo` to skip the overlay and run without pointer lock (for example `?mode=heist&demo`).

| Input | Action |
|---|---|
| WASD | Move |
| Shift | Sprint |
| Space | Jump, scramble a ledge, or bail off a climb/ladder |
| C | Crouch (toggle) |
| V or middle mouse | Swap shoulder |
| Right mouse (or Q to toggle) | Aim |
| Left mouse | Fire |
| 1 / 2 / 3 | Rifle / pistol / shotgun |
| Mouse wheel | Next / previous weapon |
| R | Reload |
| Esc | Pause |

Three weapons: the automatic rifle (30 rounds) and semi-automatic pistol (12 rounds) deal 3 damage per shot; the pump shotgun (8 shells) fires 8 pellets of 1 damage each. Boards have 6 hp and orbs 3 hp; a board is 100 points (+50 for a bullseye) and an orb 150.

C toggles crouch: lower, slower and steadier (sprinting or jumping stands you up when there is room). V or the middle mouse button swaps the camera to the other shoulder. Aiming shoulders the gun toward the camera and raises it to eye level; low cover within reach is braced over its lip automatically. Hip fire stays lower, so low cover can still block it. A red X marks nearby cover blocking the gun.

Low ledges (up to about 0.9 m) are jumped as before. Facing a taller one up to 2.6 m and pressing Space scrambles over it; press Space again before you are over the lip to hop back off. The scramble can also be triggered in midair by pressing Space again near the ledge. Walk into a ladder to grab it: W climbs and S descends (or steps off at the bottom), and Space hops off. The gun is stowed while climbing and takes a moment to come back out.

The right side of the arena has a test course: low steps, scramble blocks of 1.25 m and 2.5 m, and two ladder towers (4.5 m and 7 m).

## PvE Arena

Pick **PvE Arena** on the start screen to fight three respawning bots in the same arena; one carries the rifle, one the pistol and one the shotgun (each uses that weapon's magazine, fire rate and reload). Range targets are hidden and each bot is colour-coded by weapon.

Every fighter, including you, has **12 health**. A projectile (bullet or individual shotgun pellet) deals damage by the zone it hits:

| Zone | Damage | Hits to kill from full health |
|---|---|---|
| Head | 12 | 1 headshot |
| Body | 3 | 4 body shots |
| Limb | 2 | 6 limb shots |

Combinations add up (for example 2 body + 2 limb = 10, still alive; 2 body + 3 limb = 12, dead). Shotgun pellets count individually, so a close blast can land several hits and a single head pellet is lethal. The same rules apply to you and to the bots.

- **Stagger and stun:** a non-lethal bot hit stuns it for 0.4 s (it stops moving and firing and leans/staggers), so two body shots set up a headshot. A player hit stuns you for 0.3 s, slows movement to 25% and throws your aim randomly (yaw/pitch kick); you can still fire while re-aiming. Multiple pellets in one blast each deal damage, but the aim throw happens once.
- **Deaths and respawns:** a bot that reaches 0 health falls, disappears and respawns after 3 s at the spawn point farthest from you. If you die, you are downed for 2 s with a respawn progress bar, then respawn at the start with full health, full magazines and 1 s of invulnerability.
- **HUD:** bottom-left 12 health pips, top-left kills/deaths counters, health bars above damaged bots, a red hurt vignette on damage/low health, and a dark overlay with a respawn bar while downed. Hit markers are coloured by zone: gold/large for head, white for body, blue for limb.

Bots approach to their weapon's preferred range, strafe, avoid obstacles, fire in bursts/at their cadence and reload when empty. Ladders and climbing remain player-only.

## Heist

Pick **Heist** on the start screen, or open `play.html?mode=heist`. You start in the south-west corner of a `60 × 60 m` site with a `22 × 16 m` two-storey house, four climbable sheds, a climbable box truck, yard cover and a getaway van.

- **The loop:** infiltrate the house, get to the **vault on the second floor** (north-west room), stand in the vault to fill **three bags of money**, then reach the van at the south-east corner. Filling takes `3 × 0.8 s = 2.4 s`; stepping out of the vault pauses the bags, but not the alarm or the clock.
- **Windows:** 31 open windows (15 on the ground floor, 16 on the second floor) open sightlines and bullet paths on every side of the house. Bullets and bot vision pass through the openings; the 1.0 m sills are too high to jump or scramble through, so they are not extra entrances.
- **Ingress:** the house has seven ways in — front, back, west lounge and east dining doors on the ground floor, and ladders A (west wall, into the SW bedroom), B (north wall, straight into the vault's north hall) and C (east wall, into the main upper hall). Outside, sheds A (west), B (east), C (north-west workshop), D (north-east garage) and the box truck in the front-right yard can all be scrambled onto for a vantage point.
- **Guards:** eleven guards patrol before the alarm — three outside in the front, west and east yards, and eight inside: five on the ground floor (central hall, NW archive, SW living room, SE kitchen and NE dining room) plus three upstairs (vault, upper hall and SW bedroom). They spot a standing player within `12 m` and a crouched player within `8 m` with line of sight, and alert when hurt, when the vault alarm starts, or when a player shot passes within `2.5 m` of them even if it misses. Alerted guards immediately chase, strafe and fire; Heist guards open fire from much farther away (rifle up to `85 m`, pistol `65 m`, shotgun `50 m`) so map corners are covered, while PvE keeps its original shorter ranges. Dead guards never respawn.
- **Reinforcements:** the first bag raises the alarm. Wave 1 (4 bots) arrives `1.5 s` later across all four map corners (one bot per corner), and wave 2 (4 more) `6 s` after that, again one per corner. There are only two waves, so keep moving.
- **No revives:** if you reach 0 health, the run ends immediately and opens a **death screen** showing time, bags and score, with **Replay** (a fresh Heist run) and **Home** (back to mode select); there is no downed bar, respawn or retry from inside the run. Successful extraction uses the same result screen as **Heist Complete**.
- **Score:** based only on how long the whole loop takes, `50,000 − 500 × seconds` (bottoming out at 0 after 100 s). The live score is top-right; the elapsed `M:SS` clock is top-centre.
- **HUD:** three bag silhouettes fill gold at top-left, a gold diamond marks the vault (then the van once the bags are full), a pulsing red vignette means the alarm is live, and bot health bars work as in PvE.

The complete site plan, ground-floor plan, second-floor plan, coordinates and the designer task split are in [`HEIST_FLOOR_PLAN.md`](HEIST_FLOOR_PLAN.md).

## Change it

Needs Blood 0.0.26 and LLVM (`clang`, `wasm-ld`).

```
blood test    # tests
blood run     # rebuild play.html
```

| To tune | Edit |
|---|---|
| Camera distance, FOV, boom collision, body fade | `camera.blood` |
| Look sensitivity, pitch limits, movement | `player.blood` |
| Weapon magazines, fire rate, spread, recoil, damage | `arsenal.blood` |
| Fire control and hit resolution | `weapon.blood` |
| PvE mode, damage, stun and respawns | `pve.blood` |
| Heist rules, loot, waves, extraction and scoring | `heist.blood` |
| Heist site, house floors, cover, ladders, vault and van | `heist_map.blood`, `HEIST_FLOOR_PLAN.md` |
| Bot AI, movement and firing (PvE and Heist patrol/alert) | `bots.blood` |
| Hit zones | `hit.blood` |
| Arena, ladders and targets | `world.blood` |
| Scrambling and ladders | `climb.blood` |
| World/actor geometry, effects and software HUD | `render.blood`, `hud.blood` |
| Faceted player, bot and weapon models | `art_actors.blood` |
| Dressed world, vehicles, trim, fixtures and ground art | `art_world.blood` |
| Low-poly mesh primitives (bevels, prisms, lofts, blobs, wheels) | `mesh_kit.blood` |
| Frame UBO, camera/light matrices and palettes | `gfx.blood` |
| GPU shader sources (shipped from Blood) | `shaders.blood` |
| Sounds | `sound.blood` |

`web/shell.html` is the only non-Blood source: a thin browser executor for input, audio and the WebGL2 commands driven by the WASM exports. Static world geometry is built once per run; only dynamic actors, effects, HUD and the 128-float frame UBO cross the boundary each frame.
