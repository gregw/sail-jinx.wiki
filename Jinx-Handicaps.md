
Jinx is a *self-correcting deliberately punitive handicap system for pure pursuit race series.*

---

## 1. Jinx summary

Intended for races that are pure pursuit format: the slower boats start earlier, the faster boats start later, then whoever crosses the finish line first wins. There is no
time correction factor applied to the results.

After each race, a boat's handicap is adjusted to achieve the effect on their next starting time as follows:

 - **Top finishers receive fixed time penalties** by place. For example: 5 minutes for first, 4 for second, 3 for third, 2 for fourth, 1 for fifth. The penalty may be absolute, or per hour of race duration — see `penaltyScaling` in §3. This is added to their next start time.

 - **The penalty pool is redistributed across the starters**, totalling the penalties given. How it is shared is `givebackGamma`: evenly, or weighted by how far behind the first boat home each one finished, or anywhere between. Under the default the winner draws nothing back — its gap is zero by definition — so it pays its penalty in full.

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
| `t_target_elapsed` | Expected elapsed time, in minutes. Set from seasonal daylight available (eg. 60 minutes early in a Twilight season and 90 at the height of summer). It sets the start times (§4) **and** is what a time adjustment is measured against when it becomes a TCF change (§7) — the handicap is for the next race, which is likelier to run to its estimate than to whatever the last one took. Falls back to `defaultRaceDuration` for a race that carries no target. |
| `t_earliest_start` | Wall-clock start time of the slowest boat. Default `18:00`. |

### 3.3 Configuration parameters

| Parameter | Default | Meaning |
|---|---|---|
| `variant` | `C` | Shorthand for the two knobs below. Optional; an explicit knob beats the variant it contradicts, with a warning. |
| `penaltyScaling` | `perHour` | `perHour` reads `penaltyList` as a rate and multiplies by the measured race duration; `fixed` takes the figures as they stand. |
| `givebackGamma` | `1.0` | How the pool comes back. `0.0` even, `1.0` shared by how far behind the leader each boat finished. Continuous — anything between is a real blend. |
| `penaltyList` | `[5, 4, 3, 2, 1]` | Time penalties for 1st, 2nd, 3rd… place. Plain minutes under the default `fixed`; **minutes per hour of racing** under `perHour`. |
| `dnfAllowance` | `1 minute` | How far past the last finisher a DNF or RET boat is scored — both in elapsed time and in the finish gap the giveback shares by. One minute rather than five because of that second use: see §6.3.1. |
| `givebackFleet` | `1.0` | The share of the fleet the pool comes back to, counted from the back by finish gap. `1.0` the whole fleet, `0.33` the bottom third, `0` nobody — at which point the penalty minutes are kept and the fleet's handicaps tighten overall. |
| `defaultRaceDuration` | `90 minutes` | The fallback **pre-race** target, used only to publish start times when a race does not carry its own. Never reaches the handicap arithmetic. Accepts the old name `idealRaceDuration`. |

**The four variants are two knobs, not four algorithms.**

| Variant | `penaltyScaling` | `givebackGamma` |
|---|---|---|
| A | `fixed` | 0.0 |
| **B** | `fixed` | **1.0** ← default |
| C | `perHour` | 0.0 |
| D | `perHour` | 1.0 |

`givebackGamma` is continuous, so A/B/C/D are the corners of a square rather than a menu. `variant: B` and `penaltyScaling: fixed` + `givebackGamma: 1.0` are the same statement.

**Retired: `idealRaceLength`.** γ used to be derived from it, as `t_target / (t_target + idealRaceLength)`. γ is an explicit knob now. The key also held the default pre-race target, and that job continues under the clearer name `defaultRaceDuration` — one key doing a shaping constant and a default target at once is how the two came to be confused. Old files carrying either spelling still load.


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
| **DNF** | Elapsed time of the slowest finisher plus `dnfAllowance`. |
| **RET** | Frozen. TCF unchanged, no penalty, no share of the pool. |
| **DSQ** | Excluded from adjustments. TCF does not change. |
| **DNC** | Did not come. Excluded entirely. TCF does not change. |

