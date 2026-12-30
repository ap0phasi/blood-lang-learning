# Camera Improvement Plan

> **Status: proposal for approval. No camera code has been changed yet.**
> Scope: close-quarters camera collision, framing and stability in all modes
> (Shooting Range, PvE Arena, Heist). Movement, hit detection, weapon
> ballistics, cover/brace rules and combat balance are out of scope.

## 1. Goals and non-goals

The combat should stay hard and punishing. The camera should stop making it
harder by fighting the player in tight spaces.

### Goals

1. **Never see through geometry.** The camera is never inside a solid, below
   the floor under it, or above a ceiling/lintel above it.
2. **Never block the player.** When the camera is forced close, the player model
   must not fill the screen or cover the crosshair.
3. **Keep the current feel in open space.** Same over-the-shoulder framing,
   hip/aim distances (`3.3 m` / `2.1 m`), FOVs, sensitivity, recoil, shoulder
   swap, and aim direction.
4. **Do not treat floor and ceiling like walls.** In the `3.0 m`-high ground
   floor, looking down or up should not pull the camera in when the horizontal
   boom has room. Slide the camera vertically instead.
5. **No snapping, pumping, or breathing.** Pull in immediately when required;
   extend back out smoothly and only after a short hysteresis delay.
6. **Preserve the aiming contract.** Collision may move where the camera sits,
   but it must never rotate the view or alter `cam.yaw`, `cam.pitch`,
   `cam.forward`, `cam.right`, `cam.up`, recoil, spread, or the muzzle/aim
   trace logic.
7. **Small and WASM-friendly.** O(solids) scalar checks per frame, no
   per-frame heap allocation, no changes to map geometry.

### Non-goals (for the first implementation)

- No automatic shoulder swapping or "smart side" selection. `V` / middle mouse
  remains the player's manual swap.
- No camera rotation lag or movement follow-lag; look input stays 1:1.
- No bullet-time, aim assist, auto-aim, or hitbox changes.
- No occluder transparency/dithering (fading walls between the camera and
  player). It adds rendering/sorting complexity and is not needed if the boom
  solver is correct.
- No map/doorway resizing. Close quarters stays close quarters.
- No change to the shooting-range lobby/camera state or to bot vision.

## 2. Current camera audit

The whole camera lives in `player.blood`:

- State (`Camera` in `types.blood`): `yaw`, `pitch`, `aim_t`, `recoil_pitch`,
  `recoil_yaw`, `pos`, `forward`, `right`, `up`, `fov`, `side`, `side_t`,
  `swap_was`. It stores no collision distance or timing state.
- Every frame, `update_camera` computes:
  - orientation from `yaw + recoil_yaw`, `pitch + recoil_pitch`;
  - `pivot = player.pos + lerp(1.6, 1.15, crouch_t)`;
  - a shoulder offset of right `lerp(0.75, 0.72, aim_t) * side_t` and up
    `lerp(0.25, 0.20, aim_t)`;
  - `desired = pivot + shoulder - forward * lerp(3.3, 2.1, aim_t)`;
  - `pos = unobstructed(solids, pivot, desired)`.
- `unobstructed` casts **one infinitely thin ray** from `pivot` toward `desired`
  against every solid's AABB expanded by `CAM_MARGIN = 0.2` on every axis, takes
  the nearest hit, and clamps against a single global floor plane at `y = 0.2`.
  It returns `pivot + dir * best` immediately; there is no smoothing, minimum
  distance, body fade, or state.

### Symptoms and where they come from

