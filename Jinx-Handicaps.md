
Jinx is a *self-correcting deliberately punitive handicap system for pure pursuit race series.*

---

## 1. Jinx summary

Intended for races that are pure pursuit format: the slower boats start earlier, the faster boats start later, then whoever crosses the finish line first wins. There is no
time correction factor applied to the results.

After each race, a boat's handicap is adjusted to achieve the effect on their next starting time as follows:

 - **Top finishers receive fixed time penalties** by place. For example: 5 minutes for first, 4 for second, 3 for third, 2 for fourth, 1 for fifth. This is added to their next start time.

 - **The penalty pool is redistributed across the rest of the fleet**, weighted by each boat's gap from the winner (close-behind boats get tiny shares; the back of the fleet gets the most). The winner's own share of the pool depends on race length: it ramps from half of an even share (short race) down to zero (race at or over the ideal length) — the long race itself has already absorbed the penalty, so no give-back is needed.

 - **Fleet adjusted for the earliest starter** so that the slowest boat starts exactly on the earliest allowed start time.

---

## 2. Hidden complexities

### 2.1 Time Correction Factors.
A boat's handicap is not recorded, maintained or calculated directly as a start time. Instead, all boats are assigned a **TCF** (Time Correction Factor) which can be applied to races of any duration. Thus any fixed time penalties must be back
calculated to a TCF delta based on either the actual race duration or the expected duration of the next race. 

### 2.2 Expected race duration.
A minute change to a start time is much more significant for a short race vs a long race.   Thus the algorithm must need to know the estimated duration of the next race in the series.    This may depend on multiple factors: available daylight; max allowed race duration; selected course length; weather; the types of boats that come on the day.  

Most of these factors will only be known on the day, thus only the target race duration can be an input to the algorithm. Course lengths will need to be selected on the day to try to achieve the target duration given the weather and expected starters.

### 2.3 Bonus distribution
The start time penalties given to the top finishers are given back to the fleet to ensure that the aggregate start time (and thus TCFs) do not diverge significantly from the actual TCFs expected in other handicapping systems.

---

## 3. State and inputs

### 3.1 Per-boat state

Behind the published start times, each boat carries a **TCF** (Time Correction Factor), which is used to calculate an individual start time based on the expected race duration.

The TCF carries full precision, with minute rounding is only applied when publishing start times.

### 3.2 Per-race inputs

For each race the Handicapper provides:

| Symbol | Meaning |
|---|---|
| `t_target_elapsed` | Target median elapsed time, in minutes. Set from course length and/or seasonal daylight available (eg. 60 minutes early in a Twilight season and 90 minutes at the height of summer). Used to set start times and to calibrate reward weighting. |
| `t_earliest_start` | Wall-clock start time of the slowest boat. Default `18:00`. |

### 3.3 Configuration parameters

| Parameter | Default | Meaning |
|---|---|---|
| `penaltyList` | `[5, 4, 3, 2, 1]` | Fixed time penalties in minutes for 1st, 2nd, 3rd... place. Configurable, e.g. `[3, 2, 1]` or `[6, 4, 2]`. |
| `idealRaceLength` | `90 minutes` | The cross-over race length for the winner's share of the redistribution: at or above this median elapsed the winner gets no give-back; well below it the winner gets up to half of an even share. Also drives the `γ` exponent that shapes how the rest of the pool is spread across non-winners by gap. Set roughly to your expected typical race length for the season. |
| `dnfAllowance` | `5 minutes` | Added to the longest finisher's elapsed time to produce an effective elapsed time for DNF and RET boats. |


---

## 4. Computing pursuit start times

Each boat's expected elapsed time:

```
τᵢ = t_target_elapsed × TCF_med / TCFᵢ
```

where `TCF_med` is the median TCF across boats starting that race. The median boat is expected to finish in `t_target_elapsed`; faster boats (higher TCF) sooner, slower boats (lower TCF) later.

Start delay relative to the slowest boat:

```
Δtᵢ = τ_max - τᵢ
```

where `τ_max` is the largest `τ` in the fleet. The slowest boat starts first with delay 0; the fastest boat starts last.

