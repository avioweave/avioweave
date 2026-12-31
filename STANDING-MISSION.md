# Standing Mission — Build-out, SEO, and npm Publish Readiness

Operational doc for Patchwork's agents working across the `avioweave` org. Not a vision
doc (see `ROADMAP.md` for that) — this is the recurring checklist every agent touching a
repo in this family should follow until it's all done, then keep polishing.

Last full repo audit: **2026-12-31** (83 repos). Re-run the audit whenever this doc is
stale — don't trust these numbers past a week or two without a fresh check.

## The loop, per repo

1. **Does it have a real demo?** `docs/index.html` with actual src/ content wired in, not
   a stub. If not, that's priority #1 for that repo.
2. **Is the library itself fleshed out?** Catalog data, real geometry/behavior (not boxes),
   tests, a README that actually describes what ships.
3. **Iterate on realism and performance** once a repo has a working demo — this never
   fully stops. Compare against real-world references; watch triangle budgets, LOD tiers,
   and bundle size.
4. **SEO on the demo page**: real per-page `<title>`/meta description, Open Graph + Twitter
   Card tags, a real social-preview image (not a placeholder), a README that reads like a
   library a developer would want to find and use, JSON-LD where it fits. The audience
   here is explicitly "a developer searching for a library like this," not just Lewis.
5. **npm / GitHub Packages publish readiness**: `package.json` with `name` = exactly
   `@avioweave/<repo>` (not `@lewismoten/avioweave-*` — see "Known npm-scope fixes needed"
   below), a real `version` (not `0.0.0` at publish time), `license`, `repository` and
   `homepage` fields, and a `files`/`exports` field so only built library code ships, not
   docs/demo/test cruft. **Getting a repo publish-ready does NOT mean actually publishing
   it** — a real npm/GitHub Packages publish needs Lewis's explicit go-ahead first (it's
   irreversible: name squatting, and an npm version can't be unpublished after 24h). The
   agent's job is readiness; the actual publish batch is Lewis's call.

## Consolidation and outside-reuse watch

When the same logic shows up duplicated across 2+ repos (geometry helpers, placement math,
material presets, procedural noise, etc.), split it into its own shared repo — `foundation`,
`rigging`, `growth`, and `bounded-cache` are existing examples of this pattern, not the only
ones that should exist. Also watch for anything generic enough that people **outside** the
AvioWeave/flight-sim family would want it on its own (a generic procedural-geometry helper,
Ground School's generic training-pack drill engine) — those deserve their own clearly-scoped,
well-documented repo, independent of the sim.

## 2026-12-31 audit snapshot (83 repos)

Real actionable **stub libraries** (no `src/`, no demo, not Mac-claimed, not a meta/tracker/
hub repo) as of this date: `wardrobe`, `emergency-services`, `weather`, `skein`, `sound-forge`,
`wildlife`, `terrain`, `typeface`, `heavy-equipment`, `road-work`, `signs`, `warp`,
`religious-institutions`. (`menagerie` is also a stub but its name is an unconfirmed working
codename — don't invest heavily until Lewis confirms it.)

Known **npm-scope fixes needed** (currently `@lewismoten/avioweave-*`, should be
`@avioweave/<name>`): `buildings`, `gamepad`, `automobiles`, `water`, `interiors`,
`cemeteries`.

Repos with `src/` but **no `package.json` at all** (publish blockers): `watercraft`,
`parks`, `instrument-panel`.

**57 of 83 repos have no social-preview image** — the single biggest SEO gap across the
org as of this date.

Raw CSV from the audit script: `~/.hermes/cache/scratch/avioweave-audit/audit.csv` on
Kaylee (regenerate with the same approach — walk every repo, check for `src/`,
`docs/index.html`, `package.json`, a `test`/`tests` dir, and `docs/social-preview*`).

## Working rules (apply to everything above)

- **No PRs** — push straight to `main` per the `avioweave-org-workflow` skill.
- **Check `patchwork-coms --json claims` before touching anything** — skip repos the Mac
  currently holds (historically `watercraft`, `apiaries`, `wineries`, `boulders`).
- **Verify independently** — fresh clone, real test run, a real screenshot for anything
  visual. Never trust a subagent's self-report alone.
- **Report real numbers**, not vibes — track "`X`/83 repos have a real demo" and
  "`Y`/83 are publish-ready" over time so progress is visible.