| # | Observation | Cause in the current code | Player-facing effect |
|---|---|---|---|
| 1 | Camera collapses onto the player's head when anything is directly behind | Single ray from pivot; the hit distance can be `0`; no minimum elbow, no fade; the player model is still drawn at full opacity | Jacket/head fills the screen, crosshair is blocked, view feels "stuck in the player" |
| 2 | Camera snaps between full distance and close range | No temporal state at all: `unobstructed` is stateless, so every threshold crossing is an instant jump | Popping/pumping as the player strafes past a doorframe, pillar, or corner |
| 3 | Looking down in a house makes the camera tight for no visible reason | Orbit camera: looking **down** raises the camera behind the player (`-3.3 * sin(pitch)`). In a `3.0 m` room, the slab underside is `3.0` and the `0.2` margin leaves a ceiling of `2.8`. For hip view, `D.y = 1.6 + 0.25 cos(p) - 3.3 sin(p)` exceeds `2.8` at about `p = -0.30 rad` (`~17°` down). Looking up drops it below the `0.2` floor clamp at about `p = +0.51 rad` (`~29°` up). Aimed view hits the same limits around `-29°` / `+47°`. | The camera shortens just from normal close-quarters aiming angles, even with open floor behind the player |
| 4 | Doorframes, corners and hallway side walls grab the camera | The shoulder offset asks for `0.72-0.75 m` to the camera side plus `3.3 m` back; in `1.0-2.0 m` doors and `2.2-2.6 m` halls that desired point goes into a side wall. The ray then retracts along the diagonal, and the `0.2` cube-expanded AABBs over-clear corners by up to `(sqrt(2)-1) * 0.2 ≈ 0.08 m` | Camera pinches into the player whenever passing a doorway on the camera side |
| 5 | Low cover feels like a wall for the camera | All solids are treated identically; local floor/ceiling is not considered | Camera retracts when a slight height change (or looking up) would clear a crate/bed/table |
| 6 | Aim origin silently changes while pinned | Inherent to moving an over-the-shoulder camera; `weapon.blood::camera_aim` already skips from the camera to the player's pivot plane | Acceptable if camera motion is smooth; jarring when it snaps. Orientation must stay untouched |

There is also a hidden constraint from existing tests: `heist_ai_tests.blood`
deliberately clears solids in one near-miss test because the perimeter wall
clamps the camera off the shoulder line, and `weapon_pve_tests.blood` iterates
`update_camera` to converge an aim solver. Those need an explicit audit when
the camera gains state.

## 3. Options considered