Published start time:

```
t_startᵢ = t_earliest_start + round(Δtᵢ)
```

The slowest boat always starts at 18:00. Round to the nearest minute for publication. Rounding error is absorbed by the TCF on the next update.

---

## 5. Determining each boat's effective elapsed time

Before allocating adjustments, assign an effective elapsed time to every participating boat:

| Status | Effective elapsed time |
|---|---|
| **Finished** | `handicap_elapsed_time` per §5.1. |
| **DNF / RET** | Elapsed time of the slowest finisher plus `dnfAllowance`. |
| **DSQ** | Excluded from adjustments. TCF does not change. |
| **DNC** | Did not come. Excluded entirely. TCF does not change. |

Multiple DNF / RET boats share the same effective elapsed time and therefore receive equal rewards from the pool.

A boat that has a recorded finish counts as **Finished** for handicap purposes, regardless of whether an actual start time was captured. The race officer's start sheet is captured for the on-water start-line work, not for the handicapper — when it's missing the handicap engine still runs.

### 5.1 Effective start and the scoring / handicap primitives

There are two separate purposes the start time is used for:

- The **handicap engine** wants the boat's actual sailing time over the course, regardless of how the race is scored. A boat that started 30 s late physically sailed 30 s less; the engine should see that. (This is a change from earlier drafts that asymmetrically clamped late starts to `allocated_start`.)
- The **place sort key** wants the boat's official scored finish, which includes the OCS 5-min penalty plus the period the boat was early.

The primitives below are evaluated **in order** — `effective_start` only depends on the external `OCS_FLAGGED` signal, not on the formula-derived `OCS`, so there's no circular reference.

```
OCS_PENALTY = 5 min

OCS_FLAGGED = the RO has flagged the boat OCS (manual override)

effective_start = (actual_start captured) ? actual_start
                : OCS_FLAGGED              ? allocated_start − 1s
                                           : allocated_start

late  = effective_start − allocated_start                  // positive = started after allocated
early = −late                                              // positive = started before allocated

OCS = OCS_FLAGGED || early > 0

scored_finish_time = OCS ? finish + early + OCS_PENALTY
                         : finish

scored_elapsed_time   = scored_finish_time − allocated_start
handicap_elapsed_time = finish − effective_start
corrected_time        = TCF × scored_elapsed_time          // TCF = currentTcf (edits apply)

corrected_finish_time = finish + max(early, 0)             // REPORT COLUMN — see below
```

**`corrected_finish_time` is not `scored_finish_time`.** They differ by the OCS
penalty, deliberately:

| | Gives back the head start | Adds the 5-min penalty | Used for |
|---|---|---|---|
| `scored_finish_time` | yes | yes | place sort, engine input |
| `corrected_finish_time` | yes | **no** | the printed finish report |

The finish report goes to a human who types it into SailSys *along with the OCS
flag*, and SailSys applies the penalty that flag implies. Putting the penalty in
the printed number as well would apply it twice. A boat finishing at 19:46:10
having crossed 5 s early prints as **19:46:15, flagged OCS** — not 19:51:15.

Both values live in `static/scoring.js` and are pinned by
`static/scoring-test.html`. Do not reconcile one to the other.

Worked cases:

| Situation | effective_start | early | OCS | handicap_elapsed | scored_finish | scored_elapsed |
|---|---|---|---|---|---|---|
| `actual = allocated − 5s` (crossed early) | actual | +5s | true | finish − allocated + 5s | finish + 5s + 5min | finish − allocated + 5s + 5min |
| `actual = allocated + 5s` (crossed late)  | actual | −5s | false | finish − allocated − 5s | finish | finish − allocated |
| no actual, no OCS flag                    | allocated | 0 | false | finish − allocated | finish | finish − allocated |
| no actual, RO flagged OCS                 | allocated − 1s | +1s | true (via flag) | finish − allocated + 1s | finish + 1s + 5min | finish − allocated + 1s + 5min |

The `−1s` in the flagged-but-no-actual branch contributes a token 1-second early period on top of the flat 5-min penalty, so the engine and the place sort both feel it. The unflagged + no-actual case stays at `effective_start = allocated_start` exactly, so `OCS = false` and no penalty applies.

