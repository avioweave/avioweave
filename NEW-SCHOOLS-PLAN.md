# New "school" family — driving-school, emergency-services-school, transit-school

Addendum to `STANDING-MISSION.md`, scoping Lewis's 2026-12-31 request for a broader family of
training "schools" alongside Ground School and Boating School, each built on the same generic
drill-engine pattern (see `avioweave/boating-school`'s README for how a second subject proved
the engine generalizes). **Names below are working codenames, not yet confirmed by Lewis** —
his clarifying question card timed out unanswered, so these are my working defaults per
`project-naming` skill's fast-path (namespace-qualified under `avioweave/`, lighter vetting,
labeled unconfirmed everywhere). Easy to rename before anything ships publicly.

**Structural decisions made by default (Lewis didn't answer in time, these are reversible):**
- Emergency vehicle ops (ambulance, fire engine incl. tiller/rear-steer) → **own repo/school**,
  `emergency-services-school`, not folded into driving-school or the `emergency-services`
  vehicle-model repo.
- Bicycles/mopeds/e-bikes (no license, but real rules-of-the-road content) → **a course track
  inside `driving-school`**, not its own repo.
- Heavy equipment (forklifts, excavators, asphalt scrapers, etc.) → **no new repo**; add a
  course/sim layer to the *existing* `avioweave/heavy-equipment` model library once it has real
  content (currently being built out from stub, see STANDING-MISSION.md).

## avioweave/driving-school (working codename)

Covers US driver licensing end to end, modeled on Virginia DMV + FMCSA as the home-state/
federal baseline (Lewis is VA-based) — **every course must fact-check live against the actual
Virginia DMV driver's manual and 49 CFR Parts 383/390-397 (FMCSA), not memory**, same discipline
as Ground School's FAA sourcing, and should note where other states differ rather than
presenting VA rules as universal.

Planned courses (curriculum groups):
1. **Noncommercial license ladder** — learner's permit (supervised driving, restrictions),
   provisional/intermediate license (passenger/curfew restrictions), standard (full) license.
   **Correction (found during the 2026-12-31 build, fact-checked live against Code of Virginia
   Title 46.2 Ch. 3 and VA DMV):** Virginia has no "hardship/farm license" class as originally
   assumed here — the real mechanism is a court-ordered *restricted license*, issued only after
   a suspension/revocation, not a separate rung on the normal ladder. The shipped course teaches
   the real restricted-license mechanism instead of the fictional hardship/farm license; this
   plan doc is corrected to match. Other states may have genuine farm/hardship provisions — note
   per-state variation rather than assuming VA's rule is universal.
2. **Commercial Driver's License (CDL) basics** — Class A (combination >26,001 lb towing
   >10,000 lb), Class B (single vehicle >26,001 lb), Class C (placarded hazmat or 16+ passenger,
   under the A/B weight threshold). Knowledge + skills test structure.
3. **CDL endorsements** — H (hazardous materials, requires TSA background check), N (tank
   vehicles), P (passenger), S (school bus, P+S combined), T (double/triple trailers), X (H+N
   combined). What each actually certifies and why it exists.
4. **Motorcycle (Class M)** — separate skills test, permit restrictions, lane positioning,
   countersteering basics — content-only (no claim this app satisfies a state's required
   training course).
5. **Chauffeur / livery / for-hire** — state-specific added requirements for taxi/limo/
   rideshare-for-hire where applicable (varies a lot by state — flag this clearly rather than
   asserting one national rule).
6. **Non-commercial Class A/B and trailer towing** — the line between "still noncommercial" and
   "now you need a CDL," gross combination weight rating (GCWR) math, trailer brakes/lighting
   basics.
7. **International Driving Permit (IDP)** — what it is (a translation document, not a separate
   license), who issues it in the US (AAA/AATA), when it's actually required abroad.
8. **Traffic stops & roadside interactions — public-safety awareness** *(sensitive — see below)*.
9. **Bicycles, mopeds & e-bikes** — no license required, but real content: where you may ride
   (bike lanes vs. the road vs. sidewalk, state by state), lights/reflectors required at night,
   moped/e-bike class definitions by motor size and speed (this is exactly where states vary
   most — a 750W/20mph Class 1-3 e-bike taxonomy is federal CPSC language, but state vehicle
   codes diverge on where each class may ride), helmet laws, hand signals, right-of-way.

