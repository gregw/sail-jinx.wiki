
Jinx is a *self-correcting deliberately punitive handicap system for pure pursuit race series.*

---

## 1. Jinx summary

Intended for races that are pure pursuit format: the slower boats start earlier, the faster boats start later, then whoever crosses the finish line first wins. There is no
time correction factor applied to the results.

After each race, a boat's handicap is adjusted to effect their next starting time as follows:

 - **Top finishers receive time penalties** by place. For example: 5 minutes for first, 4 for second, 3 for third, 2 for fourth, 1 for fifth. 

 - **The total time given as penalties is redistributed** across the fleet, by weights e.g.: 0 for top finisher, 1.0 for finishers, 1.2 for DNFs, and 0.1 for DNCs.

 - **Fleet is adjusted for the earliest starter** so that the slowest boat starts on the earliest allowed start time.


---

## 2. Additional complexities
Within the basic algorithm, there are configurations, subtleties, and options:
- Penalties can be configured e.g.: 4,3,2,1 or 6,4,2 or 3,2,1,0.5 etc. (default 5,4,3,2,1).
- Penalties can be fixed or proportional to the elapsed time of the race (default fixed).
- The weights for finishers can be variable between 1.0 and 2.0, proportionally by time behind the winner (default is not variable 1.0)
- The base weight given to DNCs can be adjusted by a factor > 0 and <= 1. If it is close to 0, then boats that finish in a small fleet can get a big share of the pool, if it is close to 1, then it is too rewarding to not come. (default 0.2).
- The base weight for DNCs is always variable between 0.0 and 1.0, depending on the number of boats that came.  If most of the fleet comes then DNC base weight is near to 0.0, but if the fleet is small then DNC base weight is nearer to 1.0.

### 2.1 Time Correction Factors.
A boat's handicap is not recorded, maintained, or calculated directly as a start time. Instead, all boats are assigned a **TCF** (Time Correction Factor) which can be applied to races of any duration. Thus, any fixed time penalties must be back calculated to a TCF delta based on the the elapsed time of the penalised boat.

### 2.2 Expected race duration.
Since the time penalty is converted to a TCF delta based on the elapsed time of the current completed race, then, if the expected race duration of the next race is significantly different, then the next start time may not vary by the exact penalty.   In practice this is not an issue as race expected race durations vary little or slowly with available daylight.

### 2.3 Bonus distribution
The start time penalties given to the top finishers are given back to the fleet to ensure that the aggregate start time (and thus TCFs) do not diverge significantly from the actual TCFs expected in other handicapping systems.  If there are few finishers other than the top places, time must be given back to the DNC boats to ensure that balance.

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
| `variant` | `A` | Shorthand for the two knobs below. Optional; an explicit knob beats the variant it contradicts, with a warning. |
| `penaltyScaling` | `fixed` | `perHour` reads `penaltyList` as a rate and multiplies by the penalised boat's own elapsed; `fixed` takes the figures as they stand. |
| `givebackGamma` | `0.0` | How the pool is shared among the finishers who may receive. `0.0` every one of them the same; `1.0` weighted `1 + gap/maxGap`. Continuous. It does **not** decide whether the winner draws anything — a penalty place draws nothing at every γ. |
| `penaltyList` | `[5, 4, 3, 2, 1]` | Time penalties for 1st, 2nd, 3rd… place. Plain minutes under the default `fixed`; **minutes per hour of racing** under `perHour`. **Size it to the fleet**: about one rung per six boats — see §9. |
| `dnfWeight` | `1.2` | What a boat that ran out of time draws, counted in ordinary finishers — a fifth again what the last boat home draws. |
| `dncWeight` | `0.2` | Scales what a boat that never came draws. Its weight is `dncWeight × (stayed home / entered)`, so it rises as the fleet empties. `0` puts the pool back to the boats that raced only, which is what the algorithm did before 2026. |
| `defaultRaceDuration` | `90 minutes` | The fallback **pre-race** target, used only to publish start times when a race does not carry its own. Never reaches the handicap arithmetic. Accepts the old name `idealRaceDuration`. |

**The four variants are two knobs, not four algorithms.**

