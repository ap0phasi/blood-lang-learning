# PvE Arena Mode: Implementation Plan

> **Status: design document.** The PvE Arena mode is implemented; this file is
> kept as a reference for the design and data model. See `README.md` for the
> player-facing rules and controls.

The Shooting Range (`MODE_RANGE`) stays exactly as it is. This adds a second,
selectable mode (`MODE_PVE`): a respawning arena fight against three bots, one
carrying each weapon.

## 1. Damage model

All fighters, player and bots, use the same pool: **12 health**. Each projectile
(bullet or shotgun pellet) applies damage from the zone it hits.

| Zone | Damage | Hits to kill from full | Combination math |
|---|---|---|---|
| Head | 12 | 1 | always lethal from full health |
| Body | 3 | 4 | 2 body (6) + 3 limb (6) = 12 |
| Limb | 2 | 6 | 3 body (9) + 2 limb (4) = 13 (lethal) |
| Any mix | sum | reaches or exceeds 12 | e.g. 2 body (6) + 1 head (12) = 18 |

- A shotgun pellet is one hit. Close range lands several pellets; one head
  pellet is lethal. This is symmetric for player and bots.
- Hit zones are deterministic ray tests against the fighter's body at their feet
  position (`hit.blood`), with the player's crouch lowering the upper zones:
  - Head: sphere at feet + 1.68 m, r 0.20.
  - Body: box x +/-0.23, y 0.95..1.49, z +/-0.16.
  - Arms: boxes x 0.23..0.40 (both sides), y 0.95..1.45, z +/-0.13.
  - Legs: boxes x 0.02..0.17 (both sides), y 0..0.95, z +/-0.14.
  - Crouch (`crouch_t`): drop the upper parts by `0.5 * crouch_t`.
  - Nearest hit along the ray wins, so centre mass is body, edges/legs are
    limbs, and anything at head height is a head hit.
- Hit tests are symmetric, but bots do not crouch.

## 2. Stagger and stun (no fire lockout)

- **Bot hit (non-lethal):** `stun_t = 0.4 s`, hit flash. A stunned bot stops
  moving and firing and visibly staggers. Two body shots stun, then a headshot
  finishes.
- **Player hit:** if not already stunned by the current damage burst:
  - `stun_t = 0.3 s`, `hurt_t = 0.4 s` for HUD feedback.
  - The camera aim is thrown: yaw += random +/-0.38 rad, pitch += random
    +/-0.22 rad plus a small upward bias, clamped to the pitch limit.
  - Movement is scaled to 25% during `stun_t`.
  - Firing is **not** blocked, so you can still shoot while re-aiming.
- Multiple pellets in the same blast damage the player each time, but the aim
  throw happens once while `stun_t > 0`.
- **Death:** a bot dies at 0 hp, falls (`down_t` 0.6 s), is hidden, and
  respawns 3 s after death at a spawn point far from the player. The player
  dies at 0 hp, is downed for 2 s (HUD respawn bar), then respawns at the
  start with full health, full magazines and 1 s of invulnerability.
- Player health is restored on PvE start/respawn; every bot spawns with full
  health, full magazine and its fixed weapon.

## 3. PvE arena and bots

- Same arena geometry as the range (cover, obstacle course, towers, ladders).
  Ladders/climbing remain available to the player. Bots stay on the floor.
- Three bots, each with a fixed weapon: rifle, pistol, shotgun (one of each).
  Each uses the existing weapon specs for magazine, fire interval and reload
  time.
- Spawn points (clear floor, all far from the player start): `(0,0,-15)`,
  `(-15,0,-10)`, `(15,0,-12)`, `(-18,0,5)`, `(5,0,-25)`. Respawn picks the
  farthest free spawn from the player.
- Bot AI (`bots.blood`), per bot each frame:
  - Timers tick; dead bots wait to respawn; stunned bots do nothing.
  - Line of sight is a ray from the bot's eye (feet + 1.4 m) to the player's
    chest against solids.
  - Aim: turn `body_yaw` toward the player; fire along yaw/pitch toward the
    player's chest with weapon spread.
  - Movement: preferred range by weapon (rifle ~13 m, pistol ~8 m, shotgun
    ~5.5 m). Approach if farther, back off if closer, otherwise strafe with
    periodic direction flips. Without line of sight, walk toward the player.
  - Local obstacle avoidance: probe ahead with an expanded AABB; if blocked,
    try rotated directions (+/-35, +/-70 deg) and take the first clear one.
    Slide along solids with body radius 0.35. Same collision rules as the
    player (walls, cover, towers).
  - Firing cadence: rifle fires 3-4 shot bursts then pauses; pistol fires one
    shot every ~0.5-0.7 s; shotgun fires every ~1.0-1.2 s and only at close
    range. Ammo empties trigger a reload using the weapon's reload time.
  - Spread (bot accuracy): rifle 0.030 rad, pistol 0.025 rad, shotgun 0.065
    rad per pellet. Bots never deliberately aim at the head; head/limb hits
    come from spread, using the same zone rules.
  - Bot shots trace solids, floor and the player, emit tracers/sparks, and
    call `hurt_player(zone)` on a player hit. No friendly fire between bots.
- Player shots in PvE trace solids, floor and bots via the existing camera +
  muzzle two-stage trace; the nearest bot hit applies `hurt_bot(zone)` per
  pellet. Targets are cleared in PvE.
- Kills increment `kills` (and `score`: 100 body/limb kill, 150 headshot kill);
  player deaths increment `deaths`.

## 4. Data model and interfaces

