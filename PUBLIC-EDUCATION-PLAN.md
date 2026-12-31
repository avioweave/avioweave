# Public-education study aid (working codename, unconfirmed)

Scopes Lewis's 2027-01-01 request: a study/test-prep aid covering what K-12, GED and Virginia
homeschool assessments actually expect — **explicitly a study aid, never a substitute for real
school, a real diploma, or the legally required assessment itself**, same disclaimer pattern as
boating-school's "this is a study aid, not a substitute for a NASBLA-approved course." No
attendance tracking anywhere — only knowledge, measured and shown as growth over time.

## Corrected facts (fact-checked live, not memory)

- **Virginia never adopted Common Core.** It has its own Standards of Learning (SOL), published
  per grade/subject by the VA Department of Education.
- **Homeschoolers are explicitly exempt from SOL testing** (Code of Virginia § 22.1-254.1) —
  teaching to the SOLs is a *public-school* thing. What a VA homeschool parent must submit
  annually (by Aug 1) is ONE of: (a) a composite score at or above the 4th stanine on a
  nationally-normed standardized achievement test (or an equivalent ACT/SAT/PSAT score), covering
  core subjects — reading/language arts and math — or (b) a qualified evaluator's letter. This is
  a much narrower, cleaner target than cloning the full SOL curriculum.
- **Blue Ridge Technical Center is real and local**: part of Warren County Public Schools,
  grades 9-12, Front Royal. Programs: automotive, welding, biomedical science (PLTW), culinary,
  nursing/health science, electricity, carpentry, engineering, business/tech, criminal justice,
  cybersecurity. A Trades Academy partnership with Laurel Ridge Community College layers in
  HVAC/electrical dual-enrollment credit.
- **GED Testing Service's actual 4 subjects**: Reasoning Through Language Arts, Mathematical
  Reasoning, Science, Social Studies.

## Structure

### 1. Core academic subjects, by VA SOL grade band
Reading/Language Arts, Mathematics, Science, History & Social Science — sourced live from the VA
DOE's actual published SOL-by-grade documents, grouped elementary (K-5) / middle (6-8) / high
(9-12). Content teaches *what's expected to be known*, framed as study/review, never claiming to
replace classroom instruction or issue any credential.

### 2. The cross-grade "test-out ladder" (the fun hook)
One ladder per subject spanning K through 12 in rising difficulty. Anyone — adult or student —
starts wherever they want and the ladder finds exactly where they place, the "are you smarter
than a 5th grader" experience but with real placement instead of a binary pass/fail. Built on
top of #1's same item banks, just presented as a continuous climb rather than separate grade
silos.

### 3. GED-prep track
The 4 real GED subjects, adult-facing tone, drawn from item banks already built for #1 where
content overlaps (a GED Mathematical Reasoning item and a high-school-SOL Algebra item often
teach the exact same skill) — reuse, don't duplicate.

### 4. VA homeschool annual-assessment practice track
Reading/language-arts + math only, styled after a nationally-normed achievement test's actual
format and difficulty curve (not SOL content) — explicitly labeled as practice for the
stanine-score requirement, not the test itself, and not a substitute for the real one a parent
must file.

### 5. Blue Ridge Technical Center / CTE pathways
No new trade content duplicated here — cross-link each CTE pathway to the AvioWeave repo that
already covers it or will (automotive → `driving-school`, welding/engineering → `heavy-equipment`/
`materials`, health science/EMT angle → `emergency-services-school`, culinary → none yet, flag as
a gap). This repo's job is just the academic-credit side (the "principles of X" classroom
content), not reinventing trade-skill repos that already exist.

### 6. The real engineering gap: age-appropriate pedagogy is NOT just different content
Every existing AvioWeave course (ground-school, boating-school, driving-school) uses one teaching
style: intro card, then a multiple-choice/typed drill, same pacing and tone for every learner.
That's fine for adult test-prep but wrong for, say, a 2nd grader learning to read — phonics needs
different pacing, more repetition, audio-first delivery, concrete/visual framing, and gentler
failure feedback than an adult GED learner needs. **This means the shared drill engine itself
needs a new "age mode" concept** (teaching style + pacing + feedback tone, selectable per
learner, not just a difficulty slider) — a genuine new capability for the shared engine, not
something any existing course already has. Scoped as its own follow-up once the content side
proves out; flagging it now rather than silently building content that an adult-tuned engine
can't actually teach well to a 7-year-old.

### 7. Transcript, not attendance
A per-subject growth-over-time report (what was mastered, when, how confidently) — no attendance,
no bell schedule, no truancy concept anywhere in this repo. Matches Lewis's explicit instruction.

## First proof slice (what gets built now)

**Math**, because it ladders cleanly across grade bands without much state-specific variation:
- A real K-5/6-8/9-12 Math item bank sourced live from VA DOE's published SOL math standards.
- The cross-grade test-out ladder wired on top of it.
- One GED Mathematical Reasoning course reusing the high-school-tier items plus GED-specific item
  types, sourced live from GED Testing Service's own published test-content outline.
- Every course/page footer states plainly: *study aid only — not a substitute for school,
  a diploma, the GED exam itself, or Virginia's required homeschool annual assessment.*