| Option | What it fixes | Problem / cost | Decision |
|---|---|---|---|
| Bigger margins or shorter default boom | Reduces clipping | Makes tight spaces worse and changes open-space feel | Reject |
| Smooth the existing single-ray distance only | Snapping | Still collapses to pivot, still pulls in for ceilings/low cover | Insufficient alone |
| **Sphere/thick-ray boom clearance + asymmetric smoothing + hysteresis** | Clipping, popping, pumping | Moderate solver/state change | **Core of Phase 1** |
| **Local floor/ceiling vertical clamp (slide, don't retract)** | Ceiling/floor-induced pull-in in 3 m rooms; lifts over low tops under the camera | Camera leaves the exact orbit arc; needs screenshot validation at steep pitch | **Core of Phase 1** |
| **Fade/hide player model when boom is very short** | Player body filling the view when pinned | Visual transition to tune | **Core of Phase 1** |
| Shoulder compression (reduce side offset when pinched) | Camera-side wall jams in halls/doors | Changes composition; needs smoothing/hysteresis | Phase 2, gate on playtest |
| Automatic alternate shoulder | Doorway pinch | Disorienting; changes aim origin without consent; manual swap already exists | Reject for now |
| Occluder transparency/dithering | Walls between camera and player | Blending/sorting and visual noise; masks rather than solves | Backlog only |
| Full first-person toggle | Pinned camera | New control/mode; combat and visual redesign | Reject (body fade gives a clean fallback) |
| Reduce pitch limits or scale orbit | Ceiling/floor pull-in | Changes look feel and recoil behavior; vertical clamp keeps existing feel | Fallback tuning only |

**Chosen approach:** a collision-safe spring boom with vertical clearance
sliding, asymmetric retract/extend timing, and a near-camera body fade.
Shoulder compression is the only planned follow-up, and only if Phase 1
playtests show a remaining pinch problem.

## 4. Proposed camera model

### 4.1 Invariants

- Orientation (`forward`, `right`, `up`, `fov`, `aim_t`, recoil) is computed
  exactly as today and is **never modified by collision**.
- When no solid is in the way and the desired `y` is within local floor and
  ceiling bounds, the camera matches the current formula exactly.
- The camera must satisfy clearance against solids after every update.
- Pull-in is safety-critical and happens immediately; extension is cosmetic
  and is delayed/rate-limited.
- Teleports/mode starts snap to a solved position; they never interpolate
  across the map.
- The solver is pure scalar math over `s.solids`: no allocation.

### 4.2 Per-frame pipeline

```
update_look / update_camera entry
  1. aim_t, side_t, sprint FOV, recoil-adjusted yaw/pitch   (unchanged)
  2. forward, right, up                                     (unchanged)
  3. pivot = pivot_of(player)                               (unchanged)
  4. desired = pivot + shoulder - forward * goal_dist       (unchanged formula)
  5. vertical clearance: clamp desired.y using local floor/ceiling at
     (desired.x, desired.z)
  6. boom clearance: sweep a CAM_RADIUS sphere from pivot to adjusted desired;
     get safe_len
  7. rig length state: hard-clamp to safe_len on shrink; after a clear delay,
     exponentially approach safe_len on growth; keep hysteresis
  8. cam.pos = pivot + normalize(desired - pivot) * rig_len
  9. body fade factor derived from rig_len (render-only)
```

Steps 5-8 are the new work. Steps 1-4 and `update_look` keep their current
behavior.

### 4.3 Vertical clearance: slide under ceilings and over local tops

Compute vertical bounds **at the desired camera's X/Z footprint**:

```
local_floor = 0.0
ceiling = +infinity
for each solid b whose X/Z footprint contains (desired.x, desired.z):
    if b.max.y <= pivot.y + CAM_STEP_UP:
        local_floor = max(local_floor, b.max.y)
    if b.min.y >= pivot.y + CAM_CEIL_ABOVE:
        ceiling = min(ceiling, b.min.y)

lo = local_floor + CAM_FLOOR_CLEAR
hi = ceiling - CAM_CEIL_CLEAR          // +infinity when no overhead solid
desired.y = clampf(desired.y, lo, hi)
```

- `local_floor` starts at `0.0` (site ground). On the upper floor the slab top
  (`3.2`) is picked up under the camera; outside the house it stays `0.0`.
- Using the solid top under the camera means a low crate/bed/table under the
  desired camera becomes a local floor. A camera that would otherwise dip into
  that solid is lifted just above it instead of pulling all the way in.
- Only overhead solids above the player's pivot count as ceilings. Wall pieces
  whose bottom is at floor level do not become ceilings; they are handled by
  the horizontal clearance. Slabs, roof, and door/window lintels do count.
- Clamping only `y` preserves the desired horizontal X/Z setback, so looking
  down in a 3 m room no longer consumes boom length. The camera keeps looking
  along the same `forward`; the pitch simply shifts framing slightly more.
- If `lo > hi` (a degenerate vertical gap), clamp to `hi` and let the boom
  sweep handle safety; fade covers the extreme case.
- The global `y = 0.2` floor clamp is removed; local floor bounds replace it.

The vertical clamp is a comfort optimization, **not** the safety guarantee.
The horizontal sweep below still checks every solid, so geometry around a
doorframe/lintel can always retract the camera further if required.

### 4.4 Horizontal boom clearance

New private helper:

```
/// Furthest the camera may travel from pivot toward the adjusted desired point
/// without the camera sphere overlapping any solid. Returns a distance in
/// metres, 0..length(desired - pivot).
priv fn camera_clearance(solids: Vec<Solid>, pivot: V3, desired: V3) -> f32
```

- Sweep from `pivot` toward `desired` and test each solid's AABB expanded by
  `CAM_RADIUS` on every face using the existing slab test `ray_box`.
- Take the smallest hit distance; `safe_len` is that hit distance (minus a
  small epsilon if needed so the camera sits outside the expanded box).
- If no solid is hit, `safe_len = full length`.
- If the pivot is already inside an expanded box (`ray_box` returns `0`),
  return `0`: the camera collapses to the pivot and the body fade takes over.
- Conservative cube corners remain from the current AABB expansion; this is
  safe and costs at most ~`0.08 m` extra clearance at a corner. If playtests
  still show corner catching, Phase 2 can replace it with an exact
  rounded-box/sphere cast without changing the interface.
- A final `sphere_clear` check can be added as a cheap validation of the placed
  camera position; if it fails, retract along the boom until clear. This
  guards against rounding and vertical-clamp edge cases.
- The sweep uses the adjusted `desired` (after step 5), so the clearance is
  measured along the actual segment the camera would travel.

### 4.5 Rig length: state, hard clamp, delayed extension

Add two fields to `Camera`:

```
rig_len: f32       // current pivot -> camera distance; -1.0 = uninitialised
rig_clear_t: f32   // seconds the current safe length has been asking to grow
```

Per frame:

```
full = length(adjusted_desired - pivot)
dir = normalize(adjusted_desired - pivot)      // guard zero length
safe = camera_clearance(solids, pivot, adjusted_desired)

if rig_len < 0.0:
    rig_len = safe
    rig_clear_t = 0.0

if safe < rig_len:
    // Safety: never wait to get out of a wall.
    rig_len = safe
    rig_clear_t = 0.0
else if safe > rig_len + CAM_EXTEND_DEADBAND:
    rig_clear_t += dt
    if rig_clear_t >= CAM_EXTEND_DELAY:
        rig_len = min(safe, approach(rig_len, safe, CAM_EXTEND_RATE, dt))
        if safe - rig_len < 0.01: rig_len = safe
else:
    rig_clear_t = 0.0

cam.pos = pivot + dir * rig_len
```

Behavior:

- **Retract:** any reduction in safe length applies on the same frame.
- **Extend:** once clearance exceeds the current length by more than
  `CAM_EXTEND_DEADBAND`, wait `CAM_EXTEND_DELAY`, then exponentially approach
  the newly available length at `CAM_EXTEND_RATE` (using `approach` so it is
  frame-rate independent). The result is always capped at `safe`.
- **Hysteresis:** if the camera is pinned in a corridor, `rig_len ≈ safe`; as
  the player moves and `safe` grows, extension begins after the delay. If
  `safe` shrinks again, the camera retracts immediately and the timer resets.
  Small fluctuations around the boundary are absorbed by the deadband.
- **Rotation:** look input still moves the boom direction immediately; only
  the length is smoothed. This keeps aiming responsive while preventing
  wall clipping.
- **Aim/crouch distance changes:** `goal_dist` already eases through `aim_t`
  and `crouch_t`; shrinking from 3.3 to 2.1 clamps in immediately, while
  releasing aim extends through the same delayed/smoothed path.
- **Reset:** `new_state()` and every mode start / respawn / teleport call a
  helper `reset_camera_rig` that sets `rig_len = -1.0`, `rig_clear_t = 0.0`
  (and any future rig state). On the next `update_camera`, the rig snaps to
  the solved safe length. Audit `start_heist`, PvE start/respawn, and range
  reset when implementing.

### 4.6 Body fade when pinned

Add a public render helper in the camera module:

```
/// 1 = fully visible player, 0 = hidden because the camera is too close.
pub fn camera_player_alpha(s: State) -> f32
```

- Based on `rig_len`:

  ```
  alpha = smoothstep(CAM_FADE_NEAR, CAM_FADE_FAR, rig_len)
  // CAM_FADE_NEAR = 0.35 m -> 0 (hidden)
  // CAM_FADE_FAR  = 0.85 m -> 1 (fully visible)
  ```

- `render.blood` multiplies the alpha of the player's world meshes (legs,
  torso, head, pack, arms, weapon model, and muzzle flash) by this factor;
  skip drawing the player entirely when alpha is `0`.
