# Race Officer workflow

How sail-jinx is actually used, screen by screen. Everything is local; nothing
in here talks to another system.

---

## Once a season

### Boats — the fleet register

`/boats.html`. Roughly forty rows: sail number, name, design, notes. Add, edit,
retire.

**Handicap, division and spinnaker are not on this page.** A boat does not have a
TCF — it has one for a given series, and a different one by the end of it, and the
same hull can sail one season in Division 1 with a kite and the next in Division 2
without. Those are set on the series roster.

**Bulk import.** *Import fleet (JSON)* takes a sailing-pf handicap export —
`handicaps-YYYY-MM-DD.json` — pasted or chosen as a file. Only the identity is
read: sail number, name, and the design carried in the export's boat id.
**Handicap and variant are ignored**, because a boat has neither; those come in
through the race page instead.

**Preview** first — it runs the import without writing anything and reports what
each row would do:

| Result | Means |
|---|---|
| added | a new boat |
| already registered | recognised; nothing changed |
| design added | the boat was held without a design and the export supplied it |
| matched under another name | recognised through the alias file |
| needs a decision | two different designs claim this sail number and name |

Importing the same file twice is safe: the second run matches every boat rather
than duplicating it, on the boat id alone.

**Designs** are never entered directly. One comes into existence because someone
typed it into a boat or it arrived in an export's id, and a boat with no design
shows a dash — a normal state, not a gap to fill. The design forms part of the
boat's id, so it is fixed once set; a correction goes in `data/config/design.yaml`.

Retiring sets a flag rather than deleting — races the boat has already sailed
still have to render its name and sail number.

A boat registered on a race night is marked **casual** unless the race page was
told it was joining for the season, so the register can be tidied up later
without having to remember who was who.

### Series and roster

`/series.html` — create the season. The table shows each series' format, handicap
algorithm and spinnaker policy alongside its race and roster counts. From there:

- **Edit** — the same four fields the series was created with: name, spinnaker
  policy, race format, handicap algorithm. **Renaming is safe.** The id is minted
  from the name *once*, at creation, and an edit keeps the id it was given, so the
  races, roster and handicap settings hanging off it stay attached. The consequence
  is that a long-lived series can carry an id that no longer resembles its name —
  `myc.org.au/2026-winter-twilight` displaying as "2026 Summer Twilight". That is
  the right way round: the id is a key, and keys that follow the display name break
  every reference the moment somebody fixes a typo.
- **Roster** (`/roster.html?seriesId=…`) — tick the boats in for the season and
  set the terms each one enters on: its starting TCF, its division, and whether
  it flies a kite. A boat joining starts on 1.0 until you say otherwise; there is
  no "the boat's TCF" to inherit, because a handicap belongs to the entry.
- **Handicap settings** — per-series overrides of the algorithm parameters
  (penalties, ideal duration, DNF allowance, earliest start, V₀, sunset cap).
  Falls back to the club defaults in `config.yaml`; "Restore defaults" puts them
  back.

### Races

`/races.html?seriesId=…` — add the race dates. Race numbers are assigned
automatically in order.

---

## Race night

Everything below is one page: `/race.html?raceId=…`.

### 1. Entrants

The first race of a series seeds from the roster; every later race carries
forward the previous race's entrants **at their new handicaps**. Either way the
fleet is already there — press **Seed entrants** and it fills in.

**A boat that turns up unexpectedly** goes in through the three Add a boat
fields — sail number, name, design. Type in whichever you know; each suggests
from its own column, narrowed by whatever is in the others. Picking a suggestion
in any of them fills the other two. **Boats already in this race are not
suggested** — they cannot be added twice, so offering one leads nowhere. Typing
an entered boat's number out in full still recognises it and says so, which is
the useful answer.

Matching ignores case, spacing, punctuation and leading zeros, because that is
how visiting boats get written down. Once the fields name a boat the register
already has, only **Add from register** is offered — the other two are for boats
it does not have, and offering all three is how one hull ends up registered
twice. A boat already in this race offers none of them.

Three outcomes:

| Button | Use when | Effect |
|---|---|---|
| **Add from register** | it is one of ours, or a known visitor | entered at its register TCF |
| **Add & register** | new boat that will probably be back | added to the register *and* entered |
| **One-off only** | a visitor passing through | entered for this race only — no register entry, no handicap carried forward |

The **casual** tick box beside them says which kind of entry the first two make:
ticked, the boat races and is handicapped normally but is not carried into next
week; unticked, it is a series entrant and seeds forward. It also sets the
register flag on a boat added by **Add & register**, so a hull that joins the
season mid-way is not left labelled a casual.

