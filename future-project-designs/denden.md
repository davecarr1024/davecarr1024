# Denden Design Doc

**Status:** promoted to
[denden](https://github.com/davecarr1024/denden) as an active project. This
file is retained as the promoted design; the project's own
`docs/design.md` is authoritative.

The original concept, including long-range ideas not repeated here, is in
[denden-origin.md](denden-origin.md); section numbers refer to it. Several names
have changed since then; see [Names](#names).

## Core Question

Can AI-assisted work run as durable, typed tasks, where any implementation of a
task (a program, a model, a human, or a composition of other tasks) can stand
in for any other without its caller knowing?

## Point of View

Denden is a personal computation environment that keeps working on several
projects at once. I can open it, see what is running, blocked, or waiting for
me, make a decision, and walk away without keeping an agent session alive.

The intelligence belongs in the execution plane. The intelligence *about*
execution belongs in the control plane.

## Goals

- **Interesting and functional.** Denden should be a working system, not only
  a model that teaches how schedulers work.
- **V1 is the first slice of the real system.** It has the real shape at small
  scale: a distributed system with real contracts, API, SDK, and store, run
  locally in Docker. Work that later versions would throw away does not belong
  in it.
- **Everything is explainable.** Stored state can say why a task ran, stopped,
  waited, or cost what it did, even after a crash.

Existing workflow engines such as Temporal already provide durable execution
and waiting for humans. Denden's own ground is interchangeable implementations
behind one contract, with cost and cause recorded on every attempt.

## Fundamental Object

The **task**: a durable, typed request for an outcome, with pinned inputs that
never change after submission. The layers beneath it exist so that a task can
say exactly what it knew, what it was asked for, and what it produced.

## Names

| Name | Meaning | Replaces |
| --- | --- | --- |
| Knowledge | The versioned store of what the system knows. | Context |
| Item | One known thing with a stable identity. | Context object |
| Version | One immutable state of an item. | |
| Link | A typed relationship between items. | Relationship |
| Ref | A pointer to exactly one version. | |
| Snapshot | A fixed set of refs used as input. | Materialized context |
| Blob | Large stored bytes. | Artifact |
| Contract | A kind of work: input type, output type, version, permitted effects, and whether its values may be reused. | Task definition |
| Implementation | One way to fulfil a contract. | Processor |
| View | A stored value derived under a contract from pinned inputs. | Cached computation |
| Fingerprint | The identity used to find a view. | Cache key |
| Task | A durable request to fulfil a contract. | |
| Attempt | One run of an implementation for one task. | |
| Lease | An attempt's time-limited right to finish its task. | |
| Worker | A process that runs implementations. | Processor |
| Child task | A task submitted by another task. | Delegation |
| Handoff | Finishing by passing the obligation to a child task. | Continuation |
| Outcome | A value or a failure. | Result |
| Transition | A recorded change of task state. | Event |

"Context" is avoided because Go uses `context.Context` everywhere. "Event" is
kept for triggers from outside, which come later.

## Layers

Denden is built from the bottom up. Each layer uses only those below it and is
useful before the next one exists.

```text
4. Tasks      who does the work, when, and at what cost
3. Views      typed values derived from knowledge, stored for reuse
2. Knowledge  versioned items, links, and sources
1. Platform   PostgreSQL, blobs, API, containers, health, logs
```

These are code boundaries. They do not have to be separate services.

## Knowledge

- An item keeps its identity while its versions accumulate. Old versions are
  never changed.
- Every version records its source, such as a repository URL and commit, or an
  identifier supplied by whatever produced it.
- A writer names the version it is replacing. If another writer got there
  first, the write is rejected instead of silently overwriting.
- "Latest" is a question asked before work begins. Its answer is a ref, so a
  computation always knows which version it used.
- Repositories stay in Git. Knowledge stores their URL, commit, and the facts
  and claims taken from them.

V1 selects knowledge by explicit refs and simple link lookups. Richer
composition and automatic expansion wait for real need.

## Views

A view answers: has this contract already been fulfilled for these inputs?

- **Fingerprint.** It covers the contract, its version, and the exact inputs.
  It leaves out the implementation, because the contract rule makes
  implementations interchangeable. The view still records which one produced
  it, and its version.
- **Exact matches only** in v1. Approximate reuse comes later.
- **Reuse is opt-in per contract.** A deterministic fact extraction can be
  reused freely. A model or human judgment is reused only if its contract says
  so.
- **Only values are stored**, never failures.
- **Races are harmless.** If two computations finish together, the first stored
  value wins and both callers receive it.
- **Invalidation retires a view without deleting it.** This is how a faulty
  implementation's values are withdrawn.
- **Every answer explains itself:** reused, or computed because no view matched
  or the match had been retired.

Before the task layer exists, plain programs compute views in-process. Tasks
later add slow, paid, and human work without changing stored views. Sharing
work that is still unfinished is out of scope for v1.

## The Contract Rule

This is the hard requirement that everything else must fit:

> Any implementation of a task satisfies that task's contract, and a caller
> cannot depend on which implementation was used.

It has these consequences:

- **Values are checked, not trusted.** The layer that accepts a value checks
  it: Views for in-process work, the scheduler for tasks. A value that does not
  match the output type is rejected and counts as a failure.
- **Failure is part of the interface.** All contracts share one small set of
  failure reasons, so an outcome can pass between tasks without translation. An
  expected answer that a caller should act on, such as "no" or "nothing found",
  belongs in the output type instead.
- **Contract versions are immutable.** Changing a type, its meaning, or the
  permitted effects makes a new version. V1 matches versions exactly. Old values
  stay readable, and a conversion between versions is ordinary work with its
  own contract.
- **Authority is part of the interface.** An implementation, including any tasks
  it creates, may not exceed the contract's permitted effects.
- **Child tasks, handoffs, and reused views are implementation details.** They
  are visible when I inspect a task, never to code that awaits its outcome.

Matching types do not prove that a value is good. Each contract also has a
conformance test that every implementation must pass.

The shared failure reasons are: invalid input, insufficient information, not
possible, not permitted, budget exhausted, attempts exhausted, dependency
failed, and cancelled. Each carries a readable explanation and its cause.

## Tasks: Children

A task can ask the scheduler for other work and use its outcome.

```text
Submit(contract, input, dependencies, key) -> TaskID
Get(TaskID) -> state, and outcome if finished
```

The SDK wraps a task ID in a typed `Handle[T]` and builds `Await`, `Join`, and
`Map` from these two calls. The scheduler needs no knowledge of those patterns.

- **Retries.** `key` is unique within the parent. When a retried parent submits
  the same key and request, it gets the existing task back. The same key with a
  different request is rejected.
- **Nondeterministic plans.** If a model decides what to submit, planning is its
  own task. Its stored value then drives submission, so a retry repeats the
  same plan.
- **Failure.** `Await` returns a failure to the parent, which may handle it. A
  declared dependency that fails instead fails the dependent task, naming the
  cause.
- **Waiting.** `Await` keeps the parent's worker process alive and renews its
  lease. The SDK releases the worker's execution slot meanwhile, so waiting
  parents cannot starve their children.

## Tasks: Handoff

A handoff finishes a task's own work by passing the obligation to one of its
children. That child may take any inputs, but its output type must equal the
original task's.

```go
// Analyze: Repo -> Report
facts := Submit(ctx, "facts", ExtractFacts, repo)          // Handle[Facts]
return HandOff(Submit(ctx, "report", WriteReport, facts))  // Handle[Report]
```

`HandOff` accepts only a `Handle` of the declared output type, so Go checks it
at compile time and the scheduler checks it again. A chain whose last step
produces something else needs a final task that converts it.

- **The outcome is forwarded; the state is not.** `Get` on the original task
  reports `HandedOff` and names the child, and keeps the original's own
  attempts and cost. `Await` follows the chain to the final success, failure,
  or cancellation.
- **It is atomic.** Ending the attempt and linking the child happen in one
  transaction. A crash before it leads to a retry, which finds the already
  submitted tasks by key.
- **A handed-off task is not retried.** The child has its own attempts.

A handoff is therefore how a task waits without staying alive. It suits long
waits, especially for humans; `Await` suits short ones.

## Tasks: Structure Without Deadlock

- Every task except a root has one owner: the task that submitted it.
- A task may await or hand off to only the tasks it submitted, and those tasks
  may depend only on each other. Values from elsewhere arrive as input values.
- Dependencies must already exist when named.

Waits then only point down to children or back to earlier siblings, so cycles
cannot be built. Unrelated tasks share finished work through views.

When a task reaches a final state, its unfinished descendants are cancelled.
`HandedOff` is not final, so the child and its dependencies keep running.

## Tasks: States

| From | Event | To |
| --- | --- | --- |
| new | submitted, and a reusable view matches | Succeeded, naming the view |
| new | submitted, with or without unmet dependencies | Blocked or Ready |
| Blocked | last dependency succeeds | Ready, or Succeeded if a reusable view matches |
| Blocked | a dependency fails or is cancelled | Failed, naming the cause |
| Ready | claimed, and any cost reservation fits | Running |
| Ready, human | valid answer | Succeeded |
| Running | valid value | Succeeded |
| Running | valid handoff | HandedOff |
| Running | retryable failure, invalid value, or expiry, with attempts left | Ready |
| Running | the same with no attempts left, or a permanent failure | Failed |
| HandedOff | the child reaches a final state | the same final state |
| any unfinished | cancelled, or its owner reached a final state | Cancelled |

"Waiting for me" and "held by budget" describe Ready tasks; they are not extra
states. A dependent task's inputs are complete only when its dependencies
succeed, so it looks for a matching view then.

When a task succeeds, directly or through a handoff, and its contract allows
reuse, its value is stored as a view.

## Tasks: Execution Rules

- **Transitions are pure.** One function, `Apply(state, command, now)`, decides
  every change. The scheduler saves the new state and its transitions in one
  database transaction. Tests use the same function with a simulated clock.
- **The database settles races.** A root task and its descendants form a tree,
  and commands on one tree are serialized by a database lock on its root. Time
  comes from the database clock. Correctness never depends on there being only
  one scheduler process.
- **Leases.** Only the active attempt can finish a task, submit children, or
  renew, and only while `now < deadline`. Repeating an accepted `Finish`
  returns the recorded outcome.
- **Money.** Each root task has a spending cap shared by its descendants.
  Claiming a paid task reserves its maximum cost. If the attempt expires or is
  cancelled, the reservation stays charged as *unknown* until usage is
  reported. Late outcomes are rejected; late usage reports are accepted. The cap
  is only as firm as the bound that can be enforced on each call.
- **Uncertain spending.** When a worker dies after sending a paid call, a retry
  is allowed only if its own reservation also fits under the cap. The first
  reservation still counts, so uncertainty can waste money but not exceed the
  cap.
- **No spending by default.** The cap is zero unless I set one.
- **Human decisions.** They have no lease or timeout. An answer names the exact
  question and its pinned evidence, and is accepted once. "No" is a value, not
  a failure.
- **Authority.** V1 workers cannot change repositories. Model implementations
  see only allow-listed files at pinned commits, and store the exact text sent.
  V1 allows only repositories that are already public.

## V1 Shape

V1 is a distributed system from the start, run and tested locally with Docker
Compose:

- a Go service that provides knowledge, views, and the scheduler, and keeps no
  authoritative state in memory;
- PostgreSQL, holding all authoritative state;
- worker containers built on a Go SDK with typed handles;
- contracts and APIs defined in Protocol Buffers;
- a CLI to browse knowledge and views, and to submit, answer, cancel, and
  inspect tasks.

V1 configuration chooses one implementation per contract. Scheduler-driven
selection comes later without changing any caller.

### Ready For Kubernetes Later

Moving to Kubernetes should need new deployment files, not new application
code. V1 therefore follows these rules:

- **Containers are disposable.** Any scheduler or worker can be stopped or
  replaced at any time. On a stop signal, a worker claims nothing new and
  finishes or gives up its current attempts.
- **Workers connect out.** They call the scheduler to claim work, so nothing
  needs to know a worker's address, and adding workers needs no registration.
- **No shared disk.** Workers fetch repositories by URL and commit, not from
  mounted folders. Small blobs live in PostgreSQL behind an interface that
  object storage can implement later.
- **Configuration comes from outside.** Settings and secrets arrive through
  environment variables or mounted files, and are never built into images.
- **Services report health.** Each has health and readiness checks, and writes
  structured logs with task and attempt IDs to standard output.
- **Schema changes are a separate step**, not a side effect of starting a
  scheduler.

### Task API

`Submit`, `Get`, `Cancel`, `Answer`, `Claim`, `Renew`, `Finish`, and
`ReportUsage`.

## First Runnable Moments

- **Knowledge:** import status claims and repository facts from pinned commits,
  then browse any past version.
- **Views:** build a fact table once, reuse it, change one repository, and see
  exactly what was rebuilt and why.
- **Tasks:** `Analyze` submits two fact-finding tasks that run in parallel, then
  hands off to a task that joins them. Replacing it with a single-step
  implementation gives its caller the same typed value.

## Build Order

| Layer | Deliverable | Proof |
| --- | --- | --- |
| 1. Platform | Compose, PostgreSQL, migrations, API skeleton, health checks, logs, and a container test harness | A trivial service keeps its data when killed and restarted, and works with two copies running. |
| 2. Knowledge | Items, versions, links, refs, sources, and CLI browsing | Facts and claims are imported from pinned repositories. Two racing writers cannot silently overwrite each other. |
| 3. Views | Contracts, fingerprints, stored values, reuse, and invalidation | A fact table is computed once, reused, and explains each reuse or rebuild. |
| 4a. Task rules | `Apply`, child tasks, and handoffs, in memory | The task runnable moment, plus randomized crash and ordering tests. |
| 4b. Distributed tasks | Scheduler, SDK, and worker containers | A worker is killed between submitting and handing off, without duplicated children. A paused worker's late outcome is rejected. Two schedulers run at once, and one is killed, without a lost or doubled transition. |
| 4c. Models and humans | Model and human implementations, with a spending cap | One contract is fulfilled by a program, a model, me, and a composition, and all pass its conformance test. |
| 4d. End-to-end demo | Status drift, from import to report | I answer a question later, with no worker running, and get the report. **V1 ends here.** |

The provisional thread through every layer is **status drift**: extract facts
from several pinned repositories, compare them with the claims in my developer
record, let me choose the real findings, and write a report. For example,
`projects.md` still calls Go Forth and Spring Body Lab future designs. The demo
exercises the system; it does not define it.

## Testing

- The project starts with one command for all local checks and another for
  coverage, with 100% production-code coverage as the goal.
- Rules are tested in memory with a simulated clock. Storage and crash behavior
  are tested against real PostgreSQL and containers.
- Model implementations are tested with recorded responses. Ordinary checks
  never spend money or need the network beyond local containers.

## Later Directions

These build on v1 without replacing it: scheduler-driven choice and escalation
between implementations, project priorities and budgets, richer knowledge
selection, approximate view reuse, a web UI, and deployment to Kubernetes. Real
use decides the order.

## Out Of Scope For V1

- The later directions above.
- Speculative or quorum attempts, forecasts, and schedule optimization.
- Running on Kubernetes, autoscaling, and self-hosted inference.
- Multi-human workflows and changing repositories.

## Main Design Risk

Building a general computation platform before it performs any useful
computation. The origin concept names this risk itself (Section 21).

Building from the bottom up raises it, because the scheduler, the most
distinctive part, arrives last. Layers 1-3 therefore build only what status
drift needs, and each must end with something I can use on its own.

## Open Decisions

1. Before implementation: is this design ready to be promoted to its own
   repository, and should that repository be public?
2. Before layer 4c: which model provider comes first, and what spending cap
   should a run have?

## What Would Make A V2 Worth Starting

- V1 is useful enough that I keep running it.
- The same contracts and API have supported substantially different work.
- Real runs have exposed a specific, documented limitation.
