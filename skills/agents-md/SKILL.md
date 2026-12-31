---
name: agents-md
description: Create, review and maintain AGENTS.md files. Use when drafting, auditing, refining or updating repository instructions for AI agents, not when merely following them during another task.
---

# AGENTS.md

Optimise for better agent decisions and execution with minimal persistent
context. Treat AGENTS.md as behavioural guidance, not a repository summary.

## Establish scope and evidence

Identify the requested outcome, applicable scope and existing instructions.
Inspect relevant project documentation, configuration, code and workflows
as needed to establish requirements and verify claims.

Distinguish explicit requirements from observed conventions. Do not invent
policies or generalise isolated examples. When addressing a failure, establish
its cause and whether written guidance would prevent it. Resolve material
uncertainty from available evidence before asking the user.

When placement or precedence depends on how an agent discovers instructions,
verify the relevant behaviour rather than assuming it is universal.

## Select instructions

For each proposed or existing instruction, consider what an agent might do
incorrectly, inefficiently or unnecessarily without it. Weigh the benefit
against both persistent context and the work, restrictions or interruptions
it introduces.

- Retain guidance that changes a meaningful decision, supplies non-obvious
  knowledge, prevents a consequential mistake or avoids repeated investigation.
- Omit generic advice, temporary task details and readily discoverable
  information unless the cost of overlooking it justifies explicit guidance.
- Keep instructions at the narrowest effective scope. Maintain one authoritative
  statement of each requirement.
- Reference specialised procedures rather than reproducing them. State when
  to consult them and retain any constraints needed before doing so.

## Write and revise

Use direct, specific language. Make applicability, required behaviour and
completion criteria clear where relevant. Explain why when it changes how
an instruction should be interpreted or applied. Prescribe procedures only
when their sequence or execution matters.

Use examples when they clarify a consequential ambiguity or communicate the
intended behaviour more effectively than prose alone. Prefer references to
representative, maintained examples over duplicating them. Make clear which
aspects matter.

Preserve the intent, strength, conditions and exceptions of valid requirements.
Revise or consolidate existing guidance before adding instructions. Remove
obsolete or redundant material.

Reassess workarounds for earlier agent limitations when relevant capabilities
change. Preserve requirements that remain justified independently of those
limitations.

Do not present written instructions as enforceable permissions or guarantees.
Flag requirements that depend on reliable enforcement but rely solely on
agent compliance.

## Deliver and verify

- **Create:** Draft the smallest useful set of supported instructions. Do not
  fill a template or invent content to make the file appear comprehensive.
- **Review:** Report material findings, their behavioural consequences and
  recommended changes. Do not edit unless requested.
- **Maintain:** Make focused changes to affected guidance. Preserve unrelated
  requirements.

Check factual claims, commands and references against available evidence.
Check for conflicts, omissions and unintended changes in meaning. For material
changes, consider representative tasks where the guidance should affect
behaviour and where it should not. Where practical, compare with previous or
unguided behaviour, including unnecessary work and interaction.

Report the result, what was verified and any material uncertainty.