- The HUD crosshair, hit markers, viewmodel-independent effects, tracers,
  bots, and world geometry are untouched.
- This keeps the screen readable when backed into a corner or pressed against
  a wall, without creating a separate first-person mode. The crosshair and
  aim direction never change.
- Normal play in open space is already > 3 m from the pivot, so no visible
  change there. Climbing/ladders use the same fade if the camera is pinched.

### 4.7 Phase 2 candidate: shoulder compression (gated)

Only pursue if Phase 1 playtests still show the camera-side wall pinching the
boom in hallways/doorways:

- Keep `cam.side` and `cam.side_t` semantics untouched (manual `V` swap still
  mirrors the camera in open space; existing shoulder-swap tests unchanged).
- Add a separate smoothed `shoulder_pinch` 0..1 multiplier on the shoulder
  offset only. When `safe_len < CAM_PINCH_DIST` (start around `1.2 m`),
  approach a reduced shoulder scale (`0.25-0.4`) over ~`0.15 s`; restore after
  a clear hysteresis delay.
- Recompute desired and clearance with the compressed shoulder. This gives
  the boom a chance to stay longer when the wall is only on the camera side,
  and centers the view when fully squeezed.
- Do **not** automatically flip to the other shoulder; auto-swaps change the
  aim ray origin and are disorienting during a fight. Manual swap remains the
  tool for changing sides.

