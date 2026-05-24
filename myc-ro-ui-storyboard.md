# Race Officer UI - Storyboard

*Interaction design for the MYC Twilight Handicap system. Covers authentication through to handicap publication.*

---

## Screen 1: Login

```
┌─────────────────────────────────────────┐
│           MYC Twilight Handicaps        │
│                                         │
│  Email     [greg@example.com          ] │
│  Password  [••••••••••••••            ] │
│                                         │
│            [ Sign In ]                  │
└─────────────────────────────────────────┘
```

User enters credentials. On submit, the app calls `POST /auth`, stores the session token. On failure: "Login failed - check your credentials."

---

## Screen 2: Series List

```
┌─────────────────────────────────────────┐
│  MYC Twilight Handicaps          Greg ▾ │
├─────────────────────────────────────────┤
│  Select a series                        │
│                                         │
│  ▶  2026 Winter Twilight Series         │
│     2025 Summer Twilight Series         │
│     2025 Winter Twilight Series         │
│                                         │
└─────────────────────────────────────────┘
```

Series are fetched from SailSys. The most recent is shown first. User taps to select.

**Open question:** There is no observed `/series` list endpoint in the API reference. This may need to be a configured constant (series ID 4915) for the first season, with the list being a future enhancement.

---

## Screen 3: Race List

```
┌─────────────────────────────────────────┐
│  ← 2026 Winter Twilight Series  Greg ▾ │
├─────────────────────────────────────────┤
│  Race  Date        State                │
│  ────  ──────────  ───────────────────  │
│  R01   Thu 1 May   ✓ Published          │
│  R02   Thu 8 May   ✓ Published          │
│  R03   Thu 15 May  ◑ Processed          │
│  R04   Thu 22 May  ● Results entered    │
│  R05   Thu 29 May  ○ Start times set    │
│  R06   Thu 5 Jun   ○ Scheduled          │
│  R07   Thu 12 Jun  ○ Scheduled          │
│                                         │
│             [ + Add Race ]              │
└─────────────────────────────────────────┘
```

States and their meaning:

| Icon | State | Meaning |
|---|---|---|
| ○ | Scheduled | Race exists, no setup done yet |
| ○ | Start times set | t_target and start times computed and pushed to SailSys |
| ● | Results entered | Finish times and statuses saved, not yet processed |
| ◑ | Processed | New TCFs computed, not yet pushed to SailSys |
| ✓ | Published | TCFs written to SailSys and verified |

User taps a race to open it.

---

## Screen 4: Race Detail - Scheduled state

*User has tapped R06, which is freshly scheduled.*

```
┌─────────────────────────────────────────┐
│  ← Race List                            │
│  R06 - Thu 5 June 2026         Scheduled│
├─────────────────────────────────────────┤
│  SETUP                                  │
│                                         │
│  Target elapsed time   [ 60  ] minutes  │
│  Earliest start        [18:00]          │
│                                         │
│  Boats entered: 14  (from SailSys)      │
│                                         │
│       [ Compute & Preview Start Times ] │
└─────────────────────────────────────────┘
```

The race officer sets `t_target_elapsed` and `t_earliest_start`. The boat list is fetched live from SailSys via the series entries endpoint. Tapping Compute runs the pursuit calculation locally and moves to Screen 5.

---

## Screen 5: Start Times Preview

```
┌─────────────────────────────────────────┐
│  ← R06 Setup                            │
│  Proposed Start Times   t_target=60min  │
├─────────────────────────────────────────┤
│  Boat          Sail   TCF     Start     │
│  ────────────  ─────  ──────  ────────  │
│  Slow Turtle   AUS 1  0.8821  18:00     │
│  Ambling Rose  AUS 7  0.9104  18:02     │
│  Meridian      MYC12  0.9340  18:04     │
│  Zephyr        AUS45  0.9610  18:06     │
│  Moondance     1234   0.9870  18:08     │
│  Windseeker    AUS99  1.0140  18:10     │
│  Flashpoint    5678   1.0450  18:13     │
│  ...           ...    ...     ...       │
│                                         │
│  ⚠ 2 boats not yet entered for this    │
│    series. They will be excluded.       │
│                                         │
│  [ ← Adjust ]    [ Push to SailSys → ] │
└─────────────────────────────────────────┘
```

This is a dry-run preview. No writes have happened yet. The officer reviews the start times and checks any warnings about unregistered boats. Tapping Push calls the SailSys handicap and timing APIs with read-back verification and advances state to "Start times set."

---

## Screen 6: Race in Progress / Results Entry

