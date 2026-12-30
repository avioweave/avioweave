# Roadmap

Working codenames below are **unconfirmed** — flagged in each repo's README until Lewis
confirms. See the `project-naming` skill for the vetting process.

## 1. Wardrobe (working name) — character clothing & accessories
Builds on `avioweave/people`'s rig. Grew out of the Sector 9 / Amethyst body-painting work.
- Paint PBR material shapes over a baked-texture guide (color/roughness/metalness/normal as
  drawn regions, not just flat UV paint)
- Puffy garments (winter jackets) and attached mesh add-ons (pockets, shoes, high heels)
  that aren't just a texture layer
- Accessories: purses, glasses, etc. as attachable mesh objects
- Hair styles, dyes/highlights, beard and eyebrow varieties
- Export format: a JSON package (shape + material-region data + mesh add-on refs), versioned
- Open question: how much of this needs its own mesh tooling vs. reusing Warp (below)

## 2. Warp (working name, was "Loom" — renamed, too many same-field collisions)
Web-based mesh editor inspired by Second Life sculpted prims: many base shapes can share one
vertex/edge/face layout and UV map, so a texture or material painted once works across shapes
and across LOD levels. Not literally SL sculpt-map images — the shared-topology *concept*.
- A handful of base meshes (sphere-like, cylinder-like, etc.), each a different topology, all
  sharing one UV layout per family, with LOD variants that keep that same UV
  address stays meaningful at every zoom distance
- A second, simpler editing mode: grouped basic prims (box/cylinder/sphere/etc.) composed
  together, no shared-UV constraint — the "I don't need organic NURBS-style shapes" path
- Exports usable by Wardrobe, AvioWeave Hangar, People, and general scene building

## 3. Shuttle (name confirmed) — object scripting language
What LSL was to Second Life objects, but written so both client and server are free to
parse/compile/run it however they choose (interpret, compile to WASM, ignore — their call).
A script is a *declaration of intent* packaged with an asset, not code that runs directly.
- Permission manifest: a script declares which engine features it needs, each marked
  required or optional, so a host can run a script in degraded form instead of refusing it
- Resource limits: CPU/memory budgets per script; too many active scripts cause time
  dilation (slower script time, not a crash) client-side or server-side
- Messaging: object-to-object in the same sim, cross-sim, and HTTP — minimal, documented
  wire formats; client-side object-to-object messaging is newly in scope (SL never had it)
- Default posture: client-side only execution for static/self-hosted sims; a sim host opts
  in to server-side script processing, and can restrict to a feature subset
- Language choice undecided: evaluate a from-scratch minimal language vs. existing options
  (plain JS is the safe default; "Blood" and Rust were raised but licensing/ecosystem fit
  for a *declared-intent* script format — not directly executed code — needs real evaluation
  before picking one)

## 4. Skein (working name) — script IDE
Browser code editor for Shuttle scripts: syntax highlighting, local filesystem access, and
straightforward git save/commit — the thing Second Life never gave scripters (in-world only
editing, no local files, no unit tests, hard-to-trace compile errors).

## Signs (own repo: avioweave/signs)
Split out from Trace feedback once it was clear signage would cover roads, airports, railroads
and walking/trail paths — too broad for a single tracker issue. Lewis traces a spot in
avioweave/trace, exports GeoJSON, pastes it in; it becomes a dated observation file plus a
catalog entry there. Active intake issue: avioweave/signs#1. Material/lighting follow-ups:
avioweave/signs#2 (cracked/weathered paint base material) and #3 (retroreflective response to
low vs. high beam headlights).

## Weather (own repo: avioweave/weather)
Clouds by type/altitude (cumulus, stratus, valley/ridge fog), a map weather overlay, radio weather
broadcasts, and real flight effects (thermals, ridge lift/sink, gusts, density altitude) for
aircraft, gliders and paragliders. Needs real aerodynamics sourcing before release, not guesswork.

## Sounds (own repo: avioweave/sounds) + Sound Forge (own repo: avioweave/sound-forge)
Sounds is the aviation/sim sound-effects catalog (engines, warnings, cabin announcements, EMS/
helicopter, balloon flame, paraglider/window wind noise, jet door, repairs, magneto L/R/BOTH,
switch clicks, dial click-vs-smooth sweeps, radio-click landing lights) — running intake, same
pattern as Signs. Sound Forge is a companion sfxr/bfxr-style parametric generator for sounds that
are hard to license/record (clicks, detents, servo whines, tones), feeding Sounds' catalog format.

