# HTML report

The poteto report is a page drawn from data. You write the numbers and a few
plain sentences. The template does the layout, so every run looks the same.

## Steps

1. **Copy** [report-template.html](report-template.html) to
   `<tmpdir>/poteto-<level>-<YYYYMMDD-HHMMSS>-<repo>.html`. `<tmpdir>` is
   `$TMPDIR`, else `/tmp` (`%TEMP%` on Windows). If the path exists, add `-2`,
   `-3`, and so on. Never write it into the repo.
2. **Replace only the JSON** inside `<script type="application/json"
   id="report-data">`. Don't touch the CSS or the script. The sample data there
   shows every field filled in.
3. **Check it.** In T3, call `html_preview`, then `html_render`. Elsewhere,
   open it (`xdg-open`, `open`, or `start`). Fix every red warning.
4. **Reply** with the headline, the speedup against the 100x goal, and the
   absolute path. Nothing else repeats the page.

## Fields

| Field | What goes in it |
|---|---|
| `title`, `date` | e.g. `Fast poteto: api-server`, `2026-12-21` |
| `headline` | The gain in one plain sentence, e.g. `Imports take 0.06 s instead of 2.8 s`. The page adds the speedup, goal, and other gains below it |
| `metric` | What the time bars measure, e.g. `Import time` |
| `goal_x` | `100` |
| `method` | `workload`, `runs`, `machine`, `keep_rule` |
| `total` | `before` (first baseline) and `after` (final result), each with `median`, `p10`, `p90` in ms |
| `changes` | One per try, in order, reverted ones too. `did` and `was` in plain words, `hypothesis`, `before` and `after` shaped like `total`, and `verdict` starting with `Kept` or `Reverted:` |
| `profile` | `parts` in a fixed order (put `other` last), then `before` and `after`, each with `total_ms` and a `pct` per part |
| `safety_net` | baked and loaded only, else `null`. `found`, `tested`, `bite`, `notes` (one per skip or test that doesn't bite), `invariants` with `label` exactly `Proved`, `Counterexample`, or `Tested`. A counterexample adds `bug` and `fixed` |
| `deletions` | loaded only, else `null`. `before_lines`, `after_lines`, `goal_pct`, `count_command`, `groups` with `group`, `lines`, `proof` |
| `unproven`, `next` | List of gaps, and the biggest remaining profile entry. Tests that don't bite and unfixed bugs are added for you |

All times are in ms. Write `0.4`, not `400 µs`. The page formats them.

## Plain words

`headline`, `did`, `was`, `bug`, and `group` are for someone who never saw the
code. Name what changed and how it worked before. Technical wording goes in
`hypothesis`, which shows only under Proof.

- Bad `did`: `Dedupe is O(n²): hash map`
- Good `did`: `Look up duplicates in a hash map`, with `was`: `It used to
  compare every row with every other row`

## Red warnings

The page checks your data against itself and prints problems under the
headline:

- **Try N breaks the keep rule**: the verdict says `Kept` but `after.p90` is
  not below `before.p10`, or the reverse. Fix the verdict or measure again.
  Never edit a number to make the warning go away.
- **Try N was kept but has no plain "did" line**, or **headline is missing**:
  write it.
- **Deletion groups sum to...**: the groups don't add up to the line drop.
  Find the missing group.
- **Report data is broken**: the JSON doesn't parse or a field is missing.

## Example

Bad: hand-writing a new page with its own layout, or changing a measured
`p90` so a change shows as kept.

Good: copied the template, filled the JSON from the session's benchmark logs,
`html_preview` shows no warnings, and the reply is the headline, `44x (goal
100x)`, and
`/tmp/poteto-fast-20261221-143002-api-server.html`.
