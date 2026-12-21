# HTML report

The poteto report is a page drawn from data. You write the numbers. The
template draws the charts, so every run looks the same.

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
4. **Reply** with the verdict line and the absolute path. Nothing else repeats
   the page.

## Fields

| Field | What goes in it |
|---|---|
| `title`, `level`, `date` | e.g. `Fast poteto: api-server`, `fast`, `2026-12-21` |
| `verdict` | The verdict line from SKILL.md, word for word |
| `goal_x` | `100` |
| `method` | `workload`, `runs`, `machine`, `keep_rule` |
| `changes` | One per try, in order, reverted ones too. `before` and `after` each have `median`, `p10`, `p90` in ms. `verdict` starts with `Kept` or `Reverted:` |
| `total` | First baseline and final result, same shape as a change |
| `profile` | `parts` in a fixed order (put `other` last), then `before` and `after`, each with `total_ms` and a `pct` per part |
| `safety_net` | baked and loaded only, else `null`. `found`, `tested`, `bite`, `notes` (skip reasons), `invariants` with `label` exactly `Proved`, `Counterexample`, or `Tested` |
| `deletions` | loaded only, else `null`. `before_lines`, `after_lines`, `goal_pct`, `count_command`, `groups` with `group`, `lines`, `proof` |
| `unproven`, `next` | List of gaps, and the biggest remaining profile entry |

All times are in ms. Write `0.4`, not `400 µs`. The page formats them.

## Red warnings

The page checks your data against itself:

- **⚠ breaks keep rule**: the verdict says `Kept` but `after.p90` is not below
  `before.p10`, or the reverse. Fix the verdict or measure again. Never edit a
  number to make the warning go away.
- **Groups sum to...**: the deletion groups don't add up to the line drop.
  Find the missing group.
- **Report data is broken**: the JSON doesn't parse.

## Example

Bad: hand-writing a new page with its own layout, or changing a measured
`p90` so a change shows as kept.

Good: copied the template, filled the JSON from the session's benchmark logs,
`html_preview` shows no warnings, and the reply is the verdict line plus
`/tmp/poteto-fast-20261221-143002-api-server.html`.
