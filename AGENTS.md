# Agent instructions

This repository contains portable, independently reusable Agent Skills.
Optimise for effective agent behaviour, contextual relevance, low context
overhead and straightforward maintenance.

## Repository conventions

- Follow the Agent Skills specification: https://agentskills.io/specification
- Place each skill in `skills/<name>/SKILL.md`. Match the directory and
  frontmatter names using lowercase, hyphen-separated words.
- Keep skills independently usable. Use relative paths for bundled resources.
- Prefer standard Markdown and native harness capabilities. Introduce scripts,
  dependencies, harness-specific features or supporting files only when they
  solve a demonstrated problem.
- Keep installation instructions and the skill catalogue in `README.md`.
  Keep workflow instructions in their respective skills.

## Writing and maintaining instructions

Apply these principles to `AGENTS.md`, skills and supporting instructions.

- Include guidance that materially changes behaviour, supplies non-obvious
  knowledge or prevents consequential mistakes. Omit generic advice and
  information the agent can readily establish.
- State the intended outcome, relevant constraints and decision boundaries.
  Use direct, specific instructions with observable success conditions.
- Prescribe procedures only where their sequence or execution matters.
  Otherwise, preserve the agent's judgement.
- Put guidance at the narrowest applicable scope. Reference supplementary
  material when relevant rather than requiring it to be read unconditionally.
- Maintain one authoritative location for each requirement. Resolve
  contradictions and remove redundant, obsolete or ineffective instructions.
- Preserve the original intent, essential methodology, interaction contract
  and termination criteria when adapting or refining a workflow.
- Prefer revising an existing instruction to appending another rule.
  Do not generalise isolated failures without establishing their cause.

## Skill design

- Write descriptions that identify what the skill does and when to use it.
  Distinguish neighbouring workflows where unintended activation is plausible.
- Keep essential instructions in `SKILL.md`. Move genuinely optional or
  specialised detail into `references/`.
- Treat the specification's guidance of fewer than 500 lines and approximately
  5,000 tokens as an upper design guideline, not a target.
- Avoid assumptions about a particular model, harness, tool name, operating
  system or local environment unless the workflow requires them.
- Distinguish behavioural instructions from permissions and enforceable
  restrictions. Do not promise guarantees the skill cannot provide.

## Evidence and validation

- When behaviour depends on a changing specification, model capability or
  harness feature, verify the relevant current primary documentation or
  implementation. Distinguish documented behaviour from observed behaviour.
- For material instruction changes, identify the behaviour being improved.
  Assess representative cases, relevant failure modes and unintended effects.
  Compare against the previous version or an unguided baseline when practical.
- Check activation and non-activation where relevant, not just output quality.
  Consider unnecessary context, tool calls and interaction overhead.
- Validate changed metadata, resource paths and affected documentation.
  Report what was actually checked and any remaining limitations.

## Public repository hygiene

- Use generic examples and placeholders. Exclude personal information,
  credentials, private references and machine-specific configuration.
- Review material intended for publication, including attribution and
  redistribution rights. Never copy local agent configuration, session
  transcripts or private project content into this repository.
