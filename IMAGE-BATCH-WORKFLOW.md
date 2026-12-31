# Batch image generation — how to use `image-needs-*.csv` with ChatGPT

Each dated `image-needs-YYYY-MM-DD.csv` in this repo lists every course-cover/hero image
currently scoped across the AvioWeave training-school family (Ground School, Boating School,
and the new driving-school/emergency-services-school/transit-school) — including courses that
aren't coded yet, so art can get ahead of the build. Regenerate a fresh CSV whenever a school's
curriculum changes rather than hand-editing an old one out of sync with the code.

## Columns
- `repo` — which GitHub repo the image belongs in (`avioweave/<repo>`)
- `course_id` — matches the course's id in that repo's catalog, so a builder knows exactly where
  to drop the file
- `image_slot` — `course_cover` (per-course card/cover art) or `hero` (one site-wide banner per
  repo)
- `aspect` — target aspect ratio. **Correction (found 2026-12-31 wiring the first batch in):
  course_cover must be `2:1`, not `4:5`** — the real engine (ground-school/boating-school/
  driving-school's shared drill engine) ships cover art as `packs/<pack>/art/640/<id>.webp`
  (640x320) and `packs/<pack>/art/1280/<id>.webp` (1280x640), both exactly 2:1. A 4:5 portrait
  still works (it gets center-cropped to 2:1 before use) but loses the top/bottom of the frame,
  so compose with the main subject already centered in the middle third. `hero` stays `21:9`.
- `prompt` — the actual image prompt, already written to avoid real brand/agency marks, text in
  the image, and close-up faces (all three cause problems: logos are a licensing risk, baked-in
  text can't be localized/edited, and faces read as a specific invented "character" rather than
  a generic illustration)

## Suggested ChatGPT bulk workflow
1. Paste this file's contents (or upload the CSV) to ChatGPT along with: *"For each row, generate
   one image using the `prompt` column at the `aspect` ratio given. Name each output file
   `<repo>-<course_id>-<image_slot>.png`."*
2. Download the batch, keep the exact filenames ChatGPT (or you) assign them matching that
   pattern — that naming makes it trivial for an agent to drop each file into the right repo's
   `docs/img/` or `assets/` folder without guessing.
3. Send the batch over Taildrop same as other asset drops; mention which CSV date it corresponds
   to so the receiving agent can cross-check against the right curriculum snapshot.

## What's NOT in this CSV yet
- Individual **item-level** art inside a course (Ground School's per-item figures, for example)
  — those get scoped once each course's exact item list is written, same as Ground School did
  course-by-course. This CSV is cover/hero art only, one level up.
- `heavy-equipment`'s course layer — not scoped yet since that repo's base model library is
  still being built out; will get its own CSV row set once it has real content.