| Variant | `penaltyScaling` | `givebackGamma` |
|---|---|---|
| **A** | `fixed` | **0.0** ← default |
| B | `fixed` | 1.0 |
| C | `perHour` | 0.0 |
| D | `perHour` | 1.0 |

`givebackGamma` is continuous, so A/B/C/D are the corners of a square rather than a menu. `variant: A` and `penaltyScaling: fixed` + `givebackGamma: 0.0` are the same statement.

**The default moved from B to A.** γ = 1 was doing one important job — stopping the winner from drawing its own penalty straight back, since its gap is zero by definition. The penalty places carry weight zero now, which does that job directly and for every penalised place rather than only the one that happened to have no gap. So the proportional weighting became an option rather than the default, and A is the corner the committee modelled and adopted.

**Retired: `dnfAllowance`.** A DNF used to be scored at the last finisher plus so many minutes, and its share of the pool followed from that gap — so what a retirement actually drew depended on how spread out the fleet was that night. Five minutes was a nudge against a ninety-minute race and half the fleet's spread again against a ten-minute finish, which is why the value had to come down to one and why the right setting was never obvious. `dnfWeight` says the same thing directly and has no scale in it. Its other job was already dead: a DNF pays no penalty, so its elapsed time never sized anything.

**Retired: `givebackFleet`.** It aimed the pool at the back of the fleet, as a share counted by finish gap. Weight zero on the penalty places is that idea stated exactly rather than as a fraction, and the pool now reaches boats that have no finish gap to be counted by, so the setting no longer has a well-defined meaning. Old config files and saved series overrides carrying either key still load; both are ignored.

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

| Status | Elapsed time | Share of the pool |
|---|---|---|
| **Finished** | `handicap_elapsed_time` per §5.1. | One boat — or nothing, if it is in a penalty place. |
| **DNF** | Not needed: it pays no penalty, so nothing is sized from it. | `dnfWeight` boats. |
| **DNC** | Did not come. | `dncWeight × (stayed home / entered)` of a boat. |
| **RET** | Frozen. TCF unchanged. | Nothing. |
| **DSQ** | Frozen. TCF unchanged. | Nothing. |
| **DNS** | Frozen. TCF unchanged. | Nothing. |
| **ABN** | Frozen. TCF unchanged. | Nothing. |

Multiple DNF boats carry the same weight and therefore receive equal rewards from the pool.

**DNC is no longer frozen, and that is the 2026 change.** A boat that never came still pays nothing and still has no place, but it does draw a share — because the pool has to come back to the fleet the night's racing is measured against, and that fleet is the entry list, not the boats that turned up. See §6.3.

**DNF and RET are not the same thing.** A boat that is **DNF** was still racing when the race ended: it ran out of time, and that is a statement about its speed, so its handicap eases. A boat that **retired** stopped for a reason of its own — gear broke, someone was hurt, they had to be somewhere — and none of that says anything about how fast it is. Easing its handicap for that would reward a bad night with a better start, and a boat that retired often would ratchet its way down the fleet without ever sailing a race. So RET sits with DSQ, DNC, and DNS: frozen, and out of the arithmetic entirely.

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
RET, ABD, or AVG. A boat with a finish time but no captured actual start still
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

Who is in the arithmetic:

- **Casuals** — boats that raced but are not in the series. Handicapped, but in a race of their own: see §6.5.
- **DNS, DSQ, RET, ABN** — entered, with no time of their own and no claim on the pool. Frozen, and out of the placings and the giveback too. A retirement says nothing about the boat's speed (§5).
- **DNF** — in the giveback at `dnfWeight`, which is the largest single share — see §6.3.1. It pays no penalty.
- **DNC** — in the giveback at a fraction of a boat, rising as the fleet empties. It pays nothing and has no place.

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

The pool comes back to **everybody entered in the race** — the finishers who paid into
it, the finishers who did not, the boats that ran out of time, and the boats that never
came. Each carries a weight, and the weights are counted in **ordinary finishers**: one
boat that got round and was not on the penalty ladder is the unit, and every other figure
is a multiple of it.

| Who | Weight |
|---|---|
| a boat in a penalty place | `0` |
| any other finisher | `1 + γ·gap/maxGap` — just `1` at the default γ = 0 |
| a boat that ran out of time (DNF) | the last finisher's weight + (`dnfWeight` − 1) |
| a boat that never came (DNC) | `dncWeight × (stayed home / entered)` |
| RET, DSQ, DNS, ABN | `0` — frozen |

