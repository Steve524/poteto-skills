<p align="center"><img src="assets/banner.png" alt="poteto-skills" width="100%"></p>

# poteto-skills

Three stacked agent skills that turn delusional prompts into measured results.

Based on two posts by [@poteto](https://x.com/poteto):

> your prompts should feel a little delusional

> it's kind of a cheat code to sprinkle in "empirical(ly)" into your prompts

> **Status: experimental.** Expect changes.

## The skills

Each one includes the one before it.

| Skill | Say | What it asks for |
|---|---|---|
| [fast-poteto](skills/fast-poteto/SKILL.md) | `fast poteto` | Make this 100x faster. Be empirical. Prove it empirically. |
| [baked-poteto](skills/baked-poteto/SKILL.md) | `baked poteto` | fast-poteto, plus: turn every bug we've ever fixed into a property test. Find all implicit invariants, formally prove them or find counterexamples. |
| [loaded-poteto](skills/loaded-poteto/SKILL.md) | `loaded poteto` | baked-poteto, plus: delete half the codebase without breaking anything. |

The big goals are on purpose. They push the agent past small tweaks. The skills then hold it to honest results:

- **Measure, don't guess.** Every claim needs a benchmark, profile, or reproduction from this session.
- **Report what really happened.** An honest 8x beats a claimed 100x.
- **Tests must bite.** Each bug's property test has to fail with the bug put back.
- **Label proofs honestly:** Proved, Counterexample, or Tested (not proved).
- **Safety net first.** baked and loaded build the tests before they speed up or delete anything.

## Install

Each skill is a folder with a `SKILL.md`. Copy all three folders from `skills/` into your agent's skills folder. `baked-poteto` and `loaded-poteto` read the skills below them, so keep them side by side.

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Antigravity | `~/.gemini/antigravity/skills/` |

## Use

```
fast poteto: the search endpoint
baked poteto
loaded poteto: packages/billing
```

## Credits

The bullet lines are [@poteto](https://x.com/poteto)'s, quoted from the two posts. The skill text around them is original.

## License

[MIT](LICENSE)