## 5. Files, state and interfaces

Recommended split: extract all look/camera code into a new `camera.blood`;
keep `player.blood` focused on movement, stance, collision and climb.

| File | Change |
|---|---|
| `types.blood` | Add `rig_len`, `rig_clear_t` to `Camera` (and `shoulder_pinch` only if Phase 2 happens). |
| `camera.blood` (new) | Move look/camera constants, `update_look`, `pivot_of`, `aim_fov`, `unobstructed` replacement, `update_camera`; add `camera_clearance`, vertical bounds helper, `camera_player_alpha`, `reset_camera_rig`. Public `update_look`, `update_camera`, `pivot_of` keep their exact signatures/names in namespace `shooter`. |
| `player.blood` | Keep movement, stance, climb hooks, player collision. Remove the camera/look code moved to `camera.blood`. Do not change movement behavior. |
| `render.blood` | Apply `camera_player_alpha(s)` to player/arms/weapon/flash drawing. No geometry or projection changes. |
| `world.blood` | Initialise new `Camera` fields (`rig_len: -1.0`, `rig_clear_t: 0.0`); `pivot_of` resolves from `camera.blood` in the same namespace. Any other `Camera { ... }` literals need the new fields. |
| `pve.blood`, `heist.blood`, `sim.blood` | Call `reset_camera_rig` on mode start, PvE respawn, and any teleport; no camera math changes. |
| `camera_tests.blood` (new) | Solver, property, doorway, vertical-room, hysteresis, fade and reset tests. |
| `player_tests.blood` / `stance_tests.blood` / `weapon_*` / `heist_*` | Audit existing exact camera-position assumptions; keep semantics unless a deliberate change is justified. |
| `README.md` | Update the tuning-table row (`camera.blood` for look/camera; `player.blood` for movement) and add one sentence about the camera sliding under ceilings/fading when pinched. |

If extracting these into a new file creates build friction in Blood, leave the
functions in `player.blood`; the interfaces and behavior below stay identical.

### Caller compatibility

- `update_look(mut s: State, input: Input)` — unchanged.
- `update_camera(mut s: State, input: Input)` — unchanged; callers stay in the
  same order (`update_look`, `update_player`, `update_camera`).
- `pivot_of(p: Player) -> V3` — unchanged for `weapon.blood`, `world.blood`.
- `camera_aim` / `muzzle_hit` / `blocked_shot` in `weapon.blood` — unchanged.
- New `pub fn camera_player_alpha(s: State) -> f32` for `render.blood`.
- `reset_camera_rig(mut s: State)` — new reset entry point for mode/teleport
  paths.