*This screen covers from race start through to handoff to processing. It replaces separate "race day" and "results entry" screens.*

```
┌──────────────────────────────────────────────────────────────────────┐
│  ← Race List                                                         │
│  R06 - Thu 5 June 2026                           Start times set     │
├──────────────────────────────────────────────────────────────────────┤
│  t_target = 60 min   Starts from 18:00   Course: 8nm                │
│                                                                      │
│  [ Re-compute Start Times ]        [ Process Race → ]  (greyed out) │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Boat          Sail    Exp.start  Act.start  Finish    Status  Penalty│
│  ────────────  ──────  ─────────  ─────────  ────────  ──────  ──────│
│  Slow Turtle   AUS 1   18:00      [18:00]    [      ]  FIN ▾  none ▾ │
│  Ambling Rose  AUS 7   18:02      [18:02]    [      ]  FIN ▾  none ▾ │
│  Meridian      MYC12   18:04      [18:04]    [19:07]   FIN ▾  none ▾ │
│    elapsed: 1:03:00                                                  │
│  Zephyr        AUS45   18:06      [18:06]    [      ]  DNF ▾  none ▾ │
│  Moondance     1234    18:08      [18:08]    [19:07]   FIN ▾  none ▾ │
│    elapsed: 0:59:15                                                  │
│  Windseeker    AUS99   18:10      [18:10]    [19:07]   FIN ▾  none ▾ │
│    elapsed: 0:57:40                                                  │
│  Flashpoint    5678    18:13      [18:13]    [19:07]   FIN ▾  none ▾ │
│    elapsed: 0:54:12                                                  │
│  Long Keel     MYC 4   18:01      [      ]   [      ]  DNC ▾  none ▾ │
│                                                                      │
│           [ Save Draft ]              [ Process Race → ]            │
└──────────────────────────────────────────────────────────────────────┘
```

### Field-by-field notes

**Exp. start** - Read-only. The start time that was pushed to SailSys. Always visible for reference.

**Act. start** - Editable, initialised to Exp. start. The officer changes this only if a boat was recalled (OCS and restarted late), or if a general recall shifted all starts. Elapsed time is computed from Act. start, not Exp. start. If Act. start is changed, the elapsed time shown below the row updates immediately.

**Finish** - Wall-clock time (HH:MM or HH:MM:SS). Entered as boats cross the line. Elapsed time is shown below the row as soon as both Act. start and Finish are filled, in the format `elapsed: H:MM:SS`. The Finish field is greyed out when status is DNF, RET, DNC, or DNS.

**Status dropdown** - Options:

| Code | Meaning |
|---|---|
| FIN | Finished |
| DNF | Did not finish |
| RET | Retired |
| DSQ | Disqualified |
| DNC | Did not compete (never on the water) |
| DNS | Did not start (on the water, did not start) |

Selecting DNC or DNS greys out both Act. start and Finish. Selecting DNF or RET greys out Finish (elapsed time will be assigned by the algorithm). Selecting DSQ greys out Finish and shows a note: "TCF will not change."

**Penalty dropdown** - Options:

| Option | Meaning |
|---|---|
| none | No additional penalty |
| +20% (umpire) | Standard umpired penalty, adds 20% to elapsed time |
| +2 min | Scoring penalty, fixed time added |
| +5 min | Scoring penalty, fixed time added |
| DSQ | Overrides status to DSQ (protest outcome known before processing) |
| Other... | Opens a free-entry field for a custom number of minutes |

The penalty is applied after elapsed time is determined but before the algorithm runs. It is recorded in the Audit tab. The most common use is a protest committee outcome or an on-water penalty flag that was acknowledged.

### Interaction notes

**Elapsed time display** - Shown inline below the boat row once it can be computed. It does not occupy a column (too wide for the table layout) but appears as a small line under the row: `elapsed: 0:54:12`. It updates live as the officer edits Act. start or Finish.

**Save Draft** - Saves all entered data locally without any SailSys interaction. The race stays in "Start times set" state if no results are complete, or transitions to "Results entered" once at least one finish time or non-FIN status is saved. The officer can close the app and return mid-race without losing data.

**Process Race** - Becomes active (ungreyed) only once every boat in the list has a status set. This prevents accidental processing with missing boats. Tapping it leads to the Processing Preview screen.

**Re-compute Start Times** - Available until the first result is saved. After that it is hidden. This covers the case where the officer changes t_target on the day (weather shortened the course) and needs to re-push start times to SailSys before racing.

### Edge case: OCS restart

