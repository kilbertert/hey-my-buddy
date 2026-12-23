# Repository maintenance

Core invariants, workspace/authority contracts, dispatch boundaries, layout, and essential checks for changing `hey-my-buddy`. Detailed verification matrices, storage/harness checklists, and documentation rules live in `docs/maintenance/`. Product usage belongs to [SKILL.md](skills/hey-my-buddy/SKILL.md) and [docs/reference/](docs/README.md); this file carries no user-specific model, harness, quota, or workflow choices.

## Multi-Agent Dispatch Role Boundary

- **Same-session, same-harness collaboration**: use the harness's native subagents (or direct single-session tools) when work stays within the current session, harness, model, and checkout.
- **Cross-model, heterogeneous-harness, or isolated-checkout delegation**: use `hey-my-buddy` when delegating bounded work to another model or harness, or when parallel writers need isolated managed checkouts (`worktree`), durable blackboard state, and explicit Host verification and acceptance.

## Core Authority and Execution Invariants

Read [architecture](docs/reference/architecture.md) and [ADR-007](docs/decisions/007-neutral-core-and-single-current-contract.md) before changing ownership, persistence, worker, routing, or recovery contracts; current source and ADR-007 supersede historical design docs.

- **Service and execution ownership**: the Python service owns authoritative SQLite state and starts one execution process per admitted attempt; each execution process owns its native child handles and durable receipt and calls the service over named C-Two operations ([ADR-031](docs/decisions/031-one-process-per-execution.md)). Large work-sized facts pass as private files referenced by location and digest to keep IPC bounded.
- **Host, Worker, Lead, and Router authority**: the submitting session acts as Host with no per-run control credential ([ADR-032](docs/decisions/032-host-interface-delegation-loop.md) decision 3) and owns authorization, boundary resolution, integration, and `accept`/`conclude`. Worker and Lead calls stay confined to their execution credentials: a Worker runs attempt-scoped turns and cannot create micro tasks or accept results; a Lead ([ADR-026](docs/decisions/026-delegation-authority.md)) holds Host authority only over micro tasks owned under its delegated micro task, never granting delegation authority or changing shared settings. A Router holds no direct blackboard credential and returns only a bounded structured answer validated by the blackboard. No Host-facing operation admits the model-free `command` test adapter; Hosts delegate only through micro tasks ([ADR-007](docs/decisions/007-neutral-core-and-single-current-contract.md)).
- **Identity, atomicity, and stop evidence**: preserve task/attempt identity, idempotency, transaction/event atomicity, one answer per request or artifact, fixed artifact bindings, and actual shutdown evidence. Unknown never means stopped, and unconfirmed stop never authorizes deletion or checkout reclamation.
- **Explicit `checkout`, `writeScope`, and `accept` contracts** ([workflow](docs/reference/workflow.md), [workspace-lifecycle](docs/reference/workspace-lifecycle.md)):
  - **Workspace ownership (`checkout`)**: Host and Worker edits require explicit workspace ownership; Git is the single source of truth for checkouts and seals ([ADR-002](docs/decisions/002-host-directed-assistance-and-workspaces.md)). Parallel writers use isolated `checkout: "worktree"`; `checkout: "existing"` is only for sequential work in the Host's checkout; `checkout: "none"` runs in `cwd` with no sealing or `writeScope`.
  - **Scoped writes (`writeScope`)**: writable Git checkouts (`access: "write"` or `"full"`) require a narrow `writeScope`; read access and `checkout: "none"` forbid `writeScope`. `continue` changes `access` or `writeScope` only for future turns after confirmed lineage stop—never retroactively authorizing a refused seal—and out-of-scope edits block sealing or open a `workspace-scope-violation` boundary. Sealed snapshots and digest-bound artifacts are never rewritten.
  - **Host review (`accept` and `conclude`)**: the Host owns actual integration; a Worker completion message, patch, or RPC reply is never acceptance. `accept` binds the exact `artifactId` and review `note` to either a verified Git `target` (three-way verification against original fixed input and `beforeCommit`, with `adjusted: true` if modified) or a non-empty `notRequired` reason (mandatory for `checkout: "none"`). `conclude` ends unaccepted work only after confirmed lineage stop, settled conflicts/continuations, and sealing unsealed writable changes as an independent Host partial output. Managed checkout reclamation requires verified allocation/lock/seal proof and confirmed stop of the whole lineage.
