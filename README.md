# Blood Language Learning

A hands-on playground for learning the [Blood](https://github.com/anomalyco/blood) programming language by building something real: a playable third-person shooter compiled to WebAssembly.

## The main project: Shooting Range

**[Play the shooting game →](shooting-game/play.html)**

An over-the-shoulder third-person shooter written entirely in Blood. Grab `shooting-game/play.html` and open it in Chrome or Edge — there is nothing to install and nothing to build.

Three ways to play from the start screen:

- **Shooting Range** — target practice with boards and orbs, three weapons, ledges, scramble mantles and a ladder test course.
- **PvE Arena** — a respawning fight against three weapon-carrying bots, with per-zone damage, hit stun, health pips, kills/deaths tracking and respawns. Headshots kill in one, body shots in four, limb shots in six — for you and the bots alike.
- **Heist** — infiltrate a windowed two-storey house with seven ingress points, fill three bags in the upstairs vault, and escape to the van before the clock (and the reinforcements) catch up. Eight patrolling guards including five indoors, four climbable sheds and a box truck for vantage points, shot-aware aggro, time-based scoring and no revives.

The game includes mouse-and-keyboard controls (WASD, sprint, crouch, jump, shoulder swap, aim, three weapons with distinct feel and recoil, reload), procedural WebGL rendering, and synthesized sound — all driven from `.blood` source files.

Full controls, rules and tuning notes live in [shooting-game/README.md](shooting-game/README.md).

## Why this repo exists

Blood is a young language, and reading docs only gets you so far. This project is a place to try ideas end to end: game simulation, math, DOM/WebGL interop, input handling, tests and tooling — with a result you can actually play.

## Build from source

Requires Blood 0.0.26 and LLVM (`clang`, `wasm-ld`).

```sh
cd shooting-game
blood test    # run the test suite
blood run     # rebuild play.html
```

## Repository layout

```
shooting-game/
  play.html          prebuilt, self-contained game (open in a browser)
  main.blood         game entry point and loop
  world.blood        arena geometry, ladders and targets
  player.blood       camera, movement and input response
  weapon.blood       fire control, recoil and hit resolution
  arsenal.blood      weapon stats: magazines, fire rate, spread, damage
  pve.blood          PvE rules: health, damage, stun and respawns
  heist.blood        Heist rules: loot, alarm, waves, extraction and score
  heist_map.blood    Heist site, two-storey house, cover, ladders and vault
  bots.blood         bot AI, movement and firing
  hit.blood          hit-zone tests
  climb.blood        mantling and ladders
  render.blood       looks and HUD rendering
  hud.blood          HUD state
  sound.blood        synthesized audio
  web/shell.html     browser glue for input, WebGL and audio
  *_tests.blood      tests for each module
  PVE_IMPLEMENTATION_PLAN.md   design notes for the PvE mode
  HEIST_FLOOR_PLAN.md          site/floor plans and heist designer tasks
```

## Learn more

- [Blood on GitHub](https://github.com/anomalyco/blood)
- [Shooting game README](shooting-game/README.md)
- [PvE Arena design notes](shooting-game/PVE_IMPLEMENTATION_PLAN.md)
- [Heist floor plans and designer tasks](shooting-game/HEIST_FLOOR_PLAN.md)
