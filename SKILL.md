---
name: wtf-agent-self-improvement-cycle
description: Run the recurring product self-improvement cycle on an agent-maintained repo - "запусти цикл улучшения", "прогнать самопроверку проекта", scout/improve loop, continuous improvement autopilot, "что дальше улучшить?", end-of-release hygiene pass. Harness-agnostic (OpenCode, Claude Code, Codex, Cursor, plain cron + any CLI agent): needs a plan file (convention docs/plans/MASTER.md) and machine-checkable gates. Level C Autopilot: safe work ships itself, the human spends zero attention except genuine decision gates.
---

# Agent self-improvement cycle (Autopilot)

Goal: the product gets better every session while the human's attention is the
scarce resource. The cycle is a loop, not a project: scout -> pick one row ->
close it with proof -> commit -> report three lines.

Harness-agnostic: everything below is plain Markdown a reasoning agent can
follow. No harness-specific API is required to run the cycle; schedulers are an
adapter at the end.

## Operating contract (defaults; a repo's AGENTS.md/MASTER may tighten them)

- Permission to commit without asking: the work is a plan row AND all gates are
  green on the branch. Everything else escalates.
- Safe (autopilot): bug fixes with a red-proof test, test/doc sync, coverage of
  existing behavior, dependency patches within the same major, internal refactors
  with the surface unchanged.
- Decision gate (ask, do not act): public surface (CLI/config/API), new third-party
  dependency, destructive data ops, product scope, anything published or released
  outside the repo (npm publish, app stores, DNS, creating remotes).
- Versioned releases: bump the manifest + CHANGELOG + annotated tag in the same
  commit set; the tag is what makes the state reproducible.

## Cycle steps

1. Scout (read-only, minutes). Read the live VCS state (`git status`,
   `git rev-parse`) - never a remembered snapshot. Re-run the repo's gate
   commands once. Collect candidates: open plan rows, `shortcut:` comments,
   dependency advisories, tests that cannot fail or never run in CI, docs drift
   from the real surface, dead code, flaky signals in logs.
2. Rank by user pain per effort. Pick exactly one row for this session.
   One row fully closed beats three half-closed.
3. Implement to engineering standards: red test before the fix, no TODO
   placeholders, update docs and any agent instructions/skills that document the
   touched surface in the same change.
4. Loop the gates until green: unit, e2e, mutation (whatever the repo declares
   as its gates). A pinned/golden gate may be re-pinned only after deliberate
   review of the diff - never to silence a red.
5. Update the plan file in the same commit: closed row -> done with version or
   commit ref; skipped -> deferred with the reason; new findings made on the way
   -> new rows. A finding not written down is lost.
6. Commit (Conventional Commits, one concern per commit). Where a remote exists,
   push and verify by readback (`git ls-remote`), not by push output.
7. Report to the human in three lines: what closed, gate verdict, decisions
   needed (say "none" when none). No essays.

## Stop conditions - escalate, never guess

- Same error twice in a row: stop, write root-cause hypotheses, ask.
- The row's intent is ambiguous, or the fix touches the public surface.
- A gate cannot be verified in this environment: say so explicitly, never claim
  green.

## Wiring the loop (scheduling is the only harness-specific part)

The canonical trigger text lives in `scout-prompt.md` next to this file. Any
scheduler that can deliver that prompt to any agent runs the cycle:

| Harness | Wiring |
|---|---|
| OpenCode | automation (cron trigger, prompt action) - see README |
| Claude Code | scheduled task or external cron invoking `claude -p "<scout-prompt>"` |
| Codex CLI | cron invoking `codex exec "<scout-prompt>"` |
| CI | GitHub Actions `schedule:` weekly workflow that runs the agent in CI |
| Anything else | any cron/timer that can start an agent with the prompt |

Start weekly, not daily: a cycle that fires faster than findings appear
produces busywork and noise, which is exactly the attention cost this cycle
exists to cut.

## Requirements for a repo to join the cycle

1. Committed, working state.
2. A plan file with rows (convention: `docs/plans/MASTER.md`).
3. Gate commands that exit non-zero on failure (a script, Makefile target, or
   the CI job definition).

A repo missing any of the three gets a setup task first, not a cycle.

## Anti-patterns

- Fixing without a plan row (unreviewable scope creep).
- Merging with any gate red, or lowering a threshold to go green.
- Implementing a deferred product-scope row "while already in the file".
- A report longer than three lines, or one that hides an unverified claim.
