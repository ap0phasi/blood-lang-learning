# Shooting Range

An over-the-shoulder third-person shooter written in [Blood](https://github.com/anomalyco/blood) and compiled to WebAssembly.

## Play

Open `play.html` in Chrome or Edge and click. Nothing to install.

| Input | Action |
|---|---|
| WASD | Move |
| Shift | Sprint |
| Space | Jump |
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
| Arena and targets | `world.blood` |
| Looks and HUD | `render.blood`, `hud.blood` |
| Sounds | `sound.blood` |

`web/shell.html` is the only non-Blood source: the browser glue for input, WebGL and audio.
