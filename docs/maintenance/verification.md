# Verification, Isolation, and Release

This guide holds the full component-specific verification matrix, test isolation rules, branch protection setup, and release procedures routed from [AGENTS.md](../../AGENTS.md).

## Component Verification Matrix

Use `uv` from the repository root and never start test processes by hand; `hey_my_buddy.cli.checks` provisions private state and runtime roots and runs teardown checks automatically.

| Change scope | Required checks | Notes |
| --- | --- | --- |
| Bounded Python module or test change | `uv run --frozen python -m hey_my_buddy.cli.checks tests/python/<path>` | Runs only the named Python test files or packages with full private roots and teardown. |
| Bounded leaf console module or view (`apps/console/`) | `npm --prefix apps/console run typecheck`, `npm --prefix apps/console test -- <files>`, `npm --prefix apps/console run test:browser -- <files>`, plus cross-boundary tests (`tests/python/console`, `tests/python/cli/test_repository_hygiene.py`) | Commit `npm --prefix apps/console run build` whenever `apps/console/` changes so `src/hey_my_buddy/console/assets` stays in sync. |
| Documentation or ADR change | `uv run --frozen python -m hey_my_buddy.cli.checks tests/python/cli/test_documentation_hygiene.py tests/python/cli/test_repository_hygiene.py tests/python/cli/test_skill_workflow.py` | Verifies `CONTEXT.md` terminology, relative Markdown links, `ADR-NNN` targets, no machine-local paths, and skill packaging links. |
| Shared foundations, contracts, stored forms, PR final verification, or release | `uv run --frozen python -m hey_my_buddy.cli.checks` and `npm --prefix apps/console run test:browser` | Runs the complete Python suite, console typecheck/Vitest, packaged console asset parity check, and Playwright browser checks. |

## Python Check Runner Details

The complete check `uv run --frozen python -m hey_my_buddy.cli.checks` runs one private subprocess per Python test file using a conservative CPU-based worker count; pass `--jobs N` or set `HMB_CHECKS_JOBS` to adjust parallelism (`1` runs files sequentially). It also runs `tsc --noEmit` and `vitest run` (with one Vitest worker so `--jobs` governs total parallelism) in `apps/console/`, builds the console into its private root, and fails if the packaged assets in `src/hey_my_buddy/console/assets` differ from that build. A run with explicit paths under `tests/python/` executes only those Python tests.

The check runner requires Node.js within the `engines.node` range of `apps/console/package.json` and installed console dev dependencies (`npm --prefix apps/console ci`); it fails rather than skipping when either is missing or incompatible, naming the Node version it found. Prepare console dependencies once with `npm --prefix apps/console ci` using a supported Node version because the preview regression invokes real frontend parsers.

Exit codes from `hey_my_buddy.cli.checks`:
- `0`: tests passed and the private root was removed cleanly.
- `1`: a Python test file or frontend check failed.
- `2`: CLI usage error.
- `3`: tests passed, but teardown was incomplete or could not be observed (such as in a sandbox that blocks process listing); the private root is kept with its evidence, and `uv run --frozen python -m hey_my_buddy.cli.checks --sweep` removes kept roots whose runner has exited.

## Console and Browser Verification

In `apps/console/`, `npm --prefix apps/console run typecheck` checks types across the entire frontend, `npm --prefix apps/console test` runs Vitest (pass specific files after `--`), and `npm --prefix apps/console run test:browser` builds the console into `src/hey_my_buddy/console/assets` and runs Playwright checks in `apps/console/browser/` against the synthetic preview (pass specific check files after `--`). A source install packages `src/hey_my_buddy/console/assets` without running npm, so every change under `apps/console/` must be committed together with `npm --prefix apps/console run build`.

Browser checks need a loopback port and Playwright's headless Chromium, installed once with `PLAYWRIGHT_SKIP_BROWSER_GC=1 npm --prefix apps/console exec -- playwright install --only-shell chromium` so nothing is removed from the machine's shared browser cache.

