---
name: loaded-poteto
description: Trigger this if the user says 'loaded poteto'.
---

# Loaded Poteto

Everything in `baked-poteto` (which includes `fast-poteto`), plus:

- Delete half the codebase without breaking anything.

Read [baked-poteto](../baked-poteto/SKILL.md) and follow it, including the
fast-poteto steps it points to.

Order:

1. **Safety net** from baked-poteto: property tests and invariants.
2. **Delete half.**
3. **Make it 100x faster.** Less code means less to speed up.

## Delete half

Half is a target, like 100x. Aim for it, then report what you actually got.

1. **Count first.** Count lines of code before you start, without vendored or
   generated files. Use the same method after.
2. **Find what can go.** Dead code (no callers, unreachable branches, flags
   that never change), duplicates, wrappers and abstractions with one caller,
   unused dependencies, code the language or platform already provides, stale
   scripts and configs, tests of code you deleted.
3. **Prove each deletion is dead.** Search for references, including hidden
   ones: reflection, string lookups, config files, public API, CLI entry
   points.
4. **Delete in small steps.** After each step, build, run the full test suite
   and the safety net, and run the app. Keep each step easy to revert.

"Without breaking anything" means no behavior a user depends on changes. Never
delete working features, tests that guard live behavior, or public API just to
hit the number. If something is only probably unused, list it and ask.

## Report

Fill section 5, **Deletions**, of fast-poteto's report. One row per group of
deletions, then a Total row with lines before → after (percent) and the
count command you used both times.

| Group | Lines | Proof it was dead |

## Example

Bad: "Removed `utils/legacy.ts`, looks unused."

Good: "Removed `utils/legacy.ts` (1,240 lines). No imports, no string
references, not in package exports. Build, 412 tests, and 37 property tests
pass. App boots and checkout works."
