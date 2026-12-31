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
