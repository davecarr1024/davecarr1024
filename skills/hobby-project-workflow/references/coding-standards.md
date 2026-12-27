# Coding Standards

Project-local configuration is authoritative when it differs. Use this reference for defaults when adding code, creating repos, or selecting verification commands.

## Universal Standards

- Use Markdown for durable documentation.
- Keep behavior deterministic unless randomness is the explicit subject.
- Model the domain directly; avoid generic engines before one complete concrete experience exists.
- Choose bite-size units with explicit design, verification, and delivery criteria.
- Prefer small composable types with clear invariants.
- Return or raise context-rich errors; do not swallow failures.
- Keep generated artifacts derived from source definitions.
- Comment non-obvious logic, not restatements of code.
- Keep docs, roadmaps, and tests current with behavior changes.
- Treat 100% production-code coverage as the standard goal.
- Provide a coverage command and a presubmit or all-check command.
- For multi-module projects, group code by domain/module using directories and matching namespaces/packages.
- No push is ready until presubmit, coverage gate, documentation updates,
  fresh-context self review, and a read-only `agy` code-and-design review all
  succeed against the intended push contents. Repeat checks and review after
  material fixes. An exhausted `agy` quota or usage limit is a documented
  `quota-skipped` exception after full local gates and fresh-context self
  review; other unavailable or incomplete reviews block the push unless Dave
  explicitly waives it. Never use `--dangerously-skip-permissions` for review.
- Prefer local pre-commit hooks plus CI for the same checks.

## Unit Of Work

A good unit is small enough for one focused pass, specific enough to design before coding, testable through public behavior or an inspectable artifact, complete enough to become a dependency, and documented when it changes model, roadmap, commands, or standards.

Avoid units that only set up architecture without a runnable proof.

## Testing And Coverage

The default goal is 100% production-code coverage. Use it as a design signal: painful coverage often indicates mixed responsibilities, hidden state, incidental timing, or weak public artifacts.

Every project should have:

- a normal test command,
- a coverage command or coverage-producing target,
- a formatter check when practical,
- a static-analysis or lint check when practical,
- a presubmit/all-check command,
- coverage enforcement once mature enough.

For model projects, tests should prove behavior, invariants, diagnostics, traces, and generated artifacts.

Document narrow coverage exceptions in local design or agent files.

## Documentation Layout

Every project should have:

- `README.md`: introduction, quick start, status, and links,
- `docs/design.md`: canonical design,
- optional `docs/*.md`: roadmaps, protocols, milestones, postmortems, operating notes,
- `AGENTS.md` or `agents.md` when project-specific guidance is needed.

Keep root `README.md` concise, link detailed docs, keep design docs current, centralize roadmaps, and write down v1 lessons before a v2 rewrite.

## Python Defaults

Observed repos: `eastman`, `pirata`, `tracky`, `sudologue`.

Default stack: Poetry, Poe, Black, Ruff, Pyright strict mode, Pytest, pytest-cov, pytest-subtests, often pytest-xdist.

Default command:

```bash
poetry run poe all
```

Style:

- Use type annotations throughout.
- Prefer `X | None` over bare `Optional`.
- Use frozen dataclasses for immutable values.
- Use `typing.Protocol` for interfaces.
- Prefer `match`/`case` for state-machine or typed dispatch when it improves clarity.
- Keep tests near source when that is the repo pattern.
- Use `pytest.approx()` for floating-point checks.
- Use subtests for readable table-driven cases.
- Do not reduce coverage expectations to make a change pass.

## C++ Defaults

Observed repo: `irata2`.

Default stack: CMake 3.20+, C++20, GoogleTest, CTest, `clang-format`, optional `clang-tidy`, optional coverage.

Default commands:

```bash
cmake -B build -DBUILD_TESTING=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure -j 8
```

Style:

- Keep dependencies explicit and acyclic.
- Use subdirectories and matching namespaces for nested modules.
- Put cohesive free functions in domain namespaces.
- Generate definitions from source data such as YAML.
- Prefer strong domain types.
- Separate runtime state from immutable structure when useful.
- Keep warnings clean under `-Wall -Wextra -Wpedantic`.
- Add focused GoogleTest coverage for new behavior.

## Go Defaults

Observed repo: `doki`.

Default commands:

```bash
make build
make test
make test-int
make lint
```

Style:

- Wrap errors with context using `%w`.
- Keep user-facing errors distinguishable from internal errors.
- Inject interfaces for time, storage, clients, and external dependencies.
- Use `context.Context` for background goroutines and shut them down cleanly.
- Avoid holding multiple shard/model locks unless local design allows it.
- Use `t.Cleanup()` for test resources.
- Keep integration and reliability tests separated by tags when the project does.

## TypeScript Defaults

Observed repo: `henka`.

Default commands:

```bash
npm test
npm run build
npm run dev
```

Style:

- Keep core game logic testable without the browser.
- Separate simulation state, input, rendering, and evolution logic.
- Use Vitest for unit and integration tests.
- Make adaptive or generated behavior visible and inspectable.
- Keep mobile and desktop interaction constraints in mind when needed.

## Build And Config

Prefer existing task runners over ad hoc commands. Do not edit lockfiles, generated code, or build output unless required. Do not introduce a new formatter, linter, package manager, or build system without a project-level reason.

## Agent File Conventions

New repos should include root `AGENTS.md` or `agents.md` when project-specific instructions are needed. Keep local agent files concise and link to `README.md` and `docs/design.md` for long-form context.

Include project overview, commands, architecture map, invariants, code conventions, testing requirements, documentation update rules, current phase or roadmap pointer, pointer back to `~/projects/davecarr1024`, and instruction to promote reusable findings there.
