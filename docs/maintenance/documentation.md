# Documentation Authoring Rules

This guide holds the repository's documentation standards routed from [AGENTS.md](../../AGENTS.md). Mechanical terminology, link, ADR, and path-hygiene rules are enforced by `tests/python/cli/test_documentation_hygiene.py` and `tests/python/cli/test_repository_hygiene.py`.

## Formatting, Terminology, and Ownership

- **One line per prose paragraph**: each Markdown prose paragraph occupies a single source line; preserve structural newlines around headings, lists, tables, and fenced blocks.
- **Domain language**: follow [CONTEXT.md](../../CONTEXT.md) ([ADR-013](../decisions/013-buddy-roles-and-blackboard-terminology.md)). Host and Worker buddies act only through the blackboard, and "Buddy" never names the product, the blackboard, or a runtime.
- **Developer vs. user**: records, decisions, and the backlog call the person who builds the project and sets its direction 开发者 / the developer, and reserve 用户 / the user for whoever uses the product. What was decided, asked for, reported, or authorized—and on whose machine something happened—is the developer's; what the product offers, asks, or leaves to its owner is the user's.
- **Owning reference first**: keep setup instructions independent of temporary branches. `README.md` and `README.zh-CN.md` stay concise and maintain language parity. Detailed commands belong in their owning reference under `docs/reference/`, routed from [docs/README.md](../README.md) and [skills/hey-my-buddy/SKILL.md](../../skills/hey-my-buddy/SKILL.md); update the owning page first, then entrypoint summaries when behavior changes.
- **Public docs vs. user preferences**: public docs and the shared skill describe product behavior for any user and carry no single user's model, harness, quota, or workflow choices; those live in the user's console settings or a specific task's instructions.

## Decisions, Acceptance, Backlog, and Research

- **ADRs (`docs/decisions/`)**: every considered alternative states its strongest case before giving the reason it was not chosen, and the consequences section names costs alongside gains. Every `ADR-NNN` mention across the repository must match an existing `docs/decisions/NNN-*.md` file.
- **Acceptance records (`docs/acceptance/`)**: record actual observed verification only; never present a draft or a Worker's completion message as acceptance. State verification boundaries explicitly in public docs so any unverified, partially wired, or install-pending capability is named as such rather than described as working.
- **Backlog (`docs/design/backlog.md`)**: holds only open problems not yet in implementation. Remove an entry in the same change that promotes it to an ADR or reference or records its acceptance in `docs/acceptance/`.
- **Research notes (`docs/research/`)**: record investigations of external projects, papers, or products as one dated note per question following `docs/research/README.md`: the question, what was read and how far, the facts in our own words with their basis, what was taken and what was not, and what would make the note stale. Carry no code from another project and no address of its repository or internal files. Write implementations from the note and decision, never from external source; reuse external code only through a licensed library or framework added as a dependency. Decisions cite the note instead of repeating the survey.

## Machine Privacy and Harness Attribution

- **No machine-local paths**: records, fixtures, and saved evidence express locations with `~` or placeholders, never an absolute home directory or a machine's project directory layout. `tests/python/cli/test_repository_hygiene.py` fails whenever any tracked file contains the running machine's home path or two-level project layout.
- **Harness behavior attribution**: any statement about how a harness behaves names its form (CLI or app) and the version it was observed on, unless the behavior holds for every form.
