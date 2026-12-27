---
name: lean-review
description: Re-read every change made in the session and rebalance it toward concise, simple, lean code, cutting unneeded complexity or adding a light abstraction where it removes duplication. Use when the user invokes /lean-review after an agent has made a batch of changes.
disable-model-invocation: true
---

It's easy to lose the thread after many changes in one go. Step back and review everything you did
as a whole, as if a teammate wrote it.

The goal is code that is concise, simple, and LEAN. That cuts both ways:

- **Too much**: complexity nobody needed. A small, measured, contained trade-off beats an
  over-engineered solution.
- **Too little**: copy-paste and tangled branches. A light abstraction can simplify the code and
  remove duplication.

Judge each spot on which side makes the code simpler to read and change. Neither "fewer lines" nor
"more structure" is the goal on its own.

## Process

1. **Gather the full diff.** Run `git status` and `git diff` (plus untracked files) and read every
   changed file in full, not just the hunks. Reconstruct what the session actually changed,
   including edits that were later reverted or superseded. Then look at the end state: each touched
   file as a whole and the folder it lives in. A file that grew a second concern never shows in a
   hunk.
2. **Check it still does the job.** Re-read the original request. Flag anything missing, half-done,
   or out of scope.
3. **Challenge the approach before polishing the code.** For each non-trivial mechanism you
   introduced (cursor format, CTE, cache, queue, state machine, schema change), ask:
   *what is the simplest alternative that still fits the real scale and constraints?* If a simpler
   mechanism replaces an entire layer with an acceptable trade-off, prefer it over refactoring the
   complex version.
4. **Walk the checklist below** over every change, docs included.
5. **Apply the fixes directly, or list proposed edits if editing is not permitted (e.g. in plan
   mode).** Keep each one small and behavior-preserving.
6. **Run the narrowest relevant checks** (tests, lint, typecheck) on what you touched when
   permitted.
7. **Report** in the format below.

## Checklist

For each piece of new code, stop at the first question that holds:

1. **Does it need to exist?** Speculative need, "for later" scaffolding, unused params or options, a
   guard or batching whose limit an upstream cap already makes unreachable → delete it.
2. **Does the codebase already do it?** A helper, util, type, or pattern a few files away → reuse
   it. This is the most common slop.
3. **Does the stdlib, the platform, or an installed dependency cover it?** Use it. Never add a
   dependency for what a few lines can do.
4. **Only then:** keep the minimum code that works.

Then look for these smells:

- **Over-engineering**: an interface with one implementation, a factory for one product, config for
  a value that never changes, wrappers that only forward, layers added "just in case".
- **Under-abstraction**: the same logic in two or more places, long parallel `if`/`switch` branches,
  the same fix patched into every caller instead of the shared function.
- **Symptom fixes**: a bug patched where it surfaced instead of at its root. Grep the callers and
  fix it once, where they all route through.
- **Noise**: comments that narrate the code, dead code, debug logs, leftover TODOs, defensive checks
  for states that can't happen.
- **Drift**: naming or idioms that don't match the surrounding code. Match idioms, not a structure
  that no longer fits: don't append a feature to a file just because its neighbor lives there.
- **Mixed concerns**: a module or config file that now serves two unrelated features. Split by
  concern, one folder per feature with its own config, and keep a shared module only for what
  several features use, even if it moves existing code. A setting lives next to its only consumer;
  shared config only holds what several modules read or what comes from the environment.
- **Stale docs**: a README organized unlike the code, copying its comments or constants, or listing
  env vars and commands the code no longer reads (grep `process.env` or equivalent to check).

## Never simplify away

- Input validation at trust boundaries
- Error handling that prevents data loss
- Security measures
- Anything the user explicitly asked for: their need, not an option you proposed during the session
  and they accepted (dry-run modes, flags, extra guards). Those go through the checklist like any
  other code.

## Tests and proof

- The change must have run for real at least once (command, request, screenshot). If not, run it
  when permitted or flag it.
- Keep or add a test only if it would fail when the change is reverted, protects observable
  behavior, and isn't already covered.
- Default to integration tests at the real boundary (HTTP/gRPC endpoint, real DB, public entry
  point) with as few mocks as possible. Unit-test only where the logic itself is the contract
  (parsers, scoring, pure functions).
- Delete tautological tests: mocks that implement the asserted behavior, expected values computed by
  the code under test, assertions that mirror the implementation.

## Report

Keep it short. No essay defending the code. Open with the big picture of the whole session so the
user doesn't have to read the code: system and domain terms, no file-by-file tour.

```text
Big picture:
- <what the session changed for the system, in one sentence>
- Before → after: <each observable behavior change, one line each>
- Decisions: <implicit choices the user should agree with: defaults, error handling, what's not handled>
- Needs your eyes: <at most 3 spots where judgment is required, with path:line>

Simplifications:
- <file>: <what changed or is recommended, and why in a few words>

Kept on purpose:
- <trade-off left as-is, its known limit, and when to revisit>

Checks: <what ran and the result, or what remains unverified>
```

If nothing needed simplifying, say so in one line under Simplifications. Don't invent changes to
look busy.

