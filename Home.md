**Sail-Jinx** is a companion application to [SailSys](sailsys.com.au) that provides
an alternate race-processing UI. It has two layers:

- A **general SailSys companion** for the race officer: lists every series at
  the club, every race in a series, and offers a results-capture page
  (came / actual-start / finish / flags, drag-to-reorder, NOW-button live
  timing, hide-DNC filter, duty-boat selection, SailSys results
  publish/process workflow). Works for any race type and any handicap
  definition; what's editable adapts to the user's permissions and the
  series / race type.
- The **[Jinx Handicap System](Jinx-Handicaps)** for the MYC Twilight pursuit
  series. When a race belongs to a series scored against the configured
  handicap definition (MYC TCF at MYC), the page also offers TCF editing and
  a Process Handicaps step that back-calculates next-race TCFs.

The primary use case is the **MYC Twilight Series** at [Manly Yacht Club](myc.org.au),
Sydney. Whilst SailSys valiantly tries to apply a fair PHS-style handicapping
algorithm to this fleet, the sailors have demanded a return to a more punitive
system that applies fixed penalties to the place getters.

Rather than poison the common handicap pool with punitive PHS settings, this
system takes those handicaps out and handles them separately.

The race page also adapts to the race type. Pursuit races (raceType=0) get
per-entrant staggered start times; non-pursuit races (fleet starts) get one
gun time per division in a dedicated panel above the entrants table.

**Why "Sail-Jinx"?**
A jinx is bad luck visited upon the undeserving by forces beyond their control —
which is, almost universally, how sailors describe their handicap.