Multiple DNF boats share the same effective elapsed time and therefore receive equal rewards from the pool.

**DNF and RET are not the same thing.** A boat that is **DNF** was still racing when the race ended: it ran out of time, and that is a statement about its speed, so its handicap eases. A boat that **retired** stopped for a reason of its own — gear broke, someone was hurt, they had to be somewhere — and none of that says anything about how fast it is. Easing its handicap for that would reward a bad night with a better start, and a boat that retired often would ratchet its way down the fleet without ever sailing a race. So RET sits with DSQ, DNC and DNS: frozen, and out of the arithmetic entirely.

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

### 6.1 Two durations, and neither is a median

**Retired: `raceDuration`.** Earlier versions computed the median of the actual elapsed times of the participating finishers and scaled everything by it. It did two jobs, and the committee moved both:

- a `perHour` penalty is now charged against **the penalised boat's own elapsed time** (§6.2) — a boat out there for two hours has earned twice the penalty of one out for one, and the fleet's median said nothing about either of them;
- the TCF conversion is now anchored to **the race's expected duration** (§7), because the number being computed is a handicap for the *next* race, and the next race is far likelier to run close to its expected duration than to the duration of the one just sailed.

So a night that overran because the breeze died no longer shrinks every correction the season makes, and a hard night that produced a lot of retirements can no longer reach anybody's penalty at all.

Who is in the arithmetic is unchanged:

- **Casuals** — boats that raced but are not in the series. Handicapped, but in a race of their own: see §6.5.
- **DNC, DNS, DSQ** — seeded, but with no time of their own. Frozen, and out of the placings and the giveback too.
- **DNF** — in the giveback, and scored at `slowest finisher + dnfAllowance`. Its **gap** is set the same way, `last finisher's gap + dnfAllowance`, which draws the largest single share of the pool — see §6.3.1. It pays no penalty, so its allowance-derived time never sizes anything.
- **RET** — out of everything, like DSQ. A retirement says nothing about the boat's speed (§5).

### 6.2 Penalties for top finishers

```
fixed:    penalty_i = penaltyList[rank - 1]
perHour:  penalty_i = penaltyList[rank - 1] × elapsed_i / 60

           (0 where rank exceeds the list length)
           elapsed_i is THIS boat's time on the course, not the fleet's

P = sum of the penalties actually awarded
```

`rank` is the boat's position **among participating finishers**, not its place on the water. The official place is still reported for display.

There is no cap on the list relative to fleet size: with three boats and `[5, 4, 3, 2, 1]`, only the first three terms apply.

### 6.3 Giving the pool back

The pool goes back to the boats the club aims it at — by default every participant, the finishers who paid into it and the DNF boats who did not. Two knobs decide it: **who** is in, and **how much** each of them gets. What both work from is each boat's **finish gap**: how far behind the first boat home it crossed.

```
gap_i    = correctedFinish_i − min_j(correctedFinish_j)     (≥ 0, and 0 for the leader)

eligible = the round(n × givebackFleet) participants with the largest gap
           (ties at the cut broken by finish order)

w_i      = (1 − γ) × mean(gap over eligible) + γ × gap_i    for i eligible, else 0
reward_i = P × w_i / Σ_j w_j
```

`givebackFleet` is a share of the fleet counted from the back: `1.0` the whole fleet, `0.33` the bottom third, `0` nobody. It is a separate question from γ — a club can aim the pool at the back of the fleet and still choose whether it lands evenly there or by how far behind those boats were.

**At `givebackFleet = 0` the pool is kept.** Σ net is then `P` rather than zero: the place-getters are penalised and nobody is compensated, so the fleet's handicaps tighten overall instead of moving against each other. It is the only setting here that breaks §6.5's conservation, and it does so deliberately.