**Course 8 (traffic stops) — handle carefully, public information only:** Lewis explicitly asked
to stay inside legal gray areas. Scope this course as a **civilian-facing "what to expect and
how to stay safe" explainer** sourced from genuinely public material only — state DMV driver's
manuals already contain an official "if you're pulled over" section (signal, pull right, stay in
the vehicle, hands visible, have license/registration ready), and NHTSA/IACP publish public
driver-facing guidance on this. **Do not build this from a police-training/tactics angle** (no
content framed as "how officers decide to initiate a stop," "how to spot violations like an
officer," or anything that reads as law-enforcement procedure rather than the driver's own
experience) — that is the gray area Lewis flagged, and the honest public-safety angle (a driver
understanding their own rights and the expected procedure) covers the same practical need without
it. Fact-check against each state's own published driver's manual "traffic stop" section plus
NHTSA.gov, not assumption.

## avioweave/emergency-services-school (working codename)

Own repo, separate training app from the `avioweave/emergency-services` vehicle-model library
(that repo supplies the 3D models this school's eventual sim tie-in would drive).
1. **Ambulance operations** — emergency vehicle driving privileges and their legal limits (most
   states: due regard for safety still required even with lights/siren — this is NOT a license
   to ignore traffic law), backing up safely with a spotter, intersection procedure with lights/
   siren, patient-compartment awareness while driving.
2. **Fire apparatus driving** — standard engine/pumper driving from the front cab; **tiller
   trucks specifically** (Lewis flagged this himself in an earlier session: the rear tiller
   operator steers the back axle independently, requiring coordination with the front driver
   around turns) — cover both seats as a real, distinct two-person skill, not a simplified
   single-driver model.
Fact-check against each department/state's public EVOC (Emergency Vehicle Operations Course)
curriculum summaries and NFPA 1002 (public standard for fire apparatus driver/operator
qualifications) — these are publicly published training standards, not internal tactics.

## avioweave/transit-school (working codename)

Operators and yard/dispatch basics for public transit modes, not personal-vehicle licensing.
1. **Rail (freight/commuter) operator basics** — signal aspects, braking distance physics at
   train mass/speed, yard switching basics, grade-crossing procedure (public FRA material).
2. **Subway/metro** — third-rail awareness, automatic train control vs. manual operation,
   platform/door procedures.
3. **Light rail / trams / trolleys** — mixed street-running vs. rail-only alignment differences.
4. **Monorail** — straddle-beam vs. suspended types, mostly automated — cover as a distinct
   mode since control is usually different from the above.
5. **Transit bus operation** — ADA kneel/ramp procedure, mirror checks, fare-box/door
   coordination, articulated-bus pivot awareness.
Fact-check against FRA, FTA and APTA public operator-training summaries.

## The eventual 3D-sim tie-in (roadmap note, not built yet)

Lewis's stated end goal for every school: walk up to the vehicle/machine in `avioweave/sim` (or
a standalone demo) and actually operate it — real dials/levers/pedals visible, driven by a real
USB controller (reusing the existing `gamepad`, `throttle-quadrant`, `instrument-panel` hardware
libraries this family already has) or keyboard fallback. This is the SAME pattern AvioWeave
already uses for flight — don't build a second, separate control-input stack; extend the
existing one to recognize car pedals/wheel, heavy-equipment joystick clusters, etc. Sequence:
get each school's written/home-study content solid and fact-checked first (same order Ground
School followed), then layer the 3D hands-on practice in afterward per vehicle type, starting
with whichever already has a built 3D model from its sibling library (e.g. `automobiles`,
`heavy-equipment`, `emergency-services`).

## Tracking

Filed as `avioweave/avioweave` roadmap items (see repo issues) rather than built all at once —
same bounded-batch discipline as Ground School's 38-course rollout. `driving-school` is the
first to get a real repo + first course, since it's the most clearly scoped and highest-value;
`emergency-services-school`, `transit-school`, and the `heavy-equipment` course layer queue
after it lands and is verified.
