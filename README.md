# Skills

Portable [Agent Skills](https://agentskills.io/specification) for project discovery and repository guidance. Each skill works independently. No build step, scripts or additional runtime dependencies are required.

## Catalogue

| Skill | When to use it | Result |
| --- | --- | --- |
| [agents-md](skills/agents-md/SKILL.md) | You want to create, review or maintain `AGENTS.md` files. | Focused repository instructions or a review with recommended changes. |
| [discover](skills/discover/SKILL.md) | You have an idea or problem but need to clarify the need, requirements and boundaries before design. | A concise alignment checkpoint for your confirmation, not a design or implementation plan. |

## Install in pi

With [pi](https://pi.dev/) and Git available, replace `OWNER` with the GitHub account or organisation hosting this repository:

```sh
pi install git:github.com/OWNER/skills
```

This installs the collection across projects. For one project instead, run `pi install --local git:github.com/OWNER/skills` from that project. Run `/reload` in an active pi session after installing or updating.

## Use discover

Invoke explicitly for predictable loading:

```text
/skill:discover People keep missing important notifications. Do we need a dashboard?
```

Or start with `/skill:discover` and supply the idea when asked. Answer normally between turns. The agent investigates relevant context, challenges assumptions and asks one question at a time. Confirm or correct the alignment checkpoint. Confirmation ends discovery; request design or implementation separately.

Pi can also select a skill by its description, but automatic activation depends on the model. Read-only discovery is an instruction, not a sandbox. Use harness permissions to enforce access restrictions.

## Manage the collection

| Action | Command |
| --- | --- |
| List packages | `pi list` |
| Update this collection | `pi update git:github.com/OWNER/skills` |
| Choose enabled resources | `pi config` |
| Remove this collection | `pi remove git:github.com/OWNER/skills` |

Use the same scope as installation. Unpinned installs follow the default branch on update. To pin a reviewed revision, append `@COMMIT` to the install source, replacing `COMMIT` with the full commit hash. Review changes before updating.

For local development, run `pi install ./skills` from the parent of a checkout named `skills`, then `/reload` after edits. Avoid installing both local and remote copies of the same skill.

## Install one skill or use another harness

Copy the entire directory of the chosen skill (e.g. `skills/agents-md/` or `skills/discover/`) into a supported skill location. For pi, the resulting file for `discover` can be `~/.agents/skills/discover/SKILL.md` (shared) or `~/.pi/agent/skills/discover/SKILL.md` (pi only). Update manual copies by replacing the directory with a reviewed version.

Other Agent Skills clients can use the same directory. Follow the client's discovery and invocation conventions; `/skill:discover` is pi syntax. Repository maintenance instructions in `AGENTS.md` are not required to run a skill.

## Licence

[MIT](LICENSE)
