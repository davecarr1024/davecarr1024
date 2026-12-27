# Denden Design Doc

**Status:** concept, being developed. This is the working design. The original
concept, including long-range ideas not repeated here, is in
[denden-origin.md](denden-origin.md); section numbers refer to it.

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

The **task**: a durable, typed request for a result, with pinned inputs that
never change after submission.

- A **contract** defines a kind of task: input type, output type, version, and
  permitted effects.
- An **implementation** is one way to fulfil a contract.
- An **attempt** is one run of an implementation for one task. The same inputs
  mean another attempt; changed inputs mean a new task.

## The Contract Rule

This is the hard requirement that everything else must fit:

> Any implementation of a task satisfies that task's contract, and a caller
> cannot depend on which implementation was used.

It has these consequences:

- **Results are checked by the scheduler**, not trusted from the worker. A value
  that does not match the output type is a failed attempt.
- **Failure is part of the interface.** All contracts share one small set of
  failure reasons, so an outcome can pass between tasks without translation.
- **Authority is part of the interface.** An implementation, including any tasks
  it creates, may not exceed the contract's permitted effects.
- **Delegation and continuation are implementation details.** They are visible
  when I inspect a task, never to code that awaits its result.

Matching types do not prove that a result is good. Each contract should also
have a conformance test that every implementation must pass.

## Delegation

Delegation means asking the scheduler for other work and using its result.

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
  own task. Its stored result then drives submission, so a retry repeats the
  same plan.
- **Failure.** `Await` returns a failure to the parent, which may handle it. A
  declared dependency that fails instead fails the dependent task, naming the
  cause.
- **Waiting.** `Await` keeps the parent's worker process alive and renews its
  lease. The SDK releases the worker's execution slot meanwhile, so waiting
  parents cannot starve their children.

## Continuation

A continuation means finishing by handing the obligation to another task. It
may take any inputs, but its output type must equal the original task's.

```go
// Analyze: Repo -> Report
facts := Submit(ctx, "facts", ExtractFacts, repo)          // Handle[Facts]
return Continue(Submit(ctx, "report", WriteReport, facts)) // Handle[Report]
```

`Continue` accepts only a `Handle` of the declared output type, so Go checks it
at compile time and the scheduler checks it again. A chain whose last step
produces something else needs a final task that converts it.

- **The outcome is forwarded; the state is not.** `Get` on the original task
  reports `Continued` and names the continuation, and keeps the original's own
  attempts and cost. `Await` follows the chain to the final success, failure,
  or cancellation.
- **It is a transition.** Ending the attempt and linking the continuation happen
  in one transaction. A crash before it leads to a retry, which finds the
  already submitted tasks by key.
- **A continued task is not retried.** The continuation has its own attempts.

A continuation is therefore how a task waits without staying alive. It suits
long waits, especially for humans; `Await` suits short ones.

## Structure Without Deadlock

- Every task except a root has one owner: the task that submitted it.
- A task may await, continue to, or declare dependencies among only the tasks
  submitted by the same owner. Results from elsewhere arrive as input values.
- Dependencies must already exist when named.

Waits then only point down to children or back to earlier siblings, so cycles
cannot be built. Sharing work between unrelated tasks is left to caching.

When a task reaches a final state, its unfinished descendants are cancelled.
`Continued` is not final, so a continuation and its dependencies keep running.

## Task States

| From | Event | To |
| --- | --- | --- |
| new | submitted, with or without unmet dependencies | Blocked or Ready |
| Blocked | last dependency succeeds | Ready |
| Blocked | a dependency fails or is cancelled | Failed, naming the cause |
| Ready | claimed, and any cost reservation fits | Running |
| Ready, human | valid answer | Succeeded |
| Running | valid value | Succeeded |
| Running | valid continuation | Continued |
| Running | retryable failure, invalid result, or expiry, with attempts left | Ready |
| Running | the same with no attempts left, or a permanent failure | Failed |
| Continued | continuation reaches a final state | the same final state |
| any unfinished | cancelled, or its owner reached a final state | Cancelled |

