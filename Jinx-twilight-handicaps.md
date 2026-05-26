
Jinx is a *self-correcting deliberately punetive handicap system for pure pursuit race series.*

---

## 1. Jinx summary

Intended for races that are pure pursuit format: the slower boats start earlier, the faster boats start later, then whoever crosses the finish line first wins. There is no
time correction factor applied to the results.

After each race, a boat's handicap is adjusted to achieve the effect on their next starting time as follows:

 - **Top finishers receive fixed time penalties** by place. For example: 5 minutes for first, 4 for second, 3 for third, 2 for fourth, 1 for fifth. This is added to their next start time.

 - **All starters receive a variable time bonus** equal to the total time penalties given (e.g. 5+4+3+2+1), distributed so that slower boats get a larger share, especially in longer races.

 - **Fleet adjusted for the earliest starter** so that the slowest boat starts exactly on the earliest allowed start time.

---

## 2. Hidden complexities

### 2.1 Time Correction Factors.
A boat's handicap is not recorded, maintained or calculated directly as a start time. Instead, all boats are assigned a **TCF** (Time Correction Factor) which can be applied to races of any duration. Thus any fixed time penalties must be back
calculated to a TCF delta based on either the actual race duration or the expected duraction of the next race. 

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
| `idealRaceLength` | `90 minutes` | The race length at which reward weighting is halfway between even and fully elapsed-time-weighted. Set this to roughly your expected typical race length for the season. |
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
| **Finished** | Actual elapsed time. |
| **DNF / RET** | Elapsed time of the slowest finisher plus `dnfAllowance`. |
| **DSQ** | Excluded from adjustments. TCF does not change. |
| **DNC / DNS** | Excluded entirely. TCF does not change. |

Multiple DNF / RET boats share the same effective elapsed time and therefore receive equal rewards from the pool.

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

### 6.3 Rewards for all participating boats

The penalty pool is returned to all participating boats, weighted by elapsed time raised to a power `γ`:

```
wᵢ = eᵢ^γ
rewardᵢ = P × wᵢ / Σwᵢ
```

where `eᵢ` is each boat's effective elapsed time and the sum is over all participating boats.

The exponent `γ` controls how strongly elapsed time drives the weighting:

```
γ = t_target_elapsed / (t_target_elapsed + idealRaceLength)
```

- When `t_target_elapsed` is small relative to `idealRaceLength` (a short race), `γ` approaches 0. All `eᵢ^0 = 1`, so rewards are split evenly.
- When `t_target_elapsed` equals `idealRaceLength`, `γ = 0.5`. Rewards are moderately weighted toward slower boats.
- When `t_target_elapsed` is much larger than `idealRaceLength` (a long race), `γ` approaches 1. Rewards are strongly weighted by elapsed time.

With the default `idealRaceLength = 90 minutes`, a typical 90-minute race gives `γ = 0.5`, and a 150-minute race gives `γ = 0.625`.

### 6.4 Net adjustment

Each boat's net time adjustment is:

```
Δsᵢ = penaltyᵢ - rewardᵢ
```

A positive `Δsᵢ` means a later start next race (worse). A negative `Δsᵢ` means an earlier start (better).

By construction, `Σ Δsᵢ = 0` across all participating boats. The aggregate fleet start time is conserved.

### 6.5 Worked example

Default penalties `[5, 4, 3, 2, 1]`, `t_target_elapsed = 90 minutes`, `idealRaceLength = 90`, giving `γ = 0.5`. Fleet of 8 boats.

Elapsed times (minutes): 85, 90, 95, 100, 105, 110, 115, DNF (effective 120).

```
P = 5 + 4 + 3 + 2 + 1 = 15 minutes

wᵢ = eᵢ^0.5 (square root of elapsed time)
w = [9.22, 9.49, 9.75, 10.00, 10.25, 10.49, 10.72, 10.95]
W = 80.87

Rewards (P × wᵢ / W):
 1st (85 min):   1.71 min
 2nd (90 min):   1.76 min
 3rd (95 min):   1.81 min
 4th (100 min):  1.86 min
 5th (105 min):  1.90 min
 6th (110 min):  1.95 min
 7th (115 min):  1.99 min
 DNF (120 min):  2.03 min

Net adjustments:
 1st:  +5 - 1.71 = +3.29 min penalty
 2nd:  +4 - 1.76 = +2.24 min penalty
 3rd:  +3 - 1.81 = +1.19 min penalty
 4th:  +2 - 1.86 = +0.14 min penalty
 5th:  +1 - 1.90 = -0.90 min reward
 6th:   0 - 1.95 = -1.95 min reward
 7th:   0 - 1.99 = -1.99 min reward
 DNF:   0 - 2.03 = -2.03 min reward
```

The DNF boat recovers the most. Mid-fleet boats get a small but real reward. Pool sums to zero.

---

## 7. Converting time adjustments back into TCF changes

### 7.1 Formula

For a boat with current `TCFᵢ` and median fleet TCF `TCF_med`:

```
new_TCFᵢ = TCFᵢ / (1 - Δsᵢ × TCFᵢ / (t_target_elapsed × TCF_med))
```

A positive `Δsᵢ` (penalty) increases the TCF, which pushes the boat's start time later. A negative `Δsᵢ` (reward) decreases the TCF, pushing the start earlier.

---

## 8. Per-race procedure

1. **Pre-race.** RO sets `t_target_elapsed` (and confirms `t_earliest_start`, default 18:00). Compute `TCF_med` from current TCFs of starters. Compute each `τᵢ`, then each start time, round to the minute, and publish.

2. **Race.** Run it. Record finish times. Mark DNF / RET / DSQ / DNC as appropriate.

3. **Post-race.**
   a. Assign effective elapsed times: finishers use actual time; DNF / RET boats use the slowest finisher's time plus `dnfAllowance`. Exclude DSQ and DNC.
   b. Compute `γ` from `t_target_elapsed` and `idealRaceLength`.
   c. Compute reward weights `wᵢ = eᵢ^γ` and distribute pool `P` proportionally.
   d. Apply fixed penalties to top finishers.
   e. For each boat, compute net `Δsᵢ` and convert to `new_TCFᵢ`.
   f. Save new TCFs as input for the next race.

---

## 9. Practical notes and edge cases

**Small fleets.** The algorithm works at any fleet size including 1. If only 1 boat races with penalties `[5, 4, 3, 2, 1]`, the pool is 5 minutes: the boat cops a 5-minute penalty and gets 5 minutes back. Net zero. No special casing needed.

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
