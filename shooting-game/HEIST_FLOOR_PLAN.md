# Heist Mode — Floor Plans and Designer Tasks

> Implemented design for `MODE_HEIST` (`2`); checked by `heist_map_tests.blood`,
> `heist_plan_tests.blood` and `heist_ladder_tests.blood`. The shooting range
> and PvE Arena keep their existing maps. All coordinates are metres in the
> shared world frame: **+X east, +Z south, +Y up**. North is `-Z`. The player
> starts in the south-west corner and the getaway van is in the south-east.

## 1. Vertical stack

| Layer | Y range | Notes |
|---|---|---|
| Site ground | `0.0` | Whole `60 × 60` site; perimeter wall inner face at `±29.4` |
| Ground floor | `0.0 .. 3.0` | Ground exterior and partition walls |
| Second-floor slab | `3.0 .. 3.2` | Walkable top at `y = 3.2`; also the ground-floor ceiling |
| Second floor | `3.2 .. 6.2` | Second-floor exterior and partition walls |
| Roof slab | `6.2 .. 6.4` | Closes the house; not reachable |

House footprint: **x `[-11, 11]`, z `[-8, 8]`** (`22 × 16 m`). Exterior walls are
`0.4 m` thick, partitions `0.3 m` thick. The floor and roof slabs are full
footprint, so the slab is also the ceiling and there are no holes to fall
through.

### Windows (31: 15 ground + 16 upper)

Each window is a horizontal opening cut out of an exterior wall run, leaving a
solid sill below and a lintel above:

- Ground floor: wall `y 0..3.0`, opening `y 1.0..2.1` (1.0 m sill).
- Second floor: wall `y 3.2..6.2`, opening `y 4.2..5.3` (1.0 m sill above the
  slab).
- Windows are open holes: nothing is rendered across them, and bullets, bot
  sight and line of sight pass through. Only the sill and lintel are
  colliders. The 1.0 m sills are higher than the ~0.97 m jump, so windows
  cannot be jumped or scrambled through and are not extra ingress points.

| Wall | Ground openings | Upper openings |
|---|---|---|
| South `z[7.6,8.0]` | `x[-9.4,-7.8]`, `[-6.2,-4.6]`, `[2.4,4.0]`, `[6.2,7.8]` | `x[-9.4,-7.8]`, `[-6.2,-4.6]`, `[-0.8,0.8]`, `[4.6,6.2]`, `[8.4,10.0]` |
| North `z[-8.0,-7.6]` | `x[-9.4,-7.8]`, `[-6.0,-4.4]`, `[3.4,5.0]`, `[7.2,8.8]` | `x[-9.4,-7.8]`, `[-5.8,-4.2]` (left of ladder B); `[4.2,5.8]`, `[7.6,9.2]` (right of ladder B) |
| West `x[-11.0,-10.6]` | `z[-6.4,-4.8]`, `[-3.8,-2.2]`, `[5.2,6.8]` | `z[-6.4,-4.8]`, `[-1.6,-0.2]`, `[2.4,4.0]` |
| East `x[10.6,11.0]` | `z[-6.9,-5.3]`, `[-2.8,-1.2]`, `[0.8,2.4]`, `[4.4,6.0]` | `z[-6.6,-5.0]`, `[-4.2,-2.6]` (left of ladder C); `[0.6,2.2]`, `[4.6,6.2]` (right of ladder C) |

## 2. Site plan (2D, north at top)

```
                         N (-Z)
        x=-30              x=0               x=30
   z=-30 +---------------------------------------+
         |  [perimeter wall 4 m, not climbable]  |
         |                                       |
         |  [container]   [shed C]     [shed D]  |
         |  (-28..-25,    (-10.5..-5.5, (12.5..  |
         |   -13..-7.5)    -18..-13.2)   17.5,   |
         |                              -16.5..  |
         |                              -11.5)   |
   z=-8  |       +-------------------------+     |
         |       |  MAIN HOUSE 22 x 16     |     |
         |       |  ground 0..3, upper 3.2  |     |
   z= 8  |       +-------------------------+     |
         |  [shed A]             [shed B]         |
         |  (-23..-19, 3..7.5)   (14.2..18.2,     |
         |                        8.4..12.4)      |
         |     [car]                              |
         |  (-7.5..-3.5, 15..16.9) [truck]       |
         |                         (14.5..19.1,   |
         |                          15.8..19.0)   |
         |                          [VAN]        |
         |  S (start)              (extract)     |
         |  (-23.5, 25.5)         (20, 24)       |
   z=30  +---------------------------------------+
                         S (+Z)
```

