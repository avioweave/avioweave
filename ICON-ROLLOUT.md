# Icon rollout convention (Dec 30, 2026)

The 72-icon set staged from `.avioweave-icons-source/` (manifest.json + SVGs,
midnight #010B19 / white / cyan #00F2F2 / blue #008FFF brand palette) was
rolled out org-wide. Convention used, consistently across all 72 repos:

- **SVG placement:** `icon.svg` copied to the repo root (not `docs/`), using
  the manifest's `src` filename (handles the `.github` -> `icons/github.svg`
  exception). Repos that already keep their demo under `docs/` additionally
  got a copy of `icon.svg` + `favicon.ico` placed alongside the demo's actual
  `index.html` (root or `docs/`, whichever the live Pages site serves) so
  favicon links can use a relative `./icon.svg` path.
- **README:** a `<img src="icon.svg" width="72" height="72" alt="icon"
  align="right">` inserted immediately after the top-level `# Title` H1,
  rest of the README left untouched (additive only).
- **Favicon wiring (only for repos with a real, live GitHub Pages demo —
  verified by an actual `curl` 200 against the Pages URL, not just file
  presence):** both
  `<link rel="icon" type="image/svg+xml" href="./icon.svg">` and
  `<link rel="icon" type="image/x-icon" href="./favicon.ico">` added to the
  demo page `<head>`. `favicon.ico` is a real multi-resolution (16/32/48px)
  ICO generated from the SVG with `cairosvg` + `Pillow`. Repos that already
  had their own favicon links (e.g. `railroad`, `trace` brand-kit icons) keep
  those too — the new links are additive, browsers prefer the first matching
  `rel="icon"` so order was chosen to put the new SVG/ICO first.
- **Org/user avatar:** untouched — org avatar continues to reuse the
  AvioWeave brand-kit avatar per the source README; no per-repo "icon" API
  exists on GitHub so this was not attempted. Per-repo social preview images
  (Settings > Social preview, 1280x640) are a separate, already-completed
  deliverable from an earlier pass and were not touched here.

Full per-repo rollout log (repo -> commit SHA -> demo/no-demo ->
favicon-treatment) lives at
`.avioweave-icons-source/rollout-log.json` on the ops host.
