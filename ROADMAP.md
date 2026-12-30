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
catalog entry there. Active intake issue: avioweave/signs#1.

## 5. Multiplayer / multi-sim protocol (tracked here, no repo yet)
Later phase, depends on Shuttle's messaging work landing first.
- Minimal state-sync protocol: separate "where is this avatar/vehicle" traffic from
  "instrument/dashboard detail for me only" traffic, so a second machine can bind a browser
  view to one side of a vehicle (e.g. a left-window view) while the main machine renders
  forward, without duplicating full-scene bandwidth
- Federation: multiple independently-hosted sims and asset servers, standard discovery and
  trust/permission signaling between them, no central authority required