## Airwaves (own repo: avioweave/airwaves, working name)
In-sim music radio stations (first concepts: 80s, hold/lounge jazz, aerobics), separate from
Radio Chatter (air traffic voice). Needs real phrase-splitting and DJ-interrupt tooling, not just
a playlist — the music/station logic should be as visible and reusable as everything else here.
Needs licensed music content before anything real ships.

## Buildings (avioweave/buildings — private, not yet on GitHub)
Procedural three.js buildings already exist at `~/dev/avioweave-buildings` (Forgejo-private,
v0.1.0, 40 building types x 8 footprints x 4 LODs, full test suite). Not published to the public
AvioWeave org yet — per standing note, that needs Lewis's explicit go-ahead to publish, not an
oversight. Ask him if/when to publish.

## Water (own repo: avioweave/water)
Rivers, lakes and ponds: flow/currents, wake and reflection, depth tint, plus hydrology events —
seasonal flooding, winter ice cover, drought levels affecting visible water extent. Feeds Weather's
over-water lift work and Wildlife's fish habitat.

## Wildlife (own repo: avioweave/wildlife, working name) + Menagerie (own repo: avioweave/menagerie, working name)
Split by scale, not by domestic/exotic: Wildlife covers native small species (birds — including
airport-relevant flock behavior, fish, turtles, frogs, toads). Menagerie covers larger animals —
both Smithsonian Conservation Biology Institute-style exotics (Front Royal has a real SCBI site)
and rural/farm livestock (horses, cows, chickens, turkeys, goats). Open question: whether exotics
and livestock eventually split into two repos.

## MIDI Forge (own repo: avioweave/midi-forge, working name)
Seed-driven procedural instrumentals, ported from Kognabo's existing generator — **source not yet
located**, tracked as avioweave/avioweave#18. Once found: port as-is and verify seed-for-seed
output first, then extend to multiple genres (Lewis's own flagged gap) to feed Airwaves' stations.

## Charts (own repo: avioweave/charts, working name)
Framework-agnostic chart scale/tick/series/theme/transition/audio-spectrum helpers, ported
whole from Kognabo's `@kognabo/charts` (git.lewismoten.com) — the core library has zero
dependency on Kognabo's tile-world engine, 993 tests passing, clean build after the port.
Candidate consumers: Ground School (quiz/progress charts), Sound Forge (waveform/spectrum view
while designing effects — the `spectrum` module is built for exactly this), Astronomy (orbit/
eclipse timelines), Cockpit Designer (gauge-style widgets). No consumer wired up yet; this is a
library-only port pending a first real use. Tracked as avioweave/avioweave#20.

## UI Controls (own repo: avioweave/ui-controls, working name)
Browser-rendered game UI controls, ported whole from Kognabo's `@kognabo/lab-controls` (1.6.0):
action bars, radial menus, direction pads, HUD bars (health/XP/status), minimap, inventory grid,
dialogs, forms, i18n — 230+ exports across 16 subpaths. Distinct from avioweave/controls (which
reads *physical* USB hardware via WebHID/Gamepad API) — this is what gets drawn on screen.
2553 tests passing, clean typecheck, clean multi-entry build (one Node-26 `localStorage`
test-environment quirk worked around, documented in the repo's README, not a defect in the
ported code). No AvioWeave consumer wired up yet. Candidate first use: Sim's touch/keyboard
vehicle steering (`direction-pad`, `horizontal-swipe-control`) and a keybind-presentation widget
(`key-badge`) for onboarding. Tracked as avioweave/avioweave#23.

## Typeface (own repo: avioweave/typeface, working name)
Custom type family ported from Kognabo's `@kognabo/font`: original outlines (no third-party
glyph tracing, explicit provenance rule), OCR readability and ambiguous-glyph disambiguation
(I/l/1, O/0, S/5, B/8, rn/m) as hard design requirements, real OpenType features implemented in
the binary (GPOS kerning, GSUB ligatures/slashed-zero/fractions/contextual ordinals), `fsType=0`
unrestricted embedding matching its MIT license. **Not finished**: four design concepts exist
and Kognabo's own evaluation scorecard declared itself superseded (kognabo/font#135, #138) —
all four score differently on the old rubric but render near-identically, so concept-selection
is still open. A fuller 386-glyph `Kognabo-Regular.ttf` with real kerning/ligatures was found in
the port's test fixtures; whether it's the resolved answer to that open question isn't
established. Candidate use once resolved: cockpit HUD overlays, Ground School reading material,
Trace annotations, and typography across every repo's demo site. Tracked as avioweave/avioweave#24.

