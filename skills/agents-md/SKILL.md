---
name: agents-md
description: Create, review and maintain AGENTS.md files. Use when drafting, auditing, refining or updating repository instructions for AI agents, not when merely following them during another task.
---

# AGENTS.md

Improve agent decisions with the least persistent context. Start by asking
what can be removed, consolidated or simplified. Trust capable agents to
reason, explore the repository and apply sensible defaults.

## Establish scope and evidence

Identify the requested outcome, affected work and existing instructions.
Use project documentation, configuration, code and workflows to resolve
material uncertainty before asking the user. If placement or precedence
depends on how the target agent loads instructions, verify that behaviour.

Distinguish requirements from observed conventions. One implementation
does not establish a policy. Before adding a rule after a failure, identify
what went wrong and whether different guidance would have prevented it.

## Decide what earns its place

Apply the same test to existing and proposed instructions: what would a
capable agent likely get wrong, overlook or repeatedly spend significant
effort rediscovering without this guidance?

Keep an instruction only when the expected benefit justifies its persistent
context, additional work and restrictions on judgement.

- Remove generic advice, obvious conventions, temporary details and
  information readily available from authoritative sources, unless
  overlooking it would be costly.
- Consolidate overlapping guidance. State each requirement once, at the
  narrowest scope that reaches agents before they need it.
- Prefer a brief pointer to authoritative guidance over reproducing it.
  Keep prerequisites visible before they matter.

Remove a project requirement only with evidence it no longer applies.
Silence in newer documentation is not enough.

## Write and revise

Prefer deletion or consolidation to rewriting, and revision to adding
another rule. Preserve the strength, conditions and exceptions of each
requirement.

State when guidance applies and the intended outcome. Explain why when
it changes how to apply the rule. Prescribe steps only when execution or
order matters. Use examples only when they clarify a decision more
economically than prose.

Reassess workarounds as projects and agent capabilities evolve. Do not
retain instructions solely to compensate for limitations that no longer
apply.

Instructions do not grant permissions or guarantee compliance. Flag hard
requirements that rely solely on agent compliance.

## Deliver and verify

- **Create:** Draft the smallest useful set of supported instructions.
  Do not invent rules to fill a template.
- **Review:** Prioritise opportunities to remove, consolidate or simplify
  guidance. Report material findings and their behavioural consequences.
  Do not edit unless requested.
- **Maintain:** Prune affected guidance before adding to it. Preserve
  unrelated requirements.

Verify claims, commands and references. Check for conflicts, omissions and
unintended changes in meaning. For material changes, consider a task where
the guidance should affect behaviour and one where it should not. Where
practical, compare against previous or unguided behaviour, including extra
work or user intervention.

Report the result, what you verified and any material uncertainty.
