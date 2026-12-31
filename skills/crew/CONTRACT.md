# The contract

The contract holds what the executors cannot settle with each other. Write only decisions and constraints, not an implementation.

## Contents

- **Behavior:** what the change does, what stays the same, its settings and defaults, and what happens on failure.
- **Limits:** a number for time, memory, and size, or the name of the agent that must choose and report one.
- **Formats:** every shape that is stored, published, or used by something outside the change, with its exact names and types. These are the most expensive to change later.
- **Boundaries:** the modules, and the signatures between them.
- **Ownership:** exactly one owner for each file, including docs, configuration, and shared tests.
- **Shared rules:** if two parts need the same rule, one owner and the name of the exported function.
- **Test ownership:** which agent covers each behavior, so that two agents do not write the same test.
- **Deviations:** where the contract overrides the ticket or an existing pattern, and why.

## Before you freeze it

- Each name agrees with the glossary, above all the names that are expensive to change later.
- Everything it relies on exists in the version in use and holds at the real scale, or is listed as new.
- Each acceptance criterion in the ticket has an owner.
- Each item that the catalogue marks as not analysed or not checked has an outcome: settled by a probe, rejected with a reason, or recorded as a risk.

A rule added after the freeze gets the same check.
