---
name: unify-services
description: Sweep sibling services for code they should share, and file the opportunities the user approves as tickets. Use only when the user asks for a sweep.
argument-hint: "[services, folder, or area to sweep]"
disable-model-invocation: true
---

# Unify services

Find code that sibling services each carry their own copy of, and propose one shared home for it.

Similar code is only a lead. A **candidate** is one rule or mechanism that must stay the same in at least two live services, with evidence that it should. Two services that happen to look alike today, but change for different reasons, are better apart.

Change no project file. Write to the issue tracker only after the user approves.

The issue tracker and triage labels should have been provided to you. If `docs/agents/issue-tracker.md` is missing, tell the user to run `/terebentina:setup` and stop.

## Process

### 1. Decide what to compare

Use the services, folder, or area the user named. Otherwise take every service in the workspace.

1. List the services and the shared libraries. For each service, note its language, its last real change, and the version of each shared library it installs.
2. Compare the git remotes of the checkouts. Several checkouts of one remote are one codebase: use the one on the main branch, or ask.
3. Leave out services that are retired, experimental, or being replaced. Names such as `foo2` next to `foo3` are a hint, not proof: check the deployment config and the history. If you cannot tell which one is live, ask.
4. Read the glossary, the ADRs, the coding standards, and `.out-of-scope/` if it exists. Do not reopen a decision recorded there without new evidence.

Tell the user which services are in and which are out, with the reason, then continue. Wait only if you had to ask something.

### 2. Search by area

Split the search by area, not by service, so that one reader sees every version of the same thing:

- clients and connections
- settings and startup, shutdown, health checks
- logging, metrics, and errors
- retries, batching, and queues
- storage access and indexes
- domain rules, types, and validation
- test helpers and build config

Drop areas that do not apply, and combine small ones. Give each area to a read-only subagent, with the service list and library versions from step 1 and the evidence list from step 3. Run them in parallel when the host allows it. Without subagents, work through the areas yourself.

Weigh domain rules above plumbing. Two services that disagree on a business rule produce wrong results, while two copies of a small helper cost little.

### 3. Prove each candidate

Open the cited code yourself. A subagent's report is not evidence. For each candidate, establish:

- **Where:** `file:line` in each service that has a copy.
- **Differences:** what differs between the copies, and whether the history or a comment shows that it is deliberate. A fix that reached one copy and not the others is the strongest evidence for sharing. Report it as a possible bug too.
- **Reason to share:** what goes wrong if the copies drift, or which past changes had to be made more than once.
- **Kind:** the cheapest one that works:
  1. **Adopt:** a shared library or an installed dependency already does this. Check the version that each service installs. If the helper arrived in a later version, the upgrade is part of the work.
  2. **Extract:** no shared version exists. Name the copy to start from and the library or package it belongs in. Prefer an existing home over a new package.
  3. **Share the data:** the services use different languages. Share a schema, a config file, or test fixtures that each one must pass, not code.
- **Cost:** the services to change, the library releases and upgrades they need, and any behaviour that changes for a service.

Drop the candidate when:

- the shared version would need a flag or an option for each service
- the copies are a few obvious lines
- sharing would make services deploy together that now deploy alone
- the only reason is that the code looks the same

### 4. Check the tracker

Search the tracker for each candidate, including closed tickets. If an open ticket covers it, give its id and do not propose a new one. If it was rejected before, drop it unless you have new evidence, and say what is new.

### 5. Report and ask

Rank the candidates by what drift would cost, then by the cost of the change. Show at most ten in full, and list the rest by title. Finding none is a good result, so do not pad the list.

For each one give a title and the facts from step 3. Then list:

- possible bugs found on the way
- candidates you dropped that a reader would expect to see, with a one-line reason
- the areas and services you did not check

Ask which candidates to file. Then stop until the user answers.

### 6. File the approved candidates

Publish one ticket per approved candidate, as `docs/agents/issue-tracker.md` describes. Use the type for an enhancement and the `needs-triage` role: the user approved the idea, not yet a design. If `docs/agents/triage-labels.md` is missing, file without a label. File a possible bug as its own ticket, and only if the user approved it.

```markdown
## Opportunity

<the rule or mechanism, and what goes wrong while each service has its own copy>

## Where it lives now

Seen at <repo>@<short commit>, one per repo.

- <service>: `file:line`, <what differs>

## Proposal

<adopt, extract, or share the data; the shared home; the copy to start from>

## Behaviour to keep

<deliberate differences, and any behaviour that changes for a service>

## Rollout

<library release and upgrades, then the services in order, one at a time>

## Done when

- [ ] Each listed service uses the shared version, and its own copy is gone
- [ ] <the check that would catch a behaviour change in a service>
```

Paths are allowed here because the locations are the finding. The commit tells a later reader what they referred to.

If the user rejects a candidate for a lasting reason and the `triage` skill is installed, offer to record it in `.out-of-scope/` in the format that skill defines, so that the next sweep does not propose it again. With no ticket to cite, name the sweep and its date under "Prior requests".

Report the ticket ids and stop. Splitting a ticket into work for each service is a job for `to-tickets`.

## Boundaries

- Use `improve-codebase-architecture` for the structure inside one codebase.
- Use `subtractive-review` for code that nobody needs.
- Use `code-review` for duplication that a diff adds.
