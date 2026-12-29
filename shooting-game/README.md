# Shooting Range

An over-the-shoulder third-person shooter written in [Blood](https://github.com/anomalyco/blood) and compiled to WebAssembly.

## Play

Open `play.html` in Chrome or Edge. Choose **Shooting Range** or **PvE Arena** on the start screen, then click to play. Nothing to install.

The start/pause overlay shows the controls and the two mode buttons. After a game has started, clicking the overlay background resumes without resetting; Esc pauses and shows the overlay again. Add `?mode=pve` to start in PvE, or `?demo` to skip the overlay and run without pointer lock (for example `?mode=pve&demo`).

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

C toggles crouch: lower, slower and steadier (sprinting or jumping stands you up when there is room). V or the middle mouse button swaps the camera to the other shoulder. A red X marks nearby cover blocking the gun.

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

## Change it

Needs Blood 0.0.26 and LLVM (`clang`, `wasm-ld`).

```
blood test    # tests
blood run     # rebuild play.html
```

| To tune | Edit |
|---|---|
| Camera distance, zoom, sensitivity, movement | `player.blood` |
| Weapon magazines, fire rate, spread, recoil, damage | `arsenal.blood` |
| Fire control and hit resolution | `weapon.blood` |
| PvE mode, damage, stun and respawns | `pve.blood` |
| Bot AI, movement and firing | `bots.blood` |
| Hit zones | `hit.blood` |
| Arena, ladders and targets | `world.blood` |
| Scrambling and ladders | `climb.blood` |
| Looks and HUD | `render.blood`, `hud.blood` |
| Sounds | `sound.blood` |

`web/shell.html` is the only non-Blood source: the browser glue for input, WebGL and audio.