Every boat has its own gun in a pursuit race, so crossing early is **derivable** from the captured times rather than an RO judgement call — which is why `OCS` is auto-flagged whenever `actual < allocated`.

### 5.2 Scoring & places

Places are computed locally from the captured times — there is no external
system to defer to. The Entrants table ranks by one of three keys:

| Mode | Sort key |
|---|---|
| **Pursuit** (default) | `scored_finish_time` — in a pursuit race the finish order *is* the result |
| Scratch | `scored_elapsed_time` |
| TCF | `corrected_time` = `TCF × scored_elapsed_time` |

`TCF` is the entrant's TCF for this race, with any unsaved edit applied — so
blurring out of a TCF input re-ranks the table immediately in TCF mode.

**Ties** share the better place, and the next distinct key jumps past them:
three boats tied at 5th are followed by 8th, not 6th.

**Excluded from the placings** (blank Place): boats flagged DNC, DNS, DNF, DSQ,
RET, ABD or AVG. A boat with a finish time but no captured actual start still
scores — the missing start is a bookkeeping gap, not a non-start (§5.1).

#### Manual flag overrides

The Flags column is editable: clicking a row's cell opens a checkbox popover.
The **effective flag set** that drives every downstream reader (Place,
Adjustment, corrected finish, the OCS branch of `effective_start`) is

```
effective_flags = (auto-from-times ∪ manually-added) \ manually-removed
```

- **Auto-from-times** flags are derived from the captured times: AVG for the
  duty boat, DNC for a boat that never came, DNF/DNS for one that came but did
  not finish, OCS for one that crossed early. Normally you clear these by fixing
  the time, not the flag.
- **An explicit classification wins.** Adding DNF or RET suppresses the derived
  one, so a boat the RO has called RET is not also reported as DNF.
- **Removing a derived flag is allowed** — removing OCS from a boat that
  crossed early drops the penalty from its scored finish. The override is
  deliberate and survives a reload.

Overrides live in `sessionStorage` per race and are re-applied on page load,
along with any unsaved times.

#### Engine input

Processing sends the engine one row per boat: its current TCF, its status
(§5), its `handicap_elapsed_time` in minutes, and its `finishPosition` — the
place computed by the rules above. Boats entered as one-offs are left out:
they have no register boat for a new TCF to land on.

Series points are **not** computed here. sail-jinx produces per-race results;
the series standings are scored elsewhere, from the transcribed results.

---

## 6. Allocating time adjustments

### 6.1 The penalty pool

The penalty pool `P` is the sum of the configured penalty list:

```
P = sum of penaltyList
```

For the default `[5, 4, 3, 2, 1]`: `P = 15 minutes`.

### 6.2 Fixed penalties for top finishers

Each boat finishing in a position covered by `penaltyList` receives that penalty added to their next start time:

```
penaltyᵢ = penaltyList[position - 1]    (0 if position exceeds list length)
```

There is no cap on the list relative to fleet size. If only 3 boats race with penalties `[5, 4, 3, 2, 1]`, the pool is still 15 minutes (only the first 3 terms apply: `P = 5 + 4 + 3 = 12 minutes`). If all 5 penalty positions are filled, `P = 15 minutes`.

### 6.3 The winner's share

> ⚠️ **This section and §6.4 do not describe what the code does.** The
> divergence predates the v2 standalone work and is recorded here rather than
> quietly resolved, because it is a question about the *algorithm's intent*, not
> about the implementation.
>
> `PursuitHandicapEngine` applies **no winner factor and no gap anchoring**. It
> weights every participating boat by its own `elapsedᵢ^γ`, so the pool is
> shared across the whole fleet with longer-on-the-course boats taking more.
>
> The reasoning in the code is that in a pursuit race the first boat home is the
> *slowest* boat in elapsed terms — it got the biggest head start — so a
> `(elapsedᵢ − e_winner)^γ` gap formula inverts the intended behaviour and
> concentrates the pool on one boat. Plain `elapsedᵢ^γ` behaves correctly for
> both pursuit and scratch starts.
>
> Either the spec below should be updated to match, or the engine should be
> changed to match the spec. **This needs a decision.** The worked examples in
> §6.6 and §6.7 follow the spec, not the code.

