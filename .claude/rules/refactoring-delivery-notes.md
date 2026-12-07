---
paths:
  - "**/Core/**"
  - "**/View/**"
---

## Delivery notes — R2.8d, R3, R4, R5

> Verbose implementation notes for completed refactoring steps.
> For the compact step tables, see `refactoring-plan.md`.
> For R6 detailed prompts, see `PROMPTS-CLAUDE-CODE-R6.md` in project root.

---

### R2.8d — decided (2026-07-21): silent settle at board load

`GravitySystem.Settle()` resolves the freshly generated board to a stable rest state in
`LoadLevel()` **before** play — no telegraph, no burst, no shockwave, no crush. This kills the
reported symptom: the board no longer demolishes itself before the player moves. Pinned by
`Settle_DropsUnsupportedChunk_WithoutBursting`,
`Settle_LeavesBoardAtRest_NoWobbleOrBurstOnNextTick`,
`Settle_StacksFallingChunks_WithoutOverlap`.

**Deliberately left as-is:** the *in-play* shockwave cascade (a player-caused burst still erases
neighbor blocks and can chain — §15.1's 78-bursts-per-run mechanism). The designer chose the
settle-only route; the shockwave keeps its block-erasing bite during play. If late-game runs still
over-supply air once R2.8c pacing is finished, the next lever to consider is the shockwave scope or
`BurstFallThreshold` — but re-measure with the playtest harness first, since the board no longer
self-destructs at load and the old §15.1 numbers were taken on one that did.

**Separately, §5.2 dev 5 is resolved:** the shockwave ring no longer damages the avatar (only the
chunk footprint crushes), so a correct dodge is never punished.

---

### R3.1-R3.4 delivered 2026-07-26

`EndlessManager` (§6.3) owns absolute depth, the drain ramp and segment chaining; the View flow
is wired and play-mode verified (§5.15); the steady-state terrain was measured against the campaign
and retuned (§15.7); the Daily Dig ships as a date→seed function (§6.6). **Endless and the Daily
Dig are playable** from the main menu ("Sans fin" / "Défi du jour", with "Menu principal" to
switch back). Only **R3.5 (leaderboard)** is left, and it is a separate ASP.NET Core project rather
than Unity work.

---

### R4 delivered 2026-07-28, all 10 steps in one session

`DiamondSystem` (§6.4) owns collection tracking and the campaign gate; placement is
deterministic-exact in campaign and probabilistic in endless (§5.8); the View layer (HUD counter,
VFX sparkle, audio chime, and a shader-driven tile shine that wasn't in the original plan) is
fully wired and confirmed live in the Unity Editor via UnityMCP — not just compiled. The
hand-authored tutorial showcase (§5.14) also got a Diamonds chamber demonstrating the mechanic
before campaign level 1. Test suite: 232 → **260**.

**One real bug found along the way:** `BoardView.VisualFor()` had no case for `CellType.Diamond`
and silently rendered it as an empty cell — nobody had touched board rendering until R4.10 needed
the shine material, so it went unnoticed through R4.1-R4.9. Fixed alongside the shader (§5.10).

#### R4 step details

| Step | Notes |
|---|---|
| R4.1 | IsDrillable true, CanFuse false, DrillResult Empty (automatic). StreakTracker neutral (automatic via CanFuse). 6 new tests (BlockTypesTests + StreakTrackerTests) |
| R4.2 | Init, NotifyCollected, IsComplete, events. 7 new (`DiamondSystemTests`) |
| R4.3 | Same pattern as AirCapsuleLiberated. 1 new (`Shockwave_LiberatesDiamond`) |
| R4.4 | Same pattern as AirCapsuleLiberated. 2 new (liberated + no-diamond-no-fire) |
| R4.5 | `ScoreSource.Diamond` added. 3 new + `Score_AccumulatesAcrossEverySource` updated |
| R4.6 | `NotifyAvatarPosition` gained `bool diamondsComplete = true`. Levels with 0 diamonds: default keeps the gate open. 3 new |
| R4.7 | Exact per-level count in campaign (`PlaceDiamonds`), flat 2% per-cell roll in endless (`DiamondRate`). 9 new |
| R4.8 | Integration — 258/258 PlayMode tests + live play-mode verification (score +150, HUD updated) |
| R4.9 | Diamond counter "💎 2/5" (campaign) / "💎 7" (Endless, per-segment — §5.9 deviation). Visual check |
| R4.10 | Diamond collect sparkle + chime SFX; **BoardView + new `DiamondShine` shader** for persistent shimmer on undrilled diamonds (added on request, not originally scoped). Visual/audio check |

---

### R5 — Enemies + Arcade polish — delivered 2026-09-01

> **v3.1 arcade pivot** simplifies R5: 2 enemy types (Crawler + Boomer) instead of 3, no diamond
> gate rework needed (diamonds are already optional in scoring — just remove the CampaignManager
> gate check), plus three arcade-feel changes (streak vertical-only, drill air restore, bomb
> fuse 1.5s, score gate).

#### R5.1 — StreakTracker vertical-only

No direction enum existed anywhere in Core — `AvatarModel.TryDrill` only ever took raw `(dx, dy)`.
Added `DrillDirection { Up, Down, Left, Right }` (`Core/DrillDirection.cs`) and had `TryDrill`
derive it from `(dx, dy)` (`dy>0` → Down, matching `GridPos.Below`'s `Y+1`).
`AvatarModel.Drilled` grew a third parameter (`Action<GridPos, CellType, DrillDirection>`), which
rippled to every subscriber: `GameBootstrap`, `AudioManager.OnDrilled`, `VfxManager.OnDrilled`, and
the `tools/playtest` harness (`Avatar.Drilled` lambda). `StreakTracker.NotifyDrill` now early-returns
on any non-`Down` direction before the existing streak-neutral (`CanFuse()`) check — a lateral or
upward drill never reaches the color comparison at all. All pre-existing `NotifyDrill` call sites
(11 `StreakTrackerTests`, the tutorial-showcase streak test, `GameBootstrap`, the playtest harness)
now pass `DrillDirection.Down` to keep their prior behavior. 263/263 PlayMode tests pass.

#### R5.2 — AirSystem drill restore

`AirSystem.DrillRestoreAmount = 0.5f`, matching the unit convention every other restore constant
already uses (`BurstRestoreAmount = 0.5f`, `CapsuleRestoreAmount = 6f`, etc. are percentage-POINTS
added directly by `Restore(amount)`, not fractions of `MaxAir`). Wired into `GameBootstrap`'s
`Drilled` handler right after `NotifyDrill` and before `AwardDrill` — matching the §7 pseudocode
order exactly. `RestoreEconomy_IsSmallRelativeToDrain` gained a third assertion
(`DrillRestoreAmount <= BurstRestoreAmount`) since drill restore ties Burst as the smallest source —
the survival floor, not a shortcut. 266/266 PlayMode tests pass.

#### R5.3 — BombSystem fuse 1.5s

`BombSystem.FuseDuration` 2.5f → 1.5f. No test edits needed: every fuse-timing test already ticks
`BombSystem.FuseDuration + 0.01f` rather than a hardcoded literal (2.5 was never inlined), so all 16
detonation tests plus the tutorial-board bomb-chain test adapted automatically. Verified the fuse
telegraph (§5.10 `VfxManager`, §5.11 `AudioManager`) stays correct at the new tempo: both
`OnFuseProgress` handlers key off the normalized `frac` (0→1) that `BombSystem` already computes as
`1f - (remaining / FuseDuration)` — the beep-index quadratic (`floor(frac² × fuseBeepSteps)`) and
the glow halo never reference the duration directly, so they compress into the shorter fuse rather
than breaking. Fixed one stale doc reference (`hollow-lines-gdd-v3.md` §11 pseudocode still said
"2.5 s fuse"). 266/266 PlayMode tests pass (no new tests — a constant-only change).

#### R5.4 — CampaignManager score gate

`NotifyAvatarPosition`'s third parameter changed from `bool diamondsComplete = true` to
`int currentScore = int.MaxValue` — the `int.MaxValue` default always clears `ScoreMinimumForLevel`,
preserving the exact backward-compat behavior the old `true` default gave (tutorial showcase and any
caller that doesn't care about the gate keeps depth as the only requirement). `ScoreMinimumForLevel`
is a new static method (no state, easy to unit test directly). `GameBootstrap` now passes
`_scoreSystem.Score`; `_diamondSystem` is untouched otherwise — diamonds are still placed and
collected (§6.4), they just feed the score gate as +150 pts each instead of gating directly. The 3
old diamond-gate tests were replaced with 7 score-gate tests (block/pass/catch-up/tutorial-no-gate/
depth-still-required/default-bypass/table-values) — net +4. Also fixed a stale doc comment in
`StrateGenerator.DiamondCountForLevel` that still described diamonds as gating. 270/270 PlayMode
tests pass.

#### R5.5 — EnemyType + EnemyEntity

Three new files, no functional tests (pure data structures, per dev instruction) — compile-checked
and the full 270/270 suite re-run to confirm no regression. `EnemyType.cs` (Crawler, Boomer) and
`KillMethod.cs` (Crush, Burst, Bomb — didn't exist yet) are plain enums. `EnemyEntity.cs` is a
separate file, not folded into `EnemyType.cs` — it's a distinct data structure, matching the
one-type-per-file convention `GridPos.cs`/`DrillDirection.cs` already use. Implemented as an
immutable `readonly struct` with `With*`/`Activated()`/`Killed()` methods that return a new value,
the same pattern `GridPos.Offset()` uses (no `with`-expression: plain structs don't support that
syntax, only C# 9+ records/record structs do, and this project's other value types are plain
structs) — `EnemySystem` (R5.6+) will own the authoritative copy and replace it wholesale on each
state change. `Health` is always 1 for both current types (both die in one hit) but is carried on
the struct so a future tougher enemy doesn't need a shape change. Drive-by fix: `CellType.cs`'s doc
comment for `Bomb` still said "2.5 s fuse" (stale since R5.3).

#### R5.6 — EnemySystem core lifecycle

`EnemySystem.cs` — spawn, activate, query, kill-by-crush/burst/bomb, `Reset()`. Two deliberate
deviations from the original §6.5 API sketch:

- **`NotifyBombBlast` takes `chainMult` as an explicit parameter** (`NotifyBombBlast(List<GridPos>
  blastCells, int chainMult)`), not the bare `NotifyBombBlast(List<GridPos>)` the doc drafted. The
  §7 pseudocode's alternative — `EnemyKilled` fires, then GameBootstrap looks up
  `BombSystem.LastChainMult` to compute the Boomer's parent bonus — would need a "last chain mult"
  field that doesn't exist on `BombSystem` today and adds a second read after the event instead of
  carrying the value on the call that already has it. Since the caller (whoever resolves the blast)
  already knows the chain multiplier at the point it calls in, passing it straight through is
  simpler and matches how `NotifyBurst` already receives `fallDist` directly.
- **`SpawnEnemy` returns the new `int` id** in addition to firing `EnemySpawned` with it — the event
  alone forces every caller (including every test) to capture it via a closure just to reference the
  enemy again. Non-breaking, same id either way.

`KillMethod.Crush` never fires `BoomerDetonated` — only Burst and Bomb kills amplify (§6.5); a
Boomer crushed by a landing chunk just dies like a Crawler would. Dormant enemies die exactly like
active ones to crush/burst/bomb (only avatar CONTACT, R5.10, will check `IsActive`) — the dev's
initial test list had this backwards and self-corrected mid-prompt; implemented per the correction.
19 new tests, 289/289 PlayMode tests pass.

#### R5.7 — Crawler movement

`EnemySystem.Tick(dt, grid, avatarPos)` — only active Crawlers move; dormant ones and every Boomer
are untouched. Movement state (Direction, Timer) lives in a private `CrawlerState` class keyed by
id, NOT on `EnemyEntity` — the public struct has no notion of "which way it's walking" (§6.5 didn't
ask for one), so adding it there would leak Crawler-only concerns onto every enemy type. Default
heading is right (`CrawlerMoveInterval = 0.8f`, a public const so tests and the future GameBootstrap
wiring share one source of truth). Bounce logic: blocked ahead (`col < 0`, `col >= grid.Width`, or
`grid.IsSolid`) flips `Direction` and retries once in the same interval — a Crawler pinned between
two walls just stays put rather than oscillating in place every tick. `state.Timer` is a `while`
loop (not `if`), so a dt larger than 0.8s steps multiple cells in one `Tick` call, matching how
`AvatarModel.Tick`'s fall clock handles a big frame. Dead Crawlers' `CrawlerState` entries are
removed in `KillInZone` (mirrors `AudioManager`'s fuse-index cleanup on detonation) so the
dictionary doesn't accumulate stale entries over a long run. 5 new tests, 294/294 PlayMode tests
pass.

#### R5.8 — Boomer death explosion (biggest deviation of R5)

**`EnemySystem` now takes `GridModel` via its constructor.** The dev's spec describes the Boomer
blast as EnemySystem's OWN behavior ("quand un Boomer est tué, il explose" — destroys blocks,
liberates capsules/diamonds, chain-kills other enemies), not something GameBootstrap assembles from a
bare `BoomerDetonated` event. That requires read/write grid access at kill-time, and the established
pattern for a Core system that needs one (`GravitySystem`, `BombSystem`) is constructor injection,
not a per-call parameter — so `EnemySystem(GridModel grid)` replaces the parameterless constructor,
and `Tick` dropped its now-redundant `GridModel grid` parameter (uses the stored field instead;
every R5.6/R5.7 test updated — 24 call sites, `new GridModel(10, 10)` for the ones that don't
otherwise need a real board). §6.5 and §7 above are resynced to the new constructor/Tick signatures.

Every kill (zone-based or chain-cascaded) now funnels through one `KillOne(enemy, method,
boomerBonus, chainDepth)` — the single choke point that decides whether a Boomer detonates
(`boomerBonus.HasValue && chainDepth <= BoomerChainCap`). `DetonateBoomer` applies a radius-1
cardinal cross using the SAME block-result table as `BombSystem.Blast` (`Core/BombSystem.cs`)
with ONE deliberate difference: **Bomb cells are left completely untouched** — not armed, not
destroyed — because arming them would open a second, uncapped chain reaction through real bombs
that `BoomerChainCap` was never designed to bound (the dev's own stated reason: "pour éviter les
boucles infinies"). Two new events, `AirCapsuleLiberated`/`DiamondLiberated`, mirror
`BombSystem`'s naming exactly so the future GameBootstrap wiring (§7) is a straight copy-paste of
the bomb-liberation pattern.

**No avatar-hit code exists anywhere in the Boomer blast path** — that's the actual mechanism
behind "the explosion never hurts the avatar": there's nothing to wire wrong, because nothing
checks avatar position at all. `AvatarHitByEnemy` stays declared-but-unfired (R5.10 still owns it).

Chain depth: the Boomer directly killed by a burst/bomb is depth 1 and always detonates if it has
a bonus; each Boomer its blast kills is one depth deeper. Verified end-to-end with a 4-Boomer line
(A→B→C→D): killing A cascades through B (depth 2) and C (depth 3, at the cap) but D (depth 4)
dies without detonating — exactly 3 `BoomerDetonated` events, 4 `EnemyKilled` events.

9 new tests (the 10th requested case — "Boomer killed → BoomerDetonated fires" — was already
pinned by two R5.6 tests, not duplicated). 303/303 PlayMode tests pass.

#### R5.9 — Activation rules

Three activation entry points, all funneling through one private `ActivateAdjacent`/
`ActivateDormantAt` pair (mirrors `BombSystem.ArmAdjacent`/`TryArm` exactly — same
four-cardinal-neighbor shape, same "no-op if nothing dormant is there" contract):

- `NotifyAdjacentDrill(GridPos)` — wakes a dormant enemy adjacent to a drilled cell.
- `NotifyBurst`/`NotifyBombBlast` — now ALSO call `ActivateAdjacentToZone` on the full effect zone
  (burst footprint ∪ shockwave ring, or the blast cells) before resolving kills. An enemy just
  outside the zone wakes up without necessarily being the one that dies — verified explicitly:
  `NotifyBurst_ShockwaveAdjacentToDormantEnemy_ActivatesIt` asserts the Crawler is BOTH active AND
  still alive, since it's adjacent to a shockwave cell, not inside it.
- `ActivateInViewport(int minRow, int maxRow)` — Endless has no per-board activation event (there's
  no "drilled" or "burst" to hook), so this is a direct row-range sweep GameBootstrap calls from
  the camera's current view bounds. Inclusive both ends.

Reused `ActivateEnemy(id)` itself (not a duplicate mutation) for every trigger, so the dormant/
already-active/dead guards and the `EnemyActivated` event only exist in one place. 6 new tests,
309/309 PlayMode tests pass.

#### R5.10 — Avatar collision

One check appended to the existing Crawler loop in `Tick` — no new loop, no new per-frame
grid/enemy scan. The loop already filters to `IsAlive && IsActive && Type == Crawler` before doing
anything (movement included), so "only active Crawlers deal contact damage" and "dormant enemies
never deal contact damage" both fall out of that SAME filter for free — a Boomer or a dormant enemy
never reaches the new `if (enemy.Position == avatarPos)` line at all, there's no separate branch to
get wrong. The check runs after the movement `while` loop and reads the (possibly just-updated)
position, so it catches both directions of contact: a Crawler stepping onto the avatar's cell
mid-`Tick`, and the avatar having walked onto a Crawler that didn't move at all that frame.

**`AvatarHitByEnemy` fires on every overlapping frame, not just the first** — by design, per the
dev's note that HealthSystem's i-frames are what make repeated contact harmless. De-duplicating
here would be redundant with that cooldown and would need EnemySystem to track "have I already hit
the avatar this overlap", state it has no other reason to keep. 5 new tests, 314/314 PlayMode
tests pass.

#### R5.11 — ScoreSystem enemy scoring

`ScoreSystem.AwardEnemyKill(EnemyType, int bonus = 1)` and `AwardBoomerBlast(int blocksDestroyed,
int parentBonus)`, plus `ScoreSource.EnemyKill` / `.BoomerBlast`. `AwardBoomerBlast` deliberately
reuses `BombPointsPerBlock` rather than a new constant — the dev's own framing ("scores like a
bomb") and the §8 table's formula both point at the SAME 25-per-block rate, not a parallel one that
could drift out of sync at the next balance pass. Both bonus parameters clamp to a minimum of 1
(matching `AwardBomb`'s `chainMult` clamp) — a plain crush kill or an unscaled blast still pays out,
it just doesn't multiply. `Score_AccumulatesAcrossEverySource` grew the two new calls, 1030 → 1430.
10 new tests, 324/324 PlayMode tests pass.

#### R5.12 — GameBootstrap wiring

Items 1 and 2 of the request were already done (R5.1/R5.2 shipped the drill direction +
`RestoreDrill`, R5.4 shipped the score gate) — only `_enemySystem.NotifyAdjacentDrill(pos)` was
missing from the drill handler. The rest needed **four Core additions, because the §7 draft
referenced three members that never existed**:

- **`GravitySystem.LastShockwaveCells`** (new). The draft read this inside the `ChunkBurst`
  handler, but the ring was computed AFTER `ChunkBurst` fired — a naive property would have handed
  every burst the PREVIOUS burst's ring. `ResolveBurst` now computes the ring *before* firing the
  event (its effects still apply after, so the documented crush → land → burst → shockwave order is
  unchanged). Chosen over widening the `ChunkBurst` event because that event has five subscribers
  and only one wants the ring. It is only valid during the event — the XML doc says "never poll it".
- **`BombSystem.BlastResolved(List<GridPos> cells, int chainMult)`** (new). Nothing exposed which
  cells a blast touched. `Blast()` now appends every in-bounds cell it reaches to a list (plus the
  bomb's own centre), fired next to `BombScored`.
- **`EnemySystem.EnemyKilled` gained the bonus** (`id, type, method, bonus`). The draft had
  GameBootstrap `switch` on `KillMethod` and read `_gravity.LastFallBonus` /
  `_bombSystem.LastChainMult` — two more fields that don't exist, and an out-of-band read that only
  works while the handler runs inside the originating resolution. EnemySystem already holds the exact
  value at kill time, so it just passes it along.
- **`EnemySystem.BoomerDetonated` gained the block count** (`pos, parentBonus, blocksDestroyed`)
  and now fires AFTER the blast resolves, mirroring `BombSystem`'s `BombScored`. **The request
  asked GameBootstrap to apply the Boomer blast to the grid; it must not** — R5.8 already does that
  inside EnemySystem, so re-applying would double-destroy. GameBootstrap only scores it.

Also wired `ActivateEnemiesInView()` (Endless only) to complete R5.9's contract — it derives the
visible row band from the camera's un-shaken centre ± orthographic size, rounded outward.

**⚠️ No enemy actually spawns yet.** `SpawnEnemiesForBoard()` is deliberately an empty, documented
hook: enemies are ACTORS, not CellTypes (§6.5), so they have no map character and *cannot* appear
in the generated `rows` — `GridModel.FromStringMap` throws on unknown characters. R5.13 therefore
has to hand placements over out-of-band.

#### R5.13 — StrateGenerator enemy placement

`StrateGenerator.PlaceEnemies(board, level, rng)` + `CrawlerCountForLevel` / `BoomerCountForLevel`
(§9 table), and R5.12's empty `SpawnEnemiesForBoard()` hook is now filled — **enemies actually
spawn in campaign play from level 6.**

**The board is NOT mutated** — enemies are ACTORS with no map character, and writing one into `rows`
would make `GridModel.FromStringMap` throw. So `PlaceEnemies` is pure — it reads the board and
returns coordinates, pinned by `PlaceEnemies_DoesNotMutateTheBoard`.

**Spacing is enforced by construction, not by rejection sampling**: each enemy claims a whole row,
and rows within `MinEnemyRowSpacing` (3) of a used one are skipped. That makes the hard constraint
unfalsifiable rather than probabilistic, and sidesteps any retry loop. The two soft preferences —
Boomers within `BoomerBombProximity` (2) rows of a buried bomb, Crawlers in rows with
`CrawlerLateralSpace` (3) or more empty cells — are implemented as *ordering*, not filtering:
preferred rows shuffle to the front, everything else follows as fallback, so the per-level count is
always met. Boomers are placed first because "near a bomb" is the narrower preference. GameBootstrap
seeds placement from the level (`level * 0x85EBCA6B`) so a level's enemies are as deterministic as
its board, but on a different constant so the two streams aren't locked in step.

Campaign only: **Endless placement is explicitly deferred to R6**. 9 new tests, 333/333 pass.

#### R5.14 — HUDView enemy popups

Two new popup cases on the existing `OnScore` switch, no new plumbing — `ScoreSource.EnemyKill`
→ "+100 CRAWLER!" / "+450 BOOMER! ×3", `ScoreSource.BoomerBlast` → "+200 BOOM!". Two new colors
so all five celebrations stay tellable apart at a glance: lime for a kill, violet for a Boomer
blast.

**`ScoreEvent` carries no enemy type — the popup recovers it by arithmetic.** `Detail` is the kill
bonus and `AwardEnemyKill` computes `Points = basePoints × bonus`, so `Points / Detail` lands
exactly on `CrawlerKillPoints` (100) or `BoomerKillPoints` (150). Integer division is exact.

One guard: a Boomer that detonates in open air destroys 0 blocks → "+0 BOOM!". `BoomerBlast`
popups are suppressed at 0 points.

#### R5.15 — VfxManager enemy effects

Four effects: Crawler death (8 small olive particles, 0.28 s), Boomer death (18 bright orange
particles radiating evenly + its own `SpawnRipple`, 0.5 s), Crawler wake flash (one-shot expanding
pale square), and the Boomer's standing halo.

**The Boomer glow reuses the bomb-fuse material** (`EnsureFuseMaterial`, the additive radial glow
from §5.10) — a Boomer is a bomb with legs. It pulses ~1.5 Hz, deliberately slower and calmer than
a lit fuse (which races from 2.5 → 12 Hz).

**The events don't carry enough to draw with, so the view caches positions.** `VfxManager` keeps an
id → (type, cell) marker cache, seeded from `EnemySpawned` and refreshed from `GetAllAlive()` on a
**0.2 s timer** rather than per frame: `GetAllAlive()` allocates a fresh list, and a Crawler only
steps every 0.8 s, so 0.2 s is always well inside one move at 5 allocations/second instead of 60.

One edge case: a Boomer killed by a plain crush never detonates (§6.5), so `BoomerDetonated` never
fires — `OnEnemyKilled` covers that path explicitly.

#### R5.16 — AudioManager enemy SFX

Four procedural clips, one shared `_enemySource`, wired in `AudioManager.Rewire()`. The two
activation cues sit at opposite ends of the register on purpose: a Crawler chirps HIGH (something
small just started moving toward you), a Boomer boops LOW (something heavy woke up).

**The Boomer boom is built from `SfxSynth.Shatter` tuned the opposite way to the chunk burst** —
mostly TONE (`noiseMix: 0.35`) at 70 Hz with a heavy low-pass (`0.06`), so it lands round and
bass-heavy rather than crackly. That is exactly what separates it from the bomb blast, which is
pure `Noise` at a much brighter low-pass (0.25).

**Verified by measuring the generated waveforms, not by ear:**

| clip | length | zero-crossings/s |
|---|---|---|
| Crawler wake (Tone 1500 Hz) | 0.100 s | 2 990 (≈1 495 Hz ✓) |
| Crawler death (Noise) | 0.150 s | 13 213 |
| Boomer wake (Tone 150 Hz) | 0.200 s | 295 (≈147 Hz ✓) |
| **Boomer boom** | 0.300 s | **337** |
| *bomb blast (for contrast)* | 0.349 s | *10 884* |

The Boomer boom is **32× darker than the bomb blast**.

#### R5.17 — EnemyView (R5 feature-complete)

`View/EnemyView.cs`: one SpriteRenderer per living enemy, parented under the BoardView GameObject
so it's torn down with the board on the next `LoadLevel()`. Created *before*
`SpawnEnemiesForBoard()` so it receives every `EnemySpawned`.

**Sorting order 8 — above the tiles (0) and exit glow (1), below the avatar (10).** When a Crawler
walks onto the driller's cell, the driller stays visible at the exact moment contact damage fires.

Dormant vs active is the whole visual language: dormant is `dormantAlpha` (0.4) and *perfectly*
still; waking is what makes it opaque and starts it moving. The Crawler shuffles (lateral wiggle +
a half-rate vertical bob); the Boomer only breathes (scale pulse). Animation offsets are applied ON
TOP of the eased base position, the same split `CameraShake` uses for follow-vs-shake.

**Positions are polled, not evented** — `RefreshTargets()` reads `GetAllAlive()` every 0.1 s
(a Crawler only steps every 0.8 s) and the per-frame lerp does the smoothing; 10 list
allocations/second instead of 60. 333/333 tests still pass.

---

### R6.1 — DeathTracker + death recap (F01) — delivered 2026-10-05

`PROMPTS-CLAUDE-CODE-R6.md` / `FEEDBACK-COMPILATION.md` were **not in the repo** at delivery time;
built from the §10 R6.1 row.

**Core.** `DeathCause` enum (ChunkCrush, Collapse, BurstShockwave, BombBlast, Enemy, Suffocation)
and `DeathTracker`: logs every heart actually lost (`DamageHit`: cause, cell, run time, hearts left),
keeps a run clock and the time since the last drill (the only meaningful "why" for suffocation in
v3.1, where drilling is the main air source), and freezes a `DeathReport` on `NotifyDeath`. `Died`
fires **once** per run — `NotifyDeath` returns false afterwards — which also fixes a latent
double-`EndRun` if the last heart and the last breath went in the same frame. The report holds a
copy of the hits, so it survives `Reset()`. Pure bookkeeping: it never deals damage. 10 tests.

**Wiring.** `OnAvatarCrushed()` → `OnAvatarCrushed(DeathCause)`; each of the five damage events
tags its cause. **`HealthDepleted` no longer calls `EndRun`** — it fires *inside*
`TryTakeDamage`, before the hit could be logged — so `OnAvatarCrushed` logs the hit, then declares
the death itself when `!IsAlive`. (`AudioManager` still listens to `HealthDepleted` for the game-over
jingle.) `DeathTracker.Reset()` sits beside every `HealthSystem.Reset()` (per run and per campaign
level, since hearts refill per level); not on the endless seam, where hearts carry over.

**View.** `DeathRecapView` is a plain class (not a MonoBehaviour, no second UIDocument) that builds
a block inside UIScreenManager's overlay panel: the killer in red, one diagnostic line
("Dernier forage il y a 7,3 s" for suffocation, "Coup fatal à 1:16 · air restant N %" otherwise),
a one-sentence French tip pointing at the telegraph the player missed, and the heart-loss timeline
(last 5, fatal row in red). `ShowGameOver(string reason, DeathReport? recap = null)` — the body line
now only carries the Daily Dig result and collapses when empty (`SetBody`).

**Layout fix found by screenshot:** stacked above the run summary, the card overflowed the screen
and UI Toolkit squeezed the rows on top of each other. The recap and the run summary now sit **side
by side** in one row, and the rows are `flexShrink = 0`. Verified in play mode (UnityMCP): a
3-hit death (bomb → crush → burst) and a suffocation, zero console errors.

**Test-mode note:** the suite now runs in **EditMode** (PlayMode discovers 0 tests) after the
"Change and configuration of test script" commit — §13/§14 still say PlayMode.

---

### R6.2 — Air start buffer (F02) — delivered 2026-10-05

`AirSystem.BeginStartBuffer(grace)`: `grace` s of **zero drain**, then a 12 s linear ramp from
**0.5× to 1×** the drain rate (`DefaultStartGrace` 3 s, `StartRampDuration` 12 s, `StartDrainFactor`
0.5). This is both halves of the plan line — the "buffer" is the grace window, the "reduced initial
drain" is the ramp. Net gift: grace + 3 full-rate seconds (= 32 % air on lvl 1-3, 42 % on lvl 4+).

- **Integrated, not sampled:** `Tick` drains `DrainRate × ∫factor`, so one long frame straddling the end
  of the grace window drains exactly what 60 small ones would (pinned by a test).
- **Opt-in:** without `BeginStartBuffer` the factor is 1, so no existing test or caller changed.
  `Reset()` cancels a running buffer; GameBootstrap always resets *then* calls `LoadLevel`, which opens it.
- **Not on the endless seam:** `LoadLevel(freshBoard: false)` from `AdvanceEndlessSegment`, otherwise
  every 60 rows would hand out a free breather.
- **Per-level grace in `CampaignManager.AirStartGraceForLevel`:** 5 s on levels 1-3 (same onboarding
  split as drain and wobble), 3 s after. **`DrainRateForLevel` was NOT touched** — §15.1 says no
  drain retune without harness evidence, and the buffer alone fixed the measured F02 failures.
- Tick no longer fires `AirChanged` for a tick that drained nothing (grace, or `dt <= 0`).

Measured with a new `NEWCOMER` harness profile — see §15.8. Also fixed the harness's missing
`RestoreDrill()` (drift since R5.2). Play-mode verified: air held at 100 % through the 5 s grace on
level 1, then read 94.72 % at 2.4 s into the ramp — exactly the integral. 12 new tests, 365/365.

**HUD grace cue (added in the same step, on request):** pale shimmering fill + `AIR · N` countdown +
a gold fuse strip burning down the bar during grace, a white flash when the clock starts, pale → cyan
through the ramp (§5.9). Core gained `StartGraceRemaining` / `StartGraceDuration` for the countdown
(+1 test, 366/366). Screenshot-verified in grace (menu + live) and in the ramp. Deliberately NOT a
centre-screen "3-2-1" (it would hide the board during the window meant for reading it, and reads as
"wait" when the player can drill immediately) and no per-second beep (collides with the fuse beep).

---

### R6.3 — Drill-to-breathe hint (F02) — delivered 2026-10-05

View only (`HUDView.TickBreatheHint`), no Core change, so no new tests — 366/366 still pass.
v3.1 made drilling the main air source (+0.5 % per drill) but nothing in the game ever said so; the
hint teaches it at the exact moment it matters. Design choices:

- **Placement above the air bar**, not in the centre popup slot (celebrations live there, over the
  avatar) — the hint sits next to the thing it explains.
- **Hysteresis 30 % / 35 %** so a player drilling right at the threshold doesn't make it strobe.
- **Feedback loop:** each air gain while it's up triggers a scale pop — "do this" followed by "yes,
  that". Detected from `AirChanged` (air went up), so drills, capsules and bursts all count with no
  new wiring.
- **Urgency:** pulse 4 → 10 Hz as air drops, amber → red under 15 % (the bar itself turns red at 25 %).

Verified in play mode (UnityMCP): screenshot at 14 % (first attempt was bare amber text, unreadable over
amber/pink blocks → dark pill + outline), then 26 % shown → +6 % to 32 % still shown with pop → 38 % hidden.

Shown every time, not only for new players — it's also the low-air warning. If playtests find it
noisy for veterans, gate it behind R6.11's XP level rather than removing it. *(R6.11 dropped 2026-11-02 — no
XP; the hint, now "DESCENDS !" since R8.8, stays shown for everyone.)*

---

### R6.4 — Enemy visibility (F04) — delivered 2026-10-05

View only, 366/366 unchanged. Root cause was in the code, not the tuning: enemies were plain unit
squares tinted from the block palette's own colour families (Crawler dark green ≈ teal blocks, Boomer
orange ≈ amber blocks and bombs), and a dormant enemy was a 40 %-alpha square **on top of a solid
block** — the exact cell where placement (R5.13) always puts them. Full write-up in §5.17. In short:
new procedural silhouettes with an outline and open/shut eyes (`EnemySprites`), lime/violet colours no
block uses, dormant breath + active brightness pulse, a "!" on wake and over a threatening Crawler.

**SFX — the actual collision:** the R5.16 Crawler wake chirp was a 1500 Hz sine, 0.1 s; the bomb fuse
beep is a 1200 Hz sine, 0.035 s. Nearly the same sound, and fuse beeps are frequent. Both wake cues are
now **sweeps** (Crawler 650 → 1700 Hz "bwip!", Boomer 260 → 110 Hz "wom") — nothing else in the game
sweeps that fast. New **danger alert**: a *descending* two-note arpeggio (B5 → F5); every other
arpeggio in the game rises and means good news, so the falling one reads as "uh-oh". Rate-limited to
one per 0.8 s.

Verified: screenshots of dormant/active enemies in open air and on amber/pink blocks, the wake "!" pop,
and the danger "!" (reflection confirmed `InDanger` on a Crawler two cells from the avatar on its row).
Audio not measured by ear in this session — **listen to the three new clips in play mode.**

---

### R6.5 — Air capsule icon (F05) — delivered 2026-10-05 — Sprint 1 complete

The old AI tile had three problems, all visible in the PNG itself: the icon (a jerry can) covered
~20 % of the tile — a few screen pixels at the 16-row camera; its symbol was a water **drop**, so it
read as water/fuel, not air; and the flat cyan field sat close to the teal ColorB blocks.

**First pass rejected:** a bubble tile (one big bubble + two rising). The dev read the bubbles as water
drops too. Lesson: air has no shape, so every abstract icon (bubble, cloud, swirl) is ambiguous — the
tile has to *say* it.

**Shipped:** a Mr. Driller-style **pill capsule with "AIR" written on it** — the genre's own convention
(Mr. Driller is the reference game), in the HUD air bar's cyan, on a deep-blue tile no block uses. The
word is the HUD bar's caption, so "this fills that" needs no explanation. Generated by
**`Editor/CapsuleTileGenerator.cs`** (menu *Hollow Lines → Regenerate Air Capsule Tile*): stadium
SDF + letters as stroked segments (no font in an editor script), ~1.5 px anti-aliased, written to the
SAME path and size (512×512) — `.meta` import settings and `BoardView`'s `Resources.Load` untouched.

**Shimmer:** `BoardView.ApplyMaterial` now gives AirCapsule cells a second instance of the
`DiamondShine` shader (`EnsureCapsuleMaterial`), tuned softer and cyan (pulse 2.2 Hz / 0.18, one slow
gloss sweep ≈ every 3 s) so a capsule and a diamond never twinkle alike. A drilled capsule falls back
to the default material through the same path as a drilled diamond. Screenshot-verified at real cell
size in the tutorial board; 366/366.

---

### R6.6 — Drill score popups (F07) — delivered 2026-10-05

View only, 366/366. Every drill now shows what it earned, right where it happened: "+10", then
"+20 ×2", "+30 ×3"… — a visible staircase that makes the streak multiplier legible (design rule 1,
"drilling IS the reward"). Details in §5.9.

- **Where the number comes from:** GameBootstrap snapshots `Score` at the top of the `Drilled` handler
  and passes the delta at the bottom. Rejected alternatives: re-deriving `10 × streak` in the view
  (duplicates ScoreSystem, misses a drilled diamond's +150), or pairing `OnScore(Streak)` with
  `Drilled` in HUDView (fragile — depends on which handler GameBootstrap subscribed first).
- **Two screenshot fixes:** centred on the cell the popup covered the avatar (it falls into the cell
  it just drilled) → moved to the right of the cell; raw teal was too dark on the black well → colour
  lifted 30 % toward white, outline thickened.
- Verified in play mode: four straight-down drills on the tutorial's teal vein, frozen with
  `timeScale = 0`, show the +10 / +20 ×2 / +30 ×3 / +40 ×4 staircase in streak colour.

**R6.6 follow-up — lateral drills (dev playtest, same day).** The dev saw the streak not grow when
drilling sideways through same-colour blocks — confirmed intended (v3.1 vertical-only streak). But the
popup exposed a quirk: a lateral drill pays `10 × CurrentStreak` regardless of its colour, so it showed
e.g. a teal "+40 ×4" over a pink block. **Option A shipped:** `ShowDrillPopup(..., buildsStreak)` —
GameBootstrap passes `direction == Down && oldType.CanFuse()`; drills that don't build the streak get a
plain white "+40" (no "×N", base size). Score untouched. ~~Open design question parked on R6.11~~ —
closed: v3.2 momentum pays every direction equally (drill-momentum.md §M9), and R6.11 (XP) was dropped.

---

### R6.7 — Streak counter + crack (F07) — delivered 2026-10-05

View only (`HUDView`, `AudioManager`), 366/366. No Core change: `StreakTracker.StreakBroken(lost)`
already carried the ended count. Details in §5.9. Design notes:

- **Hidden at ×1.** StreakBroken is immediately followed by StreakGrew(1) for the new colour; showing
  "×1" made every colour change look like a (tiny) streak. Now the counter only exists for a real run.
- **The crack only plays for a ×2+ loss**, visually and audibly — losing a ×1 isn't a loss.
- **Why clipped halves, not particles:** the thing that breaks is the number itself; two
  `Overflow.Hidden` boxes each holding a full copy of the label (right one offset by -½ width) give a
  clean split with zero new assets.
- Verified in play mode at `timeScale` 0.04: ×6 teal counter after six drills down the tutorial vein,
  then a diamond (neutral) and an amber block (break) — captured the shudder (colour draining) and the
  split ("×" and "6" falling apart in red-grey). The diamond drill also confirmed the R6.6 rule: a white
  "+210" (60 streak pay + 150 diamond, no "×N" because a diamond doesn't build the streak).

---

### R6.8 — D-pad walks (F11) — delivered 2026-10-05

`GameInput`: D-pad ←/→ OR-ed into `MoveAxis` beside the left stick, so `AvatarController`'s walk
repeat treats both the same. D-pad ↑/↓ deliberately stay unbound in gameplay — they would only
duplicate the Y / A drills. Menus are unaffected (gameplay input is still gated on `timeScale == 0`).
Compile-checked; **feel needs a hardware check** (§16: the XInput hop can't be simulated).

---

### R6.14 — Level-end settle (F14) — delivered 2026-10-05, pulled forward from Sprint 4

**Bug (dev playtest):** reaching the floor fired `LevelCompleted` and showed the screen in the SAME
frame with a score snapshot, then froze `timeScale`. Chunks still wobbling/falling, lit fuses and
Boomer chains froze behind the overlay and were thrown away by the next `LoadLevel` — their points
never counted, though the player could see them start.

**Fix (View + one Core query):** `BeginLevelEnd(showScreen)` replaces the direct screen calls for
the campaign level win and the tutorial win. While `_levelEnding`:
- `GameInput.Locked` — no walk, no drill (the board plays on, the avatar stands still);
- `OnAvatarCrushed` early-returns — nothing can hurt a player who already won;
- the air tick is skipped (restores still land; `AirDepleted` can't fire);
- everything else ticks normally, so late bursts/bombs/kills score through the usual events
  (popups, VFX, SFX included).

`TickLevelEnd` shows the screen once `!_gravity.IsBusy && !_bombSystem.HasArmedBombs &&
_chainTracker.CurrentChain == 0`, after at least `LevelEndMinSeconds` (0.6 s — let the win land) and
at most `LevelEndMaxSeconds` (4 s — never strand the player). The screen gets the FINAL score — a
separate "Fin de niveau : +X" line was tried and dropped (dev call: read as a bonus on top). `LoadLevel()` clears the state, so every
restart/advance path cancels a settle in progress. Endless has no win → untouched. Crawlers walking
around don't hold the settle (they never "finish").

**Core:** `BombSystem.HasArmedBombs` (3 tests). 369/369 EditMode.

---

### R6.9 — Volume options (F10) — delivered 2026-10-05 — Sprint 2 complete

`View/OptionsMenu.cs` (new): `VolumeSettings` (master / music / sfx, 0..1, PlayerPrefs keys
`hl.volume.*`, default 1) and `OptionsMenu`, the three slider rows, hosted inside UIScreenManager's
overlay panel. "Options" on the main menu and pause; details in §5.12.

- **Levels scale the designed mix, never exceed it.** 100 % = the mix as tuned (`sfxVolume` 0.6,
  `musicVolume` 0.18), so a fresh install sounds exactly as before. Général goes on
  `AudioListener.volume` (one place for everything). `AudioManager` now keeps its SFX sources in a
  list (`NewSource` registers them; music is removed and follows its own slider) and applies the saved
  levels in `Awake`. A dedicated `_uiSource` plays the Effets preview, so no streak pitch leaks in.
- **Gamepad:** a row is one focusable element; ←/→ adjusts (event swallowed so focus stays), ↑/↓ moves
  between rows by the default navigation. B is read in `UIScreenManager.Update` (with Esc/Start) as
  "back" while the options are open.
- **Verified in play mode (UnityMCP):** screenshot of the screen; NavigationMoveEvent ←×2 on Général
  → 80 %, focus stayed, `AudioListener.volume` 0.8, saved to PlayerPrefs; ↓ → Musique; ← → music
  source 0.162 (= 0.18 × 0.9); Retour → main menu, and from pause → back to pause. Test prefs reset
  afterwards. **Listen to it with a real pad** — the physical XInput hop can't be simulated (§16).
  369/369 (View only, no new tests).

---

### R6.12 — Help page (F16) — delivered 2026-10-06

`View/HelpScreenView.cs` (new), wired like R6.9's Options: "Aide" on the main menu and the pause
screen; Options and Aide now share one back target (`_subScreenReturn` / `CloseSubScreen`, renamed
from `_optionsReturn` / `CloseOptions`). Details in §5.12.

- **8 pages**, short icon + sentence lines, written to answer what playtesters asked: the goal (exit
  line, score gate from level 4, Endless, Daily), controls, drilling and the vertical-only streak (with
  Hard = 2 hits, Steel = explosions only), air and hearts, chunks and bursts, bombs (including "a bomb
  YOU light has radius 1 — one sidestep"), enemies (Crawler hurts, Boomer never does), bonuses.
- **Numbers are read from Core constants**, so a balance change updates the help automatically.
- **Icons are the game's own sprites** (tiles from `Resources/Tiles`, procedural `EnemySprites` at
  ×1.5 — their 16×16 canvas carries margin).
- **Verified in play mode (UnityMCP):** screenshots of pages 1, 3, 7; ←/→ flips pages with focus kept
  on the page; "Retour" from pause returns to pause and hides the help block. First-pass text bug
  caught on screenshot: "Plus tu marques, plus vite tu passes" misdescribed the score gate → now
  "la sortie s'ouvre dès que tu as les points". 369/369 (View only).

---

### R6.13 — Blast radius feedback (F03) — delivered 2026-10-06

Players couldn't tell what a lit bomb would hit — especially since R5.18 made the radius depend on
who lit it (1 for the player's own drill, 2 otherwise) and chains reach cells the first bomb never
could. Now the answer is drawn on the board for the whole fuse.

- **Core:** `BombSystem.ArmedRadiusAt`, `CopyArmedCells`, `PredictBlastZone` (§ core-systems note).
  Prediction follows the real rules exactly (shared cross arrays, chain bombs at ChainBlastRadius) and
  a test compares it with the actual `BlastResolved` cells. 7 new tests, **376/376**.
- **View:** `VfxManager.AnimateBlastZones` (§5.10): red frames on the bomb's own cross, pale-yellow on
  chain-only cells, pulse ramping with the fuse, extra flare while the avatar is inside.
- **Verified in play mode (UnityMCP)** on the tutorial bomb chamber: player-lit bomb (radius 1) →
  its cross red; the bomb below chains (radius 2) → its arms, including the third bomb, pale yellow;
  after detonation all 16 pooled frames hide. **Screenshot fix:** the first frame (tinted rim + faint
  fill) was nearly invisible on pink and amber blocks → 1 px black edge, thicker rim, hatching, and a
  pale-yellow chain colour instead of orange.

---

### R7.1 — MomentumTracker — delivered 2026-10-07

`Core/MomentumTracker.cs`, per drill-momentum.md §M1. `StreakTracker` stays until R7.12; nothing
is wired yet (R7.6). Four gaps in the spec, filled as follows:

- **Color bonus only for real colors (`CanFuse`).** Two capsules, or Hard → HardCracked, in a row
  would otherwise "chain". A non-color drill adds +1.0 and sets `ColorChain` to 0.
- **`PowerDrillActivated` is `Action<float>`** carrying the ×6, per decision D1 (the M1 API block
  still said `()`).
- **Drills during a Power Drill** refresh the window and count in `DrillCount` but add no progress
  and never re-fire — GameBootstrap can route the burst's 2nd block through `NotifyDrill` safely.
- **`MomentumLost` / `TierChanged(old, 0)` fire only when there was momentum** (no per-frame spam
  from an idle `Tick`/`Reset`). `ExtendTimer` is a no-op at idle (no phantom window from a graze)
  and ignores negative values. No cap on graze extensions — revisit at R7.15 if it's abusable.

Extras for the HUD: `TimeRemaining`, `Progress`. 24 new tests, 400/400 EditMode.

---

### R7.2 — GrazeSystem — delivered 2026-10-07

`Core/GrazeSystem.cs`, per drill-momentum.md §M3.2 / §M7.4. Nothing wired yet (R7.6).

- **Danger-agnostic:** `NotifyDrill(GridPos drilled, IEnumerable<GridPos> dangers)` — Core systems
  don't reference each other, so GameBootstrap gathers the cells (active enemies from
  `GetAllAlive()`, armed bombs from `CopyArmedCells()`). Grazes when the drilled cell is ON or
  cardinally adjacent to a danger (Manhattan ≤ 1; "on" covers zone dangers). Returns bool too.
- **`GrazeTriggered` is `Action<GridPos>`** (the drilled cell, for the popup/VFX anchor) — §7 showed `()`.
- **Cooldown 0.5 s** starts only on a real graze. `MomentumExtension = 0.3f` lives here so R7.6
  doesn't hard-code it; the +50 pts belong to `ScoreSystem.AwardGraze()` (R7.5).
- **R7.6 ordering:** call it BEFORE `_bombSystem.NotifyDrilled` / `_enemySystem.NotifyAdjacentDrill`
  in the Drilled handler (§7 already does), or the bomb you just lit / enemy you just woke grazes.
- **⚠️ Open for R7.6 — "shockwave en cours" (M3.2 condition 3) has no source:** the GravitySystem
  shockwave resolves instantaneously in the burst frame, so there is never one "in progress" to
  drill through. Options: drop it, or substitute "adjacent to a wobbling chunk" (a real 0.6 s danger).

13 new tests, 413/413 EditMode.

---

### R7.3 — AvatarModel freefall — delivered 2026-10-07

`AvatarModel.FreefallCells` + `event Action<int> FreefallCell` (running count for this fall), per
drill-momentum.md §M3.3. Counted in `Tick`'s fall loop — one per cell stepped into; back to 0 on
landing and on `Teleport` (respawn). Nothing wired yet (R7.6 → `ScoreSystem.AwardFreefall()`, R7.5).

- **The drill follow-through never counts.** Drilling DOWN makes the avatar drop into the cell it
  just emptied; without a guard every downward drill would also pay a freefall cell. `TryDrill`
  remembers that cell (`_drilledBelow`) and the first fall step into it is skipped; any void below
  it pays normally. Sideways/up drills don't mark anything. Cleared on landing so it can't go stale.
- **Event carries the running count** (`Action<int>`) for a possible "FREEFALL ×N" HUD — §7 showed `()`.
- **⚠️ Balance watch (R7.14):** walking off a 1-row step and stepping back up pays +15 per loop.
  Probably harmless (air keeps draining while grounded and it never descends), but if the harness
  or playtests show farming, add a minimum drop (e.g. ≥ 2 cells) or pay only below the deepest row.

8 new tests, 421/421 EditMode.

---

### R7.4 — AirSystem Danger Zone — delivered 2026-10-07

`AirSystem.IsDangerZone` (`Air < DangerZoneThreshold`, **15f** — Air is in %, the spec's `0.15f` is
the same threshold as a fraction), per drill-momentum.md §M3.4 / §M7.6. Nothing wired yet: ScoreSystem
applies the ×2 in R7.5, GameBootstrap passes the flag in R7.6.

- **Added `event Action<bool> DangerZoneChanged`** (not in M7), fired only on a flip, after
  `AirChanged`. R7.10/R7.11 start/stop the vignette and heartbeat from it instead of polling.
- Every `AirChanged` now goes through one `NotifyAirChanged()` helper (Tick, Restore, Reset), so the
  flag can't miss a change path.
- **No hysteresis in Core** — the ×2 follows the exact threshold, as specced. A +0.5 % drill at 14.8 %
  really does leave the zone. If the vignette flickers at the edge, smooth it in the View.

8 new tests, 429/429 EditMode.

---

### R7.5 — ScoreSystem v3.2 — delivered 2026-10-07 (Sprint 1 Core complete)

drill-momentum.md §M5 formula: `base × momentum × cascade × danger + graze + freefall`.

- **Cascade and Danger Zone are INPUTS on ScoreSystem** (`CascadeMultiplier`, clamped ≥ 1, and
  `DangerZone`), kept current by GameBootstrap in R7.6 — Core systems don't reference each other.
  Every `Award*` signature stayed the same; one private `Amplified()` applies them, and ScoreSystem
  alone decides who gets what (§8 table): × cascade × danger for Drill / Burst / Bomb / EnemyKill /
  BoomerBlast; × danger only for Perfect Clear (rule 7); flat for Depth / Diamond / Graze / Freefall (⚡D3).
- **`AwardDrill(float momentumMult)`** — 10 × mult, rounded; < 1 or NaN pays ×1 (rule 1).
  `ScoreSource.Drill`, Detail = mult. **The v3.1 `AwardDrill(int, CellType)` overload stays** until
  R7.12 so GameBootstrap and the harness still work; at the defaults (×1, no danger) every v3.1
  formula is unchanged, so the shipped game scores exactly as before.
- **`AwardGraze()` +50, `AwardFreefall()` +15**, new sources `Graze` / `Freefall` (appended to the
  enum — existing values keep their numbers). New run stats: `PeakMomentum`, `Grazes`, `FreefallCells`.
- **`ScoreEvent` gained `CascadeMult` and `DangerZone`** (optional ctor args) for the R7.9 popups.
- `Reset()` also clears the two inputs (AirSystem.Reset fires DangerZoneChanged(false) anyway).

**⚠️ Finding — logged as R7.5b:** `ChainTracker` is subscribed ONLY to `CollapseSystem.PerfectClear`.
Bursts and bomb chains never add a link, so `ChainTracker.CurrentChain` is 0 in nearly every frame
and `cascade_mult` would be ×1 almost always. §M3.1 says "aucun changement Core — ChainTracker existe
déjà", which is wrong. Making bursts/bomb chains feed a cascade is a Core change with balance impact
(§15.1 burst cascades used to reach 78 per run) — decide what counts as a link before R7.6 wires it.

18 new tests, 447/447 EditMode.

---

### R7.5b — ChainTracker cascade — delivered 2026-10-07

Fixes the R7.5 finding: `ChainTracker` only listened to `CollapseSystem.PerfectClear`, so
`cascade_mult` would have been ×1 almost always. Rules chosen:

| Event | Link? | Why |
|---|---|---|
| Chunk Burst | ✅ | The core of §M3.1 — a burst causing a burst. |
| Perfect Clear | ✅ | Unchanged. Its score stays flat anyway (rule 7). |
| Bomb detonation | ❌ | A bomb chain already scales by `chainMult`; counting it again double-dips. |
| Armed bomb | holds open | The 1.5 s fuse outlasts the 0.15 s settle — without this, "burst → lights a bomb → blast drops a chunk → burst" would split into two chains. A bomb never STARTS a chain. |

- `ChainTracker(collapse, gravity, BombSystem bombs = null)` — optional, so the pre-R7.5b behavior is
  still reachable. GameBootstrap and the harness pass it.
- **Ordering contract:** the tracker subscribes to `ChunkBurst` in its constructor, and GameBootstrap
  builds it before its own `ChunkBurst` scorer subscribes — so burst N scores at ×N, not ×N-1. Pinned
  by `LinkIsCounted_BeforeALaterChunkBurstSubscriberRuns`. R7.6 must keep that order.
- **View guards (1 line each):** `HUDView.ShowChain` and `VfxManager.OnLinkAdded` now ignore step 1 —
  every lone burst is a link now, and showing "×1" / lighting the chain glow on each was noise
  (§5.9: "CASCADE ×N when > 1"). The real cascade popup is R7.9.
- Side effects in the shipped game (expected): the Perfect Clear chime pitch and its `Detail` now
  count bursts in the same cascade. Score is unchanged — nothing feeds `CascadeMultiplier` until R7.6.
- **No cascade cap.** §15.2 already saw a cascade multiplier run away (Perfect Clear ×4-×7). Measure
  chain lengths with the harness in R7.14 and add a cap in ScoreSystem if bursts get the same way.

6 new tests (ChainTracker had none), 453/453 EditMode.

---

### R7.6 — GameBootstrap momentum wiring — delivered 2026-10-07

The integration pivot: **the shipped game now scores with Drill Momentum.** StreakTracker is still
constructed and handed to HUD/Audio/VFX (deleted in R7.12) but no longer fed.

- **Drilled handler** (order matters, §7 updated): `NotifyDrill` → `AwardDrill(Multiplier)` → air →
  **graze** (after the window refresh so its +0.3 s survives; before bombs/enemies so the bomb this drill
  lights isn't a near miss) → capsule/diamond/bombs/enemies → popup → **Power Drill completion last**
  (`_powerDrillPending`, so the 10th drill is paid at ×6 — ⚡D1; R7.8 inserts the burst there).
- **Graze sources** = active enemies + armed bombs (`CollectDangerCells`, reused list). ⚡D6: the
  "shockwave in progress" condition is dropped; wobbling chunks parked for after playtests.
- **Cascade** = `ChainTracker.LinkAdded/ChainCompleted` → `ScoreSystem.CascadeMultiplier` (per board,
  reset to 1 on load). **Danger Zone** = `AirSystem.DangerZoneChanged` → `ScoreSystem.DangerZone`
  (once in Awake, re-synced on every load). **Freefall** = `AvatarModel.FreefallCell` → `AwardFreefall`.
- **Tick:** momentum skipped while `IsFalling` (§M3.3); graze cooldown ticks; **air drain skipped while
  falling** (⚡D4).
- **Momentum survives the endless seam** — `Reset()` only on `freshBoard`, like the air start buffer.
- **Drill popup** shows the momentum "×N" from Tier 1 (×2) and excludes the graze's +50 (own popup in R7.9).

**Verified in play mode (UnityMCP) on the tutorial board:** 12 drills straight down — the ColorB vein
reached Tier 1 at drill 3 and Tier 2 at drill 5 (same-color ×1.5 bonus), drill 8 paid **+60 (×6, Power
Drill)** then dropped to Tier 1, a diamond paid +150, falling through the burst chamber paid 3 × +15
freefall. Air forced below 15 % → `ScoreSystem.DangerZone` true and drills paid ×2 (`+20 … danger ×2`).
Zero console errors. 453/453 EditMode.

**⚠️ Interim gap until the View sprint (R7.9-R7.11):** no streak counter, flat drill pitch, no avatar
tint — the drill popup "×N" is the only momentum feedback. Cascade not exercised live (needs a burst
chain); its ordering is pinned by `LinkIsCounted_BeforeALaterChunkBurstSubscriberRuns`.

---

### R7.7 — FissureTracker — delivered 2026-10-07

`Core/FissureTracker.cs` (⚡D5), per drill-momentum.md §M2. Per board (`new FissureTracker(_grid)` in
`LoadLevel`, like every grid-dependent system), wired in the Drilled handler after bombs/enemies and
BEFORE the Power Drill completes (so the Tier 3 drill cracks too).

- `NotifyDrill(pos, tier)`: Tier ≥ 2 → +1 fissure on each cardinal **color** neighbour; the 2nd breaks it
  (`grid.Set(Empty)` → `FissureBroke(pos)`; GravitySystem picks up the hole). `FissureAdded(pos, count)`
  for the R7.10 overlay. `GetFissures`, `Count`, `Clear`.
- **Color blocks only** (`CanFuse`) — deviation from "non-vides": capsules/diamonds would vanish
  uncollected, Hard/Steel are meant to resist, bombs only arm from a drill or a landing. Fits §M2:
  fissures feed chunks, and chunks are color.
- **Keyed by position:** a fissured block that is drilled/blasted/falls reads 0 immediately and is pruned
  on the next drill, so a block sliding into the spot never inherits the crack.
- Breaking pays nothing and restores no air — the fall/burst it causes does.

**Verified in play mode** on the tutorial vein: Tier 2 drills cracked the block below (ColorB, then the
ColorA divider, then the ColorC slab on the Tier 3 Power Drill), zero console errors. 462/462 EditMode.

**✅ Resolved by R7.7b (⚡D7) — see below.** ~~Design finding for R7.14 — straight-down descent never breaks anything.~~ A block beside the shaft
at (x+1, y) is a neighbour of exactly ONE cell of column x, so a pure vertical dig cracks it once and
moves on. The block below gets cracked, then drilled anyway. Breaks need lateral drilling or a zigzag.
So the "passive destabilisation" only fires for players who already move sideways — measure it in the
harness; levers if it's too rare: break side blocks at 1 fissure, crack diagonals too, or a 2-cell reach.

---

### R7.8 — Power Drill — delivered 2026-10-08 (Sprint 2 complete)

drill-momentum.md §M2 / ⚡D1. Orchestrated in `GameBootstrap.PowerDrillFollowThrough`, called at the end
of the Drilled handler while `IsInPowerDrill` is still true, then `CompletePowerDrill()` → Tier 1.

- **2nd block = next cell in the drill's direction** (down = "le bloc en dessous"; sideways = the next one
  along the line). A real drill hit with the drill's side effects (×6 drill pay, air, capsule/diamond,
  bomb arming, enemy wake, fissures). Not drillable (Steel/bomb/void/wall) → no 2nd drill, wave still lands.
- **Mini shockwave** = new `GravitySystem.ApplyShockwave(center, 1)`: the burst ring's per-cell rules were
  extracted into a shared `ApplyShockwaveCell`, so bursts and the Power Drill can't drift apart. Capsules,
  diamonds and bombs flow through the already-wired GravitySystem events.
- **Scoring:** each destroyed block is worth one drill — `ScoreSystem.AwardPowerShockwave(blocks, mult)`,
  new `ScoreSource.PowerDrill`, × cascade × danger. Enemies in the cross die (`NotifyBombBlast(cells, 1)`).
- Camera shake as a placeholder until the R7.10 Tier 3 flash.

**Verified in play mode** on the tutorial vein: drill 8 went Power Drill — +60 drill, +60 for the pierced
ColorC slab, +120 for 2 blocks of wave (`PowerDrill, detail 2`), back to Tier 1. Zero console errors.
471/471 EditMode.

**Known nit:** the pierced 2nd cell also pays +15 freefall when the avatar drops through it (AvatarModel
only skips the cell it drilled itself). Negligible next to the ×6 burst; fix with an AvatarModel hook if
the harness shows it matters.

---

### R7.9 — HUDView momentum — delivered 2026-10-08

View only, 471/471. Details in §5.9. `HUDView.Init` gained `MomentumTracker momentum`; it subscribes to
`TierChanged` / `PowerDrillActivated` and `AirSystem.DangerZoneChanged`. StreakTracker is no longer read
by the HUD (the param stays until R7.12).

- **Counter = the R6.7 streak counter, renamed and re-sourced** — same slot under the score, same punch
  and crack. Tier colours are deliberately NOT block colours: momentum isn't about colour any more.
- **Progress bar** (new): the time-based rule needed to be visible. It fills toward Tier 3 and blinks
  when the window is about to close; it freezes in freefall because the window does.
- **Power Drill hold:** `TierChanged(3,1)` arrives in the same frame as the activation, so "×6" would
  never be seen. The drop is deferred while the 0.5 s flash runs; the live tier is re-read when it ends.
- `OnLevelLoaded` re-reads the tier instead of hiding the counter: momentum survives an endless seam.

**Verified in play mode (screenshots, `timeScale = 0`) on the tutorial board:** Tier 1 "×2" yellow with
the bar at 50 % and "+20 ×2" popups; then air forced to 11 % and drilled into a Power Drill — red "×6"
with a full bar, "POWER DRILL ×6 !", "×2 DANGER" badge, "+80 ×4" (danger-doubled) and "+15" freefall
popups. Not exercised live: the graze popup and "CASCADE ×N" (need an enemy/bomb neighbour and a burst chain).

**Tooling note:** grabbing a screenshot right after a long `execute_code` logs "PlayerLoop called
recursively" and can capture a frame without the UI — take a second screenshot; the game is fine.

---

### R7.10 — VfxManager momentum effects — delivered 2026-10-08

View only, 471/471. Details in §5.10. Streak glow/trail removed from VfxManager (StreakTracker no longer
passed). **Verified in play mode (screenshots):** Tier 2 orange avatar tint; crack overlays on amber and
pink blocks (dark, readable on both); Power Drill white board flash; Danger Zone vignette — first pass far
too strong (ramp from 38 % of the radius reddened everything), retuned to 62 % and alpha 0.30-0.60:
red edges, board fully readable, in step with the HUD badge. Zero console errors.

Notes:
- The level-2 crack sprite exists but is rarely seen: the 2nd fissure breaks the block in the same call.
- The Power Drill flash covers the board (the chain flash's extent), not the full screen — same as bomb chains.
- **For R7.12:** the run summary still lists "MEILLEUR STREAK —" (UIScreenManager reads
  `ScoreSystem.BestStreak`). Switch it to `PeakMomentum` / Grazes / Freefall (§5.12) during the cleanup.

---

### R7.11 — AudioManager momentum — delivered 2026-10-08 (Sprint 3 complete)

View only, 471/471. Details in §5.11. **Verified by measuring the generated clips and the live sources,
not by ear:** every new clip starts and ends at 0 (no clicks); heartbeat exactly 1.000 s at 60 bpm; graze
~2.6 kHz (highest tone in the mix); in play mode the heartbeat source plays looped at full level in the
Danger Zone, drops to 0 and stops under pause, and stops once air is restored above 15 %.

**Found by measurement:** the first rumble (55 Hz) and heartbeat (70 → 45 Hz) sat below what laptop
speakers reproduce — rumble raised to 80 Hz with more noise, heartbeat given a 2nd harmonic.

**⚠️ Listen in play mode** (headphones AND laptop speakers): rumble under Tier 2 drills, the Power Drill
hit + "yes!", the graze ting, and the heartbeat. Levels were set by reasoning, not by ear.

---

### R7.7b — Fissures with impact (⚡D7) — delivered 2026-10-08

Dev request: fissures should matter for a player who just descends. Option B + D of the proposal.

- **B — 8 neighbours.** `FissureTracker.Neighbours` gained the 4 diagonals. A wall block beside a vertical
  shaft is the diagonal neighbour of the drill above it and the cardinal neighbour of the drill at its own
  row, so **at Tier 2 it breaks right beside the driller** (not "one row behind", as first pitched —
  corrected after working it through in the test): the shaft widens to 3 as you descend.
- **D — breaks pay.** `ScoreSystem.AwardFissureBreak(momentumMult)` = 10 × mult × cascade × danger,
  `ScoreSource.FissureBreak`, `FissureBreaks` run stat; GameBootstrap shows a tier-coloured popup on the
  broken cell. The fissure call moved AFTER the drill popup (in the Drilled handler and in the Power Drill
  follow-through) so the popup's score delta never counts a break twice.

**Verified in play mode (Endless, dense terrain, straight down):** 15 drills → **9 paid breaks** (up to 3
in one drill), vs 0 before. 476/476 EditMode.

**⚠️ Balance watch (R7.14):** at Tier 2 a straight dig now earns roughly +80 in breaks per drill on top of
the drill's +40, plus the bursts the collapsing walls cause. Measure total income and crush deaths in the
harness — more falling mass means more crush risk whenever the driller stops (Hard / Steel).

---

### R7.12 — StreakTracker removed — delivered 2026-10-08 (v3.2 migration complete)

**Core:** `StreakTracker.cs` deleted; `ScoreSystem` lost the v3.1 `AwardDrill(int, CellType)`, `BestStreak`
and `BestStreakColor`; `ScoreSource.Streak` removed (no enum value is persisted anywhere). New run stat
`ScoreSystem.PowerDrills` (one per `AwardPowerShockwave`).

**Tests:** `StreakTrackerTests` (15) and 4 streak-only `ScoreSystemTests` deleted; the tutorial vein test
became `TutorialBoard_VeinChamber_BuildsTier2Momentum` (6 ColorB drills → 8.5 progress → Tier 2). The
`CampaignBoard_ProducesVerticalVeins_*` test is kept — veins still feed the colour bonus and chunk fusion.
457/457 EditMode.

**View:** GameBootstrap / HUDView no longer hold a StreakTracker; `AvatarView.SetStreakTint` →
`SetMomentumTint`. Run summary: "MEILLEUR STREAK" → **"MOMENTUM MAX"** ("×6 · 1 Power Drill") + a new
**"FRÔLÉS / FISSURES"** row (grazes · fissure breaks). Help: "FORER ET STREAK" → "FORER ET MOMENTUM",
a new page **"MOMENTUM ×4 ET ×6"** (fissures, Power Drill, graze, freefall), a Danger Zone line on the air
page and a CASCADE line on the falling-blocks page — 9 pages now, numbers read from Core constants.

**Harness:** minimal port so it compiles and scores like the game — `MomentumTracker` drill pay, window
frozen in freefall, Power Drill completed immediately. **Full parity (graze, freefall, fissures + breaks,
cascade, danger, the Power Drill burst) is R7.14.** First run already shows v3.2 scores well above the
v3.1 pass (tunnel bot lvl 7: 16 810).

**Verified in play mode (screenshots):** help pages 3/9 and 4/9; the game-over summary after a run with
one Power Drill reads "×6 · 1 Power Drill" and fits the card.

**Left for R7.13:** `StrateGenerator`'s level-2 "streak tutorial" vein and its test name
(`CampaignBoard_Level2_StreakVein_*`) still speak streak — R7.13 replaces the vein with a momentum zone.

---

### R7.13 — Level 2 momentum zone — delivered 2026-10-08

`StrateGenerator.InjectMomentumTutorial` replaces the v3.1 `InjectStreakTutorial` (`StreakTutorialRows` 5 →
`MomentumTutorialRows` 7). Layout and rationale in §5.8. The zone is sized so a straight-down driller —
the natural first instinct — lives the whole system: ×2, ×4 with the walls giving way, then a Power Drill
on the last block of the vein. Walls are ColorB (never fuse with the ColorA vein); the support row is ColorC
(fuses with neither). Injected in place, so level 2 keeps its 30 rows.

Tests: 3 streak-vein tests → 5 momentum-zone tests, incl. `SurvivesSettle_AsOneVein` (Settle may lower the
zone with the terrain under it, but the vein stays one full-length run) and an integration test that drives
`MomentumTracker` + `FissureTracker` down the vein and asserts ≥ 4 wall breaks, none in the vein. 459/459.

**Verified in play mode on campaign level 2:** drills 1-7 on ColorA → T0 T0 T1 T1 T2 T2 then the 7th fired
the Power Drill (pierced the ColorC support); **6 wall blocks broke**; the wall stubs then fell and burst
(score 845 → 1 195 while gravity settled); the shaft is visibly 3 wide above the driller. No exceptions.

The showcase tutorial board (§5.14) is unchanged — its ColorB vein now reads as "Tier 2" (comments updated).

---

### R7.14 — Harness parity + campaign rebalance — delivered 2026-10-08

Full write-up in `balance.md` §15.9. Harness: full v3.2 parity + a score-gate report. Measured a cascade
runaway (chains of 37-49, scores up to 223k); dev chose **cascade ×3 cap + gates ×4** (⚡D8) from a measured
comparison (uncapped / ×5 / ×3 / ×1). `ScoreSystem.MaxCascadeMultiplier = 3` (setter clamps; HUD reads
"CASCADE ×3 MAX" when the chain runs past it); `CampaignManager.ScoreMinimumForLevel` 500/1500/3000/5000 →
2000/6000/10000/15000. Gate tests now read the table instead of literals. 460/460 EditMode.

**Not verified in play mode:** the change is two constants and a HUD string; the harness is the evidence.

---

### R7.15 — Endless momentum vs drain ramp — delivered 2026-10-08 (v3.2 COMPLETE)

Harness only (`tools/playtest`): report 6b "ESQUIVE PARFAITE" (crush-immune), `UnstuckBot`, `idle`-at-death
column, `DUMP_STUCK=1` trap dump (now dumps the current segment via `Persist.Current`). Measured the ramp
against four drilling speeds — it already scales survival with drilling speed (slow ≈ depth 160, realistic
500+, fast out-earns the 10 %/s cap). **Decision: no constant changed.** Full table in `balance.md` §15.10.
No Unity code touched; 460/460 EditMode unchanged.

---

### Help text touch-up after R7.14 — 2026-10-08

`HelpScreenView`: the cascade line read "CASCADE ×2, ×3…" (open-ended) → "jusqu'à ×{MaxCascadeMultiplier}"
(the R7.14 cap, read from the constant); the momentum line now says what happens when you stop
("Arrête-toi et il retombe"), shortened so page 3 keeps its two-line layout.

**⚠️ Found while checking it — pre-existing, NOT fixed:** at a **16:9** Game view (1280×720) the help card is
taller than the screen and the "Retour" button is cut off at the bottom. Cause: `HUD Panel Settings.asset` is
ScaleWithScreenSize, reference **1200×800 (3:2)**, `m_Match: 0` (match width) — on 16:9 the effective
reference height drops to ~675 units, so anything laid out for 800 overflows. The R6.12 screenshots were taken
at a taller Game view. Candidate fix: `m_Match` 0.5 or 1 (height) — it rescales every UI screen, so it needs
a pass over HUD / menus / game over / options / help at 16:9 and 16:10.

### R6.20 — UI scales with the window — 2026-10-26

**The 10-08 diagnosis above was wrong.** `HUD Panel Settings.asset` was not ScaleWithScreenSize: `m_ScaleMode: 1`
is **ConstantPhysicalSize** (enum: 0 ConstantPixelSize, 1 ConstantPhysicalSize, 2 ScaleWithScreenSize), so
`m_ReferenceResolution` / `m_ScreenMatchMode` / `m_Match` were all ignored. The UI was sized by screen DPI
(`m_ReferenceDpi: 96`), not by the window: at 96 DPI a 1280×720 window gave 720 units and the help card fit,
but a small window on a scaled display (125-150 % Windows scaling → 120-144 DPI) gave 480-576 units → "Retour"
cut off. That is almost certainly what the 10-08 check hit. It also meant the UI shrank on big 100 %-scaled screens.

**Fix (asset only, no code):** `m_ScaleMode: 2` (ScaleWithScreenSize), `m_ReferenceResolution: 1280×720`,
`m_ScreenMatchMode: 2` (**Expand** — the panel is never smaller than 1280×720 units on either axis).
- 1280×720 → scale 1, so 16:9 at 720p looks exactly like the layout that was already verified.
- 16:9 at any size (960×540, 1920×1080…) → always 1280×720 units, just scaled.
- 16:10 1280×800 → 1280×800 units (extra height = extra margin). Narrower than 16:9 (4:3, portrait) still
  gets ≥ 1280 units of width, so nothing is cut horizontally either.
- The runtime fallbacks in `HUDView` / `UIScreenManager` (1920×1080, used only when no asset is assigned) were
  left alone — the scene assigns the asset.

**Verified in play mode** (Game view forced via `GameViewSizes` reflection, UI opened via `UIScreenManager`
reflection, every visible element's `worldBound` checked against the panel): main menu, pause, options, game
over + run summary, death recap, all **9** help pages — at 1280×720, 1280×800, 1920×1080 and 960×540.
**0 elements outside the panel anywhere.** Screenshots checked at 16:9 and 16:10.

**⚠️ Tight spot:** help page 6/9 ("Les blocs qui tombent") is the tallest card — 693 of 720 units at 16:9
(≈14 units margin top and bottom). One more line on that page will overflow at 16:9; split it across two
pages instead.

### R8.1 — `CeilingSystem` (Core) — 2026-10-27

New pure-C# `Core/CeilingSystem.cs`, built **alongside** `AirSystem` (nothing wired yet — R8.6 switches over).
Spec: `cave-in.md` §3.3. 25 new NUnit tests, **485/485** (EditMode).

**Deviation from the first draft of the spec (caught while writing it, before any code): the recoil may climb
back into the rubble.** The draft bounded every recoil by `SwallowedRows` ("never un-swallow a row"). But when
the front reaches the avatar, the rubble is necessarily right above it — a bounded `HitRecoil` would always be
~0, decision C would do nothing, and the player would be struck again the moment the i-frames end. Now:
- `SwallowedRows` only ever grows — rubble is permanent (the grid changed).
- `CeilingRow` (the front) can recoil above it: the lead it shows is **time** before the next contact, not
  distance to the rubble. The rubble itself is harmless (solid, like Steel); only the front strikes.
- Swallowing resumes only once the front re-crosses the rubble bottom.

**Order inside `Tick` / `NotifyAvatarRow` is load-bearing:** advance → leash → **contact** → swallow
`< min(floor(CeilingRow), AvatarRow)`. Contact first means the strike recoils before any row goes, so the
avatar's own row is never turned to rubble under it (`Swallowing_NeverReachesTheAvatarsRow`).

**Other choices:**
- `Reset(avatarRow)` marks rows above the starting front as already swallowed **silently** — they are spawn
  air, not play space; firing `RowsSwallowed` for them would make the caller fill the spawn zone with rubble.
- `Recoil` clamps at the leash (`avatar − MaxLead`): a lead beyond it would be yanked back next tick anyway.
- `ShiftDown` (Perfect Clear, §5.2) moves the front **and** `SwallowedRows`, with no event — the grid already
  shifted the rubble.
- `SpeedForDrainRate(drain)` = `drain × MaxLead / 100` — the §2.2 translation, for R8.5's campaign/endless speeds.
- The start buffer is a copy of `AirSystem`'s (same integral). Not extracted: `AirSystem` is deleted in R8.9.

**Test-run note:** `run_tests` in PlayMode now finds **0 tests** — the test asmdef gained the `Editor` platform
in `aee9538`. Use **EditMode**; CLAUDE.md §12/§14 and `tests.md` updated.

### R8.2 — `CellType.Rubble` + swallowed-row conversion (Core) — 2026-10-27

Core only, still not wired (R8.6). 15 new NUnit tests (`RubbleTests`), **500/500** (EditMode); the
`tools/playtest` harness still builds (0 warnings). Spec: `cave-in.md` §3.1.

**What landed:**
- `CellType.Rubble = 10`, map char `R` (tests only — the generator never emits it). Solid, not drillable, never fuses.
- `GridModel.FillRows(from, to, type)` — rows `[from, to)`, clamped to the board (callers map absolute rows and
  may overshoot), through `Set` so BoardView hears every cell; returns the cells changed.
- `GravitySystem.ComputeSupport` seeds rubble like the floor row → it never falls, `Settle` included. Support
  still only comes from below, so a chunk hanging under the rubble over a void drops (pinned).
- `BombSystem.DisarmRows(from, to)` / `EnemySystem.BuryRows(from, to)` — silent: no blast, no `EnemyKilled`, no
  Boomer detonation. A buried enemy just leaves `GetAllAlive()`, which EnemyView / VfxManager already poll.

**Nothing needed — and pinned by a test instead:** shockwave / bomb / Boomer blasts already leave an unknown
type alone (`default:` in their result tables), and `FissureTracker.GetFissures` already reads 0 on a cell
that is no longer `CanFuse`. No `FissureTracker` API was added.

**⚠️ Found while reading `CollapseSystem` — would have been a free +500 per board:** a Perfect Clear fires on
any void row with *something solid above it* (`HasSolidAbove`, the guard that stops the empty spawn rows
"collapsing" every frame). Rubble fills the TOP rows, so every empty spawn row under it would have become a
Perfect Clear — and shifted the rubble down a row. `HasSolidAbove` now ignores `Rubble`. With real blocks
above, a collapse still clears and shifts the rubble along with them (§5.2, `CeilingSystem.ShiftDown`).

**Known gap until R8.8:** `BoardView.VisualFor` has no `Rubble` case, so it would render as an empty cell.
Harmless today — nothing in the game creates rubble before R8.6.

### R8.3 — `CellType.Gas` + `GasSystem` (Core) — 2026-10-27

Core only, still not wired (R8.6). 15 new NUnit tests (`GasSystemTests`), **515/515** (EditMode); the
`tools/playtest` harness still builds. Spec: `cave-in.md` §4.

**`CellType.Gas = AirCapsule` — an alias, not a new value.** Renaming the enum member now would have dragged
every air-capsule site (12 in Core/View, plus the tests) into this step while the air must keep working
until R8.6. As an alias the pocket inherits every capsule rule for free (drillable, never fuses, freed by
bursts / bombs / Boomers — the `AirCapsuleLiberated` events become the gas release points in R8.4). Cost:
`ToString()` on value 7 is ambiguous, and a switch must never list both names (duplicate case). R8.9 deletes
`AirCapsule`.

**`GasSystem`:** `Release(vent)` → 0.6 s hiss (harmless — the telegraph) → the vent opens with one puff →
every 0.25 s each puff moves up, else sideways (preference alternates each step), and the vent emits until
4 puffs → gone at 3 s. `AvatarHitByGas` fires on every overlapping Tick (caller's i-frames dedupe, like a
Crawler). Two details that matter:
- **Tick order is clouds, THEN hisses**, and a vent opening mid-frame is advanced only by its overshoot —
  otherwise a long frame would age a brand-new cloud twice (`ALongFrame_AcrossTheHissEnd_StillStepsTheNewCloud`).
- **The gas never writes to the grid.** A puff in a cell that turns solid is dropped — which is all the
  "rubble absorbs gas" rule needed. A pocket refilled during its hiss never vents.

**Measured design check (test, not harness):** a player who drills one row down before the vent opens is
never touched over the cloud's whole life — the gas rises away (`Contact_DrillingDownBeforeTheVentOpens_Escapes`).
Standing on the pocket is a hit the instant it vents.

**Two tests had to dodge float traps** (`0.6f − 0.5f − 0.1f` > 0): ticks are chosen so the hiss end never
lands on a subtraction residue.

### R8.4 — Gas in the rest of Core: release points + Crawler kills — 2026-10-27

Core only, still not wired (R8.6). 8 new NUnit tests (`GasInteractionTests`), **523/523** (EditMode); the
`tools/playtest` harness still builds. Spec: `cave-in.md` §4.3.

- **`GasReleased(GridPos)`** on `GravitySystem` (burst ring + Power Drill shockwave — both go through
  `ApplyShockwaveCell`), `BombSystem` (blast) and `EnemySystem` (Boomer blast). Fired **right after**
  `AirCapsuleLiberated`, at the same cell — the old event keeps feeding the air until the R8.6 switch, R8.9
  deletes it. Added alongside rather than renamed, same build-alongside rule as `CellType.Gas`.
- **`KillMethod.Gas`** + **`EnemySystem.NotifyGas(ICollection<GridPos> gasCells)`** — the caller passes
  `GasSystem.CopyGasCells` each frame (Core systems don't reference each other). Every living **Crawler**
  in a puff dies, dormant or active (like every physics kill, §6.5), at ×1 through the shared `KillOne`, so
  `EnemyKilled` → `AwardEnemyKill` pays 100 with no new scoring code.

**Decision (mine, flagged in the spec): Boomers are immune to gas.** The spec only named the Crawler. A gas
kill has no parent bonus, so going through `KillOne` a Boomer would die *without* detonating — the amplifier
(rule 9) silently wasted, the opposite of what a Boomer is for. Easy to flip later if playtests want it.

**Moved to R8.6: gas as a graze source.** It is one line in `GameBootstrap.CollectDangerCells()` (the
`GrazeSystem` takes any cells), which is View wiring — and `GameBootstrap` has no `GasSystem` until R8.6.
Decided now: **puffs only, never the hissing pocket** — the player drills the pocket themselves, so the
very next drill would be adjacent to it and every pocket would hand out a free +50.

**No View change needed for `KillMethod.Gas`:** `AudioManager` / `VfxManager` only special-case `Crush`
(the Boomer fallback), so a gas kill plays the normal Crawler death.

### R8.4b — `previewCaveIn`: the Cave-in + gas playable in Unity (debug toggle) — 2026-10-27

Dev request after R8.4: something visual to try the mechanic before the R8.6 switch. A **temporary**
`GameBootstrap` toggle that wires the real `CeilingSystem` + `GasSystem` in place of the air, with placeholder
visuals. Spec + limits: `cave-in.md` §10. 523/523, harness builds, **verified in play mode** (UnityMCP).

**Files:**
- `GameBootstrap` — `previewCaveIn` field; `SetUpCaveInPreview(freshBoard)` called from `LoadLevel` (nulls
  `_ceiling` / `_gas` when off, so nothing stale survives a toggle change), `TickCaveInPreview(dt)` at tick
  step 10c, `CaveInRespawnCell()` (decision B) used by `OnAvatarCrushed`; three one-line hooks: a drilled /
  Power-Drill-pierced pocket → `_gas.Release`, Power Drill → `RestorePowerDrill`, puffs in `CollectDangerCells`.
  The air tick is skipped while the preview is on; the Endless drain ramp also drives the ceiling speed.
- `CaveInPreviewView` (new, to delete in R8.8) — front line, dust band over the crumbling row, pooled puff /
  hiss sprites, `OnGUI` lead readout.
- `BoardView` — `rubbleColor` + a `Rubble` case in `VisualFor` (closes the R8.2 "renders as empty" gap).
- **Pulled forward from R8.5:** `DeathCause.CaveIn` / `DeathCause.Gas` (appended — existing values unchanged)
  + their `DeathRecapView` title / tip. Without them a cave-in hit would have been logged under a wrong cause.

**Play-mode check (tutorial board):** the front enters the board on time (5 s grace, 0.48 r/s), row 0 turns to
rubble, a still avatar takes 3 `CaveIn` hits and the recap names the cave-in; a straight dig where the Power
Drill pierced the (3,12) pocket → hiss → cloud rising behind the descending avatar → absorbed by the rubble.
The one heart lost came from the tutorial bomb (`BombBlast`, accepted in §5.14). No exceptions.

**Known placeholder limits:** board-local rows (full leash again at each Endless seam), frozen HUD air bar, the
pocket still drawn as the "AIR" pill, recap still prints "air restant 100 %" (R8.5 fixes that line).

### R8.4c — Gas dropped, the capsule pushes the front back — 2026-10-27

Dev call after playing the preview: "la mécanique de gaz ne m'intéresse pas mais je veux garder le ceiling
system". Asked what the capsule becomes without gas or air → **it pushes the front back** (recommended option).
Spec renamed `ceiling-gas.md` → **`cave-in.md`**; §4 rewritten. **503/503** (`dotnet test`, see below).

**Removed** (R8.3 + R8.4 undone): `Core/GasSystem.cs`, the `CellType.Gas` alias, `GasReleased` on
Gravity / Bomb / Enemy systems, `EnemySystem.NotifyGas`, `KillMethod.Gas`, `DeathCause.Gas` + its recap title / tip,
`GasSystemTests` (15) and `GasInteractionTests` (8). `BombSystem` / `GravitySystem` / `EnemySystem` / `KillMethod` /
`CellType` are back to their pre-gas versions (checked out from b041c16 / dd0da14 — R8.3/R8.4 had only
added gas to them; spec refs then renamed to `cave-in.md`). `DeathCause.Gas` was the last enum value, so no other value moved.

**Added:** `CeilingSystem.CapsuleRecoil = 0.75f` + `RestoreCapsule()` — the old +6 % × 12 / 100 = 0.72, rounded
like the Perfect Clear. 3 tests: the restore recoils by its constant (folded into `Restores_RecoilByTheirConstants`),
nothing extra at the leash, worth the old capsule (and < 3 s of front, like the air guard), a shockwave-freed
capsule wired to it recoils the front.

**Preview (`previewCaveIn`):** a drilled capsule (and the Power Drill's pierced 2nd block) → `RestoreCapsule`;
`AirCapsuleLiberated` from Gravity / Bomb / Enemy systems → `RestoreCapsule`. `CaveInPreviewView` lost its puff /
hiss sprites. Cave-in recap tip now names capsules first among the things that push the front back.

**⚠️ Not verified in Unity:** the UnityMCP server was down. Core + tests were compiled and run outside Unity
(a scratch net8.0 NUnit project compiling `Core/*.cs` + `CoreTests.cs` — the suite has no Unity dependency):
503 passed. The `tools/playtest` harness builds. **The View changes (GameBootstrap, CaveInPreviewView,
DeathRecapView) are not compiled yet** — open Unity and check the console, then try the preview.

**Update (R8.5 session): Unity was back** — the R8.4c View changes compile, and the suite runs 512/512 in Unity.

### R8.5 — Cave-in speeds + margin in the death recap — 2026-10-27

Core, built alongside the air like R8.1-R8.4 (the live game still runs on `AirSystem` until R8.6). 9 new NUnit
tests, **512/512 in Unity** (EditMode, compiled clean) and with `dotnet test`; the harness builds. Spec: `cave-in.md` §2.2 / §5.

- **`CampaignManager.CeilingSpeedForLevel`** (0.48 r/s levels 1-3, 0.84 after) and **`CeilingStartGraceForLevel`** (5 s / 3 s).
  Literals, not `SpeedForDrainRate(DrainRateForLevel)`: the air goes in R8.9 and these stay. A test pins that they
  equal the translated drain today (same 25 s / 14 s to die standing still); R8.7 may move them, R8.9 drops the guard.
- **`EndlessManager.CeilingSpeedForDepth`** (0.6 + 0.06 per 20 rows, capped 1.2 at depth 200) + live **`CeilingSpeed`**
  and **`CeilingSpeedChanged`**, updated next to the drain in `NotifyAvatarPosition`, reset in `Reset`. Same
  pin-to-the-drain-curve test over depths 0-300.
- **`DeathReport.Lead`** (`float?`, rows of margin at death, clamped ≥ 0; null on the air game) via an optional
  `NotifyDeath(..., lead)`. **Recap detail line** moved into `DeathRecapView.DetailLine`: a `CaveIn` death reads like
  suffocation ("Dernier forage il y a 2,4 s · après 1:16" — both mean "you stopped"); any other death reads
  "Coup fatal à 1:16 · marge 3,5 rangées" when a margin was reported, else the old "air restant N %".
- **Preview** now uses these: front speed from `CeilingSpeedForLevel` / `_endless.CeilingSpeed` (+ `CeilingSpeedChanged`
  instead of translating `DrainRateChanged`), grace from `CeilingStartGraceForLevel`, and passes `_ceiling.Lead` to
  `NotifyDeath` — the recap's last placeholder ("air restant 100 %") is gone.

**Deviations from the plan row:**
- **`DeathCause.Suffocation` NOT removed** — the air still kills in the shipped game until R8.6, and `AirDepleted` →
  `NotifyDeath(Suffocation)` is live. It goes with `AirSystem` in R8.9.
- **`ScoreSystem` untouched** — `DangerZone` has been an input bool since R7.5; R8.6 only rewires its source
  (`CeilingSystem.DangerZoneChanged`, already done in the preview).

### R8.6 — The switch: the Cave-in runs the game — 2026-10-27

**The air no longer kills.** `GameBootstrap` now plays on a persistent `CeilingSystem`; the `previewCaveIn`
toggle and its `SetUpCaveInPreview` / `TickCaveInPreview` are gone. Full wiring list: `cave-in.md` §11.
3 new NUnit tests (`AirSystem.Mirror`), **515/515 in Unity**, harness builds, **verified in play mode** (UnityMCP).

- **Absolute rows via `_rowOffset`** (Endless: `SegmentStartDepth`, else 0). Worked out before coding: an Endless
  board is `SpawnRows + SegmentRows + FloorRows` = 64 rows and the seam fires at the exit row 62; the next board's
  spawn row 2 maps to `S + 60 + 2` — the same absolute row. So the front survives the seam with no special case,
  which is why `CeilingSystem` lives in `Awake` and is only `Reset` on a fresh board.
- **Seam pre-fill** (`cave-in.md` §5.1): after the new board, its views and its enemies are built,
  `SwallowBoardRows(0, SwallowedRows − offset)` turns every row the front already passed into rubble, then
  `NotifyAvatarRow`. `SwallowBoardRows` clamps to the board and **never reaches the avatar's row**.
- **Every former air restore is now a recoil** on the existing handlers (drill capsule, Power Drill 2nd block,
  `AirCapsuleLiberated` ×3, burst, bomb chain, Perfect Clear with `ShiftDown`, Power Drill). The drill itself
  restores nothing (§2.3). No `AirSystem.Restore*` call remains in the View.
- **Respawn decision B for every hit** (`RespawnCell`, the preview's `CaveInRespawnCell` with absolute→board rows).
- **⚡D4 retired:** the front ticks in freefall (falling IS gaining margin). Frozen during the R6.14 level-end settle.
- **`disableAir` → `disableCeiling`** with `[FormerlySerializedAs("disableAir")]`, so a scene that had it ticked keeps it.

**The bridge (deviation — not in the plan row): `AirSystem.Mirror(float percent)`.** The plan said "switch off
`AirSystem`", but the HUD bar + grace cue + breathe hint (R6.2/R6.3), the Danger Zone vignette (R7.10) and the
heartbeat (R7.11) all read `AirSystem`, and rewriting them is R8.8. Switching the air off outright would have left
the player with a frozen 100 % bar and no danger feedback for two steps. Instead: `DrainRate = 0`, no `AirDepleted`
wiring, its `Tick` only runs the start-buffer clock (same grace as the front, so the HUD countdown matches), and
`Mirror(_ceiling.LeadPercent)` every frame. Everything downstream works unchanged; R8.8 repoints it, R8.9 deletes it.
Known wording leftovers until R8.8: the bar is labelled "AIR", the hint says "Fore pour respirer !".

**Play-mode check (UnityMCP, reflection probes):**
- Tutorial, still avatar, front sped to 3 r/s: 5 s grace held, row 0 → rubble, the HUD air bar tracked the margin
  (3 % → DANGER ×2), 3 `CaveIn` hits → game over, recap "Rattrapé par l'éboulement · Dernier forage il y a 14,5 s".
- Endless, forced seam with the front 0.6 rows behind: segment 1 loaded with offset 60, front speed 0.84 r/s
  (depth ramp), the new board's top rows rubble, no exception, console clean.
- **Fixed on the screenshot:** the placeholder margin readout (`OnGUI`) drew over the game-over card → hidden while
  `Time.timeScale == 0`.

**Not exercised live:** a capsule recoil and a Perfect Clear `ShiftDown` (unit-tested in R8.1/R8.4c; wiring is one
line each). The harness still plays on the air — parity is R8.7.

### R8.7 — Harness parity + Cave-in calibration — 2026-10-27

Harness only (`tools/playtest`), no Unity code touched except two doc comments ("Provisional" → "measured, kept").
Full write-up: `balance.md` §15.11. 515/515 unchanged; the harness builds and runs (~55 s).

- **Parity with R8.6:** `Persist.Ceiling` (one front per run, absolute rows, `RowOffset`), `Sim.UseCampaignLevel(level)`
  replaces the 7 copies of the air drain + buffer set-up, `SwallowRows` mirrors `GameBootstrap.SwallowBoardRows`,
  `OnCaveIn` counts front hits (never covered by `CrushImmune`), every air restore became a `Recoil` that records the
  rows it actually bought (the leash caps it), the Endless seam pre-fills passed rows. Air removed from the harness.
- **Spawn row 0 → 2** (the game's `spawnCell`): with row 0 the Endless seam would hand out 2 free rows of margin.
- **Reports** now speak margin: `lead@end` / `leadMin`, the front ledger, `cave-in` outcomes; 6b's columns are
  descent rows/s, recoil rows/s and front hits.
- **Knobs** `CEIL_SPEED_SCALE` / `CEIL_MAXLEAD` (env vars) so one build compares settings.

**Measured** ×1 / ×1.5 / ×2 front speed and `MaxLead` 12 / 8. **Dev kept ×1** — see §15.11.

### R8.8 — Cave-in visuals + audio — 2026-10-27

View pass, play-mode verified with screenshots (UnityMCP). 1 new NUnit test, **516/516 in Unity**. Full list:
`cave-in.md` §12. Two player-facing picks asked first: the capsule becomes a **mine timber prop** (étai), the bar is
labelled **"ÉBOULEMENT"**.

- **Repointed, not bridged:** HUD (`Init(…, CeilingSystem …)`), `VfxManager` vignette and `AudioManager` heartbeat now
  read `CeilingSystem`. `GameBootstrap` has **no `AirSystem` any more** (field, resets, Tick, Mirror all gone) — only
  `HelpScreenView` still reads its constants (R8.9). HUD identifiers renamed (`_leadFill`, `RefreshLead`,
  `_descendHint`…); the R6.2 grace cue needed `CeilingSystem.StartGraceDuration` (+1 test).
- **`CaveInView`** (git-renamed from `CaveInPreviewView`, OnGUI readout removed): procedural pixel-art teeth per column,
  a glow strip behind them (sorting 8, teeth 9 — silhouettes), dust band, a 48-pebble pool. It subscribes to the
  persistent `CeilingSystem` (`RowsSwallowed`, `AvatarReached`) and unsubscribes in `OnDestroy` (rebuilt per board).
- **Rubble tile**: `BoardView.GetRubbleSprite()` — 16×16 Voronoi cobbles, wrapped so neighbours tile seamlessly.
- **Capsule tile**: `CapsuleTileGenerator` rewritten (timber prop; square-ended beams after the first render read as
  a stool; continuous grain after the first one looked blocky). Capsule shine retuned gold.
- **Audio**: `SfxSynth.Rumble` + a looped `_caveInSource`, level = proximity². **Name clash caught by the compiler**:
  AudioManager already had a Tier 2 `rumbleVolume` / `_rumbleClip` (R7.11) — the new ones are `caveIn*`.

**Not done here (R8.9):** help pages still describe air; `AirSystem` + its tests + `Mirror` + `DeathCause.Suffocation`
still exist (unused by the game). **Listen in play mode**: the rumble level was set by reasoning, not by ear.

### R8.9 — Cleanup: the air is gone — 2026-10-28 (R8 COMPLETE)

**462/462 in Unity** (EditMode, compiled clean), harness builds, help page screenshot-checked. Details: `cave-in.md` §13.

- **Core:** `AirSystem.cs` deleted (incl. the R8.6 `Mirror` bridge). `DeathCause.Suffocation` removed — it sat
  before `CaveIn`, so `CaveIn`'s value moved; safe, no enum value is persisted. `CampaignManager` lost
  `DrainRateForLevel` / `AirStartGraceForLevel`; `EndlessManager` lost the whole drain ramp (its depth→speed ramp
  now has its own `CeilingStepRows`); `CeilingSystem.SpeedForDrainRate` removed. Comments that pointed at
  `AirSystem.RestoreCapsule` / `IsDangerZone` now point at `CeilingSystem`.
- **`DeathReport`:** `Air` field gone, `Lead` non-nullable, `NotifyDeath(cause, position, lead)`; `None` with no
  recorded hit falls back to `CaveIn`. `DeathRecapView.DetailLine` lost its air branch.
- **Tests:** −54 (46 `AirSystemTests`, 8 drain / translation-guard tests). The DeathTracker suite was rewritten
  around `CaveIn` + `Lead`; the speed tests keep their literal values but no longer pin the old drain translation.
- **Help:** page 5 is "L'ÉBOULEMENT ET LES CŒURS"; "capsules d'air" → "étais"; pages 1/3/4 lost their air lines.
  **Screenshot fix:** the first wording left ~5 px under the card at 1280×720 → two lines shortened to fit on one
  line each (~24 px margin now; page 6 stays the tightest at 693/720).
- **Docs:** CLAUDE.md pitch, v3 bullets, a new "v3.3 The Cave-in" section and rules 1/3/4/5/10 rewritten (the
  `cave-in.md` §7 proposal, adopted); architecture §3.3/§7 now show `CeilingSystem` wiring; GDD updated to v3.3
  (header, pillars, §4.9 → the Cave-in, §4.10/4.12/4.13, §7 front ramp, §8 rules).

**Not done (out of R8's scope):** the GDD's older v3.1 sections (Color Streak §4.7, etc.) still predate v3.2 — the
GDD was last synced 2026-07-23; a full resync is separate work.

### R6.19 — Endless enemy placement — 2026-11-02

Deferred from R5.13: until now only campaign boards had enemies, so Endless — "the real game" — had none.
4 new NUnit tests, **466/466** (`dotnet test` outside Unity — the UnityMCP server was unreachable this session,
see below). The harness builds (it has no EnemySystem, unchanged).

- **Counts** (`StrateGenerator.EndlessCrawlerCount` / `EndlessBoomerCount(startDepth, rows)`): quoted per
  `EndlessCountRows` (60) and scaled with the segment height; they follow the endless terrain's own ramp
  (difficulty = `startDepth / EndlessRampRows`, capped at 1). Crawlers 2 → 5, Boomers 0 → 4: segment 0 gets 2
  Crawlers and no Boomer, segment 1 (start depth 60) 4 + 3, every later segment 5 + 4 — the campaign's level-10
  density (11 enemies / 72 rows), pinned by a test so the two can't drift apart.
- **Placement** reuses the campaign rules unchanged: `PlaceEnemies(board, level, rng)` is now a thin overload of a
  new `PlaceEnemies(board, crawlers, boomers, rng)` (negative counts clamp to 0); a test checks the two give
  identical results for the same level.
- **Wiring:** `GameBootstrap.SpawnEnemiesForBoard` gained an Endless branch, seeded from
  `EndlessManager.SegmentSeed(runSeed, index)` × the same constant as the campaign — so a Daily Dig well has the
  same enemies for every player. Activation was already there (`ActivateEnemiesInView`, R5.9/R5.12); the seam
  pre-fill (R8.6) runs after the spawn, so an enemy in a row the front already passed is buried silently.

**✅ Play-mode check (2026-12-07, UnityMCP):** compiles clean; an Endless run spawned **2 Crawlers + 0 Boomer** on
segment 0, **4 + 3** on segment 1 (start depth 60) and **5 + 4** on segment 2 (start 120) — exactly the tested
counts. The old board's `EnemyView` is torn down at each seam, the in-view Crawler woke with its "!" and two
`Enemy` hits were logged on the idle avatar (expected: nobody was playing). Console clean.