### Site assets

| Asset | Footprint `(x0..x1, z0..z1)` | Height | Purpose |
|---|---|---|---|
| Perimeter wall | `±29.4..±30` all sides | `4.0` | Arena edge; too tall to scramble |
| Shed A (west) | `-23.0 .. -19.0`, `3.0 .. 7.5` | `2.4` | Scramble-on roof; vent box `-21.4..-20.6, 4.2..5.0`, y `2.4..3.2` |
| Shed B (east) | `14.2 .. 18.2`, `8.4 .. 12.4` | `2.4` | Scramble-on roof; vent box `15.8..16.8, 9.4..10.4`, y `2.4..3.1` |
| Shed C (north-west workshop) | `-10.5 .. -5.5`, `-18.0 .. -13.2` | `2.4` | Scramble-on roof; vent box `-9.0..-8.0, -16.8..-15.8`, y `2.4..3.1` |
| Shed D (north-east garage) | `12.5 .. 17.5`, `-16.5 .. -11.5` | `2.5` | Scramble-on roof; vent box `14.0..15.0, -14.5..-13.5`, y `2.5..3.2` |
| Box truck / trailer | `14.5 .. 19.1`, `15.8 .. 19.0` | `2.4` | Scramble-on roof east of the x=13 route; roof AC box `16.0..17.0, 16.8..17.6`, y `2.4..3.0` |
| Parked car | `-7.5 .. -3.5`, `15.0 .. 16.9` | `1.35` | Front-yard cover |
| Shipping container | `-28.2 .. -24.8`, `-13.0 .. -7.5` | `2.5` | West-yard cover, below ladder A |
| Getaway van | `22.6 .. 25.4`, `21.8 .. 26.2` | `2.0` | Extraction landmark |
| Front hedges | `-4..-2` and `2..4`, `12.0..12.6` | `0.9` | Front approach cover |
| West-side crates | `-13.8..-12.8, 2.3..3.3` and `-14.0..-13.1, 3.8..4.7` | `0.9 / 1.1` | Cover outside west lounge door |
| Back-yard planters | `-8..-4, -12.0..-11.5` and `5..8, -12.5..-12.0` | `0.9` | Rear approach cover |

Player insertion: **`(-23.5, 0, 25.5)`**, facing the house.
Extraction zone: **`(20.0, 0, 24.0)`**, horizontal radius `2.3`, on foot.

### Outside patrol routes (pre-alarm, 3 guards)

| Guard | Index | Weapon | Point A | Point B | Notes |
|---|---|---|---|---|---|
| Front yard | 0 | Rifle | `(2.5, 0, 19.5)` | `(9.5, 0, 19.5)` | South of the front hedges |
| West yard | 1 | Pistol | `(-16.5, 0, 0.0)` | `(-16.5, 0, 10.0)` | Between house and shed A |
| East yard | 2 | Shotgun | `(13.0, 0, 5.0)` | `(13.0, 0, 13.0)` | Between house and shed B |

### Indoor ground-floor patrol routes (pre-alarm, 5 guards)

| Guard | Index | Weapon | Point A | Point B | Notes |
|---|---|---|---|---|---|
| Ground hall | 3 | Rifle | `(-0.3, 0, -2.5)` | `(0.3, 0, 5.5)` | Central hall |
| NW archive | 4 | Rifle | `(-4.8, 0, -1.25)` | `(-2.0, 0, -1.25)` | Clear lane south of the racks |
| SW living | 5 | Pistol | `(-5.4, 0, 0.3)` | `(-5.4, 0, 6.0)` | Clear lane between bookshelf and sofa |
| SE kitchen | 6 | Shotgun | `(2.4, 0, 1.1)` | `(8.0, 0, 1.1)` | South of the island |
| NE dining | 7 | Rifle | `(3.4, 0, -7.0)` | `(3.4, 0, -1.2)` | Clear lane east of the cupboard |

### Second-floor patrol routes (pre-alarm, 3 guards)

| Guard | Index | Weapon | Point A | Point B | Notes |
|---|---|---|---|---|---|
| Vault | 8 | Rifle | `(-8.2, 3.2, -3.1)` | `(-8.2, 3.2, -4.5)` | Vault room, west of the low divider |
| Upper hall | 9 | Pistol | `(-8.5, 3.2, -0.5)` | `(8.5, 3.2, -0.5)` | Main upper hall, clear of the console |
| SW bedroom | 10 | Shotgun | `(-6.6, 3.2, 1.2)` | `(-6.6, 3.2, 6.8)` | Clear lane east of the bed |

