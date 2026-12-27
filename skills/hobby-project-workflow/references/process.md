# Agent-Enabled Development Process

Use this reference for new projects, major phases, rewrites, and broad or ambiguous work.

## Goal

Each project should become a small deterministic world that is:

- named clearly,
- designed around one core question,
- organized around one fundamental object,
- split into phases with explicit deliverables,
- implemented in small verified increments,
- documented in Markdown,
- useful as a foundation for the next layer.

A phase is not complete because code exists. It is complete when a sub-module, tests, docs, and an inspectable artifact prove what was built.

## Standard Loop

1. Brainstorm and discuss the idea.
2. Find a good name.
3. Write the initial design.
4. Create or promote the project repo when the idea is ready to implement.
5. Plan phases, deliverables, and checkpoints.
6. Execute one bite-size unit at a time.
7. Verify each unit before expanding scope.
8. Record lessons, regrets, and next steps.

## Brainstorming

Brainstorm toward a seed question, not an architecture. Ask:

- What hidden system should become visible?
- What is the smallest world that captures the interesting part?
- What would be delightful to inspect, operate, or understand?
- What previous project does this continue or repair?
- What historical failure mode could this repeat?
- What should be out of scope even if tempting?

The output should be a short project thesis.

## Naming

Choose a good name before implementation starts.

- Use a short proper-noun name for creative or releasable projects.
- Use a descriptive name for labs, experiments, and educational projects.
- Prefer names from the fundamental object, visible artifact, fantasy, personal hook, or main operation.

Ask whether the name is memorable, specific, scope-setting, and still fits the v1 first runnable moment.

## Initial Design

The initial design should become `docs/design.md` once the project has a repo. While the idea is still forming, it can live in `~/projects/davecarr1024/future-project-designs/`.

Answer:

- What is the core question?
- What is the fantasy or point of view?
- What is the fundamental object?
- What is the first runnable moment?
- What is explicitly out of scope for v1?
- What are the main model objects?
- What must be deterministic and inspectable?
- What proves the model is working?
- What old failure mode is most likely?

## Repo Creation

When a future design becomes active, promote it into its own repo after design discussion and naming, before implementation.

Create:

- a repo with the chosen project name,
- `README.md`,
- `docs/design.md`,
- optional `docs/roadmap.md`,
- project-local `AGENTS.md` or `agents.md` when root guidance is not enough,
- initial commands and verification expectations.

After promotion, the active design source lives in the project repo. Leave an origin note or pointer in `~/projects/davecarr1024` when useful.

## Phases

A good phase has one purpose, one or two central model changes, a concrete deliverable, tests or checks that prove it, docs updated to match, and a checkpoint question before moving on.

Avoid phases named only for architecture, setup, or framework work. If a phase cannot be verified, shrink it until it can.

Example:

```text
Phase: Static Map Validation
Deliverable: one map file can be loaded and rejected with structured diagnostics.
Verification: validation tests for unknown towns, unknown goods, disconnected routes, and invalid quantities.
Checkpoint: is the map representation clear enough to support waybills?
```

## Execution Unit

For each bite-size unit:

1. Define the next bite.
2. Define done.
3. State the local design.
4. Implement the change.
5. Run relevant verification.
6. Update docs when behavior, architecture, commands, or phase state changed.
7. Summarize what changed and name the next bite.

Prefer vertical slices that produce inspectable artifacts over broad foundations with no proof.

## Verification

Use unit tests, integration tests, coverage runs, golden outputs, structured diagnostics, deterministic replay, project task-runner commands, and visual checks only when the experience requires them.

Verification should answer whether the behavior changed as intended, invalid states are rejected, the result is deterministic, the artifact is inspectable, code is thoroughly testable, and docs/tests remain synchronized.

## Push-Boundary Review

Every push, including incremental and documentation-only pushes, requires a
fresh-context self review followed by a completed `agy` code-and-design review
in read-only plan mode. Review the final intended files and relevant design
context. Apply obvious findings, rerun local checks, and repeat the external
review after material changes. Surface tradeoffs before pushing.

Tell `agy` to use file-reading tools only and not run terminal, shell, Git,
test, or file-editing commands. Use sandboxing when supported and never use
`--dangerously-skip-permissions`. If `agy` reports an exhausted quota or usage
limit, record a `quota-skipped` review and proceed only after the full local
gates and fresh-context self review pass; do not retry to evade the limit or
describe the skip as an `agy` pass. Other unavailable, authentication,
permission, or incomplete-review failures block the push unless Dave explicitly
waives the review; report the exact failure without describing a self-review or
pasted review as an `agy` pass.

## Phase Completion

A phase is complete when:

- the deliverable exists,
- tests or checks pass,
- docs reflect the current model,
- known gaps are written down,
- the intended push contents pass fresh-context self review and the read-only
  `agy` code-and-design review, or have a documented `quota-skipped` review
  under the push-boundary policy,
- the phase is committed,
- the commit is pushed when a remote exists,
- the next phase can build on it without re-explanation.

Before leaving a phase, write a checkpoint note covering what became visible, what surprised you, what became load-bearing, what should not be generalized yet, and the next smallest useful phase.
