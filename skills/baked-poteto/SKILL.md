---
name: baked-poteto
description: Trigger this if the user says 'baked poteto'.
---

# Baked Poteto

Everything in `fast-poteto`, plus:

- Turn every bug we've ever fixed into a property test.
- Find all implicit invariants. Formally prove them or find counterexamples.

Read [fast-poteto](../fast-poteto/SKILL.md) and follow it. Its "be empirical"
rule covers everything here too.

Build the safety net first: the property tests and invariants. Then do the
speed work. The net is how you prove the speed work broke nothing.

A property test checks a rule against many generated inputs, not one example.
Use the repo's property library (Hypothesis, fast-check, proptest, ...). If it
has none, add the standard one for the language and say so.

## Every fixed bug becomes a property test

1. **Find every fixed bug.** Search the whole git history for fix commits, plus
   closed bug issues and their PRs. If the list is huge, work through all of it
   in order and report coverage. Don't quietly sample.
2. **Name the rule each bug broke.** Not the one input that crashed, but the
   general rule. That rule is the property.
3. **Write the property test.**
4. **Prove the test bites.** Reintroduce the bug locally, watch the test fail,
   restore the fix, watch it pass. A test that never failed proves nothing.
5. **Skip a bug only with a written reason**, such as "that code no longer
   exists".

## Implicit invariants

1. **Hunt for unstated assumptions** the code relies on: ordering, uniqueness,
   non-null, value ranges, round-trips (`parse(format(x)) == x`), idempotency,
   totals that must balance, allowed state transitions, lock order.
2. **Try to prove each one.** Types that make the bad state impossible, a model
   checker or solver (TLA+, Alloy, Z3, Kani, Dafny, ...), or a written proof
   checked line by line against the code.
3. **Or find a counterexample** with property tests and fuzzing. A
   counterexample is a real bug. Give its smallest reproduction. Fix it when
   the fix is small and clear; otherwise report it.
4. **Label honestly.** Passing tests are not a proof. Use exactly three labels:
   Proved, Counterexample, Tested (not proved).

## Report

Fill `safety_net` in fast-poteto's report: how many fixed bugs you found, how
many became tests, how many of those bite when reverted, the reason for each
skip, and one entry per invariant with its label and evidence.

Every counterexample also gets a plain `bug` sentence and `fixed` true or
false. Fixed ones show as a gain, the rest under Still open.

## Example

Bad: "Added a test for #212 using the input that crashed."

Good: "#212 (negative quantity crashed checkout). Property: `total(cart) >= 0`
for any cart. Fails with the fix reverted (shrinks to qty = -1), passes with
it."