All eleven guards (3 outside, 5 ground-floor inside, 3 upper-floor inside) patrol at walking pace and pause
briefly at each end. They alert on seeing the player (line of sight within
`12 m`; `8 m` if crouched), when hurt, when the vault alarm starts, or when a
player shot passes within `2.5 m` of them while they are still patrolling —
even a clean miss alerts that guard immediately. Once alerted they chase,
strafe and fire using Heist fire ranges — rifle `85 m`, pistol `65 m`, shotgun
`50 m` — so they can engage across the `60 x 60 m` site and map corners are
covered; PvE keeps its original shorter ranges.

### Reinforcement spawn corners

`(-27.5, 0, -27.5)`, `(27.5, 0, -27.5)`, `(27.5, 0, 27.5)`, `(-27.5, 0, 27.5)`
(clockwise from north-west). Each wave fills all four corners, one bot per
corner; wave 2 is shifted by two corners (starting at the south-east corner),
so both waves have four bots (`2 rifle, 1 pistol, 1 shotgun`).

## 3. Ground floor (2D, north at top)

```
                         N (-Z)
        x=-11        -3  -1 1   3            x=11
   z=-8  +---------+----+--+--+----+-------------+
         |  NW     | back door |    NE           |
         |  ARCHIVE|    D      |    DINING       |
         |  [racks]| |         |    [table]      |
   z=-3  |   [safe]| |   HALL  |    [cupboard]   |
         |         D |         D                 |
   z=-1  +----+----+ |         |  +----+---------+
         |  SW     D |         D  |    SE         |
         |  LIVING | |         |  |    KITCHEN    |
         |  [bar]  | |         |  |  [island]     |
         |  [sofa] | |         |  |  [table]      |
   z= 8  +--------+-+---D-----+--+---------------+  -> south / front
                    front door
```

Room blocks (clear inside faces):

| Room | Clear area `(x0..x1, z0..z1)` | Doors |
|---|---|---|
| Central hall | `-1.1 .. 1.1`, `-7.6 .. 7.6` | Front `x[-0.9,0.9]`; back `x[-1.0,1.0]`; NW/NE `z[-5.8,-4.6]`; SW/SE `z[0.8,2.2]` |
| NW archive | `-10.6 .. -1.4`, `-7.6 .. -0.8` | Hall door `z[-5.8,-4.6]`; cross door `x[-8.6,-7.6]` |
| SW living | `-10.6 .. -1.4`, `-0.5 .. 7.6` | Hall door `z[0.8,2.2]`; cross door `x[-8.6,-7.6]`; west outside door `z[2.4,4.2]` |
| NE dining | `1.4 .. 10.6`, `-7.6 .. -0.8` | Hall door `z[-5.8,-4.6]`; cross door `x[7.6,8.6]`; east outside door `z[-5.0,-3.2]` |
| SE kitchen | `1.4 .. 10.6`, `-0.5 .. 7.6` | Hall door `z[0.8,2.2]`; cross door `x[7.6,8.6]` |

Exterior ground-wall runs (wall extents `0 .. 3.0`; cut by the ground windows
in §1 into full-height pieces, sills and lintels):

- South `z[7.6,8.0]`: `x[-11,-0.9]`, `x[0.9,11]`
- North `z[-8.0,-7.6]`: `x[-11,-1.0]`, `x[1.0,11]`
- West `x[-11,-10.6]`: `z[-7.6,2.4]`, `z[4.2,7.6]` (door gap `2.4..4.2`)
- East `x[10.6,11]`: `z[-7.6,-5.0]`, `z[-3.2,7.6]` (door gap `-5.0..-3.2`)

Partition segments (all height `0 .. 3.0`):

- Hall west `x[-1.4,-1.1]`: `z[-7.6,-5.8]`, `[-4.6,0.8]`, `[2.2,7.6]`
- Hall east `x[1.1,1.4]`: same three Z spans
- Cross wall west `z[-0.8,-0.5]`: `x[-10.6,-8.6]`, `x[-7.6,-1.4]`
- Cross wall east `z[-0.8,-0.5]`: `x[1.4,7.6]`, `x[8.6,10.6]`

