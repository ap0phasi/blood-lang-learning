# Shooting Range

An over-the-shoulder third-person shooter written in [Blood](https://github.com/anomalyco/blood) and compiled to WebAssembly.

## Play

Open `play.html` in Chrome or Edge and click. Nothing to install.

| Input | Action |
|---|---|
| WASD | Move |
| Shift | Sprint |
| Space | Jump |
| Right mouse (or Q to toggle) | Aim |
| Left mouse | Fire |
| R | Reload |
| Esc | Pause |

Boards take two hits (100 points, +50 for a bullseye). Orbs take one (150 points).

## Change it

Needs Blood 0.0.26 and LLVM (`clang`, `wasm-ld`).

```
blood test    # tests
blood run     # rebuild play.html
```

| To tune | Edit |
|---|---|
| Camera distance, zoom, sensitivity, movement | `player.blood` |
| Fire rate, spread, recoil | `weapon.blood` |
| Arena and targets | `world.blood` |
| Looks and HUD | `render.blood`, `hud.blood` |
| Sounds | `sound.blood` |

`web/shell.html` is the only non-Blood source: the browser glue for input, WebGL and audio.
