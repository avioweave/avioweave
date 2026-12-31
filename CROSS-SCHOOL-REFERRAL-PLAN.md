# Cross-school course referral ("satisfied elsewhere")

Scopes Lewis's 2027-01-01 request: schools should be able to depend on coursework another
school already built, and send a learner there directly instead of rebuilding it — concrete
first case is `ground-school`'s existing FAA-written-test content vs. Randolph-Macon Academy's
real Aviation Pathway (Exploring Aviation → Ground School → Drone Applications), which teaches
the same material. Same need applies wherever any two schools' item banks genuinely overlap
(GED Math vs. SOL high-school Math, driving-school's traffic-safety content vs. a future
emergency-services course, etc.)

## Why this is cheap

All AvioWeave school demo sites are paths under one real origin, not separate domains:
`avioweave.github.io/ground-school/`, `avioweave.github.io/boating-school/`,
`avioweave.github.io/driving-school/`, etc. Browser storage (localStorage) is scoped to the
*origin*, not the path — so a value written by one school's site is already readable by every
other school's site on load, with zero backend, zero accounts, zero sync code. Confirmed live
(both return the shared `avioweave.github.io` origin).

## Design

1. **New small shared repo: `avioweave/credentials`** — not a backend, just a tiny protocol +
   JS helper, imported the same way `foundation`'s math primitives are. Exposes:
   - `recordCompletion(schoolRepo, courseId, { score, completedAt })` — writes one shared-origin
     localStorage record.
   - `getCompletion(schoolRepo, courseId)` — reads it back (used by ANY school, not just the one
     that wrote it).
   - A frozen storage-key namespace (`avioweave.schools.v1.<schoolRepo>.<courseId>`) so two
     unrelated courses never collide.
2. **Catalog schema addition**: a course entry may declare `satisfiedBy: [{ repo, courseId,
   label }]` — one or more equivalent courses elsewhere that cover the same material. When the
   shared engine renders that course card, it checks `getCompletion()` for every listed
   equivalent:
   - If satisfied elsewhere → show "Already covered via **Ground School → FAA Written Test
     Prep**" with a link out, no retake required.
   - If not yet satisfied anywhere → show both "Take it here" and "Take it at **Ground
     School** →" as equal options, since it's the same content either way.
3. **No duplication required at authoring time** — a school lists the equivalence once; it
   doesn't need to import or copy the other school's item bank.
4. **First real wiring**: `avioweave/ground-school`'s FAA-written-test course ↔ Randolph-Macon
   Academy's own documented pathway as the worked example in the README (R-MA is real, local,
   and literally teaches to the same FAA Airman Knowledge Test — good proof this isn't
   hypothetical). Also wire `public-school`'s planned GED Math course to reuse/cross-reference
   high-school-tier SOL Math items once both exist (SOL and GED skills overlap directly).

## Not in scope here
- No shared login/account system — this is anonymous, per-browser, same as today's per-site
  progress tracking already is (confirmed no login exists on any school site currently).
- No change to any existing course content — purely additive (`satisfiedBy` is optional).