Its default is what the race number implies — **series entrant in race 1**,
where the season's fleet is being built and everyone typed in is joining for the
season, and **casual from race 2 on**, where the fleet already arrives by seeding
and a boat being typed in by hand is one nobody expected. Either way it is one
click to say otherwise, and the answer sticks for the next boat added.

Boats added this way enter on a TCF of 1.0000, editable in the table.

**A whole fleet at once** goes in through *Add entrants from JSON*, which takes
the same sailing-pf export as the Boats page but uses the numbers in it: each
boat's handicap becomes its TCF for this race, and its variant sets spinnaker.
Boats already entered have their TCF updated and keep their place; boats missing
from the file are left alone, because a handicap export does not say who is
racing tonight.

### 2. Setup and start times

Set the **target elapsed time** (how long you want the race to take) and confirm
the **earliest start** (the slowest boat's gun, usually 18:00). Computing the
start times stores both, so there is nothing separate to save.

Both sit on one line and both are typed as `HH:MM` — no picker. They take `6:05`
and `1800` as readily as `18:00`, and the duration also takes a plain `90`.

**Publishing start times closes everything that feeds them**: the two boxes, the
Compute button, the TCF column and the add-a-boat form. Each of those changes a gun
the fleet has already been told, and a boat added afterwards has no gun at all.
**Unlock starts**, beside the disabled button, reopens them. It discards nothing and
moves nobody — the published sheet stands until Compute start times replaces it — so
unlike unlocking results it does not ask twice.

There is no course length to set — that is a judgement made on the water from the
breeze, and the app's business is how long the race is meant to take.

If the series has `limitBySunset` on, the panel shows sunset and how much daylight
that leaves, and computing the start times caps the target so the fleet is expected
home by sundown. If sunset falls before the earliest start, it refuses rather than
capping to nothing — move the start earlier, or turn the limit off.

**Compute start times** produces the stagger (wiki §4) — slowest boat on the
earliest start, everyone else behind by their handicap. It is stored, not
recomputed on the fly: once the fleet has been told when it starts, editing a
TCF must not silently move anybody's gun. Recomputing asks for confirmation.

**Start sheet ▸** opens the printable report. Its columns sort — click a heading
for sail number or name when somebody is asking about one boat, click again to
reverse, and a third time to return to start order, which is the order the guns
fire in and what prints by default:

```
Sail #   Boat             Offset   Start
A123     Slow Poke           +0    18:00
5678     Mid Fleet           +6    18:06
AUS9     Quick Silver       +13    18:13
```

The `Offset` column is the `+0 / +6 / +13` form because that is how start times
are entered in SailSys.

### 3. Capturing the race

The entrants table, with a column for each thing you need:

- **Came** — tick as boats show up. Clearing it clears their times too: a boat
  that never came cannot have a start or a finish.
- **Actual Start** / **Actual Finish** — type `HH:MM:SS`, or hit **NOW**.
  Clicking into an empty box fills in the likely minute and puts the caret in
  the seconds, so two keystrokes complete the time; for finishes the minute comes
  from the last finish recorded, because a pursuit fleet arrives bunched. **Up
  and down arrows** nudge whichever segment the caret is in — one second in the
  seconds, one minute in the minutes — which is how a mis-keyed capture is fixed
  without retyping it. A box you click into and leave without changing anything
  is cleared again, so an idle click never records a time. The **NOW** button in
  the header stamps every empty cell in the column at once.
- **Late** — how far off the gun the boat was. Negative means early.
- **Flags** — click the cell. Most flags derive themselves from the times
  (DNC for a boat that never came, DNF/DNS for one that came but did not finish,
  OCS for one that crossed early); the popover is for overriding that. An
  explicit RET suppresses the derived DNF.
- **Casual** — tick it for a boat that turned up but is not on the season roster.
  It races and is handicapped like anyone else, but it is *not* carried into next
  week's race; otherwise a boat nobody expects appears on a printed start sheet.
  **It asks before it changes**, in both directions — it is one tick in a table of
  tick boxes that are all harmless, and it decides who is on next week's sheet.
- **Duty boat** — the selector above the table. Gets AVG and is scored on
  average points; its own times are ignored.

Sort by clicking a header (shift-click to add a second key), or drag rows into
whatever order you want to watch them in. **Empty cells always sort last**, in both
directions: a boat with no Late is not the earliest away when the column is reversed,
it simply has not started.

The tick boxes under the heading shrink the table as the race resolves: **Hide
didn't come**, **Hide finished**, **Hide details** and **Hide NOW** (the last two
on by default). *Details* is design, corrected finish and scored elapsed — the
columns that are reference rather than capture; *NOW* is the buttons and their log,
which only matter while boats are actually crossing. They are remembered for as
long as the browser tab is open, so printing a start sheet and coming back does not
reset them.