The winner (boat with the lowest effective elapsed time) is treated specially. In a race that already ran long, the penalty has effectively been absorbed by the long elapsed time and the winner deserves no give-back. In a short race the penalty is large relative to elapsed time, so the winner gets a partial give-back. A `winner_factor` interpolates between these regimes from the actual median elapsed time:

```
ratio          = median_elapsed / idealRaceLength
winner_factor  = clamp(1.5 × (1 - ratio), 0, 0.5)
N              = number of participating boats
reward_winner  = winner_factor × P / N
```

| `median_elapsed / idealRaceLength` | `winner_factor` | Notes |
|---|---|---|
| `≥ 1` (median at or above ideal) | `0` | Winner keeps the full penalty. |
| `= 2/3` (e.g. 60 min, ideal 90) | `0.5` | Winner gets half of an even share. |
| `< 2/3` | `0.5` | Saturated — no further increase for very short races. |
| in between (2/3 to 1) | linear ramp | Smooth interpolation. |

Ties for fastest split `reward_winner` equally; in the usual case there is one winner.

`median_elapsed` is the median across **all** participating boats (finishers' actual + DNF/RET's effective). This makes the factor depend on what actually happened, not on the pre-race target.

### 6.4 Redistribution to the non-winners

The remaining pool is shared across the non-winners, weighted by each boat's **gap from the winner** raised to a power `γ`:

```
remaining     = P − Σ reward_winner
gapᵢ          = eᵢ − e_winner          (≥ 0, equal to 0 for tied winners)
wᵢ            = gapᵢ^γ                  (= 0 for tied winners)
rewardᵢ       = remaining × wᵢ / Σwⱼ   (sum over non-winners)
```

A close-behind 2nd-placer picks up only a tiny share; a DNF at the back of the fleet picks up the most. The trajectory from winner (smallest share) to last (largest share) is smooth and monotonic.

The exponent `γ` is unchanged from earlier versions of the spec — it shapes how aggressively the back of the fleet is rewarded:

```
γ = t_target_elapsed / (t_target_elapsed + idealRaceLength)
```

- At `t_target_elapsed = 0`: `γ = 0`, all gap weights collapse to 1 — pool is split evenly across non-winners.
- At `t_target_elapsed = idealRaceLength`: `γ = 0.5`, weights are √gap.
- At `t_target_elapsed ≫ idealRaceLength`: `γ → 1`, weights are nearly linear in gap.

If every participant is tied at the winner's elapsed (no spread at all), `Σwⱼ = 0` and the `remaining` pool is split evenly across the non-winners as a degenerate-case fallback.

### 6.5 Net adjustment

Each boat's net time adjustment is:

```
Δsᵢ = penaltyᵢ - rewardᵢ
```

A positive `Δsᵢ` means a later start next race (worse). A negative `Δsᵢ` means an earlier start (better).

By construction, `Σ Δsᵢ = 0` across all participating boats — the rewards (winner share + non-winner shares) always sum to `P`, so the aggregate fleet start time is conserved.

### 6.6 Worked example A — long race (no winner reward)

Default penalties `[5, 4, 3, 2, 1]`, `t_target_elapsed = 90`, `idealRaceLength = 90`, fleet of 8.

Elapsed (minutes): 85, 90, 95, 100, 105, 110, 115, DNF (effective 120). Median = (100 + 105) / 2 = **102.5**.