Flashpoint jumps the start and must restart. The officer taps the Act. start field for Flashpoint and enters `18:16` (three minutes late). The Exp. start field still shows `18:13` for reference. The elapsed time shown under the row immediately recalculates from 18:16. The algorithm receives the corrected elapsed time. No special flag is needed - Act. start is the sole input to elapsed time.

### Layout note for implementation

On a narrow phone screen the table columns will not fit. Suggest collapsing to a card-per-boat layout below a certain breakpoint, with the same fields stacked vertically within each card. The expected and actual start times sit on one line, finish and status on the next, elapsed time and penalty below that.

---

## Screen 7: Processing Preview

```
┌─────────────────────────────────────────┐
│  ← Results                             │
│  Processing Preview   R06 5 June 2026  │
├─────────────────────────────────────────┤
│  t_target=60  γ=0.40  Pool=15min        │
│                                         │
│  Boat         Pos  Penalty  Reward  Net │
│  ───────────  ───  ───────  ──────  ─── │
│  Flashpoint    1    +5.00   -1.68  +3.32│
│  Windseeker    2    +4.00   -1.74  +2.26│
│  Moondance     3    +3.00   -1.79  +1.21│
│  Meridian      4    +2.00   -1.85  +0.15│
│  Ambling Rose  5    +1.00   -1.91  -0.91│
│  Zephyr       DNF     -     -2.03  -2.03│
│  Slow Turtle  DNF     -     -2.03  -2.03│
│                                         │
│  New TCFs                               │
│  ───────────  ──────────  ──────────    │
│  Flashpoint   1.0450  →   1.0666        │
│  Windseeker   1.0140  →   1.0291        │
│  ...                                    │
│                                         │
│  DNF effective elapsed = slowest        │
│  finisher (1:03:00) + 5 min = 1:08:00  │
│                                         │
│  ← Back      [ Confirm & Publish → ]   │
└─────────────────────────────────────────┘
```

This is the key review screen. The officer sees the full derivation: γ value, penalty pool, each boat's penalty and reward, net adjustment, and the resulting TCF change. No writes have occurred yet. The DNF elapsed time basis is shown as a footnote.

---

## Screen 8: Publish Confirmation

```
┌─────────────────────────────────────────┐
│  Publish to SailSys?                    │
├─────────────────────────────────────────┤
│  You are about to write new TCFs for    │
│  7 boats to SailSys series              │
│  "2026 Winter Twilight Series".         │
│                                         │
│  This will overwrite current TCFs.      │
│  A read-back check will confirm each    │
│  write.                                 │
│                                         │
│  [ Cancel ]        [ Publish ]          │
└─────────────────────────────────────────┘
```

---

## Screen 9: Publish Progress

```
┌─────────────────────────────────────────┐
│  Publishing...                          │
├─────────────────────────────────────────┤
│  Flashpoint    ✓  1.0666 confirmed      │
│  Windseeker    ✓  1.0291 confirmed      │
│  Moondance     ✓  1.0158 confirmed      │
│  Meridian      ✓  0.9345 confirmed      │
│  Ambling Rose  ✓  0.9019 confirmed      │
│  Zephyr        ✓  0.9482 confirmed      │
│  Slow Turtle   ✓  0.8697 confirmed      │
│                                         │
│  DSQ / DNC boats - TCF unchanged.       │
│                                         │
│  7 / 7 written and verified.            │
│                                         │
│         [ Done - Back to Race List ]    │
└─────────────────────────────────────────┘
```

Each write uses the per-boat PUT endpoint. After writing, the value is read back and compared. A mismatch shows a red warning and halts further writes, leaving state as "Processed" rather than "Published" so the officer can retry.

If a write fails mid-batch, completed writes are shown as confirmed and the failed boat is flagged. The officer can retry from that point.

---

## Error States

**Auth failure on publish:**
> "Session expired. Re-enter your password to continue. Your processed results are saved locally and will not be lost."

**Read-back mismatch:**
> "Write verification failed for Flashpoint. Written 1.0666, SailSys returned 1.0650. Publishing halted. Check SailSys manually before retrying."

**SailSys unreachable:**
> "Cannot reach SailSys. Results are saved. You can retry publishing later, or use the printable handicap sheet for manual entry."

---

## State Machine Summary

```
Scheduled
   |  set t_target, compute start times, push to SailSys
   v
Start times set
   |  enter finish times and statuses, save locally
   v
Results entered
   |  review processing preview, confirm
   v
Processed
   |  push TCFs to SailSys, all read-backs pass
   v
Published
```

Backward transitions are possible at every step up until Published. Once Published, the race is locked - corrections would require a specific "Amend" action (not in scope for v1).
