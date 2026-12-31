# Terebentina agent skills

This repository contains reusable skills for planning, research, design, diagnosis, and delivery.
Most skills started from Matt Pocock's work and include changes for this workflow.

The shared `SKILL.md` files use host-neutral instructions. Product-specific metadata stays in separate integration files.

## Install in Codex

Add this repository as a plugin marketplace:

```bash
codex plugin marketplace add terebentina/skills
```

Start Codex and run `/plugins`. Install the `terebentina` plugin, then start a new session.

## Install in Claude Code

```bash
claude plugins marketplace add terebentina/skills
```

## Install in another Agent Skills host

```bash
npx skills@latest add terebentina/skills
```

## What, not how

Run `/what-not-how <desired change>` to describe an outcome rather than implementation instructions.
The skill asks only about behavior, confirms its understanding with you, then implements the change.
It runs only when explicitly invoked. With no description, it asks you to provide one.

## Crew

Run `/crew <ticket or description>` to build one risky or cross-cutting change with several agents.
Executors write the code and each has an advisor. A guardian checks it against existing patterns, a reviewer looks for defects, and an observer watches how the crew works together.
The skill serves any kind of software work. A run proposes a change to it only for a teamwork problem that more than one project has shown, so most runs propose none.
Whichever agent starts another one chooses its model and effort.
It runs only when explicitly invoked. Run `/setup` in the repo first to choose where the crew keeps its run notes and its list of proposed improvements.

## Unify services

Run `/unify-services [services, folder, or area]` to find code that sibling services each carry their own copy of.
It compares only live services, checks each finding against the code and its history, and reports what is worth sharing.
It files a ticket in your issue tracker for each one you approve, and changes no code.
It runs only when explicitly invoked. Run `/setup` in the repo first to choose the issue tracker.

## Thanks

Thanks to [Matt Pocock](https://github.com/mattpocock) for his teaching and original skills.
