# Race Officer workflow

How sail-jinx is used, screen by screen. Hover over a label, button or column heading
in the app for a one-line explanation; this page covers what those do not.

---

## Who can do what

With sign-in off (the default), whoever is at the keyboard can do everything. With it
on, **anyone** can read the series, the races and their results; **anyone signed in**
can also see the boat register; a **race officer** — a club account, or someone named
as one — can run a race night: times, start sheet, processing, unlocking, TCF edits,
abandoning; an **admin** can also manage series, races, handicap settings, the fleet
register, and which boats are in a race. Controls you cannot use are hidden.

---

## Once a season

### Boats — the fleet register

`/boats.html`. Sail number, name, design and notes. Add, edit, retire.

**Handicap, division and spinnaker are not here.** A boat has a TCF for each race it
sails, not one of its own; they are set on the race.

**Import fleet (JSON)** takes a sailing-pf handicap export (`handicaps-YYYY-MM-DD.json`)
and reads identity only — sail number, name, and the design carried in the export's boat
id. **Preview** shows which rows are already registered by id; the real import also
matches by name and through `aliases.yaml`, and reports each row as added, already
registered, design added, matched under another name, or **needs a decision** (two
different designs claim the same sail number and name). Importing twice is safe.

**Designs** are never entered directly; one exists because somebody typed it or an
import carried it. A boat with no design shows a dash — normal, not a gap. The design is
part of the boat's id, so it is fixed once set; corrections go in
`data/config/design.yaml`.

**Retiring** a boat hides it rather than deleting it, because past races still name it.

### Series

`/series.html`. **New series**, then per row:

- **Edit** — name, spinnaker policy, race format, handicap. Renaming is safe: the id is
  minted once and kept, so races and settings stay attached.
- **Handicap settings** — this series' penalties and weights, overriding the club
  defaults in `config.yaml`. See [the algorithm](Jinx-Handicaps) §3.3.
- **Archive** hides a finished series; **Delete** removes it and every race in it, and
  cannot be undone.

### Races

`/races.html?seriesId=…`. Add the dates — one race, or *every 7 days for 10 races*.
Each race takes its earliest start and expected duration from the series settings.

---

## Race night

Everything below is one page: `/race.html?raceId=…`.

### 1. Entrants

**Race 1**: enter the fleet with the Add a boat fields, or **Import entrants (JSON)**
from a sailing-pf export, which brings each boat's handicap as its TCF.

**Every later race fills itself**: the first time an admin opens it, the season's boats
from the previous race are added at their new TCFs. Boats already in the race are left
alone.

**A boat that turns up unexpectedly** goes in through the three Add a boat fields —
sail number, name, design. Each suggests from the register, narrowed by the others, and
picking one fills the rest. Boats already in the race are not suggested.

| Button | Use when | Effect |
|---|---|---|
| **Add from register** | the register knows the boat | entered on the TCF its last race in this series left it, or 1.0000 if it has not raced in it |
| **Add & register** | a new boat that will probably be back | registered *and* entered on TCF 1.0000 (or its last TCF, if the register already knew it) |
| **One-off only** | a visitor passing through | entered for this race only — no register entry, no handicap carried forward |

Edit the TCF in the table, then **Save**.

The **casual** tick box says which kind of entry the first two make. A casual is
handicapped but cannot move the series boats' handicaps, and is not carried into the
next race. It defaults to unticked in race 1, where the season's fleet is being built,
and ticked after that.

**Allow remove & casuals** reveals a ✕ per row and makes the Casual column editable. It
is for a boat **entered by mistake**. A boat that did not come stays in with Came
unticked — that is what scores it DNC.

### 2. Start times

Check the **earliest start** (the slowest boat's gun) and the **expected race duration**
(`H:MM`, or plain minutes), then **Compute start times**. Unsaved edits are saved first.
Every gun is rounded to the nearest minute.

Publishing the start times **locks** the TCFs, the entry list and the two boxes, because
each would move a gun the fleet has been told. **Unlock starts** reopens them; the
published sheet stands until you compute again.

If the series caps the duration at sunset, the page shows sunset and how much daylight
there is, and computing shortens the duration to fit — or refuses, if sunset is before
the earliest start.

**Start sheet ▸** opens the printable sheet: Sail #, Boat, Offset, Start, then blank
Came / Actual Start / Actual Finish / Notes columns to write in on the water. It prints
in start order; click a heading to sort, a third click to go back. The `+0 / +6 / +13`
offset is the form SailSys takes.

### 3. Capturing the race

- **Came** — tick as boats come out. Unticking clears the boat's times.
- **Actual Start / Actual Finish** — type `HH:MM:SS`, or press **NOW**. An empty box
  pre-fills the likely minute and puts the caret in the seconds; **Enter** or **Tab**
  moves down the column; **↑/↓** nudge the segment under the caret. A box left
  unchanged is cleared again, so an idle click never records a time.
- **Flags** — most follow from the times. Click the cell to override one; hover a flag
  for what it does to the handicap. **RET vs DNF matters**: DNF (still racing at the
  end) eases the handicap; RET (stopped for its own reasons) freezes it.
- **Duty boat** — the selector above the table. Scored AVG, times ignored.

Sort by clicking a heading (shift-click adds a second key), or drag rows into your own
order. The filters — **Hide DNC**, **Hide finished**, **Hide details**, **Hide NOW** — and
the order are remembered per race for as long as the tab is open. **Hide NOW** starts
ticked unless the race is today.

**The NOW log.** The **NOW** button in a column heading just logs the time. Every NOW
press appears in the list under the table; drag an entry onto a time box to set it.
A time it replaces goes back into the log. The log lives in this browser tab only.

Anything typed is kept in the tab as you go, so a stray reload loses nothing; **Save**
writes it to the server.

### 4. Processing

**Process Results** saves any edits, computes every boat's handicap change, carries the
new TCFs into the next race, and **locks** the race. The **Adjustment** column shows
each boat's change in minutes — hover for the penalty, the giveback and the new TCF.

**Unlock results** discards the saved changes so the race can be corrected and
processed again. The next race keeps the TCFs it was given until you do.

**Abandon Race** flags every boat ABN and processes, so nobody's handicap changes. The
captured times are kept, and **Unlock results** puts the race back.

### 5. The finish sheet

**Finish sheet ▸**, once the race is processed:

| Column | |
|---|---|
| **Place · Corrected Finish · Flags · Sail # · Boat** | what gets typed into SailSys |
| Adjustment | the handicap change, in minutes |
| Late · Start Place | how far off the gun, and the starts ranked (early and untimed boats unranked) |
| Scored Elapsed · Elapsed Place | time from the gun including any OCS penalty, ranked |

**Corrected Finish** has any early head start given back and **nothing else** — the
5-minute OCS penalty is implied by the flag and applied when the results are entered.
Non-finishers are listed below the placed boats. The columns sort like the start sheet's.

---

## Race states

Shown on the Races page, and derived from the data rather than stored:

| State | Means |
|---|---|
| scheduled | nothing recorded yet |
| start times set | the start sheet is published |
| results captured | times recorded, not yet processed |
| processed | handicaps saved — locked |
| abandoned | called off |

---

## Errors

Anything that fails says so in the notice above the table, with the server's message.
Two worth knowing:

- **"race is locked"** — the results are processed; unlock them to edit.
- **Unreadable data files** — flagged in the nav bar and on the home page. The file was
  skipped, not lost: fix the JSON by hand, or recover it from `data/store/journal/`.