## bworlds/Kognabo survey (mining the predecessor engines)
A survey of bworlds (the original tile-based world game, ~80 packages, predecessor) and Kognabo
(bworlds' successor split into ~20 standalone repos on git.lewismoten.com, which in turn feeds
avioweave/sim) for content beyond the MIDI/music system (tracked separately at #18). Full
findings written to `~/.hermes/state/handoff/bworlds-kognabo-survey.md`. Summary: almost
everything in bworlds that *didn't* make the jump into a standalone Kognabo repo (the map-*
vehicle traversal packages, tile-sign, tile-water, watercraft-support, atlas, terrain-splat-
support, worldgen, runtime-weather, runtime-celestial*, tree-support, map-building, etc.) turned
out to be tightly coupled to bworlds' own 2D tile-grid/plugin-registry engine — not portable as
standalone repos without dragging that whole engine along. Charts, UI Controls and Typeface
(above) were the three clean exceptions, once the search widened to the rest of the live Kognabo
org per Lewis's own leads (each Kognabo library ships its own demo/game; the controls widgets
and the font project were specifically his tips, not found by package-name guessing alone).
Everything else was mined for ideas only (noted on the relevant existing repo's roadmap/issue —
see avioweave/weather, avioweave/astronomy, avioweave/materials, avioweave/trees, and the
terrain note at #19) or explicitly skipped as not reusable. Tracked as avioweave/avioweave#21
(epic).

## Apiaries (own repo: avioweave/apiaries, working name)
Hives, apiary layouts, and the processing/labeling side of honey production. Ties into Plants/
Trees' bloom timing and Wildlife's pollinators.

## Wineries (own repo: avioweave/wineries, working name)
Vineyard rows, trellising, seasonal vine states, and winery processing/labeling. Ties into
Weather's seasonal system and Surfaces' hillside terrain.

## Pets (own repo: avioweave/pets, working name)
Domesticated companion and working animals — cats and dogs by real breed, humane-society/shelter
context, K-9 units for law enforcement. Distinct from Wildlife (native small species) and
Menagerie (exotic/farm larger animals). K-9 content handled accurately and respectfully, not as
a toy.

## MIDI Player (own repo: avioweave/midi-player, working name)
Browser MIDI playback (distinct from MIDI Forge's generation). Grounded in Lewis's real prior work,
not guessed: Option A is the proven single-sample pitch-shift approach from his pre-bworlds
Athens-Acropolis soundtrack player (GM/GS/XG/game-heuristic profiles, manual Track Sound Mapper,
oscillator fallback). Option B is MOD-family playback (samples travel with the file, no licensing
question). Option C is a self-authored, zero-licensing-risk OPL2 FM-chip emulator + `.CMF` support
already shipping in GameMaker: Sandbox Edition, alongside its own piano-roll music editor and
`.VOC` sample editor. Tracked as avioweave/avioweave#22 (epic); which option(s) ship is still open.

## 5. Multiplayer / multi-sim protocol (tracked here, no repo yet)
Later phase, depends on Shuttle's messaging work landing first.
- Minimal state-sync protocol: separate "where is this avatar/vehicle" traffic from
  "instrument/dashboard detail for me only" traffic, so a second machine can bind a browser
  view to one side of a vehicle (e.g. a left-window view) while the main machine renders
  forward, without duplicating full-scene bandwidth
- Federation: multiple independently-hosted sims and asset servers, standard discovery and
  trust/permission signaling between them, no central authority required

## Boulders (own repo: avioweave/boulders, working name)
Procedurally-generated boulder meshes instanced across mountain slopes/elevation bands (randomized rotation/scale)
so mountains read as naturally rocky, grounded in the Gaea/World Machine/open-world-scatter precedent. Reuses
avioweave/trees' seeded-location + instancing pattern and avioweave/surfaces' plan/scatter split rather than
inventing a new one; explicitly does not duplicate surfaces' existing `scatterRocks()`. Rock-type PBR presets
(granite, limestone, shale, sandstone) live in avioweave/materials#2, not here. The road-cut exposed-strata
question Lewis raised is split: the rock-face surface itself is avioweave/surfaces#1, the cut-face geometry is
avioweave/sim#1.

## Garden (own repo: avioweave/garden, working name)
Cultivated ornamentals and food crops (roses, hostas, tulips, tomato/vegetable rows, cultivars) for three.js,
set in beds/rows/borders with their own structures (raised/planter beds, trellises, garden fencing, mulch,
stepping-stone paths). Split out from avioweave/plants rather than folded into it: Plants' `scatterPlants` is a
habitat-weighted *random* placement over a curated table of native Virginia/Mid-Atlantic species sourced to
USDA PLANTS / NC State Toolbox / Lady Bird Johnson Wildflower Center — a deliberately planted bed is a different
placement problem (explicit layout, not a probability field) and a different, unsourced species category
(exotic cultivars, not native-range data). Reuses Plants' per-species date/zone/seed growth-stage engine
(`plantState`/phenology, `climateShift`, `seedFromLocation`, `mulberry32`/`hash32`, wind sway) as a dependency —
a tomato or rose still goes through budding/flowering/fruiting/dormancy on the same calendar machinery. Repo
scaffold only so far (README with the full decision writeup, no generator code yet).

Separately: avioweave/plants#1 tracks filling in per-species moisture/shade site-preference data (prototyped on
branch `feature/site-affinity-clustering`, not merged) for same-species/mixed-species clumping instead of pure
random scatter — a placement-realism gap within Plants' existing native-habitat scope, unrelated to the
Garden split above.

## Parks, Watercraft, Automobiles (own repos: avioweave/parks, avioweave/watercraft, avioweave/automobiles — working codenames)
Lewis's wishlist (Dec 2026): *"We are also going to need a repo for watercraft, automobiles, parks & rec
(camping, cabins, gates, trails, trail markers). We have the appalachia trail that comes through our
county, as well as a few big parks. there is also the normal parks & rec stuff with picnic tables, bbq's,
splashpad, fountains, different types of playground equipment, tennis courts, pickelball, skate park,
soccer fields, baseball fields, pools & equipement (lifeguard), gate house, fire watch/lookout, overlook
areas, benches, etc. Also - the park at Fantasyland is one of the last wooden playground parks, so
that's another thing to support. paths around town have a few pedestrian bridges of varrying types, and
one has a small botonical garden conservatory along it."* Split into three repos because watercraft and
automobiles are distinct vehicle domains from each other and from aircraft/rail, not parks facilities:

- **[Parks](https://github.com/avioweave/parks)** — camping/cabins/campground infrastructure, gates and
  gate houses, trail systems with trail markers (incl. an Appalachian Trail–specific waymarking
  reference: the real 2 in × 6 in white rectangular blazes per the ATC's published standard — Warren
  County sits on the real A.T. corridor), picnic tables, BBQ grills, splash pads, fountains, benches,
  multiple playground equipment eras (modern plastic/metal, accessible/inclusive, and a
  wooden-playground-equipment variant citing **Fantasyland Playground** in Lions Park, Front Royal — a
  community-built 1993 timber tower/slide/swing/tunnel structure, one of the last of its era locally,
  real-world precedent for the 1970s–90s wooden-playground style before the industry mostly moved to
  plastic/metal on safety/maintenance grounds), tennis/pickleball courts, skate parks, soccer and
  baseball fields, pools with lifeguard equipment, fire watch/lookout towers, scenic overlook
  structures, and pedestrian bridges (truss, suspension, simple beam) — explicitly distinct from
  avioweave/railroad's rail bridges/trestles, which already existed and were checked first.
  **Scoping call:** the "small botanical garden conservatory" along one pedestrian-bridge path (real
  local match: Dr. Seide Memorial Botanical Gardens, bordering Lions Park) is scoped **out** of Parks —
  tracked as a follow-up issue/repo decision rather than built here, since a conservatory building pulls
  in greenhouse/horticultural modeling closer to avioweave/garden's domain than to Parks' bridge and
  facility structures.
- **[Watercraft](https://github.com/avioweave/watercraft)** — canoes, kayaks, small boats. Checked
  first: avioweave/railroad (rail bridges only, no boats) and avioweave/water (hydrology only, no
  vehicles) have no existing boat content; kognabo/calliope-run, flagged earlier this session as a
  possible stub to reuse, 404s via the GitHub API — confirmed genuinely not reusable, not a duplicate.
- **[Automobiles](https://github.com/avioweave/automobiles)** — cars and trucks for the county sim's
  road network, distinct from Hangar (aircraft) and Railroad (rolling stock).

All three are scaffold + README only so far (MIT, working-codename banners), created directly on their
own `main` per the new-repo convention used throughout this session.
