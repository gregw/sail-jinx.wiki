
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

OCS_FLAGGED = SailSys flags include 'OCS' (or future manual override)

effective_start = (actual_start captured) ? actual_start
                : OCS_FLAGGED              ? allocated_start − 1s
                                           : allocated_start

late  = effective_start − allocated_start                  // positive = started after allocated
early = −late                                              // positive = started before allocated

OCS = OCS_FLAGGED || early > 0

scored_finish_time = OCS ? (Pursuit ? finish + early + OCS_PENALTY
                                    : finish + OCS_PENALTY) // scratch start OCS: no per-boat early
                         : finish

scored_elapsed_time   = scored_finish_time − allocated_start
handicap_elapsed_time = finish − effective_start
corrected_time        = TCF × scored_elapsed_time          // TCF = currentTcf (edits apply)
```

Worked cases:

| Situation | effective_start | early | OCS | handicap_elapsed | scored_finish | scored_elapsed |
|---|---|---|---|---|---|---|
| `actual = allocated − 5s` (crossed early) | actual | +5s | true | finish − allocated + 5s | finish + 5s + 5min | finish − allocated + 5s + 5min |
| `actual = allocated + 5s` (crossed late)  | actual | −5s | false | finish − allocated − 5s | finish | finish − allocated |
| no actual, no SailSys flag                | allocated | 0 | false | finish − allocated | finish | finish − allocated |
| no actual, SailSys OCS flag               | allocated − 1s | +1s | true (via flag) | finish − allocated + 1s | finish + 1s + 5min | finish − allocated + 1s + 5min |

The `−1s` fudge in the OCS-flagged-but-no-actual branch contributes a token 1-second early-period uplift on top of the flat 5-min penalty (the engine and the scored-place sort both feel it). The unflagged + no-actual case stays at `effective_start = allocated_start` exactly, so the formula reads `OCS = false` and no penalty is applied.

### 5.2 Scoring & places (Entrants table Handicap selector)

The Entrants table shows Place and Points under whatever handicap the user picks in the **Handicap** selector. The selector swaps between two modes automatically:

- **SailSys-authoritative mode** — race results have been processed by SailSys and there are no in-flight local edits. The selector lists:
  - A synthetic **Scratch** option (computed locally from each boat's elapsed time — SailSys doesn't expose scratch as a separate `calculations[]` entry, but the raw `elapsedTime` is in the response anyway), followed by
  - Every handicap SailSys actually scored, one per `calculations[].handicapDefinitionId`, labelled from the club's handicap-definition catalogue (`shortName`, falling back to `fullName`).
  - **Default:** the first non-Scratch option (i.e. the first real SailSys handicap).
  - For real SailSys options the Place + Points columns come straight from SailSys's `placings[0]`.

- **Local mode** — there are unsaved edits, or SailSys hasn't yet processed the race. The selector lists, in this fixed order:
  - **Scratch** — rank boats by `scored_elapsed`.
  - **TCF** — rank boats by `scored_elapsed × allocated_TCF`.
  - **Pursuit** — rank boats by `scored_finish_time`. Only offered when the race is pursuit-format (top-level `raceType == 1`).
  - **Default:** the **last** option in the list — Pursuit when offered, otherwise TCF.

The transitions are immediate: clicking into a TCF field swaps the selector to Local; saving (or SailSys finishing its processing) swaps it back to SailSys-authoritative.

#### Local scoring formulas

See §5.1 for the canonical primitives (`scored_finish_time`, `scored_elapsed_time`, `corrected_time`, `handicap_elapsed_time`). Local-mode ranking maps each selector option to one primitive:

| Selector option | Sort key |
|---|---|
| Scratch | `scored_elapsed_time` |
| TCF     | `corrected_time` = `TCF × scored_elapsed_time` |
| Pursuit | `scored_finish_time` |

`TCF` is `currentTcf` — `dirtyTcf` when the user has edited it, otherwise the SailSys-original. TCF edits affect THIS race's score: blurring out of a TCF input re-ranks the table when the selector is in TCF mode.

Excluded from local places (blank Place + Points): boats flagged DNC, DNS, DNF, AVG always; OCS additionally when the race is a scratch start (boats over early are out of the result entirely, regardless of the displayed Scored values). Boats with a finish time but no captured actual start still score — the missing actual start is a bookkeeping gap, not a non-start.

#### Manual flag overrides

The Flags column is editable: clicking a row's cell opens a checkbox popover. The **effective flag set** that drives every downstream reader (Place, Points, Adjustment, Corrected, `isOcsForEntrant`, the OCS-flagged branch of `effective_start`) is

```
effective_flags = (SailSys ∪ auto-from-times ∪ manually-added) \ manually-removed
```

- **Auto-from-times** flags (AVG / DNC / DNS / DNF / OCS derived by `flagsForEntrant`) appear checked + disabled in the popover. Clear them by fixing the underlying time, not by clicking the flag.
- **SailSys-supplied** flags appear checked + italic. They can be locally suppressed via the override but won't be pushed back to SailSys until a future Save-to-SailSys flow is implemented.
- **Manual additions** (and removals of SailSys flags) live in `dirtyFlags`, which is dirty-tracked the same way as `dirtyTcf` — adding a flag swaps the Handicap selector to local mode, surfaces the Save bar, and clears any previously-computed Jinx adjustments.

Overrides are persisted per-race in sessionStorage and re-applied on page reload.

#### Points (local mode only)

Local scoring uses simple low-point points = place number. The Points column is blank for excluded boats.

#### Engine input

The `finishPosition` that `doProcessHandicaps` sends to the Jinx engine tracks the currently selected handicap. In SailSys mode with a real handicap, that's `byHandicap[selectedId].place`. In local mode (or with the synthetic Scratch selected), it's the local `placeMap` computed by the rules above.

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

### 7.1 Calibration

The TCF conversion needs to know how SailSys translates TCF into per-boat start offsets — specifically `V₀`, the speed (in knots) SailSys assumes a notional 1.000-TCF boat sails at. This is constant for a given SailSys deployment but is not directly exposed by the API. Jinx measures it with a one-off **calibration probe** (`POST /races/{id}/calibrate`) that forces every division to a known course length and start time, reads back the per-boat staggered starts, and solves:

```
V₀ [kn] = D [nm] / Δt [hours] × (1/TCF_slow − 1/TCF_fast)
```

across the slowest and fastest TCF in the probe. The result is stored once (`data/store/calibration.json`) and reused by every Process Handicaps run. Process Handicaps refuses to run if no calibration is on file.

### 7.2 Formula

For a boat with current `TCFᵢ` and net adjustment `Δsᵢ` (minutes), with `V₀` from the calibration and `D_race` the course length of the race just sailed (nautical miles):

```
new_TCFᵢ = TCFᵢ / (1 − Δsᵢ × TCFᵢ × V₀ / (60 × D_race))
```

`D_race` is back-calculated from the actual race: each finisher's `D_i = TCF_i × V₀ × elapsed_i / 60` is the distance that boat would have sailed if its actual speed matched the predicted `TCF_i × V₀`. The median of these per-finisher estimates is taken as `D_race`. This anchors the formula to what actually happened rather than to a pre-race target.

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
   f. For each boat, compute net `Δsᵢ` and convert to `new_TCFᵢ` using the saved calibration (`V₀`) and the race's back-calculated `D_race`.
   g. Save new TCFs as input for the next race.

### 8.1 Local TCF history (`data/store/race-tcfs/{raceId}.json`)

SailSys only stores the *latest* TCF for each boat — once race N+1 has been processed, SailSys's view of race N's TCFs is gone. To preserve a season-long audit trail, sail-jinx writes a local per-race snapshot under `data/store/race-tcfs/{raceId}.json` containing `{raceId, savedAt, source, sourceRaceId, tcfs:[{boatId,value,spinnakerType}]}`.

Snapshots are written from two paths:

- **`PROCESS_HANDICAPS`** — when Save Handicaps is pressed on race N, the server writes race N+1's snapshot from `Adjustment.newTcf`. No SailSys push happens at this point; the new TCFs only land in SailSys when the admin reviews them on race N+1.
- **`MANUAL_EDIT`** — when an admin edits a TCF cell in the entrants table and clicks Save, the snapshot is written for the *current* race and then immediately pushed to SailSys via `PUT /races/{raceId}/handicaps` (one bulk round-trip, see `wiki/sailsys-api-reference.md` §6 "Step 2 alternative").

On the race page, the displayed TCF is `dirtyTcf → local snapshot → SailSys` in that order. Past races therefore keep their historical TCFs in the UI even after SailSys overwrites; this is by design.

**Mismatch banner.** When the user opens the **earliest race in the series with `resultStatus < 2`** (i.e. the next race to be sailed) and the snapshot's TCFs differ from SailSys's current ones, the entrants page surfaces a warning banner with two buttons:

- **Push to SailSys** — POSTs `/api/races/{raceId}/push-handicaps`, which loads the snapshot, overlays it onto the SailSys entrants payload, and does one bulk PUT. Banner disappears on reload (snapshot now matches SailSys).
- **Reset** — DELETEs `/api/races/{raceId}/tcf-snapshot`, dropping the local override. Banner disappears and the display reverts to SailSys's values.

The banner intentionally fires on the *one* race that's about to be sailed; opening a past race that happens to have a snapshot just displays it silently.

---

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

## 11. Implementation plan

### 11.1 Technology stack

The application is a self-contained Java server, modelled on the sailing-pf project (https://github.com/gregw/sailing-pf). Key technology choices:

| Concern | Choice |
|---|---|
| HTTP server | Jetty (embedded) |
| HTTP client | Jetty HttpClient (for SailSys API calls) |
| Front end | Plain HTML + JavaScript, served as static resources from the Jetty server |
| Configuration | YAML file (`config.yaml`) loaded at startup |
| Persistence | JSON files on disk (one per logical entity: boats, races, results, audit) |
| Build | Maven |
| Target runtime | Local Linux or Windows JVM; deployable to Google App Engine standard (Java 21) or similar PaaS |

No Google Sheets, no Apps Script, no database.

### 11.2 Application structure

```
myc-twilight/
  config.yaml                  # YAML config: SailSys credentials, series IDs, algorithm params
  data/
    boats.json                 # Fleet state: name, sail number, starting PF, current TCF
    races.json                 # Race list: date, t_target_elapsed, t_earliest_start, status
    results.json               # Per-race results: boat, finish status, elapsed time
    audit.json                 # Per-race trace of every TCF adjustment
  src/
    main/java/...
      Server.java              # Jetty startup, static resource handler, REST API routes
      SailSysClient.java       # SailSys REST API integration (sessiontoken auth)
      HandicapEngine.java      # Pure algorithm: TCF calculation, start times, adjustments
      model/                   # POJOs for Boat, Race, Result, AuditEntry
      store/                   # JSON read/write for each data file
    main/resources/
      static/                  # HTML, CSS, JS front end
  pom.xml
