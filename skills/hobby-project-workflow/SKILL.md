---
name: hobby-project-workflow
description: Personal workflow for Dave Carr's programming hobby projects. Use when starting or shaping a new project, turning a future design into an active repo, planning phases, choosing the next bite-size implementation task, preserving the small deterministic world philosophy, updating project docs, or applying Dave's cross-repo coding and verification standards.
---

# Hobby Project Workflow

Use this skill to keep Dave's hobby projects moving from idea to stable, verified building block without losing the project thesis.

## First Moves

1. Read the project-local `README.md`, `docs/design.md`, relevant `docs/*.md`, and local `AGENTS.md`, `agents.md`, `CLAUDE.md`, or `claude.md` before changing code.
2. If the repo lacks local guidance, use `~/projects/davecarr1024/agents.md` and `~/projects/davecarr1024/CODING_STANDARDS.md` as the fallback source of truth.
3. Prefer the repo's exact commands, task runners, patterns, abstractions, and phase boundaries.
4. Preserve user changes. Never revert unrelated work unless explicitly asked.
5. When a reusable workflow, style, tooling, or process lesson appears, promote it back to `~/projects/davecarr1024`.

## Workflow

For new projects and major phases, follow the agent-enabled process:

1. Brainstorm the seed question and hidden system being made visible.
2. Choose a good name before implementation starts.
3. Write or update the design.
4. Create or promote the project repo when the idea is ready for implementation.
5. Plan phases with concrete deliverables and verification.
6. Execute one bite-size unit at a time.
7. Verify the result with tests, checks, or inspectable artifacts.
8. Record lessons, regrets, next steps, and reusable standards.

Read `references/process.md` when planning a new repo, major phase, rewrite, or ambiguous task.

## Design Compass

Prefer small executable models over production-shaped systems. Keep one concrete world, one central object, deterministic behavior, inspectable state, readable diagnostics, and tests that prove the model.

Read `references/project-compass.md` when brainstorming, naming, defining scope, evaluating project fit, or resisting generic architecture.

## Verification Standard

Before calling a coding task done:

- Run the project's local all-check or presubmit command when practical.
- Add or update tests for changed behavior.
- Keep the 100% production-code coverage goal intact unless the project documents a narrow exception.
- Update Markdown docs when architecture, commands, phases, or behavior change.
- Treat every push as a review boundary. After local verification, perform a
  fresh-context self review and run `agy` in read-only plan mode for an
  independent code-and-design review of the intended push contents. Apply
  obvious findings and repeat verification and review after material changes.
- When `agy` reports an exhausted quota or usage limit, record a
  `quota-skipped` review, complete the full local gates and fresh-context self
  review, and proceed without a waiver. Do not retry to evade the limit or
  describe the skip as a completed review. Other unavailable, authentication,
  permission, or incomplete-review failures block the push unless Dave
  explicitly waives it. Never use `--dangerously-skip-permissions`; tell `agy`
  to use file-reading tools only and prohibit terminal, shell, Git, test, and
  file-editing commands.
- Report exactly which checks ran and which did not.

Read `references/coding-standards.md` when adding code, creating a repo, selecting commands, or applying language-specific defaults.