```
gap_i    = correctedFinish_i − min_j(correctedFinish_j)     (≥ 0, and 0 for the leader)
reward_i = P × w_i / Σ_j w_j
```

Σ `reward` is exactly `P`, so §6.4's conservation holds over the entry list. That is the
invariant the scheme exists to protect: give back exactly what was charged, or the fleet's
start times drift apart from one race to the next.

#### Why the entry list and not the starters

Until 2026 the pool went to the boats that raced. That divided a fixed pool by a varying
fleet, so what a boat gained went as **1/turnout**:

| turnout (of 30 entered) | minutes back per ordinary finisher |
|---|---|
| 30 | 0.60 |
| 20 | 1.00 |
| 5 | 3.00 |

Thirty boats out and the fifteen minutes spread thirty ways. Five boats out on a filthy
night and the same fifteen minutes came straight back to the five that had just been
charged them — and under the old γ = 1 weighting the boat that finished **last of five**
collected six of them against a one-minute penalty. Finishing last of five was the best
handicap outcome available that night, and the twenty-five boats at home did not move at
all.

Two separate things fix it, and both are needed:

- **A penalty place draws nothing.** The ladder is the club's statement of what a good
  result costs, and handing part of it straight back in the same breath makes the printed
  5, 4, 3, 2, 1 a fiction. This is also what γ = 1 used to do for the winner alone; doing
  it by status does it for every penalised place.
- **The boats at home hold weight.** They are the fleet the night's racing is measured
  against. Without them the pool has nowhere to go but back to the few boats that turned
  up.

#### Why a non-starter's weight rises as the fleet empties

`dncWeight × d/N`, where `d` is how many stayed home and `N` how many were entered. On a
full night the two or three absentees are worth almost nothing and the pool circulates
among the boats that raced, which is right — they are the race. On a thin night most of
the fleet is at home and most of the pool goes there, which is also right: five boats out
of thirty all had a good result by default, and the handicap should say so relative to the
fleet they did not have to beat.

The product is bounded by one, so **absence is never worth more than racing.** And nothing
is created by it: the fleet still sums to zero, so a boat that never comes is only ever
moving relative to boats that did.

**It is a de facto scaling of the penalties, and that is the point of putting it here.**
If the boats at home take a third of the pool, then a five-minute penalty is a
three-and-a-third-minute penalty in its effect on the racing fleet — but the headline stays
five minutes, and nobody has to explain a fraction on a start sheet. The alternative was to
scale `penaltyList` by turnout directly, which is the same arithmetic and unreadable:
"first place, 0.83 minutes".

#### γ: sharing among the finishers who may receive

At γ = 0 every eligible finisher draws the same — they turned up and got round, and that
is the whole of what is being rewarded. At γ = 1 the weight is `1 + gap/maxGap`, so the
boat furthest behind the first boat home draws twice what a boat on the leader's own gap
would.

**Not proportional to the gap.** The weight starts at one for a boat eligible at all, and
the gap adds to that rather than being it. The bare gap was the old form and it handed the
boat just outside the ladder almost nothing on a night when the fleet finished close
together.

**γ gives an extra boat for how far behind a boat was.** A finisher is worth one boat for
getting round and up to one more for how far behind it crossed. `dnfWeight` and `dncWeight`
do not scale with it, so turning the dial up moves the pool towards the boats that got
round — away from the boats that stayed home, and away from the boats that ran out of
time.

**The weights are deliberately not normalised.** A version of this divided the finishers
through by their own mean, so that an ordinary finisher stayed worth exactly one boat at
every γ and `dnfWeight` and `dncWeight` kept a fixed meaning. That is tidier and it is not
what the knob is for — it left the finishers holding the same total weight as at γ = 0, so
the dial only reshuffled the pool among them and never shifted any of it their way. It
survived a full test suite because every γ test compared two finishers with each other,
and a ratio cannot see a factor common to both.

**A retirement is the last boat home plus a fifth of a boat**, not 1.2 times it. The
difference only shows above γ = 0, and it is the form that keeps two properties that pull
against each other:

| reading of `dnfWeight` | retirement always draws most | γ's bonus reaches the finishers |
|---|---|---|
| flat `1.2` | no — overtaken at about γ = 0.2 | yes |
| `1.2 × lastHome` | yes | no — their total goes flat |
| **`lastHome + 0.2`** | **yes** | **yes** |

A constant margin above the furthest-behind finisher outranks every boat that got round at
any setting, while leaving γ's extra boat to move the pool towards them. All three readings
are the same number at γ = 0. `aRetirementOutdrawsEveryFinisherAtEveryGamma` and
`theProportionalWeightingMovesThePoolTowardsTheBoatsThatRaced` are the two tests, and each
of the rejected readings fails one of them.

The gap is measured from the **corrected** finish — the head start of an early starter
given back, and the OCS penalty deliberately not included. Using the scored finish would
enlarge an OCS boat's gap by the five-minute penalty, handing it a *larger* share and
easing its handicap: the infringement would pay.

**Why not elapsed time.** Earlier versions weighted by `elapsed_i^γ`. In a pursuit race
that is close to meaningless. Substituting §4's start times back gives

```
elapsed_i  =  gap_i  +  τ_i  −  late_i  +  constant
```

and `τ_i = t_target × TCF_med / TCF_i` depends only on the boat's rating. Across a typical
fleet τ spreads *further* than a night's finishing does, so the rating term dominated the
performance term. Subtracting the leader's finish removes the τ term exactly.

**On anchoring at the leader.** An earlier draft anchored on the winner in *elapsed* terms,
which goes **negative** whenever a slow-rated boat wins, because it was on the water
longest. A finish gap cannot — the first boat home is the minimum by definition.

**When every eligible gap is zero** — a dead heat, or a single eligible finisher — there is
nothing to share by and they draw alike. That is the answer rather than a fallback from an
error: boats that cannot be separated should not be separated.

#### 6.3.1 A boat that ran out of time draws the largest share

A retirement is scored at what the **last boat home** draws plus `dnfWeight − 1`, so it
outdraws every boat that got round at **every** γ, by a constant margin. At the default 1.2
and the club's γ = 0 that is a fifth again. It is intended: a boat that could not get round
in the time is the one whose handicap should ease most.

Above γ = 0 the *ratio* narrows — `(dnfWeight + γ) / (1 + γ)` — because the finisher it is
measured against is itself worth more. The margin does not. See §6.3 for the two readings
this was chosen over.

Said as a weight rather than as an allowance, deliberately. `dnfAllowance` expressed the
same thing indirectly — score the DNF at the last finisher plus so many minutes and let
the gap weighting do the rest — so what a retirement actually drew depended on how spread
out the fleet was that night:

| fleet | allowance | DNF's share of the pool |
|---|---|---|
| 25 boats over 20 min | 5 min | 9.1% |
| 5 boats over 10 min | 5 min | 37.5% |

Five minutes was a nudge against a ninety-minute race and larger than the whole fleet's
spread against a ten-minute finish, which is why the value had to come down to one and why
the right setting was never obvious. A weight has no scale in it: 1.2 boats is 1.2 boats on
any night.

#### 6.3.2 Nobody may receive

Every boat that raced is on the penalty ladder, there is no DNF, and nobody was entered who
stayed home. Then `Σ w = 0` and there is no one to give the pool to.

**Nothing is charged.** Keeping the pool would move the whole fleet's handicaps against a
fleet that is not there, and §9 has always promised that a boat racing alone finishes the
night where it started.

The case is a fleet no bigger than `penaltyList` — one boat sailing alone, or a five-boat
series scored on `[5, 4, 3, 2, 1]`. The answer to it is a shorter ladder, not anything in
the arithmetic: see §9.

### 6.4 Net adjustment

```
net_i = penalty_i − reward_i
```

`Σ net_i = 0` over **the whole entry list**, by construction: the pool is distributed in full. The engine asserts it, and every variant is tested for it. The one case where it does not hold is §6.3.2, where the pool is never collected in the first place.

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

### 6.6 Worked example — an ordinary night

