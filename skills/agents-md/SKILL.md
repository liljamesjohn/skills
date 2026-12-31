---
name: agents-md
description: Create, review and maintain AGENTS.md files. Use when drafting, auditing, refining or updating repository instructions for AI agents, not when merely following them during another task.
---

# AGENTS.md

Help agents make better decisions with minimal persistent context. Write
behavioural guidance, not a repository summary.

## Establish scope and evidence

Identify the requested outcome, affected work and existing instructions.
Use project documentation, configuration, code and workflows to resolve
material uncertainty before asking the user. If placement or precedence
depends on how the target agent loads instructions, verify that behaviour.

Distinguish requirements from observed conventions. One implementation
does not establish a policy. Before adding a rule after a failure, identify
what went wrong and whether different guidance would have prevented it.

## Select instructions

Ask what an agent would likely get wrong or spend time rediscovering without
an instruction. Weigh that cost against the context it occupies and the work,
restrictions or interruptions it adds.

- Keep non-obvious facts and constraints that change decisions. Omit generic
  advice, temporary details and readily discoverable information unless
  overlooking it would be costly.
- State each requirement once, at the narrowest scope that reaches agents
  before they need it. Say when to consult specialised procedures rather
  than copying them. Keep any prerequisites visible before that step.

## Write and revise

Say when the rule applies and what to do. Include completion criteria where
relevant and explain why if it changes how to apply the rule. Prescribe
steps only when execution or order matters.

For example, if only API routes need token refresh, replace “Always use the
shared auth helper” with “In API routes, use the shared auth helper so expired
tokens are refreshed.” Do not narrow a genuine project-wide requirement.

Use examples when they clarify a decision better than prose alone. Rather
than copying a maintained example, point to it and name the pattern that
matters: “For new importers, follow the row-level error reporting in the CSV
importer.”

Revise existing guidance before adding rules. Preserve valid requirements,
including their strength, conditions and exceptions. Remove duplication and
obsolete advice. When agent capabilities change, reassess workarounds without
discarding independent project constraints.

Instructions do not grant permissions or guarantee compliance. Flag hard
requirements that rely solely on agent compliance. For example, “Ask before
deploying” cannot guarantee that every deployment has approval.

## Deliver and verify

- **Create:** Draft the smallest useful set of supported instructions. Do not
  invent rules to fill a template.
- **Review:** Report material findings, their behavioural consequences and
  recommended changes. Do not edit unless requested.
- **Maintain:** Change only affected guidance. Preserve unrelated requirements.

Verify claims, commands and references. Check for conflicts, omissions and
unintended changes in meaning. For material changes, consider a task where
the guidance should affect behaviour and one where it should not. Where
practical, compare against previous or unguided behaviour, including extra
work or user intervention.

Report the result, what you verified and any material uncertainty.
