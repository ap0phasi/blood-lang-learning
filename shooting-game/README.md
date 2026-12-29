# Shooting Range

An over-the-shoulder third-person shooter written in [Blood](https://github.com/anomalyco/blood) and compiled to WebAssembly.

## Play

Open `play.html` in Chrome or Edge and click. Nothing to install.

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
| Arena, ladders and targets | `world.blood` |
| Scrambling and ladders | `climb.blood` |
| Looks and HUD | `render.blood`, `hud.blood` |
| Sounds | `sound.blood` |

`web/shell.html` is the only non-Blood source: the browser glue for input, WebGL and audio.