Not built yet, queued after Math proves the pattern: Reading/Language Arts (needed first for the
VA homeschool stanine-score track since that's core-subjects-only), Science, History & Social
Science, the full GED 4-subject set, and the age-mode engine work from #6.

## Additions (2027-01-01): electives, sports, local private/military/Catholic schools

Fact-checked live against each school's own published source, not memory.

### 8. Electives
WCPS actually publishes a Program of Studies (wcpsva.org/programofstudies). Real elective
categories found there: Business (Accounting, Entrepreneurship, Fashion Merchandising),
Fine Arts, Engineering Foundations (Electronics, Energy/Power, Structural, Architecture),
Journalism, Sociology, Public Speaking, Yearbook, Choir. No course named exactly "Typing" in
what's published, but keyboarding/typing fits naturally under Business/Tech and is cheap to
build as a plug-and-play proof elective — genuinely reusable outside this school too (anyone
practicing touch-typing, not just students). First elective to build: **Typing**.

### 8b. Radio / ham radio (new, 2027-01-01)
Real local grounding, all confirmed live against FCC public records (not `avioweave/airwaves`,
which is in-sim music/DJ playback — this is licensing/engineering study content, a different
repo: proposed `avioweave/radio-school`):

- **Front Royal's actual broadcast stations**, good worked examples for a "how broadcast
  licensing works" module: WZRV 95.3 FM and WFTR 1450 AM (both commercial, Royal Broadcasting
  Inc.), WXDM 90.3 FM (noncommercial educational, licensed to Christendom Educational
  Corporation — Christendom College's own station), plus two low-power FM translators relaying
  other stations rather than originating programming: W221EQ 92.1 FM (class D, Winchester Radio
  Broadcasters LLC) and W255CK 98.9 FM (class D noncommercial, 10W max, Positive Alternative
  Radio Inc.). Real, good material for teaching commercial vs. noncommercial-educational class,
  full-power vs. translator, and studio-vs-transmitter-site distinctions.
- **Amateur (ham) radio licensing** — the FCC's 3 real license classes (Technician, General,
  Amateur Extra) and the NCVEC-coordinated question pools behind each written exam are
  genuinely public domain and republished everywhere (ARRL, ham study sites) — ideal
  study-aid-only content, same framing as GED/SOL. First course to build: **Technician class**
  exam prep (the entry-level written test), sourced live from the current NCVEC pool, not
  memory.
- **Note on sourcing, not publishing, private individuals**: Lewis mentioned a specific
  neighbor's amateur radio tower/license as local color. That is a real person's private
  property/identity, not something to name or locate in any published repo content — the city-
  data.com aggregator page he linked lists real FCC registrants by name/address, which is public
  record, but republishing a specific neighbor's home address in a GitHub repo is a different
  and unnecessary privacy exposure. This repo should talk about the *types* of real stations and
  license classes present in Warren County, never doxx a specific private resident.

### 9. Sports rules/plays
A "how to play X" module — rules, positions, common plays — for real sports, starting with
football since Warren County has real football fields already being modeled elsewhere in the
AvioWeave family (parks/surfaces/carnival-grounds work). Scope as its own small course set,
cross-linking to those spatial repos for the eventual 3D walkthrough rather than duplicating
field geometry here. Content is public rules-of-the-game knowledge, no licensing/IP concerns
(league rules themselves aren't copyrightable, team branding/logos would be and are out of
scope).

### 10. Randolph-Macon Academy (real, Front Royal boarding school)
R-MA's own published Aviation Pathway is: Exploring Aviation (careers/survey course) →
Ground School (explicitly preps for the FAA Private Pilot written/Airman Knowledge Test) →
Drone Applications I (preps for the FAA Part 107 Commercial Drone Pilot Certificate; R-MA
states it covers ~45% of their own Ground School requirement). This overlaps heavily with
`avioweave/ground-school`, which already exists — treat R-MA's pathway as a cross-link/
validation reference for ground-school's content, not a separate course set.

**Open discrepancy, not resolved, flagging rather than guessing**: Wikipedia states R-MA
dropped its Air Force JROTC program as of 2023. R-MA's own current site content still
describes an active AFJROTC curriculum in detail (aerospace science, rocketry, navigation,
leadership/drill). If a military-pathway elective (aerospace science, leadership/drill
fundamentals, physical fitness standards) gets built, it needs a fresh check of R-MA's current
site at build time to confirm the program is still live before citing it as current.

### 11. Chelsea Academy / Seton Home Study School / Christendom College (Catholic classical track)
All three are real, local (Front Royal), and share a recognizable pattern: a classical Catholic
liberal-arts curriculum built on Latin/French, "Great Books," 4 years of Theology/Religion as a
core requirement (not an elective), and (at Christendom) majors in History, Theology,
Philosophy, Political Science & Economics, Classics, English, and Mathematics under an
explicitly Catholic-worldview core curriculum.

Proposed as an **optional elective/pathway track** inside this repo, not a replacement for the
core SOL subjects: Latin I/II, a "Great Books" literature track, Civics, and — carefully — a
**Theology/Religion course that explicitly teaches Catholic doctrine AS Catholic doctrine**,
labeled plainly by tradition and sourced from the Church's own catechism/official teaching
documents, never presented as a universal or sim-endorsed truth claim. Framing matches #12
below.

### 12. Church Sunday-school perspectives (sensitive — scoped, not yet built)
Lewis's own framing: he and his sister "wish we could sit in and learn from their perspective" —
this is explicitly about exposure to how different traditions teach their own kids, not about
the sim asserting any one tradition's claims as fact. Asked Lewis directly how to frame this;
the clarification card timed out, so defaulting to the one approach that avoids the two failure
modes (platforming one tradition as default-true, or flattening real differences into mush):

**Default (reversible, not yet built): strictly comparative/descriptive.** Each tradition's own
Sunday-school-level teaching, clearly labeled by denomination/tradition, sourced from that
tradition's own official materials (catechism, confession of faith, etc.), presented side by
side rather than blended, and never narrated in the sim's own voice as if it were the objectively
correct account. No actual content has been written yet — this section is scope only, pending
Lewis's confirmation of the framing before any real build starts.