```

### 11.3 Server API (internal REST)

The Jetty server exposes a small REST API consumed by the HTML front end:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/boats` | List fleet with current TCFs |
| GET | `/api/races` | List races |
| GET | `/api/races/{id}/startTimes` | Compute and return start sheet for a race |
| POST | `/api/races/{id}/results` | Submit finish order and elapsed times |
| POST | `/api/races/{id}/process` | Run post-race TCF update, write audit entry |
| POST | `/api/races/{id}/push` | Push updated TCFs to SailSys (dry-run flag supported) |
| GET | `/api/audit` | Full audit log |

### 11.4 SailSys integration

SailSys write integration uses the reverse-engineered REST API documented in `sailsys-api-reference.md`. The `SailSysClient` class uses Jetty HttpClient with `sessiontoken` auth, PUT per boat. Read-back verification after every write. Conservative pacing (200-500ms) between writes. Dry-run by default, with explicit confirm required before live push.

Fallback if SailSys write integration is blocked: the `/api/races/{id}/startTimes` endpoint returns a printable start sheet. The local JSON store remains the source of truth either way.

### 11.5 Configuration file shape

```yaml
sailsys:
  email: "user@example.com"
  password: "secret"
  seriesId: 4915
  clubId: 23

algorithm:
  penaltyList: [5, 4, 3, 2, 1]
  idealRaceLength: 90
  dnfAllowance: 5
  earliestStart: "18:00"

server:
  port: 8080
  dataDir: "./data"
```

Credentials stay in `config.yaml` on the local machine; the file is not committed to source control.

---

*Document version: draft 3, revised implementation stack.*