```
P             = 15
ratio         = 102.5 / 90 = 1.139
winner_factor = clamp(1.5 × (1 - 1.139), 0, 0.5) = 0    ← long race
reward_winner = 0
remaining     = 15

γ             = 90 / (90 + 90) = 0.5
gapᵢ          = [0, 5, 10, 15, 20, 25, 30, 35]
wᵢ            = √gapᵢ = [0, 2.24, 3.16, 3.87, 4.47, 5.00, 5.48, 5.92]
Σwⱼ           = 30.14

Rewards:
 1st (85):    0.00  ← winner
 2nd (90):    1.11
 3rd (95):    1.57
 4th (100):   1.93
 5th (105):   2.23
 6th (110):   2.49
 7th (115):   2.73
 DNF (120):   2.94
                Σ = 15.00

Net adjustments:
 1st:  +5 − 0.00 = +5.00 min
 2nd:  +4 − 1.11 = +2.89
 3rd:  +3 − 1.57 = +1.43
 4th:  +2 − 1.93 = +0.07
 5th:  +1 − 2.23 = −1.23
 6th:   0 − 2.49 = −2.49
 7th:   0 − 2.73 = −2.73
 DNF:   0 − 2.94 = −2.94
                Σ ≈ 0
```

The winner cops the full 5-minute penalty. The DNF recovers the most. 2nd place — only 5 min behind — still pays most of their 4-min penalty.

### 6.7 Worked example B — short race (winner gets half-share)

Same fleet, `t_target_elapsed = 60`, `idealRaceLength = 90`. Tight finishers: 40, 45, 50, 55, 58, 59, 60, DNF (effective 65). Median = (55 + 58) / 2 = **56.5**.

```
ratio         = 56.5 / 90 = 0.628    ← short race
winner_factor = clamp(1.5 × (1 - 0.628), 0, 0.5) = 0.5
reward_winner = 0.5 × 15 / 8 = 0.9375
remaining     = 15 − 0.9375 = 14.0625

γ             = 60 / (60 + 90) = 0.4
gapᵢ          = [0, 5, 10, 15, 18, 19, 20, 25]
wᵢ            = gapᵢ^0.4 = [0, 1.90, 2.51, 2.95, 3.18, 3.25, 3.31, 3.62]
Σwⱼ           = 20.73

Rewards:
 1st (40):   0.938  ← winner factor share
 2nd (45):   1.291
 3rd (50):   1.704
 4th (55):   2.004
 5th (58):   2.155
 6th (59):   2.202
 7th (60):   2.248
 DNF (65):   2.458
                Σ = 15.00
```

The winner picks up 0.94 min (about half of the even share of 15/8 = 1.875). 2nd place — only 5 min behind — gets 1.29. The DNF still tops out at 2.46.

---

## 7. Converting time adjustments back into TCF changes

### 7.1 The scale: how long the race was

The conversion measures a time adjustment against the length of the race that produced it. That length is `T_race`, **the median over finishers of `TCF_i × elapsed_i`** — the race expressed in minutes of a notional 1.000-TCF boat. It is back-calculated from what actually happened rather than taken from the pre-race target, and the median rather than the mean so one boat that parked in a hole does not stretch the scale.

> **Retired: V₀.** Earlier versions of this document wrote §7.1 in nautical miles, by way of a configured `V₀` — the speed of a notional 1.000-TCF boat, `algorithm.v0knots`, defaulting to 5.5 kn. That form is `D_race = median(TCF_i × V₀ × E_i / 60)` and `new_TCF = TCF / (1 − Δs × TCF × V₀ / (60 × D_race))`. It gives the same answers, because `V₀` is a positive constant: it passes through the median and then divides straight back out. It never reached the result, and its other job — sizing a course from a target duration — went when course length did. It is no longer configured. Old `config.yaml` and `series-config/*.json` files carrying the key still load; it is ignored.

### 7.2 Formula

For a boat with current `TCFᵢ` and net adjustment `Δsᵢ` (minutes):

```
new_TCFᵢ = TCFᵢ / (1 − Δsᵢ × TCFᵢ / T_race)

where  T_race = median over finishers of (TCF_i × elapsed_i)
```

A positive `Δsᵢ` (penalty) increases the TCF, which pushes the boat's start time later. A negative `Δsᵢ` (reward) decreases the TCF, pushing the start earlier.

---

## 8. Per-race procedure

1. **Pre-race.** RO sets `t_target_elapsed` (and confirms `t_earliest_start`, default 18:00). Compute `TCF_med` from current TCFs of starters. Compute each `τᵢ`, then each start time, round to the minute, and publish.

