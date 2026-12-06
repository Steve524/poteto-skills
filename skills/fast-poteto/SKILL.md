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
   several times. Record the median, the spread, and the inputs.
2. **Profile.** Find where the time actually goes before you change anything.
   Don't optimize what the profile doesn't show.
3. **Think 100x first.** Skip the work, do it once, change the algorithm or
   data structure, batch, cache, parallelize, or move it off the hot path.
   Micro-tweaks come last.
4. **One change, then re-measure.** Keep a change only when the benchmark
   shows it helps. Revert the ones that don't.
5. **Prove nothing broke.** Same outputs before and after on the benchmark
   inputs, and the existing tests still pass.

Don't game the benchmark. No shrinking the workload, caching the benchmark's
own inputs, or dropping correctness or features to win time.

## Report

A table of before, after, and speedup for each kept change and the total. Then
how you measured, and what is still unproven.

## Example

Bad: "Switched to a hash map, so this should be about 10x faster."

Good: "Hash map lookup: 412 ms → 9 ms median over 20 runs on the 50k-row
fixture (46x). Outputs identical. JSON parsing is now 70% of the profile."