### Ground-floor cover

| Room | Piece | X | Z | Height |
|---|---|---|---|---|
| NW | Rack A / Rack B | `-9.9..-9.3` / `-7.7..-7.1` | `-6.0..-3.4` | `2.1` |
| NW | Crate | `-5.4..-4.2` | `-7.0..-5.8` | `1.0` |
| NW | Safe | `-3.9..-2.7` | `-4.6..-3.4` | `1.4` |
| NW | Low cabinet | `-6.0..-5.0` | `-2.6..-2.0` | `0.9` |
| SW | Bar counter | `-9.4..-6.4` | `1.5..2.0` | `1.0` |
| SW | Sofa | `-8.8..-6.0` | `3.8..4.4` | `1.0` |
| SW | Coffee table | `-8.0..-6.8` | `5.2..6.0` | `0.6` |
| SW | Bookshelf | `-4.2..-3.6` | `1.2..3.0` | `2.1` |
| SW | Planter | `-4.2..-3.6` | `5.2..7.0` | `1.1` |
| SW | Crate | `-6.0..-5.0` | `6.6..7.6` | `1.2` |
| NE | Cupboard | `2.2..2.8` | `-7.4..-6.2` | `2.1` |
| NE | Dining table | `4.2..7.6` | `-4.8..-3.6` | `0.9` |
| NE | Low island | `7.0..9.0` | `-6.2..-5.7` | `1.0` |
| NE | Shelf | `9.4..10.0` | `-7.4..-5.6` | `2.1` |
| NE | Low crates | `5.2..6.2` | `-2.8..-1.8` | `1.1` |
| SE | East counter | `9.9..10.6` | `0.3..6.4` | `0.95` |
| SE | Fridge | `8.5..9.5` | `0.8..1.5` | `2.0` |
| SE | Island | `4.8..8.0` | `2.6..3.6` | `0.95` |
| SE | Dining table | `2.4..4.4` | `4.8..6.8` | `0.9` |
| SE | West counter | `1.4..1.9` | `2.8..6.8` | `0.95` |

## 4. Second floor (2D, north at top)

```
                         N (-Z)
                       B (ladder in at x=1)
        x=-11   -3.2 -0.6 0.6 3.0 3.3  7.4        x=11
   z=-8  +------+--------+---+----+----+-----------+
         |      |  NORTH  D  |  NE BEDROOM        |
         |VAULT |  HALL   |  |  [bed] [wardrobe]  |
         | [cash]         |  |                    |
         |      D         |  |                    |
   z=-2.7|------+----D----+--+----D---------------|
         |             MAIN UPPER HALL       C (in)|
         |  [console]                            |
   z=0.2 |--D------D-----+D+-----D---------------|
         | SW BEDROOM | CORRIDOR | SE LOUNGE     |
         | (A in at   | [crates] | [sofa]        |
         |  west)     D          D               |
   z=8   +------------+----------+---------------+
```

Main upper hall: clear `x[-10.6,10.6]`, `z[-2.4,0.2]` (`2.6 m` wide).
North hall / vault vestibule: clear `x[-2.9,3.0]`, `z[-7.6,-2.7]`.
Vault room: clear `x[-10.6,-3.2]`, `z[-7.6,-2.7]`.
Vault point: **`(-6.9, 3.2, -5.15)`**, loot radius `2.2 m` (3D distance, so it
cannot be looted from the ground floor below). Loot takes **3 bags × 0.8 s =
2.4 s** of standing in the radius.

South rooms: SW bedroom clear `x[-10.6,-1.4], z[0.5,7.6]`; SE lounge clear
`x[1.4,10.6], z[0.5,7.6]`; central corridor clear `x[-1.1,1.1], z[0.5,7.6]`
(`2.2 m` wide, with two staggered crates: the first hugs the west side and the
second the east side, forcing a `1.3 m` slalom through the corridor).

Exterior upper-wall runs (wall extents `3.2 .. 6.2`; cut by the upper windows
in §1 into full-height pieces, sills and lintels):

- South `z[7.6,8.0]`: full `x[-11,11]`
- North `z[-8.0,-7.6]`: `x[-11,0.0]`, `x[2.0,11]` (opening for ladder B)
- West `x[-11,-10.6]`: `z[-7.6,5.0]`, `z[7.0,7.6]` (opening for ladder A)
- East `x[10.6,11]`: `z[-7.6,-2.0]`, `z[0.0,7.6]` (opening for ladder C)

