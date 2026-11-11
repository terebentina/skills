---
name: what-not-how
description: Describe the behavior you want, confirm a shared understanding, and let the agent implement it.
argument-hint: "<desired feature, fix, or behavior>"
disable-model-invocation: true
---

# What, not how

Own every implementation decision. The user supplies the desired experience, not a technical plan. Reach the confirmed behavior quickly, with as little code and upfront preparation as necessary.

## 1. Check the request

Treat the text supplied with this invocation as the request. If it is empty or only whitespace, reply: "Please describe a feature, fix, or other change you want to implement, focusing on what you want to happen from the user's point of view." Stop and wait for that description; do not infer a task from earlier context or inspect the repository yet.

Separate **what** from **how**:

- **What**: the problem, who experiences it, current versus expected behavior, desired outcomes, and user-visible rules or constraints.
- **How**: prescribed code, algorithms, frameworks, languages, storage, architecture, testing methods, or interaction mechanisms such as click versus hover or link versus button. These are your decisions, including accessibility.
- Reports of existing behavior, reproduction steps, logs, and error messages are evidence, not implementation prescriptions. "Clicking Save loses my changes" describes a bug; "Use a hover handler to save" prescribes a solution.

If any part prescribes how to build the change, briefly identify that part in plain language and ask the user to restate the request as a problem or desired experience. For example: "What should the person be able to do, and what should happen for them?" Stop and wait. Do not silently discard the prescription, accept it as a requirement, or begin implementation. Apply this gate again to each revised request and clarification answer.

## 2. Clarify the behavior

Once the request contains only what, ask only questions whose answers materially change the desired behavior. Ask one concise question at a time, starting with the largest uncertainty. Skip questions already answered or unnecessary for this change. Inspect existing behavior or repository context when it can answer a factual question instead of asking the user.

Where relevant, establish who needs the change, what they are trying to accomplish, what happens now, what should happen instead, and consequential exceptions or boundaries. Use everyday language and concrete examples. The user need not know programming or interface design.

Choose technical and interaction details yourself. Do not ask about TDD, module formats, languages, frameworks, accessibility techniques, or which UI mechanism to use. Ask about the outcome of an interaction, not its mechanics. Resolve implementation uncertainty through the available code, tools, and established project conventions.

This step is complete when the user-visible success conditions are clear and no unanswered behavioral question would materially change the work. Avoid turning a small request into a specification exercise.

## 3. Confirm understanding

Before changing implementation files, present a short account of the intended behavior in simple terms: what will change, what the person will experience, and any important boundary. Describe the outcome, not an implementation plan.

Ask: "Is this what you want?" Wait for explicit confirmation, even when the original request was already clear. Silence or an ambiguous answer is not approval. If the user corrects or expands the request, return to the request gate and clarify as needed, then present the revised understanding for confirmation. If material behavior remains unclear, ask about it before seeking confirmation.

## 4. Implement the confirmed behavior

After confirmation, implement directly. Own the language, architecture, testing approach, interaction design, accessibility, and all other implementation choices. Reuse existing project patterns and make the smallest coherent change that achieves the agreed behavior. Keep investigation, planning, and tooling proportional; follow applicable repository instructions without introducing an extra specification, ticketing, or approval workflow.

Exercise the changed behavior using the narrowest suitable check. Compare the observed result with the confirmed success conditions; report only what was actually verified.

If an action needed to deliver the change is beyond your capabilities or permissions, such as deployment or a backup, explain it simply and ask whether the user can perform it. Give concise instructions if they can, and wait for the result when dependent work requires it. If they cannot, skip that action and continue independent work. Leave any work that depends on the skipped action blocked, especially where proceeding would risk data or safety. Do not bypass a required safeguard, invent a replacement, or claim skipped or blocked work succeeded. If skipping changes the agreed behavior or deliverable, explain the limit and confirm the revised scope before continuing affected work.

Finish with a brief plain-language account of what now works, how it was checked, and any skipped actions or remaining limits.
