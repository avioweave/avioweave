# AvioWeave Draft — plain-language requirements, compiled once

Scopes Lewis's 2027-01-01 idea: most programming is becoming "prompting," so why not make the
plain-language requirement itself the real source of truth — structured enough to have
features, behaviors, and acceptance criteria, loose enough that literally anyone can write it,
with an LLM doing the compiling. Name: **Draft** — the real weaving term for a loom's written
setup instructions (the Warp/Weft/Shuttle naming lineage continues).

## Refinement (same day, Lewis): verbosity is the actual mechanism, and it's cross-modal

The real lever isn't "plain language instead of JSON" — it's **over-specification as a
compatibility layer for weaker consumers**. A Draft spec should spell out exactly what a strong
frontier model would otherwise infer on its own, specifically so a **smaller model with less
context/tokens** (Kaylee's local Qwen 4 is the concrete, already-running example of exactly this
kind of consumer) can execute it correctly without needing strong inference to fill gaps a
terser spec would leave open. Think of it as writing instructions a weak model can't get wrong,
not shorthand for a strong model to interpret cleverly.

Lewis also named this as explicitly **cross-modal, not code-only**: the same discipline (be
maximally explicit, don't rely on inference) applies whether the generative target is code
(Shuttle scripts), images, 3D models, music, sound effects, or video — every one of those already
has a "terse prompt gets you something plausible but wrong, verbose spec gets you something
correct" problem in this project (e.g. image-prompt checking already exists for Claudia's
gallery; `midi-forge`'s placeholder melody-walk bug was exactly a too-terse spec problem). Draft's
first real instance targets Shuttle scripts specifically; the 4-section format below is meant to
generalize to those other targets in later repos/sections, not be rebuilt from scratch each time.

## The one hard design rule: compile-once, not interpret-forever

Discussed and agreed: an LLM reasoning about a Draft spec and producing a real `.shuttle.json`
script (+ generated tests) is fundamentally different from an LLM re-deciding what a script does
on every single execution. The second one breaks everything Shuttle's own design protects —
budgets, time dilation, host trust, same-behavior-every-time. So:

- A Draft file is **source**, reviewed and versioned in git like any other source file.
- Compiling it (Draft → Shuttle manifest + implementation + tests) happens **once**, as a build
  step, not at run time.
- The **compiled output is what actually runs**, deterministically, forever — same as compiling
  any other language. The LLM is the compiler, not the interpreter.
- Live, per-tick LLM judgment calls (an NPC deciding what to say, where to go) are explicitly a
  *different* problem with a different, already-started home: `avioweave/minds` (small,
  narrow-trained models for exactly that). Draft is for static object/script behavior — doors,
  signs, pollers, particle effects — the overwhelming majority of what Shuttle scripts do.

## Format (first pass)

A Draft file is loose, structured English with four required sections:
- **Intent** — one or two sentences, what this thing is for.
- **Behaviors** — a numbered list of "when X, do Y" statements, as plain as the author wants.
- **Features needed** — which Shuttle feature ids this will require (required vs. optional),
  can be stated loosely ("needs to detect touch" rather than the exact registry id) — the
  compiler resolves loose language to Shuttle's real feature-id registry.
- **Acceptance criteria** — concrete, checkable statements ("touching the door opens it and it
  stays open for 5 seconds unless someone is still in the doorway") that become the generated
  test suite's actual assertions, not vibes.

## Pipeline

1. Author writes a `.draft.md` file (or dictates it; format is literally just structured
   markdown, no syntax to learn).
2. A compile step (one LLM call, logged and reviewable, same discipline as any dispatched build
   in this project) produces: a real `.shuttle.json` script validated against Shuttle's existing
   `validateScript()`, and a real test file whose assertions are drawn directly from the
   acceptance criteria.
3. **A human or reviewing agent approves the compiled output before it's committed** — same
   gate as `requesting-code-review`/`sdlc-review` already use elsewhere in this project. The
   Draft file and its compiled output are committed together; re-running the compiler on an
   unchanged Draft file should be idempotent (same spec in, same script out, modulo irrelevant
   formatting).
4. If the Draft file changes, recompile and re-review — same as editing source and rebuilding.

## First proof slice

Scaffold `avioweave/draft` with the format/pipeline docs above, then compile ONE real example
end-to-end: take one of Shuttle's existing 9 `examples/*.shuttle.json` scripts, write a Draft
spec that describes the same behavior in plain language (without looking at the existing
script), compile it, and diff the result against the real, hand-written original — proving the
loop actually produces a working, validator-passing script from prose, not just a plausible-
looking one.