Partition segments (all height `3.2 .. 6.2`):

- Hall north wall `z[-2.7,-2.4]`: `x[-10.6,-0.6]`, `x[0.6,6.0]`, `x[7.4,10.6]`
  (door gaps `x[-0.6,0.6]` to north hall and `x[6.0,7.4]` to NE bedroom)
- Vault east wall `x[-3.2,-2.9]`: `z[-7.6,-5.8]`, `z[-4.4,-2.7]` (vault door gap `z[-5.8,-4.4]`)
- North hall east wall `x[3.0,3.3]`: `z[-7.6,-2.7]`
- Hall south wall `z[0.2,0.5]`: `x[-10.6,-4.0]`, `x[-2.8,-1.1]`, `x[1.1,2.8]`, `x[4.0,10.6]`
  (gaps: SW bedroom `-4.0..-2.8`, corridor `-1.1..1.1`, SE lounge `2.8..4.0`)
- Corridor west wall `x[-1.4,-1.1]`: `z[0.5,4.0]`, `z[5.2,7.6]` (door gap `z[4.0,5.2]` to SW bedroom)
- Corridor east wall `x[1.1,1.4]`: `z[0.5,4.0]`, `z[5.2,7.6]` (door gap `z[4.0,5.2]` to SE lounge)

### Second-floor cover / vault dressing

| Room | Piece | X | Z | Height (from `y=3.2`) |
|---|---|---|---|---|
| Vault | North shelf | `-9.8..-5.0` | `-7.4..-6.8` | `0.8` |
| Vault | Cash crate | `-9.6..-8.6` | `-5.8..-4.8` | `0.8` |
| Vault | Cash crate | `-4.6..-3.8` | `-6.6..-5.6` | `0.9` |
| Vault | Low divider | `-6.0..-4.8` | `-4.0..-3.4` | `0.9` |
| NE bedroom | Bed | `4.0..5.8` | `-7.0..-5.0` | `0.8` |
| NE bedroom | Wardrobe | `8.8..9.8` | `-7.2..-5.8` | `2.1` |
| NE bedroom | Dresser | `7.8..9.8` | `-3.5..-3.0` | `1.0` |
| NE bedroom | Crate | `4.0..5.0` | `-4.0..-3.2` | `0.9` |
| SW bedroom | Bed | `-9.6..-7.0` | `5.6..7.2` | `0.7` |
| SW bedroom | Dresser | `-9.8..-8.8` | `2.4..3.8` | `1.1` |
| SW bedroom | Wardrobe | `-4.0..-3.0` | `5.8..7.2` | `2.1` |
| SW bedroom | Low table | `-6.0..-4.8` | `2.8..4.0` | `0.9` |
| SE lounge | Sofa | `5.4..8.6` | `4.6..5.2` | `1.0` |
| SE lounge | Table | `6.2..7.4` | `2.8..3.6` | `0.7` |
| SE lounge | Cabinet | `2.2..2.8` | `6.0..7.4` | `2.1` |
| SE lounge | Shelf | `9.8..10.6` | `2.0..5.0` | `1.1` |
| SE lounge | Crate | `3.0..4.0` | `2.0..3.0` | `0.9` |
| Main hall | Console | `4.8..6.4` | `-1.9..-1.3` | `0.9` |
| Corridor | Crate 1 / 2 | `-0.9..-0.2` / `0.2..0.9` | `2.2..2.8` / `5.8..6.4` | `0.9` |

### Ladders and ingress summary

| Ladder | Base on face | Normal | Top | Landing | Route into vault |
|---|---|---|---|---|---|
| A (west) | `(-11.0, 0, 6.0)` | `(-1, 0, 0)` | `3.2` | `(-10.55, 3.2, 6.0)` in SW bedroom | SW bedroom → corridor door → corridor → hall → north hall → vault |
| B (north) | `(1.0, 0, -8.0)` | `(0, 0, -1)` | `3.2` | `(1.0, 3.2, -7.55)` in north hall | North hall → vault door directly |
| C (east) | `(11.0, 0, -1.0)` | `(1, 0, 0)` | `3.2` | `(10.55, 3.2, -1.0)` in main hall | Hall → north hall → vault |

Ground ingress points: front door, back door, west lounge door, east dining
door. Upper ingress points: ladders A, B and C. That is **seven building
ingress points** in total.

## 5. Heist loop

