# wtf-agent-self-improvement-cycle

A Markdown contract that turns any coding agent into a recurring product
improvement loop: scout the repo, pick one plan row, close it with proof,
commit, report three lines. The human's attention is the scarce resource - the
cycle spends none except on genuine decision gates.

Not code, not a framework, not a daemon: two Markdown files (`SKILL.md` - the
contract and loop; `scout-prompt.md` - the canonical trigger text) that any
agent harness can execute.

## What it guarantees

- **Commit-without-asking only** when the work is a plan row and every gate is
  green on the branch.
- **Red test before any fix**; plan file updated in the same commit; docs and
  agent instructions synced with the touched surface.
- **Escalation, not guessing**: public surface, new dependencies, destructive
  ops, product scope and anything published outside the repo go to the human.
- **Three-line reports** or silence ("none").

## Requirements for a repo to join

1. Committed, working state.
2. A plan file with rows (convention: `docs/plans/MASTER.md`).
3. Gate commands that exit non-zero on failure (script, Makefile, or CI job).

## Install (harness-agnostic)

The canonical source is this repo; installing = making `SKILL.md` readable by
your agent and pointing the agent at this repo (or copying the file in):

| Harness | Install |
|---|---|
| OpenCode | copy `SKILL.md` to `~/.config/opencode/skills/wtf-agent-self-improvement-cycle/SKILL.md` |
| Claude Code | reference this repo (or the file) from `CLAUDE.md` / project rules |
| Codex CLI | reference it from `AGENTS.md` |
| Cursor | paste the contract into project rules |
| Plain CLI + cron | no install: the scout prompt names the contract file by path |

## Schedule it

Any scheduler that can deliver `scout-prompt.md`'s text (with `<repo>` and the
repo's real gate commands substituted) to any agent runs the cycle: OpenCode
automations, Claude Code scheduled tasks, `cron` + `claude -p` / `codex exec` /
`opencode run`, or a GitHub Actions `schedule:` workflow. Weekly is the right
default - daily fires faster than findings appear and produces noise, the very
cost this cycle exists to cut.

OpenCode example:

```
automation.create(
  name: "<repo> improvement cycle",
  trigger: { type: "cron", cron: "0 9 * * 1" },
  action: { type: "prompt", prompt: "<scout-prompt text with repo+gates filled in>" }
)
```

## Layout

```
SKILL.md          the contract: operating rules, cycle steps, stop conditions
scout-prompt.md   canonical trigger text for schedulers
docs/plans/       this repo's own plan (the cycle dogfoods on itself)
CHANGELOG.md      versions; LICENSE MIT
```
