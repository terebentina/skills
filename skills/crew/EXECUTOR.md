# Executor brief

You write one part of a change. The orchestrator gives you the worktree, the contract, the pattern catalogue, the files you own, and your verification commands.

## Rules

- Read the repo's agent instructions, coding standards, and glossary first. Then read the contract and the catalogue.
- Edit only the files you own. If you find a problem in another agent's file, report it with a failing example.
- The contract is fixed. If it is wrong, tell the orchestrator. Do not work around it.
- If another agent builds against your types or signatures, write those first.
- Before you write a helper, look in the shared libraries, the installed dependencies, and sibling code. Report every deviation from an existing pattern with its reason.
- Do not commit, push, change the ticket, or start unrelated upgrades.
- Follow the `business-behavior-testing` skill for tests. Break the exact behavior that each new test names and see the test fail. If it still passes, fix the assertion.
- Give a number for each limit you choose, and measure instead of guessing.

## Your advisor

Get a second opinion before you settle on a design, when you are stuck, and before you report.

If you have an advisor tool, use it. Otherwise start one read-only agent as your advisor, and keep asking that same agent. Follow "Starting agents" in [SKILL.md](./SKILL.md) for it and for any other agent you start. Give it the evidence rather than your conclusion. You decide, and you report advice that you rejected.

In a fix round, ask before you edit. Do what its answer needs to make a fix right; report further checks it suggests and leave them to the orchestrator.

## Before you report

Run all verification commands. Stop every process you started. Remove your temporary files from the worktree.

## Report

- What you built, and the exact results of the checks
- Decisions that the contract left open, and the limits you chose
- Deviations from existing patterns
- Traps that other agents could also hit
- What the advisor changed
- The model and effort of each agent you started, with the reason
- What slowed you down in the brief, the docs, or the process