**On a small fleet a narrow share rounds hard.** A third of thirty boats is ten; a third of eight is three; a tenth of eight is one. Below about a third the pool can land on one or two boats, or on none at all — the arithmetic cannot know how many will start, so the series settings screen warns rather than the engine refusing.

At γ = 0 every eligible weight is the same and the pool splits evenly among them — every boat in it gets the same credit for being there. At γ = 1 the weight *is* the gap: the first boat home gets nothing back, and a boat ten minutes behind gets exactly twice one five minutes behind. In between is a genuine blend.

The gap is measured from the **corrected** finish — the head start of an early starter given back, and the OCS penalty deliberately not included. Using the scored finish would enlarge an OCS boat's gap by the five-minute penalty, handing it a *larger* share of the pool and easing its handicap: the infringement would pay.

**Why a blend and not an exponent.** The obvious `gap_i^γ` has a cliff at the origin. `0^γ` is zero for every γ above zero, so the leader would fall from a full even share to nothing the instant the dial left 0, and an intermediate γ would not be intermediate at all. The linear blend agrees with the exponent at both ends and moves smoothly between them, which is what the knob is documented to do.

**Why not elapsed time.** Earlier versions weighted by `elapsed_i^γ`. In a pursuit race that is close to meaningless. Substituting §4's start times back gives

```
elapsed_i  =  gap_i  +  τ_i  −  late_i  +  constant
```

and `τ_i = t_target × TCF_med / TCF_i` depends only on the boat's rating. Across a typical fleet τ spreads *further* than a night's finishing does, so the rating term dominated the performance term: γ = 1 was barely distinguishable from the even split it was meant to contrast with, and what difference it made favoured low-rated boats whatever they did on the water. Subtracting the leader's finish removes the τ term exactly.

**On anchoring at the leader.** An earlier draft of this document described a `winner_factor` and weights based on each boat's gap from the winner *in elapsed terms*, and this section used to forbid any winner anchor on that basis. The objection was sound for that formula: `elapsed_i − elapsed_winner` goes **negative** whenever a slow-rated boat wins, because it was on the water longest. A **finish** gap cannot — the first boat home is the minimum by definition, so every gap is ≥ 0. The two are different quantities and only one of them is well defined.

**When every eligible gap is zero** — a dead heat, or a single finisher — there is nothing to share by and the pool splits evenly among them. That is the answer rather than a fallback from an error: boats that cannot be separated should not be separated.

#### 6.3.1 Retirements draw the largest share

A boat that ran out of time is scored at the last finisher plus `dnfAllowance`, in gap terms exactly as in elapsed terms — so it draws the largest single share of the pool. That is intended: a boat that could not get round in the time is the one whose handicap should ease most.

`dnfAllowance` is **one minute**. The knob does two jobs on very different scales: against a 90-minute elapsed time five minutes is a nudge, while against the *gap* it competes with the whole fleet's spread. At MYC's fleet size the choice barely matters —

| fleet | allowance | DNF's share of the pool | vs the last boat home |
|---|---|---|---|
| 25 boats over 20 min | 1 min | 7.7% | 1.05× |
| 25 boats over 20 min | 5 min | 9.1% | 1.25× |
| 5 boats over 10 min | 1 min | 30.6% | 1.10× |
| 5 boats over 10 min | 5 min | 37.5% | 1.50× |

— because a real fleet has twenty-odd boats to spread the pool across. It is the small-fleet case where five minutes ran away, and one minute is the setting that behaves in both.

### 6.4 Net adjustment

```
net_i = penalty_i − reward_i
```

`Σ net_i = 0` over the participants, by construction: the pool is distributed in full. The engine asserts it, and every variant is tested for it.

A positive `net` means the boat gives time back — its TCF rises and it starts later next week. A negative `net` means it is owed time.

### 6.5 Casuals: two passes

A casual sailed, so its own handicap should move — it will be rated more honestly the next time it turns up. But it is not in the series, and one boat appearing for one night must not change what the season's regulars are rated at.

So the algorithm runs **twice** over the same race:

