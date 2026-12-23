# Component Contracts: Execution Stop Evidence, Storage Upgrades, Harnesses, and Console

This guide holds the detailed component-level maintenance contracts routed from [AGENTS.md](../../AGENTS.md). Read the relevant section before changing execution stop verification, SQLite schema/upgrades/seals, `CONTRACT_VERSION`, harness adapters, or console UI.

## Process Identity and Stop Evidence

Unknown never means stopped, and a bare process id proves nothing because process ids are reused ([ADR-010](../decisions/010-production-workflow-repair-plan.md), 2026-10-14; [ADR-031](../decisions/031-one-process-per-execution.md) decisions 4, 5 and 15). The full execution identity recorded at launch is the evidence:
- On POSIX: the boot session plus the process id and start time of an execution root that leads its own session. A different boot session, or the absence of that root identity with no remaining member of its session, proves the processes ended. Session members are attributed only while the root still holds its process id, so a member first seen after that leaves stop status unknown.
- On Windows (which has no boot session recorded by the product): the process id and start time of the created execution root plus the Job object that root holds. A Job that is gone or empty proves the processes ended.
- A verified execution identity lets the service stop an orphan; an unverified or unknown stop never authorizes checkout reclamation or deletion.

## Storage, Sealing, and Schema Upgrade Chain

Stored data is unambiguous: the meaning of a value never depends on when it was written, structured records get their own table instead of key-value rows, and any change of form occurs in an explicit schema upgrade that converts or clears existing stock; where two forms must coexist, the row states which form it holds.

A change of stored form prunes the tables it touches in the same upgrade: any table or column that nothing reads is dropped, and any column that repeats or can be derived from another stored value is merged or dropped; nothing is kept speculatively for later use. Values frozen as historical evidence of what held when written, and columns required by a key or constraint, are independent facts rather than repetitions; frozen evidence is still removed when what it describes is deleted.

Sealed content is never rewritten: a sealed snapshot and everything bound to it by digest (turn inputs, native checkpoints, receipts, physical seal records) remain as written, so a format change for sealed content applies only to new seals, each declaring its form. Facts whose size grows with work cross from an execution process to the service as a file in private state referenced by location and digest, keeping inter-process messages bounded.

`meta` holds only the board's two scalar values: its schema version and its secret.

Schema upgrade chain rules:
- The source upgrades any board from the upgrade floor to the current schema via a chain of one-version steps; an install runs steps starting from the board's schema, while a brand-new board is created directly in the current form without replaying the chain.
- Each upgrade step owns its own table definitions, constants, and conversion logic and writes its target version without importing the current schema or current application code.
- A step that has run on a real board is never edited: subsequent form changes add a new step, and only an unreleased step that has not run on a real board may be extended.
- The check suite upgrades the fixture board through every step and compares the resulting schema and state against a freshly created board. Every stored form converted or dropped by a step must have stock in the fixture board; any change touching a form absent from the fixture extends the generator in the same change.
- Fixture rows originate from the floor's writers; any form written only by an earlier version and still carried at the floor is derived from a floor-written row, with the derivation recorded beside the fixture.
- The upgrade floor moves only by an explicit decision recorded in [ADR-021](../decisions/021-router-buddy-planes-and-routing-evidence.md), and installs refuse boards below it while naming the release capable of upgrading them. After a release (cut from an installed commit), steps since the previous release may be squashed into one.
- Current upgrade floor recorded beside the fixture board: first release `0.54.1` (tag `v0.54.1`, commit `4de1dd94`, schema `30`), with thirteen steps (`30 -> 31` through `42 -> 43`), all thirteen of which have already run on a real board.

## 0.x Versioning and `CONTRACT_VERSION`

While the version is `0.x`:
- The middle version number increments only when a contract or stored form changes: either the Host-facing contract, or the contract between the service and execution processes together with the fact formats crossing it.
- Any other change that gets installed increments the patch (last) number; changes to documents or tests alone increment none.
- `CONTRACT_VERSION` equals the version with patch `0` and moves only with the middle number. The check suite pins C-Two method signatures to `CONTRACT_VERSION`, and an install keeping the same `CONTRACT_VERSION` does not stop running executions ([ADR-031](../decisions/031-one-process-per-execution.md) decision 10).
- An install sends requests to the running service of the version it replaces, so every such request uses only fields accepted by that replaced version; the batch's install rehearsal from the installed version exercises this path.

## Harness Integration Checklist (ADR-023 and ADR-030)

Read [ADR-023](../decisions/023-harness-integration-principles.md) and the per-part [harness integration](../reference/harness-integration.md) checklist (which maps each part to its owning file and guarding test) before adding a harness, sharing behavior across harnesses, or setting role requirements. Every harness adapter must:
- Use the harness's native mechanisms instead of rebuilding its tools.
- Record harness differences as declared capabilities rather than ad-hoc branching.
- Maintain consistency through normalized evidence judged by the service.
- Reuse an execution path the harness already runs instead of building a second path for a role.
- Limit eligibility checks to confirming that a required capability exists.

Read [ADR-030](../decisions/030-harness-layer-scope.md) before changing what a harness process receives or what the harness layer inspects. The user's harness is used as it is: its settings, providers, login, skills, MCP servers, hooks, and user-level instructions belong to the user, and the blackboard neither rewrites them nor constructs its own configuration home.

The blackboard gives a harness process **only**:
1. The task text with the role text prepended.
2. The working directory.
3. The permission level expressed through the harness's own parameters.
4. Where sessions and evidence go when the harness offers a switch for it.
5. The role's own private session service when the role uses one (Worker completion, inquiry, and prior-session history reads; Router and maintenance read-only frozen-snapshot queries).
6. The result contract.

That list is complete with no per-harness exception: no call disables or toggles a native feature for reasons such as cost. When a harness client protocol asks its host for a preference, answer with the user's own setting whenever readable. The check suite gives every test process a private home and private harness configuration paths and never touches real user homes; real-harness probes live exclusively in `tests/probes/`.

## Console Frontend Design Rules (ADR-029)

Read [ADR-029](../decisions/029-console-frontend-foundation.md) before changing what the console draws:
- Carry information through hierarchy, space, and shape instead of piled text and hints.
- Do not nest rounded boxes inside containers.
- On timeline and task views, assign every colour exactly one meaning.
- Give dark-theme graphics colour rather than rendering only white and grey.
- Keep screens visually comfortable to read.
