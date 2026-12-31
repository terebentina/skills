# Records

The repo's `docs/agents/crew.md` says where the run notes and the ledger live. If it is missing, tell the user to run `/terebentina:setup` and stop. Do not guess a location.

Records can contain private project details. Commit them only if `docs/agents/crew.md` says so, and never copy them into this skill.

Each run has its own folder in the run notes location:

```
YYYY-MM-DD-<ticket or slug>/
├── log.md
├── contract.md
├── patterns.md
├── observer-notes.md
└── report.md
```

For a location inside the repo, use the main checkout and not the run's worktree. Removing a worktree also deletes notes that are not committed.

Create folders and files that are missing. On the first run there is no report or ledger to read.

## log.md

The orchestrator adds a line, with the time, for each event: an agent started or resumed (role, model, effort, reason), a contract change and its cause, a finding, a decision, a failed check, and rework.

## report.md

```markdown
# <ticket>: <title>

Date, repo, branch, result:

## Agents
| Role | Model | Effort | Time | Tokens | What only this role caught |
|---|---|---|---|---|---|

## What worked

## What went wrong
<problem, cause, cost>

## Proposals
<ledger ids>
```

Write "not recorded" for a number you do not have.

Tokens and time cover the agent's whole run, not its last turn.

## LEDGER.md

One row for each proposal or note. Several projects can share one ledger, so name a run as `<project>/<run folder>`.

```markdown
| Id | From run | Proposal | Destination | Status | Tested in |
|---|---|---|---|---|---|
```

- **noted:** for a shared skill, seen in one project only. Not shown to the user as a proposal. If a run of another project shows the same cause, it can become proposed.
- **proposed:** waits for the user's decision. For a shared skill, it has passed the tests under "Improving this skill".
- **rejected:** the user said no. Do not propose it again without new evidence.
- **accepted:** approved, not applied yet
- **applied:** in place, not tested by a later run yet
- **confirmed:** a later run showed that it helped
- **no effect:** two later runs could have shown a benefit and did not. Propose removing it.

Only the user's decision moves a proposal to accepted or rejected.