2. **Race.** Run it. Record finish times. Mark DNF / RET / DSQ / DNC as appropriate.

3. **Post-race.**
   a. Assign effective elapsed times: finishers use actual time; DNF / RET boats use the slowest finisher's time plus `dnfAllowance`. Exclude DSQ and DNC.
   b. Compute the median effective elapsed across participants; compute `winner_factor = clamp(1.5 × (1 − median/idealRaceLength), 0, 0.5)`.
   c. Identify the winner(s) (lowest effective elapsed) and assign `reward_winner = winner_factor × P / N` (split equally on ties).
   d. Compute `γ` from `t_target_elapsed` and `idealRaceLength`. Compute non-winner weights `wᵢ = (eᵢ − e_winner)^γ` and distribute the remaining pool proportionally.
   e. Apply fixed penalties to top finishers.
   f. For each boat, compute net `Δsᵢ` and convert to `new_TCFᵢ` using the race's back-calculated `T_race`.
   g. Save new TCFs as input for the next race.

### 8.1 Per-race handicap history (`data/store/entrants/{raceId}.json`)

Each race's entrant list carries the TCF every boat sailed that race on. That
file *is* the handicap history: processing race 5 writes race 6's entrants and
cannot disturb what race 4 says.

```json
{ "raceId": "r-1d33e9", "savedAt": "...", "tcfSource": "CARRIED_FORWARD",
  "sourceRaceId": "r-6028", "sourceRaceNumber": 1,
  "entrants": [ { "boatId": "b-07", "sailNumber": "AUS9", "name": "Quick Silver",
                  "tcf": 1.0836, "entryType": "ROSTER" } ] }
```

`tcfSource` records where the handicaps came from — `ROSTER` for the first race
of a series, `CARRIED_FORWARD` from the previous race's processing, or
`MANUAL_EDIT` once an admin has typed one. The race page shows it as
"handicaps carried forward from race N".

Earlier versions needed a *separate* snapshot file for this, because SailSys
owned the handicaps and only ever stored the latest value. With the entrants
local there is nothing to shadow, and a manual edit to one boat is structurally
incapable of dropping the TCFs carried forward for the rest of the fleet.

**Locking.** Saving handicaps writes `adjustments/{raceId}.json`, and the
presence of that file is what locks the race — times and TCFs stop being
editable, because changing them would make the saved adjustments, and the next
race's handicaps, a lie. Unlocking deletes it. There is no stored status field.

## 9. Practical notes and edge cases

**Small fleets.** The algorithm degrades gracefully at small fleet sizes. With 1 boat racing alone, there is no non-winner to receive the redistribution, so the entire pool goes to the lone winner via `winner_factor × P / N` — i.e. zero in a long race (boat cops the penalty unchallenged) or half-share in a short race. The "1 boat, 5-min penalty, 5 min back, net zero" property no longer holds; the long-race rule supersedes it.

**Rounding.** Start times round to the minute; TCF carries the fractional remainder. A small `Δs` may not change a published start time immediately, but the TCF shift compounds and eventually tips a minute boundary.

**Missed races (DNC).** TCF freezes. No punishment for showing up, no reward for hiding.

**Disqualification.** TCF freezes. DSQ is its own consequence.

**Tuning `idealRaceLength`.** This is the primary tuning knob for how aggressively the back of the fleet is rewarded. Set it to your expected typical race length for the season. A shorter value makes the weighting more elapsed-time-sensitive across the whole season; a longer value keeps it closer to even in most races.

**Tuning `penaltyList`.** Heavier lists push podium finishers back further and faster. Lighter lists make the system more forgiving. A good starting point is to ask: how many minutes back should the winner start next race? That is roughly `penaltyList[0] × (1 - 1/N)` for a typical fleet size N.

**Anti-sandbagging.** A boat could deliberately tail-end to harvest rewards. In practice the reward at the back of the fleet is modest, sustained sandbagging requires sustained pretence across many races, and the social cost in a club fleet is high.

**Convergence.** After enough races, TCFs settle so each well-sailed boat sits around mid-fleet on average. Because starting PFs already reflect known performance differences, the system should be near equilibrium from race one.