The columns run: sail number, boat, design, casual, spin, TCF, allocated start,
came, then each **NOW button immediately before the box it fills** — start, late,
then finish — and finally corrected finish, scored finish, scored elapsed, flags,
place and adjustment. **Spin** appears only in a mixed series, since in any other
kind every boat gives the same answer. It is display only: the Jinx handicap does
not separate spinnaker from non-spinnaker boats, the TCF absorbs it.

A dash there means **nobody has said**, and that is a normal state rather than a gap
to fill. A design marked `noSpinnaker` gives NS, because a cat rig genuinely cannot
fly one; the absence of that mark is not the opposite fact, so it gives nothing. The
value arrives from the roster, from the series policy where the series is one-way,
or from the variant in a `handicaps-*.json` import.

### The NOW log

Every NOW click is also written to a list under the table — the time, and what it
was captured for. It is a scratchpad for the night: it lives in the browser tab
and never reaches the store.

It exists for the mistake that actually happens, which is stamping the right time
against the wrong boat. **Drag an entry onto any time box** and that box takes the
time. Whatever the box held is pushed back into the log rather than lost, labelled
with where it came from, so it can be dragged onto the boat it really belonged to.

**Clear** empties the log after confirming. The boats' own captured times are not
touched — only the list.

The log is hidden along with the NOW buttons by **Hide NOW**, and on a locked race,
where there is nothing left to capture.

Anything typed is mirrored into the browser tab's storage as you go, so a stray
reload does not cost the finish times — the page says so when it restores them.
**Save** commits to disk.

### 4. Results

**Finish sheet ▸** opens the printable report:

```
Pl   Sail#    Boat             Finish      Corrected   Flags
 1   AUS9     Quick Silver     19:44:20    19:44:20
 2   5678     Mid Fleet        19:45:02    19:45:02
 3   A123     Slow Poke        19:46:10    19:46:15    OCS
 —   MYC12    Meridian                                 DNF
```

`Corrected` is the finish with any head start from crossing early given back —
**and nothing else**. The 5-minute OCS penalty is not in that number; it is
implied by the flag beside it and applied when the results are entered. See
wiki §5.1 — this is deliberate and is not the same as the internal *scored*
finish that decides the places.

Non-finishers are listed below the placed boats so the transcriber sees every
entrant.

### 5. Handicaps

**Process handicaps** runs the algorithm, saves the adjustments, and seeds the
*next* race's entrants at their new TCFs — one step. Any unsaved times are
written first, so the stored handicaps were computed from the times on disk.
**Finish sheet ▸** sits beside it.

Every action reports into the **one notice box at the top of the page** — what was
computed, what was saved, what went wrong. Those notices describe something that has
just happened, so they are allowed to disappear on reload; what replaces them is the
race's derived status, which is always true.

From that moment the race is **locked**: times and TCFs stop being editable,
because changing them would make the saved adjustments — and the next race's
handicaps — a lie. The Adjustment column shows each boat's signed time change,
with the new TCF in the tooltip.

**Unlock results** discards the saved adjustments so they can be redone. The next
race keeps the handicaps it was already given until you process again; nothing
is rewritten behind your back.

There are two locks and they are not the same. *Starts* close when the stagger is
published and guard the inputs that produced it. *Results* lock when the handicaps
are processed and guard the whole race.

---

## Race lifecycle

There is no status field. The state is derived:

| State | Means |
|---|---|
| scheduled | no times captured yet |
| results captured | times saved, handicaps not processed |
| processed | adjustments saved — locked |
| abandoned | flagged on the race |

Unlocking is deleting the adjustments. This is deliberate: a stored status is a
second source of truth for something the data already answers, and the version
of this field in the SailSys era was sticky and lied.

---

## Errors

Anything that fails says so in place, in a banner, with the server's own
message. Two worth knowing:

- **"race is locked"** (409) — process finished; unlock to edit.
- **Unreadable data files** — shown in the nav bar and on the home page. The
  file was skipped, not lost: fix the JSON by hand, or recover it from
  `data/store/journal/`.