Thirty boats entered. Twenty come, nineteen finish, and one runs out of time; ten stayed
home. Penalties `[5, 4, 3, 2, 1]`, `fixed`, γ = 0, `dnfWeight` 1.2, `dncWeight` 0.2, and
the race's target is 90 minutes.

```
P            = 5 + 4 + 3 + 2 + 1                    = 15.000 min

weights      14 finishers outside the ladder × 1    = 14.000
             1 DNF × 1.2                            =  1.200
             10 at home × 0.2 × 10/30               =  0.667
                                                    ---------
             Σ w                                    = 15.867

per weight   = 15.000 / 15.867                      =  0.945 min

1st place:   net = 5.000 − 0                        = +5.000
6th place:   net = 0     − 0.945                    = −0.945
the DNF:     net = 0     − 1.134                    = −1.134
stayed home: net = 0     − 0.063                    = −0.063

scale        = expected × TCF_med = 90 × 1.0        = 90
new_TCF(1st) = 1.0 / (1 − 5.000 / 90)               ≈ 1.058824
new_TCF(6th) = 1.0 / (1 + 0.945 / 90)               ≈ 0.989614
```

The winner pays its five minutes in full — its weight is zero, so nothing comes back —
and the boats at home gain about four seconds each. Note what does not appear: the
duration the fleet actually sailed. §7 measures against the race's *expected* duration.

### 6.7 The same club on a filthy night

Same thirty entered, same ladder. **Five boats come and all finish.**

```
P            = 5 + 4 + 3 + 2 + 1                    = 15.000 min

weights      0 finishers outside the ladder         =  0.000
             25 at home × 0.2 × 25/30               =  4.167
                                                    ---------
             Σ w                                    =  4.167

per weight   = 15.000 / 4.167                       =  3.600 min

1st place:   net = 5.000 − 0                        = +5.000
5th place:   net = 1.000 − 0                        = +1.000
stayed home: net = 0     − 0.600                    = −0.600
```

Every boat that came pays, and every boat that did not gains 0:36. **This is the intended
answer, not a defect.** Five boats out of thirty all took a good result and good series
points off a night the rest of the fleet sat out, and the handicap says so relative to the
fleet they did not have to beat.

Compare what the pre-2026 rule gave, at γ = 1 with the pool going to the starters alone:
the five shared the whole fifteen minutes among themselves, the boat that finished **last
of five** netted **−5.00**, and the twenty-five at home did not move. Finishing last of
five was worth a 5.3% handicap improvement in one night.

`PursuitHandicapEngineTest` and `GivebackWeightsTest` pin both of these.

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
   a. Freeze DSQ, DNS, RET **and ABN**. Finishers take their actual time; DNF and DNC need none.
   b. Take `expectedDuration` from the race's target, or the club default if it has none (§6.1, §7.1).
   c. Apply penalties by rank among participating finishers, each scaled by that boat's own elapsed under `perHour` (§6.2). Sum them into the pool `P`.
   d. Give `P` back over the **whole entry list** by weight (§6.3): nothing to a penalty place, one boat to any other finisher, `dnfWeight` to a DNF, and `dncWeight × (stayed home / entered)` to a boat that never came. If nothing carries weight, charge nothing (§6.3.2).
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

**Small fleets: size the ladder.** A boat in a penalty place draws nothing back, so a ladder nearly as long as the fleet leaves nobody who may receive — and then nothing is charged at all (§6.3.2). One boat sailing alone therefore finishes the night with its TCF unchanged, which is the right answer: there is nobody to be faster than.

The rule of thumb is **about one rung per six boats, counting down**:

| fleet | 30 | 24 | 18 | 12 | 8 or fewer |
|---|---|---|---|---|---|
| `penaltyList` | `[5,4,3,2,1]` | `[4,3,2,1]` | `[3,2,1]` | `[2,1]` | `[1]` |

It reproduces MYC's own list by construction, so it describes what the club already chose rather than adding a rule. What it holds roughly constant is the ratio the system's character lives in: what an ordinary finisher gains against what the winner pays. At MYC that is about 12% — the winner pays eight times what a mid-fleet boat gains. Let it climb past about 25% and the giveback starts competing with the penalty.