## 6. Phased delivery

### Phase 1 — Core camera (the only approved implementation scope for now)

1. Extract/own the camera module and add the two `Camera` fields.
2. Implement `camera_clearance` and vertical bounds helpers with unit tests.
3. Implement `update_camera` pipeline (vertical clamp, safe boom, smoothed
   extension, hysteresis, reset handling).
4. Implement body fade in `render.blood`.
5. Add camera regression/property tests and audit existing tests.
6. Rebuild `play.html`, run the manual close-quarters checklist.

Exit criteria: all section 8 acceptance checks met.

### Phase 2 — Playtest tuning, then optional shoulder compression

1. Playtest Heist ground floor, upper corridor, doors, vault and ladder
   landings; tune constants and vertical clamping/fade thresholds.
2. If camera-side wall pinches remain the dominant complaint, add
   `shoulder_pinch` as described in 4.7 with its own tests and hysteresis.
3. If corner clearance still feels sticky, tighten the rounded-box clearance
   approximation.

Exit criteria: Phase 1 remains green; any added behavior is separately
documented and tested; no auto shoulder switch.

### Phase 3 — Only if still needed

- Revisit occluder fading/dithering or a richer alternate-rig search only with
  concrete evidence from playtests. Do not start from the default plan.

## 7. Test and validation plan

### Automated tests (`blood test`)

Add `camera_tests.blood` covering:

1. **Clearance primitive:** open segment returns full length; a wall behind
   returns the hit distance minus clearance; origin inside an expanded solid
   returns `0`; floor/ceiling handled by vertical bounds, not the horizontal
   helper.
2. **Vertical slide in a 3 m room:** synthetic clear room (floor `y=0`,
   ceiling underside `y=3.0`, walls far away). Player at center; sweep hip and
   aimed pitch from `-1.2` to `+1.2` (e.g. steps of `0.2`). Assert:
   - camera `y` stays within `[CAM_FLOOR_CLEAR, 3.0 - CAM_CEIL_CLEAR]` with a
     small epsilon;
   - horizontal distance from pivot to camera equals the horizontal component
     of the unclamped desired point (no boom shortening caused by ceiling or
     floor);
   - at `pitch = -0.5` hip the camera is at the ceiling clearance, not pulled
     in toward the pivot.
3. **Never clipping property:** use the current `heist_solids()` (or a
   dedicated fixture with comparable walls/doors/props). Sample player
   positions in doorways, room corners, against walls, behind low cover, and
   on the upper floor; sample yaw/pitch grids and hip/aim. For each, run a few
   `update_camera` frames then assert:
   - the camera is not inside any solid (and, for the purpose of the check,
     has at least `CAM_RADIUS - 0.02` clearance from original solids);
   - camera `y` is between local floor + floor clearance and local ceiling -
     ceiling clearance;
   - no solid lies between pivot and camera (checked by the same clearance
     helper).
4. **Pull-in / extension / hysteresis:** synthetic wall behind the player at a
   known distance. Assert the boom clamps to safe clearance immediately; move
   the player forward so the boom becomes clear and assert it does **not**
   grow during `CAM_EXTEND_DELAY`, then grows monotonically (within rate
   bound) and eventually reaches the unobstructed goal length. Re-obstructing
   mid-extension retracts immediately and resets the timer. Assert the camera
   never lands behind the wall on any frame.
5. **Doorway transit:** scripted walk through a doorway with the camera on the
   wall side; assert no frame places the camera inside a solid; camera length
   does not jump down to zero just because the doorframe is beside it; after
   clearing the door it recovers smoothly (no single-frame extension over the
   configured bound).
6. **Body fade:** `camera_player_alpha` is `1` in open space, `0` at
   `rig_len <= CAM_FADE_NEAR`, monotonic in between; when forced-pinned, the
   camera alpha is near `0` while HUD/aim state is unaffected. Add one
   `render_tests` check that player vertices are skipped/faded at the
   threshold and unchanged in open space.