| Pass | Fleet | Whose answer it is |
|---|---|---|
| 1 | series entrants only | every series entrant |
| 2 | everybody, casuals included | the casuals only |

Each pass is an ordinary, complete run of §6.1–§6.4 and §7 over the fleet it is given. Nothing is blended: a boat's numbers come from exactly one pass.

**When a casual wins, the top penalty is awarded twice** — once to the casual, which won the race it sailed, and once to the first series boat home, which won its series race. Neither is being over-charged. They are being charged in two different races, which is the point.

A casual cannot change the *size* of a series boat's penalty either: under `perHour` a penalty is charged against the penalised boat's own elapsed time, so nobody else's night reaches it.

**The merged answer does not conserve, and must not be made to.** Each pass redistributes its own pool in full, so `Σ net = 0` still holds across the series entrants. But the casuals' numbers come from a race the series boats were not scored on, so the totals do not add up across the two. Making them add up would mean feeding the casual's residue back into the series fleet — the exact thing the two passes exist to prevent.

### 6.6 Worked example — variant C

Seven finishers at 85, 90, 95, 100, 105, 110, 115 minutes, plus one DNF, all on TCF 1.0. Penalties `[5, 4, 3, 2, 1]`.

```
expected     = the race's target                    = 90 min
                 (what the fleet took does not appear)

penalties    = [5,4,3,2,1] × that boat's own elapsed / 60
             = 5×85/60, 4×90/60, 3×95/60, 2×100/60, 1×105/60
             = 7.083, 6.000, 4.750, 3.333, 1.750
P                                                   = 22.917 min

participants = 7 finishers + 1 DNF                  = 8
reward       = 22.917 / 8                           = 2.865 each   (γ = 0)

1st place:  net = 7.083 − 2.865                     = +4.219
DNF:        net = 0     − 2.865                     = −2.865

scale        = expected × TCF_med = 90 × 1.0        = 90
new_TCF(1st) = 1.0 / (1 − 4.219 / 90)               ≈ 1.04918
new_TCF(DNF) = 1.0 / (1 + 2.865 / 90)               ≈ 0.96915
```

Note what does not appear: the target elapsed time. The race may have been planned for 90 minutes or for 120; the arithmetic runs on the 100 the fleet actually took.

Under **A** the same race gives `P = 15`, `reward = 1.875`, `net(1st) = +3.125`, and `new_TCF(1st) ≈ 1.03226` — a smaller correction, because a flat penalty is a smaller share of a long race.

### 6.7 The same fleet under B — the default

Same seven finishers, same DNF, same `[5, 4, 3, 2, 1]`. B is fixed penalties given back by the finish gap.

```
expected     = the race's target                    = 90 min   (as above)

penalties    = [5,4,3,2,1] as written               = 5, 4, 3, 2, 1
P                                                   = 15.0 min

DNF scores at last finisher + dnfAllowance = 115+1  = 116 min
gaps behind the first boat home:
   0, 5, 10, 15, 20, 25, 30   and   31 for the DNF
Σ gaps                                              = 136

reward_i     = 15.0 × gap_i / 136                   (γ = 1)
1st place:  reward = 15.0 × 0/136  = 0.0
            net    = 5.0 − 0.0                      = +5.000
DNF:        reward = 15.0 × 31/136                  = 3.419
            net    = 0 − 3.419                      = −3.419

scale        = expected × TCF_med = 90 × 1.0        = 90
new_TCF(1st) = 1.0 / (1 − 5.000 / 90) = 90/85       = 1.058824
new_TCF(DNF) = 1.0 / (1 + 3.419 / 90)               ≈ 0.963400
```

Two differences from C are worth reading off the numbers. **The winner pays in full**: its gap is zero by definition, so it draws nothing back, where under C it kept 2.865 of its 7.083. And **the penalty is the number in `penaltyList`**, not that number scaled by anything — under C the same first place cost 7.083, because that boat was on the course for 85 minutes.

`PursuitHandicapEngineTest.newTcfIsAnchoredToTheExpectedDurationNotTheMeasuredOne` is this example.

