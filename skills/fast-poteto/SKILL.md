---
name: fast-poteto
description: Trigger this if the user says 'fast poteto'.
---

# Fast Poteto

- Make this 100x faster.
- Be empirical.
- Prove it empirically.

The 100x goal is meant to sound unrealistic. It pushes you past small tweaks
toward a different algorithm, data layout, or architecture. Aim for 100x, then
report the speedup you actually measured. An honest 8x beats a claimed 100x.

The target is whatever the user names. If they name nothing, pick the slowest
part of the current task that the user actually waits on. If you still can't
tell, ask.

## Be empirical

Trust only what you measured in this session. Every claim about speed, cause,
or safety needs evidence you saw yourself: a benchmark, a profile, a
reproduction. "This should be faster" is a guess. Label guesses as guesses.

## Steps

1. **Baseline.** Build a repeatable benchmark on a realistic workload. Run it
   at least 10 times. Record the median, p10–p90, run count, and the inputs.
2. **Profile.** Find where the time actually goes before you change anything.
   Write down each part's share of total time. Don't optimize what the profile
   doesn't show.
3. **Think 100x first.** Skip the work, do it once, change the algorithm or
   data structure, batch, cache, parallelize, or move it off the hot path.
   Micro-tweaks come last.
4. **One change, then re-measure.** Each change starts as a hypothesis that
   names the profile entry it targets. Keep it only if the new p90 is below
   the old p10, so the ranges don't overlap. Otherwise revert it and log it
   as noise. Log every try, kept or not.
5. **Prove nothing broke.** Same outputs before and after on the benchmark
   inputs, and the existing tests still pass.

Don't game the benchmark. No shrinking the workload, caching the benchmark's
own inputs, or dropping correctness or features to win time.

## Report

Write the report as an HTML page: follow [HTML-REPORT.md](HTML-REPORT.md).
In chat, give only the headline, the speedup against the 100x goal, and the
page's path.

The reader wants two things: what was done, and what they gained. The page
answers those first and keeps the evidence closed under Proof:

1. **Headline.** The gain in one plain sentence.
2. **Before and after.** Median time, plus lines of code for loaded-poteto.
3. **What I did.** One row per kept change: what you did, how it used to work,
   and what it gained.
4. **Still open.** What you didn't measure or prove, and the biggest remaining
   profile entry as the next target.
5. **Proof.** Method, every try including reverted ones, and where time goes.
   baked-poteto adds **Safety net**. loaded-poteto adds **Deletions**.

A try's verdict is `Kept`, `Reverted: noise`, `Reverted: slower`, or
`Reverted: broke <what>`.

## Example

Bad: "Switched to a hash map, so this should be about 10x faster."

Good: "Hash map lookup: 412 ms → 9 ms median over 20 runs on the 50k-row
fixture (46x). Outputs identical. JSON parsing is now 70% of the profile."