1. **Infiltrate** — start at the south-west corner, avoid or clear patrols,
   enter through a ground door or climb a ladder to the second floor.
2. **Reach the vault** — the vault is the north-west room on the second floor.
3. **Take the money** — standing within the vault radius fills three bags over
   `2.4 s`. The first fill starts the alarm and schedules reinforcements.
4. **Reinforcements** — wave 1 (4 bots) arrives `1.5 s` after the first loot
   tick; wave 2 arrives `6.0 s` after wave 1. Both spawn across the four map
   corners and are alerted. Only two waves; the pressure is on the clock.
5. **Escape** — with all three bags full, reach the extraction zone beside the
   van. Bags can be filled while taking fire; leaving the vault pauses the bag
   fill but keeps alarm, bots and waves running.
6. **Win/lose** — extraction wins; reaching 0 hp fails immediately. **No
   revives and no respawns** — neither the player nor dead guards return.

### Score and HUD

- `score = max(0, 50_000 - 500 × elapsed_seconds)` where `elapsed` is time
  from heist start until extraction. The live value is shown top-right; a
  failed heist scores `0`.
- HUD: timer `M:SS` top-centre, three bag silhouettes top-left (partial fills
  show the bag currently being filled), bot health bars as in PvE, red alarm
  pulse while the alarm is live, and a gold diamond marker over the current
  objective (vault before escape, van after).
- End screen: dark overlay with a gold medal (win) or red X (fail); the shell
  overlay gives the result and lets the player restart by choosing Heist again.
- Death: `HEIST_FAILED`; `step_heist` freezes the scene, so `dead_t` never
  counts down to a revive. No second wind, no respawn, no retry from inside the
  run.

## 6. Designer task split (check each against the 2D plans above)

Each task is implemented and tested independently against the coordinate
tables, so a builder can verify their piece against the plan before the next
task starts.

| Task | Owner | Scope | Plan checks before handing off |
|---|---|---|---|
| D1 — Site and exterior | Map designer | Perimeter, sheds A/B/C/D, box truck, van, car, container, hedges, yard cover, vent/AC boxes, ladder A/B/C bases | Shed and truck footprints/heights match §2; each roof (sheds A–D and the truck) is `≤ 2.6 m` above ground and free of blocking overhead solids, with clear standing room beside its vent/AC; no asset overlaps another; start and extraction circles are clear |
| D2 — Ground floor | Map designer | Exterior shell y `0..3` with 15 window openings, partitions, ground cover, 4 ground doors, 5 indoor patrol routes | Every room is reachable from the front and back doors via the 1 m grid clearance check; all five indoor patrol routes (hall, NW, SW, SE, NE) are clear for a 0.35 m body; all door gaps ≥ `1.2 m`; no cover blocks a hall or door lane; ground window openings match §1 and their sills are not climbable; all solids touch/nest without overlapping |
| D3 — Second floor | Map designer | Slab, outer walls y `3.2..6.2` with 16 window openings, roof, partitions, vault, cover, ladder openings | Each ladder landing is supported at `y=3.2`, has standing room and a route to the vault point; all rooms reachable; no cover blocks any door; upper window openings match §1 (clear of ladder gaps and partitions); overlap check passes; roof blocks overhead space |
| D4 — Rules and loop | Gameplay engineer | `Heist` state, loot, alarm, waves, extraction, score, no-revive death | Start/finish points match §1–§2; loot radius and bag time match §4–§5; wave counts and delays match §5; score formula matches §5 |
| D5 — Patrol / reinforcement AI | Gameplay engineer | Patrol, vision alert, near-miss alert within `2.5 m`, alarm alert, no respawn, wave spawn corners | All 11 patrol endpoints (3 outside + 5 ground-floor indoor + 3 upper-floor indoor) match the patrol tables in §2 and §4 and every route is clear on the plan; alert radii, near-miss radius, wave spawn corners and Heist fire ranges (`85 / 65 / 50 m`, PvE unchanged) match §2; dead heist bots never respawn |
| D6 — HUD / shell | UI engineer | Timer, bags, alarm, objective marker, end overlay, Heist mode button and `?mode=heist` | HUD states map one-to-one to the loop states in §5; Heist button/query starts mode `2`; end overlay reports win vs fail |
| D7 — Regression and docs | Verifier | Heist tests, range/PvE regression, full suite, README, `play.html` rebuild | All tests pass; render stays under 30,000 vertices with all guards and both waves alive; headless browser shows all three mode buttons and the heist start frame |