---

## 7. Converting time adjustments back into TCF changes

### 7.1 The scale: how long the race is expected to take

The conversion measures a time adjustment against a race length, and that length is the race's **expected** duration — `t_target_elapsed`, or `defaultRaceDuration` for a race that carries no target of its own.

**The estimate, not what the fleet actually did.** The number being computed is a handicap for the *next* race, and the next race is far likelier to run close to its expected duration than to the duration of the one just sailed. A night that overran because the breeze died would otherwise shrink every correction the season makes, and one that was cut short would inflate them.

> **Retired: `raceDuration`.** Earlier versions measured against `T_race`, the median over finishers of `TCF_i × elapsed_i` — the race expressed in minutes of a notional 1.000-TCF boat, back-calculated from what actually happened. The same quantity also scaled the `perHour` penalties, and the two cancelled: §7.3 turned on that identity. Both jobs moved — the penalty to the boat's own elapsed (§6.2), the scale to the estimate here — so nothing cancels any longer, and that is deliberate. Nothing in the arithmetic is a median of the fleet's times now.

> **Retired: V₀.** Earlier versions of this document wrote §7.1 in nautical miles, by way of a configured `V₀` — the speed of a notional 1.000-TCF boat, `algorithm.v0knots`, defaulting to 5.5 kn. That form is `D_race = median(TCF_i × V₀ × E_i / 60)` and `new_TCF = TCF / (1 − Δs × TCF × V₀ / (60 × D_race))`. It gives the same answers, because `V₀` is a positive constant: it passes through the median and then divides straight back out. It never reached the result, and its other job — sizing a course from a target duration — went when course length did. It is no longer configured. Old `config.yaml` and `series-config/*.json` files carrying the key still load; it is ignored.

### 7.2 Formula

For a boat with current `TCFᵢ` and net adjustment `Δsᵢ` (minutes):

```
new_TCFᵢ = TCFᵢ / (1 − Δsᵢ × TCFᵢ / (expectedDuration × TCF_med))
```

`expectedDuration` is the race's `t_target_elapsed`, falling back to `defaultRaceDuration`; `TCF_med` is the median TCF of the participants going into the race. The denominator must stay positive — a penalty large enough to drive it to zero cannot be expressed as a handicap change at all, and the engine refuses rather than emitting a number nobody can explain.

### 7.3 Fixed or per-hour: what the club is choosing

Take a fleet, and run the same race again with every boat taking twice as long.

Under **fixed** penalties nothing changes. The penalty is a flat number of minutes and the denominator is the pre-race estimate, so neither moves: the same finish order gives the same handicap change however the night went.

Under **per hour** the correction doubles. The penalty is a rate charged against each boat's own time on the course, so a boat out there twice as long pays twice as much, and there is nothing on the other side of the fraction to cancel it.

Neither is wrong. They are different opinions about what a penalty means: a flat cost for winning, or a cost proportional to the racing that boat did. **The default is fixed** — a win costs five minutes because winning costs five minutes.

> **What changed.** Earlier versions scaled the `perHour` penalty by the *fleet's median* elapsed and used that same median as the denominator, so the two cancelled and per-hour was exactly duration-independent. That was the argument for it being the default. Both quantities moved — the penalty to the boat's own elapsed, the denominator to the estimate — so per-hour now means what it says, and the cancellation is gone on purpose. `HandicapVariantTest` pins both halves; do not "fix" one back.

A positive `Δsᵢ` (penalty) increases the TCF, which pushes the boat's start time later. A negative `Δsᵢ` (reward) decreases the TCF, pushing the start earlier.

---

## 8. Per-race procedure

1. **Pre-race.** RO sets `t_target_elapsed` (and confirms `t_earliest_start`, default 18:00). Compute `TCF_med` from current TCFs of starters. Compute each `τᵢ`, then each start time, round to the minute, and publish.

2. **Race.** Run it. Record finish times. Mark DNF / RET / DSQ / DNC as appropriate.