## Model-Free Execution and Test Safety

The check suite makes no model calls. The `command` adapter exists exclusively as the execution layer's own model-free test execution: tests enqueue a command execution directly through the store (`submit_execution` in `tests/python/support.py`), and the service scheduler picks it up. No Host-facing method or operation admits a `command` execution and product code adds no caller; Hosts delegate only through micro tasks ([ADR-007](../decisions/007-neutral-core-and-single-current-contract.md), 2026-10-17).

Tests use private state directories and runtime roots created by the test harness and never touch the daily board or the user's real harness homes. Checks against a real harness with the user's own configuration belong exclusively under `tests/probes/` and run only on purpose.

The only resource test processes share with the caller is the `uv` cache (`UV_CACHE_DIR` when set, otherwise `uv`'s caller default); install tests need network access only until that cache holds the locked dependencies.

When running tests inside an existing `hey-my-buddy` process, clear all inherited runtime and agent credentials for every test subprocess: `HMB_STATE_DIR`, `HMB_RUNTIME_ROOT`, `HMB_RUNTIME`, `HMB_RUNTIME_IDENTITY`, `HMB_AGENT_CREDENTIAL_FILE`, `HMB_AGENT_CREDENTIAL_FD`, `VIRTUAL_ENV`, and `UV_PROJECT_ENVIRONMENT`. `HMB_DEV_SOURCE=1` alone cannot override a pinned runtime.

A private cold-start test verifies stable interpreter, package, and resource paths even after the source directory is replaced. An installed launcher and service always run from their own pinned runtime copy, never from this checkout: editing source files does not change a running installed service until an install runs.

## Disposable Board Samples (`export_board_sample.py`)

Never copy the daily board or its state directory, in whole or in part. Development that needs real data uses only `uv run --frozen python tools/export_board_sample.py <new or empty directory>`, which reads the daily board read-only (`--source` names another state directory) and writes a disposable private board with these guarantees ([ADR-031](../decisions/031-one-process-per-execution.md) decision 13):
- Holds at most 100 accepted micro tasks and no unfinished execution, together with the inquiry journals of their attempts.
- From a schema 34 or later source, copies the workspace manifests, output records, retained patches, and fixed results referenced by digest; from a schema 35 or later source, includes the projects they belong to and the applied cleanup plans of the selected runs.
- Copies the catalog's current state and every row of the catalog tables present in the source schema (with every buddy disabled so a private service starts no harness until explicitly enabled) plus each catalogued model service's full correspondence history.
- Excludes any run whose checkout the source has not yet reclaimed (as decided by the product's reclamation candidates after upgrading the sample to the current schema), preventing a private service on the sample from planning cleanup of the source's checkouts.
- Output directory must lie outside the source state directory (which also holds managed checkouts), so work inside a managed checkout copies a sample exported elsewhere.
- Preserves the source board's schema (any version from the upgrade floor to current) so the upgrade path brings it to current; delete the sample after use.

## Branches, Packaging, and Releases

`main` changes only through pull requests and is protected on GitHub. Enable the shared hooks once per clone with `git config core.hooksPath .githooks`; `.githooks/reference-transaction` keeps local `main` aligned with fetched `origin/main`.

A release goes out from `main` after the integration branch reaches it through a pull request. Place the `v<version>` tag on the commit that was installed (reachable from `main` via the PR), not on the merge commit, so the published package records the exact same source commit as the installed build. Pushing the tag triggers `.github/workflows/build-distribution.yml`, which packages committed console assets with the pinned build backend for byte-identical distributions across machines; manual workflow dispatch builds without publishing. After publishing, compare the files on PyPI byte for byte against a local build of the tagged commit.

Build the shared skill with `uv run --frozen python packaging/build-skill.py --destination <separate directory>/hey-my-buddy`. Installation and upgrade procedures live in [operations](../reference/operations.md). Keep raw local logs and experiment scripts in the ignored `tmp/` directory.
