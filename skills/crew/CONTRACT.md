# The contract

The contract holds what the executors cannot settle with each other. Write only decisions and constraints, not an implementation.

## Contents

- **Behavior:** what the change does, what stays the same, its settings and defaults, and what happens on failure.
- **Limits:** a number for time, memory, and size, or the name of the agent that must choose and report one.
- **Formats:** every stored or published shape with its field names, index names, and types. These are the most expensive to change later.
- **Boundaries:** the modules, and the signatures between them.
- **Ownership:** exactly one owner for each file, including docs, manifests, lockfiles, and shared tests.
- **Shared rules:** if two parts need the same rule, one owner and the name of the exported function.
- **Test ownership:** which agent covers each behavior, so that two agents do not write the same test.
- **Deviations:** where the contract overrides the ticket or an existing pattern, and why.

## Before you freeze it

- Each name, above all each stored field name, agrees with the glossary.
- Each helper that it requires exists in the installed version, or is listed as new.
- Each required helper or method also works at the real data size.
- Each acceptance criterion in the ticket has an owner.
- Each item that the catalogue marks as not analysed or not checked has an outcome: settled by a probe, rejected with a reason, or recorded as a risk.
- A probe of a handover, rebalance or shutdown ran with work in progress and new input arriving, and the instance under test both lost and gained work.
- If a library version changes, a comparison of how both versions report failures shows that none became silent.

A rule added after the freeze gets the same check. If it blocks or delays input, say for each gesture what happens to one that starts inside the window.