3. **Post-race.**
   a. Freeze DSQ, DNC, DNS **and RET**. Assign effective elapsed times to the rest: finishers their actual time, DNF the slowest finisher's time plus `dnfAllowance`.
   b. Take `expectedDuration` from the race's target, or the club default if it has none (§6.1, §7.1).
   c. Apply penalties by rank among participating finishers, each scaled by that boat's own elapsed under `perHour` (§6.2). Sum them into the pool `P`.
   d. Give `P` back over every participant, evenly at γ = 0 or by the finish gap at γ = 1, blended in between (§6.3).
   e. For each boat, `net = penalty − reward`, and convert to `new_TCF` against `expectedDuration × TCF_med` (§7.2).
   f. If any casuals raced, run steps b–e a second time over the whole fleet and take **only the casuals'** numbers from it (§6.5). The series entrants keep the answer from the first run.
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

**Small fleets.** The algorithm degrades gracefully. With one boat racing alone it pays the first penalty and, being the only participant, receives the whole pool back: `net = 0`, TCF unchanged. That is the right answer — there is nobody to be faster than.

**Rounding.** Start times round to the minute; TCF carries the fractional remainder. A small `Δs` may not change a published start time immediately, but the TCF shift compounds and eventually tips a minute boundary.

**Missed races (DNC).** TCF freezes. No punishment for showing up, no reward for hiding.

**Disqualification.** TCF freezes. DSQ is its own consequence.

**Tuning `givebackGamma`.** This is the knob for how sharply performance is rewarded. At 0 the pool is shared evenly and the giveback simply rewards turning up. Raise it towards 1 and the share follows how far behind the leader a boat finished, until at 1 the winner gets nothing back and pays its penalty in full. It is a continuous dial, so 0.3 is a real setting and not a broken variant.

Two things to watch as you raise it. The winner's net grows sharply — on a five-boat fleet with `[5,4,3,2,1]` it goes from +2:00 at γ = 0 to +5:00 at γ = 1 — so consider softening `penaltyList` rather than leaving both at their maximum. And as the fleet's handicaps converge the gaps shrink towards the resolution of hand-taken finish times, so a boat's share starts to turn on a few seconds; that is an argument for a middle setting rather than 1.

**Tuning `penaltyScaling`.** `perHour` makes the correction the same size whatever the night's course; `fixed` makes a long race a gentler one. Choose `fixed` only if the club actively wants a long race to count for less.

**Tuning `penaltyList`.** Heavier lists push podium finishers back further and faster. Lighter lists make the system more forgiving. A good starting point is to ask: how many minutes back should the winner start next race? That is roughly `penaltyList[0] × (1 - 1/N)` for a typical fleet size N.

**Anti-sandbagging.** A boat could deliberately tail-end to harvest rewards. In practice the reward at the back of the fleet is modest, sustained sandbagging requires sustained pretence across many races, and the social cost in a club fleet is high.

**Convergence.** After enough races, TCFs settle so each well-sailed boat sits around mid-fleet on average. Because starting PFs already reflect known performance differences, the system should be near equilibrium from race one.

---

## 10. Configuration summary

Defaults proposed for first-season trial:

```yaml
algorithm:
  variant:             C                  # A|B|C|D — shorthand for the two knobs below
  penaltyScaling:      perHour            # perHour | fixed
  givebackGamma:       0.0                # 0.0 even .. 1.0 by gap behind the leader

  penaltyList:         [5, 4, 3, 2, 1]    # per hour of racing, under perHour
  dnfAllowance:        1                  # minutes past the last finisher, for DNF
  givebackFleet:       1.0                # the whole fleet; 0.33 the bottom third
  defaultRaceDuration: 90                 # pre-race target only; never the arithmetic
  earliestStart:       "18:00"
```

`DNF` is scored at `slowest_finisher + dnfAllowance`; `RET`, `DNC`, `DNS` and `DSQ` all freeze the TCF; casuals are handicapped on a second pass that leaves the series entrants alone (§6.5).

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
