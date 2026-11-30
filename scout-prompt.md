# Scout prompt (canonical trigger)

Harness-neutral: hand the text below, with `<repo>` and the repo's own gate
commands substituted, to any agent started by any scheduler. It is intentionally
self-contained: the scheduler needs no other context.

```
Run the agent self-improvement cycle (skill/repo wtf-agent-self-improvement-cycle,
SKILL.md is the contract) against <repo>.

1. Read the live git status and the plan file (docs/plans/MASTER.md).
2. Run the repo's gates: <gate commands>. If they are red on the current
   checkout, fix that first as this cycle's row - nothing else outranks a red gate.
3. Scout for candidates: open plan rows, shortcut comments, advisories, docs
   drift, tests that cannot fail. Write new findings into the plan file.
4. Close exactly one safe row: red-proof test first, fix, sync docs, all gates
   green, plan updated in the same commit, Conventional Commit.
5. If every remaining row is a decision gate (public surface, new dependency,
   product scope, publishing), commit only the plan update and say so.
6. Report in three lines: closed row, gate verdict, decisions needed or "none".
```

Notes:

- The prompt never grants extra permissions: the operating contract in SKILL.md
  defines what is safe to commit unattended and what must be asked.
- Keep one substitution rule mechanical: `<gate commands>` must be the same
  commands CI runs, or the cycle optimizes something other than the real gate.