"Waiting for me" and "held by budget" are views of Ready tasks, not states.

## Execution Rules

- **Transitions are pure.** One function, `Apply(state, command, now)`, decides
  every change. The scheduler saves the new state and its events in one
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
  reported. Late results are rejected; late usage reports are accepted. The cap
  is only as firm as the bound that can be enforced on each call.
- **Human decisions.** They have no lease or timeout. An answer names the exact
  question and its pinned evidence, and is accepted once. "No" is a value, not
  a failure.
- **Authority.** V1 workers cannot change repositories. Model implementations
  see only allow-listed files at pinned commits, and store the exact text sent.

## V1 Shape

V1 is a distributed system from the start, run and tested locally with Docker
Compose:

- a Go scheduler service that keeps no authoritative state in memory;
- PostgreSQL, holding all authoritative state;
- worker containers built on a Go SDK with typed handles;
- contracts and the task API defined in Protocol Buffers;
- a CLI to submit, answer, cancel, and inspect.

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
  mounted folders. Small artifacts live in PostgreSQL behind an interface that
  object storage can implement later.
- **Configuration comes from outside.** Settings and secrets arrive through
  environment variables or mounted files, and are never built into images.
- **Services report health.** Each has health and readiness checks, and writes
  structured logs with task and attempt IDs to standard output.
- **Schema changes are a separate step**, not a side effect of starting a
  scheduler.

### API

`Submit`, `Get`, `Cancel`, `Answer`, `Claim`, `Renew`, `Finish`, and
`ReportUsage`.

## First Runnable Moment

`Analyze` delegates two fact-finding tasks that run in parallel, then continues
to a task that joins them. Replacing it with a single-step implementation gives
its caller the same typed result. A timeline shows why each task ran.

## V1 Phases

| Phase | Deliverable | Proof |
| --- | --- | --- |
| 0. Core | Contracts, `Apply`, delegation, and continuation, in memory | The first runnable moment, plus randomized crash and ordering tests. |
| 1. Distributed system | Scheduler, PostgreSQL, API, SDK, workers, and CLI in Docker Compose | A worker container is killed between submitting and continuing, without duplicated children. A paused worker's late result is rejected. Two schedulers run at once, and one is killed, without a lost or doubled transition. |
| 2. Interchangeable processors | Model and human implementations, with a spending cap | One contract is fulfilled by a program, a model, me, and a composition, and all pass its conformance test. |
| 3. End-to-end demo | One useful workflow on my own repositories | It uses all of the above. I answer a question later, with no worker running, and get the report. **V1 ends here.** |

The provisional demo is **status drift**: extract facts from several pinned
repositories, have a model compare them with the claims in my developer record,
let me choose the real findings, and write a report. For example, `projects.md`
still calls Go Forth and Spring Body Lab future designs. The demo exercises the
system; it does not define it.

## Later Directions

These build on v1 without replacing it: scheduler-driven choice and escalation
between implementations, project priorities and budgets, versioned context,
caching, a web UI, and deployment to Kubernetes. Real use decides the order.

## Out Of Scope For V1

- The later directions above.
- Speculative or quorum attempts, forecasts, and schedule optimization.
- Running on Kubernetes, autoscaling, and self-hosted inference.
- Multi-human workflows and changing repositories.

## Main Design Risk

Building a general computation platform before it performs any useful
computation. The origin concept names this risk itself (Section 21). Building
the real layers from the start raises it, so each phase must end with something
that runs.

## Open Decisions

1. How do contracts evolve? V1 requires exact type and version matches.
2. Is a shared failure vocabulary enough, or will contracts need their own
   typed failures?
3. When a worker dies after sending a paid call, retry within the cap or ask
   first? The rules above allow a retry.
4. Before Phase 2: what is the default cap, and which repositories may be sent
   to a model provider?

## What Would Make A V2 Worth Starting

- V1 is useful enough that I keep running it.
- The same contracts and API have supported substantially different work.
- Real runs have exposed a specific, documented limitation.