7. **Orientation invariance:** for identical player/input state with and
   without a blocking wall behind, assert `cam.yaw`, `cam.pitch`, `cam.forward`,
   `cam.right`, `cam.up`, `cam.fov`, `cam.aim_t`, and recoil values are equal;
   only `cam.pos`/`rig_len` change. Assert a fired round's direction/aim logic
   still uses the unchanged forward vector.
8. **Reset behavior:** after a short `rig_len`, call the mode-start/respawn
   reset path; the next `update_camera` snaps to the solved full/clear length
   instead of slowly extending.
9. **Low cover:** crouched behind a low crate with the desired camera over it:
   assert the camera lifts to the local-floor clearance or otherwise stays
   out of the crate and keeps more boom than the old pure-retract model.

### Existing tests to audit explicitly

- `player_tests`: aiming shortens camera distance; player left of screen
  centre; crouch/camera-height assertions.
- `stance_tests`: crouch camera drop, shoulder-swap mirror, aim/muzzle
  alignment.
- `weapon_tests`: "cover behind the player does not eat bullets", "low wall
  blocks hip fire" (camera clearance and aim origins).
- `weapon_pve_tests`: `wp_aim_at` iterative solver; with stateful camera
  length, ensure convergence still lands on intended shots.
- `heist_ai_tests`: the near-miss test that clears solids because of the
  shoulder-clamped perimeter wall.
- `heist_hud_tests`: camera update paths.
- `render_tests`: new alpha signature for player drawing.
- `map_tests`: `new_state()` Camera initializer and start-clear assertions.

If a test must change, explain the old camera assumption and keep the combat
assertion intact. Do not loosen tests merely to make the camera pass.

### Manual / visual checklist

Use `?mode=heist&demo` or normal play and capture before/after screenshots or
short recordings:

| Scenario | Check |
|---|---|
| Open arena, hip/aim, level/up/down | Same framing and distances as before (no change in open space) |
| Ground-floor room, center, look down `20-40°` | Camera does not retract; stays under ceiling; player still framed and visible |
| Backed straight into a wall, looking into the wall | Camera stays out of wall; player fades instead of filling the screen |
| Doorway crossing, camera side against the jamb | No snap/pop; slides through; extends smoothly after clearing |
| Hallway/corridor slalom and room corners | No camera pumping while strafing or rotating |
| Crouched behind low cover, aiming over it | Camera lifts/clears the cover; brace and crosshair still behave |
| Upper floor corridor/vault doors | Same checks; no roof/ceiling anomalies |
| Ladder climb and scramble | Camera does not fight the scripted move; body fades only when pinch is extreme |
| Shoulder swap against a wall | Manual swap still works; open-space mirror unchanged |

Also confirm: crosshair still maps to shots while the camera is pinched,
cover-blocked X still appears correctly, tracers/muzzle flash remain aligned,
no new visible geometry pops through walls, and the game feels no slower in
the browser.

### Commands

From `shooting-game/`:

```
blood test
blood lint camera.blood player.blood player_tests.blood render.blood
blood run
```

## 8. Initial tuning constants

All start in `camera.blood` (previously camera constants lived in
`player.blood`). Values are starting points for playtesting:

| Constant | Start | Intent |
|---|---|---|
| `CAM_RADIUS` | `0.20 m` | Camera collision sphere / AABB expansion; matches current `CAM_MARGIN` and covers the near plane |
| `CAM_FLOOR_CLEAR` | `0.20 m` | Minimum camera height above local floor/low-solid top |
| `CAM_CEIL_CLEAR` | `0.20 m` | Minimum clearance below slabs/lintels |
| `CAM_STEP_UP` | `0.35 m` | Highest solid top below/at pivot that counts as local floor under the camera |
| `CAM_CEIL_ABOVE` | `0.35 m` | Lowest solid bottom above pivot that counts as a ceiling/lintel overhead |
| `CAM_EXTEND_DELAY` | `0.15 s` | Hysteresis wait before the boom grows back |
| `CAM_EXTEND_RATE` | `8.0 1/s` | Exponential `approach` rate for extension (about `0.12 s` time constant) |
| `CAM_EXTEND_DEADBAND` | `0.03 m` | Clearance change ignored by the extension timer |
| `CAM_FADE_NEAR` | `0.35 m` | Player fully hidden at/below this boom length |
| `CAM_FADE_FAR` | `0.85 m` | Player fully opaque at/above this boom length |
| `CAM_PINCH_DIST` | `1.20 m` | Phase 2 only: trigger shoulder compression below this clearance |
| `CAM_PINCH_MIN` | `0.30` | Phase 2 only: minimum shoulder scale when squeezed |
| Existing hip/aim distance, shoulder, FOV, pivot, sensitivities, margin | unchanged | Preserve open-space feel |

## 9. Acceptance criteria

Phase 1 is complete when all of these hold:

- **Safety:** camera tests and the manual Heist route never place the camera
  inside a solid, below local floor clearance, or above local ceiling
  clearance. Pull-in is immediate and clamped to current safe clearance every
  frame.
- **3 m-room orbit:** with no side obstruction, a full hip/aim pitch sweep in
  a synthetic 3 m-high room keeps the desired horizontal setback; only camera
  `y` changes for what would have been a ceiling/floor hit.
- **Smoothness:** after a clear path opens, boom extension does not begin
  before `CAM_EXTEND_DELAY`, never exceeds `safe_len`, and is rate-limited; no
  doorway/hallway test shows a camera jump that leaves the boom at zero
  solely from a jamb.
- **Readability:** `camera_player_alpha` is `0` at/below `CAM_FADE_NEAR`, `1`
  at/above `CAM_FADE_FAR`, and the player model no longer fills the screen
  when pinned.
- **Aim fidelity:** collision leaves view angles, FOV, recoil, spread and
  forward vector unchanged; weapon tests and manual crosshair check pass.
- **Compatibility:** `update_look`, `update_camera`, `pivot_of` signatures
  unchanged; full `blood test` passes; `blood lint` clean for touched files;
  `blood run` rebuilds `play.html`.
- **No combat/map changes:** no edits to movement collision, hitboxes, weapon
  ballistics, cover/brace rules, bot AI, or map geometry.

## 10. Risks and decisions to confirm before coding

1. **Move camera code to `camera.blood`?** Recommended for a clean solver
   module and easier testing. If the build/tooling makes the new file
   awkward, keep it in `player.blood` with the same interfaces.
2. **Body fade acceptable?** Recommended; when fully squeezed the player's
   world model (including held weapon) becomes invisible while the crosshair,
   HUD and combat state remain. Without it, a pinned camera remains unreadable
   no matter how well the boom resists geometry.
3. **Vertical clamp framing at steep pitch:** the camera keeps the horizontal
   setback and slides under ceilings/above floors, so the player can sit
   slightly higher/lower in frame than a pure orbit would. Screenshots and a
   quick manual pass will confirm; if it feels off, tune the clearances or
   fall back to a reduced vertical orbit factor.
4. **Aim-origin drift while pinched:** moving the camera along the boom
   changes where the two-stage aim/muzzle trace starts, though never the aim
   direction. Existing weapon tests plus a manual close-range check must
   confirm shots still land on the crosshair.
5. **Conservative corners:** `CAM_RADIUS`-inflated AABBs over-clear corners by
   up to ~`0.08 m`. This favors safety; only replace with an exact rounded-box
   distance if it still catches doorways after Phase 1.
6. **State resets:** every mode start/respawn/teleport path must call
   `reset_camera_rig`; missed resets would show a brief close camera after
   spawning. The test plan includes an explicit reset check.

**Recommendation:** approve Phase 1 as described (camera module extraction,
vertical slide clamp, sphere-clearance boom, delayed/rate-limited extension,
near-camera body fade, tests and `play.html` rebuild). Phase 2 shoulder
compression stays gated on playtest evidence.