This is about the size of the **series**, not the turnout. A thirty-boat series keeps `[5,4,3,2,1]` even on a six-boat night, because the twenty-four boats at home absorb the pool. It is a genuinely small club — eight boats, all of whom come — that needs a shorter list, because there is nobody at home to absorb anything.

The series settings screen says what fleet a ladder suits, since the arithmetic cannot know how many boats will start.

**Rounding.** Start times round to the minute; TCF carries the fractional remainder. A small `Δs` may not change a published start time immediately, but the TCF shift compounds and eventually tips a minute boundary.

**Missed races (DNC).** No longer frozen: a boat that never came draws `dncWeight × (stayed home / entered)` of an ordinary finisher's share (§6.3). The product is bounded by one, so absence is never worth more than racing, and at the default 0.2 it is worth very little on a night when most of the fleet turns up. What it does is stop a thin night handing its whole pool straight back to the few boats that sailed.

**Disqualification.** TCF freezes. DSQ is its own consequence.

**Tuning `givebackGamma`.** How sharply performance is rewarded *among the boats that may receive*. At 0 they all draw the same, and the giveback rewards turning up and getting round. At 1 the share follows how far behind the first boat home each finished, as `1 + gap/maxGap`. Continuous, so 0.3 is a real setting.

It no longer decides what the winner draws — a penalty place draws nothing at every γ — so raising it does not sharpen the top of the fleet, only the tail. And as the fleet's handicaps converge the gaps shrink towards the resolution of hand-taken finish times, so a boat's share starts to turn on a few seconds. That is an argument for a low setting rather than 1.

**Tuning `dncWeight`.** How much of the pool leaves the racing fleet on a thin night. At 0 none of it does, and the algorithm is back to dividing a fixed pool by however many boats turned up. At 1 the absentees carry as much weight as their share of the fleet allows, and what an ordinary finisher gains barely moves with turnout at all. The committee adopted 0.2, which leaves the effect small on a full night and substantial on an empty one; 0.25 and 0.5 are the same shape, turned up.

**Tuning `penaltyScaling`.** `perHour` makes the correction the same size whatever the night's course; `fixed` makes a long race a gentler one. Choose `fixed` only if the club actively wants a long race to count for less.

**Tuning `penaltyList`.** Heavier lists push podium finishers back further and faster. Lighter lists make the system more forgiving. A good starting point is to ask: how many minutes back should the winner start next race? That is roughly `penaltyList[0] × (1 - 1/N)` for a typical fleet size N.

**Anti-sandbagging.** A boat could deliberately tail-end to harvest rewards. In practice the reward at the back of the fleet is modest, sustained sandbagging requires sustained pretence across many races, and the social cost in a club fleet is high.

**Convergence.** After enough races, TCFs settle so each well-sailed boat sits around mid-fleet on average. Because starting PFs already reflect known performance differences, the system should be near equilibrium from race one.

---

## 10. Configuration summary

Defaults proposed for first-season trial:

```yaml
algorithm:
  variant:             A                  # A|B|C|D — shorthand for the two knobs below
  penaltyScaling:      fixed              # perHour | fixed
  givebackGamma:       0.0                # 0.0 even .. 1.0 by gap behind the leader

  penaltyList:         [5, 4, 3, 2, 1]    # size to the fleet: ~1 rung per 6 boats
  dnfWeight:           1.2                # what a DNF draws, in ordinary finishers
  dncWeight:           0.2                # scales what a non-starter draws
  defaultRaceDuration: 90                 # pre-race target only; never the arithmetic
  earliestStart:       "18:00"
```

`DNF` draws `dnfWeight`; `DNC` draws `dncWeight × (stayed home / entered)`; `RET`, `DNS`, `DSQ` and `ABN` all freeze the TCF; casuals are handicapped on a second pass that leaves the series entrants alone (§6.5).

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

- **`pursuit/PursuitHandicapEngine.java`** does the arithmetic of §§4, 6, and 7 —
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
| POST | `/api/races/{id}/entrants/seed` | add the boats this race is missing, from the previous race |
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
  defaultRaceDuration: 90
  dnfWeight: 1.2
  dncWeight: 0.2
  earliestStart: "18:00"
  limitBySunset: false

server:
  port: 8080
```

A series may override the whole `algorithm` block via the Series page; the
override is stored in `data/store/series-config/{seriesId}.json`.