- **Single distribution, 0.x strictness, and harness boundary**: the shared `hey-my-buddy` skill is the only distribution ([ADR-015](docs/decisions/015-shared-agent-skill-distribution.md)); keep no legacy compatibility facades. While `0.x`, validate once at external or destructive boundaries and fail loudly internally (no fallbacks, repeated checks, or swallowed exceptions); fix defects at the cause and delete replaced code, tests, and docs in the same change after migrating live guarantees. The user's harness runs as-is ([ADR-030](docs/decisions/030-harness-layer-scope.md)): never rewrite user harness homes/settings or toggle native features; tests always use private homes and state directories.

**Component contracts**: before changing stop-evidence checks, SQLite storage/upgrades (floor `0.54.1` / schema `30 -> 43`), `CONTRACT_VERSION` / `0.x` versioning, harness adapters ([ADR-023](docs/decisions/023-harness-integration-principles.md), [ADR-030](docs/decisions/030-harness-layer-scope.md), [harness-integration](docs/reference/harness-integration.md)), or console visuals ([ADR-029](docs/decisions/029-console-frontend-foundation.md)), read [docs/maintenance/component-contracts.md](docs/maintenance/component-contracts.md).

## Layout

- `src/hey_my_buddy/`: two sides ([ADR-025](docs/decisions/025-harness-run-module.md) decision 12)—`blackboard/` (service process, `store/`, `tasks/`, `routing/`, `catalog/`, `evaluation/`, `service/`, owning DB connections) and `buddy/` (`runtime/`, `roles/`, `harnesses/{codex,claude,zcode,dsh}/`), bridged by `protocol/` (C-Two contracts, transport, client, fact formats), plus `cli/`, `console/`, `install/`, and root shared modules (`errors.py`, `home.py`, `locking.py`, `private_dirs.py`). `tests/python/cli/test_repository_hygiene.py` AST-enforces that `protocol/` and root shared modules never import either side and pins remaining cross-side imports (`docs/acceptance/adr025/step5-cross-imports.tsv` is historical only).
- `apps/console/`: React/Vite frontend; built assets are committed under `src/hey_my_buddy/console/assets/`.
- `tests/python/`: Python and cross-component tests mirroring package layout (every test directory must be a package); real-harness probes live only in `tests/probes/`.
- `docs/`: `reference/` (shipped operational contracts), `maintenance/` (maintainer verification, component contracts, doc rules), `decisions/` (ADRs), `acceptance/`, `design/` (backlog), `research/`.
- `packaging/`, `skills/hey-my-buddy/`, `tools/`: runtime asset manifest & skill build, shared Agent Skill (`SKILL.md` + launcher), and source-only tools (`export_board_sample.py`).

## Verification

Run checks from the repo root via `uv`; never start test processes manually or copy the daily board:
- **Focused Python**: `uv run --frozen python -m hey_my_buddy.cli.checks tests/python/<path>` (private roots + teardown).
- **Full suite**: `uv run --frozen python -m hey_my_buddy.cli.checks` (Python + console typecheck/Vitest/asset parity; requires `npm --prefix apps/console ci` on the Node version in `apps/console/package.json`; commit `npm --prefix apps/console run build` when `apps/console/` changes).
- **Console targeted**: `npm --prefix apps/console run typecheck`, `npm --prefix apps/console test`, `npm --prefix apps/console run test:browser`.
- **Isolation**: use `tools/export_board_sample.py` for disposable real-data samples; scrub inherited `HMB_*`, `VIRTUAL_ENV`, and `UV_PROJECT_ENVIRONMENT` when running tests inside a `hey-my-buddy` process; editing source does not update an installed runtime.

**Full matrix & release**: read [docs/maintenance/verification.md](docs/maintenance/verification.md) for the component verification matrix, exit codes (`0`/`1`/`2`/`3`) and `--sweep`, Playwright setup, `export_board_sample.py` guarantees, exact env-var scrub list, `.githooks`, PyPI release steps, and `packaging/build-skill.py`.

## Documentation

- One source line per Markdown prose paragraph; preserve structural newlines.
- Use [CONTEXT.md](CONTEXT.md) domain language ([ADR-013](docs/decisions/013-buddy-roles-and-blackboard-terminology.md)) and never commit machine-local paths (checked by `test_documentation_hygiene.py` and `test_repository_hygiene.py`).
- Update the owning `docs/reference/` page first, then entrypoint summaries (`docs/README.md`, READMEs, `SKILL.md`); record actual verification in `docs/acceptance/` and state unverified boundaries explicitly.

**Authoring rules**: read [docs/maintenance/documentation.md](docs/maintenance/documentation.md) before authoring ADRs, acceptance records, `docs/design/backlog.md` updates, `docs/research/` notes, or harness behavior statements.