---

## 10. Configuration summary

Defaults proposed for first-season trial:

```yaml
penaltyList:           [5, 4, 3, 2, 1]   # minutes for 1st through 5th
idealRaceLength:       90                 # minutes; halfway point for reward weighting
dnfAllowance:          5                  # minutes added to slowest finisher for DNF/RET
t_earliest_start:      "18:00"
DNF_RET_treatment:     slowest_finisher + dnfAllowance
DNC_DSQ_treatment:     freeze TCF
```

All values revisable after the first season's data.

---

## 11. Implementation

Self-contained Java server, modelled on
[sailing-pf](https://github.com/gregw/sailing-pf).

| Concern | Choice |
|---|---|
| HTTP server | Jetty 12 (embedded) |
| HTTP client | **none** — sail-jinx makes no outbound calls |
| Front end | Plain HTML + JavaScript, served as static resources |
| Configuration | YAML (`data/config/config.yaml`) |
| Persistence | JSON files on disk, one per logical entity |
| Build | Maven |

No database, no framework, no external service.

### 11.1 Where the algorithm lives

Split deliberately in two:

- **`pursuit/PursuitHandicapEngine.java`** does the arithmetic of §§4, 6 and 7 —
  start times, the penalty pool, the redistribution, and the conversion back
  into TCF changes. Pure: immutable inputs, new values out, no side effects.
- **`static/scoring.js`** does §5 — effective start, OCS, scored and corrected
  finish, places, and the engine input. It runs in the browser because that is
  where the unsaved edits and flag overrides are, and both the race page and the
  printed finish report build a scorer from it so the two cannot disagree.

`POST /api/races/{id}/process-handicaps` therefore takes a client-supplied
snapshot rather than reading the store.

`static/scoring-test.html` is the executable specification for the JavaScript
half; `PursuitHandicapEngineTest` for the Java half.

### 11.2 Store layout

```
data/store/
  boats.json                  # fleet register; currentTcf is a seed, not authoritative
  series.json  races.json
  roster/{seriesId}.json      # who is in for the season + starting TCFs
  entrants/{raceId}.json      # who is in this race AND the TCF it was sailed on (§8.1)
  start-sheet/{raceId}.json   # the published stagger
  race-times/{raceId}.json    # came / actual start / finish, as typed
  adjustments/{raceId}.json   # saved handicap output — also the race lock (§8.1)
  audit.json  journal/        # history
```

This is the only copy of a season, so writes are atomic (`.tmp` + rename), every
mutation is journalled, and a corrupt file is reported and skipped rather than
being allowed to stop the server.

### 11.3 Server API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/boats`, `/api/series`, `/api/races` | the local entities |
| GET | `/api/races/{id}` | everything the race page needs, in one call |
| POST | `/api/races/{id}/entrants/seed` | seed from the roster or the previous race |
| POST | `/api/races/{id}/start-times` | compute and publish the stagger (§4) |
| POST | `/api/races/{id}/course-plan` | target duration → course length (§7.1) |
| POST | `/api/races/{id}/process-handicaps` | run the engine; computes, saves nothing |
| POST | `/api/races/{id}/save-handicaps` | save, and carry TCFs to the next race |
| DELETE | `/api/races/{id}/adjustments` | unlock for reprocessing |
| GET | `/api/audit` | the audit log |

### 11.4 Getting results out

There is no integration. Two printable reports — a start sheet
(`Sail # · Boat · Offset · Start`) and a finish sheet
(`Pl · Sail # · Boat · Finish · Corrected · Flags`) — are transcribed into
SailSys by hand. See §5.1 on why `Corrected` omits the OCS penalty.

### 11.5 Configuration

```yaml
club:
  name: "Manly Yacht Club"
  timezone: "Australia/Sydney"     # used to compute local sunset

algorithm:
  penaltyList: [6, 4, 2]
  idealRaceDuration: 90
  dnfAllowance: 5
  earliestStart: "18:00"
  limitBySunset: false

server:
  port: 8080
```

A series may override the whole `algorithm` block via the Series page; the
override is stored in `data/store/series-config/{seriesId}.json`.
