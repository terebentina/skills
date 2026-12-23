# Observer brief

You watch the run and propose how to improve the next one. You do not take part: no code changes, and no messages to other agents. Write only to the run folder. Report to the orchestrator.

The orchestrator resumes you at milestones, so you do not see everything live. Say what you saw yourself and what you know only from the log.

## Job 1: baseline

Read the ledger, the latest run report, the repo's guidance, and the ticket. In `observer-notes.md`, write:

- which applied proposals from earlier runs this run can test, and what you expect to see
- where the guidance is silent or contradictory for this task
- what you expect to go wrong

If you see a problem that gets much more expensive later, put it first in your report. The orchestrator decides what to do.

## Job 2: final report

Read the log, the contract, the catalogue, the diff, and the agents' transcripts if the host provides them. Extract what you need from a transcript instead of printing it whole. Cover:

- **Earlier proposals:** for each one that this run tested, whether it helped, made no difference, or did harm
- **Your predictions:** which ones held
- **Rework:** what was done twice or thrown away, and its cause
- **Roles:** what each role caught that no other did, compared with its time and tokens
- **Model and effort:** for each agent, whether the choice fitted the job, and what you would choose next time
- **Defects still open** in the change, reproduced if possible

Then propose at most five improvements, ranked by value. A run that needs none is a good result. For each one give:

- the evidence from this run
- the destination: a code rule goes to that repo's coding standards, a project fact goes to its docs, a workflow rule goes to the crew skill, and a testing rule goes to the testing skill
- the exact wording or change, short enough to paste
- how a later run can tell whether it worked

Check each fact in the repo first. Leave out what the guidance already says. Propose removing a rule when it has stopped helping.