`types.blood`:
- Constants: `MODE_RANGE = 0`, `MODE_PVE = 1`, `ZONE_HEAD = 0`, `ZONE_BODY = 1`,
  `ZONE_LIMB = 2`, `FIGHTER_HP = 12`, `DMG_HEAD = 12`, `DMG_BODY = 3`,
  `DMG_LIMB = 2`, `BOT_COUNT = 3`, `BOT_RESPAWN = 3.0`,
  `PLAYER_RESPAWN = 2.0`, `PLAYER_INVULN = 1.0`, `BOT_STUN = 0.4`,
  `PLAYER_STUN = 0.3`, `EV_HURT = 256`, `EV_BOT_SHOT = 512`.
- `Player`: add `hp: i32`, `stun_t: f32`, `hurt_t: f32`, `dead_t: f32`,
  `invuln_t: f32`.
- `Weapon`: add `hit_zone: u32` (last hit zone, for HUD feedback).
- New `Bot` (`@derive(Copy)`): `id`, `kind` (weapon), `pos`, `vel`, `vel_y`,
  `on_ground`, `body_yaw`, `aim_pitch`, `walk_phase`, `speed`, `hp`, `alive`,
  `down_t`, `respawn_t`, `stun_t`, `flash_t`, `ammo`, `cooldown`, `reload_left`,
  `burst_left`, `fire_pause`, `strafe`, `strafe_t`, `think_t`, `spawn_at`.
- `State`: add `mode: u32`, `bots: Vec<Bot>`, `kills: u32`, `deaths: u32`.

New files:
- `hit.blood`: `BodyHit { t, zone }`, `ray_fighter_body`, `ray_player`,
  `ray_bot`; zone damage helper `zone_damage(zone) -> i32`.
- `pve.blood`: `start_pve`, `step_pve`, `hurt_player`, `hurt_bot`,
  `spawn_bot`, `respawn_player`.
- `bots.blood`: bot AI, bot movement/collision/avoidance, bot firing and
  tracing (`update_bots`).
- `pve_tests.blood`, `hit_tests.blood`, `bot_tests.blood`.

`api.blood`:
- Keep `g_new()` as the range (tests and default stay compatible).
- Add `@export("g_new_mode") g_new_mode(mode: u32) -> u64` (0 range, 1 PvE).
- Add `@export("g_free") g_free(h: u64)` to release a state when switching
  modes/restarting.
- `g_frame` steps via `step` in `sim.blood`, which dispatches to
  `step_pve` when `mode == MODE_PVE`, otherwise the existing range chain.

`weapon.blood`:
- `Impact` gains `on_bot`, `bot`, `zone`; `cast` tests live bots via
  `ray_bot` (player shots only, range targets unaffected).
- `shoot` applies `hurt_bot(s, bot, zone)` for bot hits; rifle/pistol/shotgun
  player behaviour otherwise unchanged. `damage` for range targets untouched.
- `blocked_shot` ignores bots (already only counts solids within 4 m).

`player.blood`:
- Scale movement wish to 25% while `stun_t > 0`.
- Expose small slide helpers (or duplicate in `bots.blood`) for bot collision.

## 5. Rendering, HUD and mode selection

- `render.blood`: draw bots as blocky humanoids (same style as the player,
  colour-coded by weapon) with walk animation, aim pose, hit flash, stun
  wobble/lean, and a death fall during `down_t`; hidden while waiting to
  respawn. Bot tracers/sparks reuse existing effects. No gun first-person view
  changes.
- `hud.blood`:
  - PvE only: player health bar (12 segments) bottom-left; kills/deaths top
    centre/right; bot health bars above damaged bots (world-projected quads);
    red hurt vignette while `hurt_t > 0` or low health; dark overlay +
    respawn progress bar while `dead_t > 0`.
  - Hit marker colours by zone: head gold/large, body white, limb blue; kill
    marker red as now. Range HUD unchanged when `mode == MODE_RANGE`.
  - Hide crosshair/reload while climbing as now.
- `web/shell.html`:
  - Overlay gets two mode buttons (Shooting Range / PvE Arena) and Resume.
    Clicking a mode button creates a new state via `g_new_mode` and requests
    pointer lock; losing lock shows the overlay titled Paused. `?mode=pve`
    selects PvE for `?demo`. `?demo` stays overlay-free.
  - `g_sound` gains kind 8 = player hurt, kind 9 = bot shot; the shell creates
    buffers 0..9 and plays events as before.
- `sound.blood`: synth hurt (short low thud/noise) and bot shot (muted crack).

## 6. Build order and verification

1. `types.blood` + `hit.blood` + hit tests (zones on player/bot, crouch,
   nearest hit).
2. `pve.blood` setup + `g_new_mode`/`g_free` + `sim.blood` dispatch + range
   regression tests; PvE mode flag, 3 bots with one of each weapon, targets
   cleared, `step_pve` runs player movement.
3. Damage/stun integration in `weapon.blood`, `pve.blood`, `player.blood`;
   tests for 4 body / 1 head / 6 limb / combinations, stun timers, aim throw
   randomness, fire allowed during stun, death/respawn.
4. `bots.blood` AI + firing + respawn; tests for LOS, approach/strafe,
   reload, stun stops bots, bot hits player, kills/deaths, respawn distance.
5. Render/HUD bots, health bars, hurt vignette, death bar, hit-zone markers;
   render tests and headless Edge screenshots of PvE start/fight.
6. Shell mode selection, sounds, README updates; headless Edge proof of mode
   buttons, PvE demo mode and a scripted fight showing damage/kill/respawn.

Every stage ends with `blood test`, `blood check`, `blood lint` (only the
existing large-struct advice) and `blood run`.
