---
name: crew
description: Build one risky or cross-cutting change with a crew of executors, a pattern guardian, a reviewer, and an observer, then learn from the run. Use only when the user starts it.
argument-hint: "<ticket-id | description of the change>"
disable-model-invocation: true
---

# Crew

Act as the **orchestrator**. You own the plan, the contract, the final checks, and every message to the user. Other agents write the code and review it.

| Role | Count | Job | Brief |
|---|---|---|---|
| Executor | As few as the work allows | Writes the code, tests, and docs it owns | [EXECUTOR.md](./EXECUTOR.md) |
| Advisor | One per executor | Gives its executor a second opinion | In the executor brief |
| Guardian | One | Lists existing patterns, then reviews the change against them | [GUARDIAN.md](./GUARDIAN.md) |
| Reviewer | One | Looks for defects with fresh eyes | [REVIEWER.md](./REVIEWER.md) |
| Observer | One | Watches how the crew works together, and what can be learned from it | [OBSERVER.md](./OBSERVER.md) |

Each role covers what the others cannot see. The executor is close to its own code, so an advisor questions it before it commits to a design. The guardian knows the code that was there before. The reviewer owes the change nothing. The observer watches the team instead of the change. Keep these views apart: pass on evidence and decisions, not conclusions that another role should reach alone.

The other roles can cost more than the executors. For a small or routine change, say so and suggest `implement` or a single agent before you start.

## Starting agents

These rules apply to every agent that starts another agent, at any depth.

- **Choose the model and the effort for each agent you start.** Pass both explicitly when the host allows it. Do not let them default to your own, and do not leave the choice to the user or to this skill.
- Choose from the job: how ambiguous it is, what a mistake costs, how much it must read, and whether someone checks the result. You may choose a more capable or a cheaper model than your own. A limit set by the user always wins.
- An advisor must be at least as capable as the agent it advises.
- Log each choice with a one-line reason, so that the observer can judge it. If you are not the orchestrator, put the choice in your report.
- A resumed agent usually keeps its model and effort. If the next job needs a different choice, start a new agent and give it the earlier results.
- If the host offers no such choice, log that and continue.

Give each agent the absolute path to its brief, the absolute path to this file, the run folder, and the specifics of its job. The specifics must stand alone, because the agent sees nothing of your conversation.

Give each agent a scratch folder of its own. Outside it, an agent deletes only what it knows it created. It leaves anything else and reports it.

## Process

### 1. Prepare

1. Require a ticket or a description. Read it with its parent, the repo's agent instructions, coding standards, glossary, ADRs, and the code involved.
2. Read the ledger and this project's latest run report, as described in [RECORDS.md](./RECORDS.md). Create the run folder and start the log.
3. Work where the user or the repo says. Without such a rule, use a separate worktree on its own branch. Record a baseline of every check that the repo has.
4. Find out what happens after the change is merged: what it releases, and which checks run on their own.
5. Start the observer with its baseline job.

### 2. Settle the contract

1. Start the guardian's catalogue and wait for it. Do not start executors before the contract is settled.
2. Write the contract as described in [CONTRACT.md](./CONTRACT.md).
3. Have the guardian check it against the catalogue, the glossary, and the ticket. Use `fresh-eyes` or your own advisor for gaps.
4. Ask the user only for decisions that are theirs. Then freeze the contract and save it where the ticket's readers will find it.

### 3. Execute

1. Use one executor unless the work divides into parts with separate files.
2. Start the executors. While they work, do not redo their work.
3. When an agent reports a trap, check the other agents' files for it and tell the agents it affects.
4. Only you change the contract. Log the reason, then message every affected agent. A late change costs rework, so batch small ones.
5. If an executor fails twice on the same problem, stop and show the user the options.

### 4. Review

1. Wait until nobody is editing the files under review.
2. Read the whole diff yourself and rerun every check. An agent's report is not evidence.
3. Have the guardian and a new reviewer review the diff at the same time. Do not resume an agent as the reviewer, and do not give the reviewer your conclusions.
4. Decide on each finding, and send the accepted ones to one executor.
5. If the review led to an edit, give the guardian one last bounded pass over what changed since its review, including the docs. Have the reviewer confirm the fixes for its own findings.

### 5. Verify

1. Run every check again on the final files, in conditions as close to production as you can get.
2. Count a check as evidence only if its result depends on the thing it checks. The same check must show the defect without the fix and pass with it.
3. Check what should have stayed the same, as well as what should have changed.
4. Ask your advisor for a last look, and check its claims before you act on them.

### 6. Learn

1. Have the observer write its report. Verify any defect it finds in the change, then fix it.
2. Hold each proposal for a shared skill against "Improving this skill" yourself, and drop those that fail. No such proposal is the normal result.
3. Complete the run report and the ledger.

### 7. Finish

1. Confirm that nothing the crew started is still running, and that nothing temporary it created is left. Touch nothing else.
2. Report to the user:
   - the outcome, the checks you ran, and what is still open
   - every place where the code drifts from existing patterns, with the reason
   - the proposals that are left, if any, each with its evidence and its exact destination
   - the decisions the user must make
3. Ask before you commit, push, open a pull request, or remove anything the crew did not create.
4. Apply only the proposals that the user approves, then update the ledger.

## Improving this skill

This skill describes how a team works together: what each role is for, what it hands to the others, and what keeps its judgment independent. It serves every kind of software work, so it must not favor one. Expect changes to be rare.

A proposal must pass every test:

1. **It is about teamwork.** It changes a role, a handover, the order of the work, or what counts as evidence. A lesson about a technology, a tool, a kind of product, or a testing technique does not belong here.
2. **It holds anywhere.** Name two kinds of work that are far from this run and from each other, and say what goes wrong in each without the rule. If an example feels forced, the proposal fails.
3. **The skill was at fault.** The agents followed it and the work still went wrong. An ignored rule or a slip is not a reason for a new rule.
4. **It happened more than once.** The ledger shows the same cause in a run of another project. Until then, note it there and do not propose it. A proposal that only removes or shortens a rule does not need this.

Word it without the technology, the product, or the events of the run. Sharpen, merge, or delete a rule before you add one.

Change this skill only when the user asks, or through a proposal in the ledger that the user approved. Hold a proposal for any other shared skill to the same tests, with that skill's subject in place of teamwork.
