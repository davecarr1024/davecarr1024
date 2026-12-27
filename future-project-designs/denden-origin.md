> **Origin document.** This is the original December 2026 concept, kept as
> provenance and verbatim except for two paragraphs omitted from Section 24. It
> is not authoritative; the working design is [denden.md](denden.md). Some
> interface mockups survive only as flattened text.

# **Denden**

*A distributed, context-aware computation system for AI-assisted development, creative work, and human collaboration.*

**Status:** Concept / future project design\
**Implementation language:** Go\
**Deployment target:** Personal, self-hosted cloud infrastructure\
**Long-term aspiration:** An independently developed, free and open-source platform\
**Design date:** December 2026

## **1. Motivation**

Denden explores the idea that AI-assisted work can be represented as a general-purpose distributed computation system rather than as a collection of conversational agents.

Most conventional agent systems place considerable responsibility inside the agent itself. An agent decides what to do, maintains its own context, invokes tools, delegates work, waits for results, handles failures, and communicates with the user. This makes much of the system's actual execution state implicit in conversations and difficult to inspect, optimize, or control.

Denden approaches this problem from the opposite direction.

**The intelligence belongs in the execution plane. The intelligence about execution belongs in the control plane.**

An AI model is one possible processor of a task. Deterministic software is another. A human being is another. A composition of other tasks is another.

The system itself owns the representation of work, its dependencies, scheduling, context, resource consumption, failure handling, and lifecycle.

This makes AI-assisted work amenable to many of the techniques used in other areas of computer science:

- Distributed systems.
- Operating system scheduling.
- Compiler intermediate representations.
- Typed functional composition.
- Database transactions.
- Build systems and incremental computation.
- Memoization.
- Resource allocation and optimization.
- Graph algorithms.
- Human-computer interaction.

The eventual goal is a system in which I can pursue many independent projects simultaneously, at different levels of priority and investment, without personally orchestrating every execution step or constantly rebuilding the context needed to continue working.

Denden should make that work visible, understandable, interruptible, and economically controllable.

## **2. The fundamental idea**

**Everything is a task.**

A task is a persistent, typed, schedulable unit of computation.

There is no privileged executive agent, permanent conversational agent, or separate hierarchy of intelligent entities. There are only tasks and processors capable of completing those tasks.

The following are all examples of tasks:

- Interpret a request from a human.
- Design an implementation plan.
- Analyze a source code repository.
- Generate a piece of software.
- Run a deterministic test suite.
- Review a proposed change.
- Generate an image.
- Update project context.
- Materialize context for another task.
- Ask a human to resolve an ambiguity.
- Make a decision based on several independent analyses.
- Generate a report.
- Interpret an incoming GitHub event.
- Optimize the presentation order of pending human decisions.

The system should avoid introducing new execution mechanisms when an existing task abstraction can express the necessary behavior.

This is not merely an API convenience. It is the architectural principle that allows budgeting, scheduling, observability, failure recovery, and composition to be applied uniformly across otherwise very different kinds of work.

### **The fundamental object**

The fundamental object of Denden is provisionally:

> A durable, typed computation request, with associated context, whose execution is managed by a scheduler and whose result may participate in further computation.

A task is not an agent, a thread, a process, a container, a conversation, or even necessarily a particular function invocation.

It represents the work to be accomplished independently of the mechanism ultimately selected to accomplish it.

## **3. Design philosophy**

Denden should preserve several important distinctions.

| Concept                        | Distinction                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------- |
| Task and processor             | What needs to happen versus what performs it.                                 |
| Control and execution          | Managing computation versus performing computation.                           |
| Ownership and dependency       | Why work exists versus what must execute before it.                           |
| Context and conversation       | Persistent knowledge versus an interaction with that knowledge.               |
| Task and attempt               | Desired computation versus an individual effort to complete it.               |
| Failure and resolution         | Why computation did not complete versus what the system should do about it.   |
| Priority and intelligence      | How urgently work should happen versus the capabilities needed to perform it. |
| Cost and quality               | Resources consumed versus value delivered.                                    |
| Known work and executable work | The anticipated shape of a project versus currently runnable tasks.           |

These distinctions should remain explicit in the model rather than being encoded in conventions inside processors.

The scheduler should be deterministic with respect to its recorded inputs, policies, and state. Individual computations may be nondeterministic.

The objective is not to eliminate nondeterminism from AI-assisted work. It is to contain it within explicit, observable boundaries.

## **4. High-level architecture**

**Interaction layer**

Web UI · Discord · CLI · API · External events

## **Control plane**

Task API

Scheduler

Execution graphs

Budgets & priorities

Task store

Resource controller

**Execution plane**

Deterministic workers

Frontier model workers

Open model workers

Human processors

Specialized tools

**Context system**

Versioned knowledge

Relationships

Artifacts

Computation cache

Provenance

**Infrastructure**

Transactional database · Object storage · CPU workers · GPU inference · Hosted model APIs

The major distributed systems are:

1. The task and scheduling system.
2. The context system.
3. The execution and resource management system.
4. The interaction system.

These are conceptual boundaries. They do not necessarily need separate deployments during early implementation.

A single Go application backed by PostgreSQL could implement much of the initial model while preserving explicit service interfaces.

## **5. The task model**

### **5.1 Task definitions and task instances**

A task definition describes a class of computation:

- Input type.
- Output type.
- Required capabilities.
- Context requirements.
- Permitted side effects.
- Caching semantics.
- Execution and leasing semantics.
- Possible incomplete-result reasons.
- Available resolution strategies.

A task instance represents a specific request to execute that computation.

An illustrative Go model might look like:

```go
type TaskSpec struct {
    ID          TaskID
    Type        TaskType
    Version     ContractVersion
    Input       TypedValue
    Context     ContextExpression
    Project     ProjectID
    Owner       TaskID
    Constraints TaskConstraints
}
```

The specification should be serializable and persistable independently of an in-memory process.

Scheduling state, attempts, results, and dependency relationships belong to associated system-owned records rather than mutable processor-owned fields.

### **5.2 Typed inputs and outputs**

Task interfaces should be sufficiently formal to allow machine validation of their composition.

For example:

```plaintext
AnalyzeRepository:
    RepositorySnapshot -> ArchitectureReport

GenerateImplementationPlan:
    ChangeRequest + ArchitectureReport -> ImplementationPlan

ImplementChange:
    ImplementationPlan -> CandidatePatch

RunTests:
    CandidatePatch -> TestReport

ReviewChange:
    CandidatePatch + TestReport -> ReviewResult
```

A plan that connects the output of one task to the incompatible input of another should be rejected before execution.

Versioned, language-independent schemas, potentially Protocol Buffers, are a promising foundation.

Go processors would obtain strongly typed interfaces through generated code or an integration library. Other languages could implement the same distributed protocol.

### **5.3 Processor substitution**

A task definition should not require a single processor implementation.

A task to analyze the architecture of a repository could be implemented by:

- A deterministic static analyzer.
- A small open language model.
- A frontier model.
- A composition that combines static analysis and model interpretation.
- Several independent processors followed by a synthesis task.
- A human software engineer.

Each is a potentially valid implementation of the same computation contract.

Their differences are expressed through capabilities, cost, expected quality, availability, security constraints, and other processor metadata.

Typed task interfaces also make it possible to substitute an entire subgraph for a single processor without changing the surrounding execution graph.

## **6. Task decomposition and execution graphs**

Tasks can produce additional work.

An intake task might interpret a request, decide that the request needs architectural analysis, an implementation plan, and a human decision, and submit those tasks for execution.

The scheduler maintains two distinct structures.

### **6.1 Ownership tree**

The ownership tree represents why a task exists.

```plaintext
Implement feature X
├── Understand existing implementation
├── Design feature
│   ├── Explore approach A
│   ├── Explore approach B
│   └── Compare approaches
├── Implement selected design
└── Generate completion report
```

Ownership supports:

- Project organization.
- Hierarchical inspection.
- Cost attribution.
- Cancellation.
- Accountability.
- Progress reporting.
- Understanding the original motivation for work.

### **6.2 Execution DAG**

The execution directed acyclic graph represents dependencies between computations.

An example of mixed human, deterministic, and AI computation.

The execution graph need not mirror the ownership tree.

A task may consume results from multiple ownership branches. Previously computed results may be reused. One task may satisfy the dependencies of several unrelated requests.

The distinction between ownership and execution is particularly important when caching and shared computation are introduced.

### **6.3 Explicit continuations**

Processors should not need to remain alive while waiting for downstream work.

A task may:

1. Submit several child tasks.
2. Register a continuation dependent on their results.
3. Finish its current execution attempt.
4. Allow the scheduler to activate the continuation once its dependencies are satisfied.

For example:

```go
type Continuation struct {
    Dependencies []ResultReference
    Next         TaskSpec
}
```

This is an explicit, durable equivalent of asynchronous fan-out and gather.

Coroutines might eventually offer syntactic convenience in some processor implementations, but they should not be fundamental to the execution model.

The persistence boundary is the serializable representation of computation.

### **6.4 Planned future work**

The scheduler should eventually represent more than pending and currently executing tasks.

A processor should be able to submit a description of anticipated work:

- Sequential chains.
- Parallel branches.
- Conditional branches.
- Repeated computations.
- Alternative implementations.
- Fan-out and gather structures.
- Tasks dependent on future decisions.
- Estimated subgraphs whose exact structure is not yet known.

There are therefore several levels of knowledge:

| State    | Meaning                                                            |
| -------- | ------------------------------------------------------------------ |
| Forecast | Some amount or category of future work is anticipated.             |
| Planned  | A typed task structure exists, potentially with unresolved inputs. |
| Blocked  | A concrete task exists but is waiting for prerequisites.           |
| Ready    | The task can execute when resources are available.                 |
| Running  | An attempt is executing under a lease.                             |
| Resolved | A result has been accepted or a terminal outcome recorded.         |

The presence of future work information enables scheduling decisions that would be impossible with a simple queue.

For example, the scheduler could recognize that a GPU-intensive stage will become runnable after several CPU-bound tasks complete and begin warming an inference service in advance.

It could recognize a future human decision on the critical path and prioritize the computation needed to present that decision.

It could estimate whether increased parallelism would materially reduce project completion time.

Plans are not commitments to execute every possible branch. Conditional and speculative work remains subject to scheduling and budget policy.

## **7. Distributed task execution**

### **7.1 Ephemeral processors**

Processors are distributed, replaceable clients of the task system.

They may be implemented as:

- Long-lived worker pools.
- Short-lived containers.
- Serverless jobs.
- Local processes.
- Remote services.
- Human-facing interfaces.

The lifetime of a worker process is independent of the lifetime of the task.

A worker can disappear without destroying the system's knowledge of the computation.

The scheduler should not depend on a specific agent process remaining alive to preserve a project or conversation.

### **7.2 Task API**

The task system should expose a common distributed API.

Conceptually:

```plaintext
SubmitTask
SubmitPlan
GetTask
ListTasks
WatchTasks
AcquireLease
RenewLease
ReleaseLease
CompleteAttempt
ReportIncomplete
RegisterContinuation
AwaitResult
CancelTask
```

The API should distinguish between read operations and authoritative state transitions.

Notifications and watches are conveniences layered over durable state. Correctness must not depend on a worker or UI receiving every notification.

The Go processor SDK should provide reusable implementations of:

- Authentication.
- Serialization.
- Registration.
- Lease lifecycle management.
- Heartbeats.
- Result submission.
- Context retrieval.
- Cancellation.
- Structured telemetry.
- Integration testing.

### **7.3 Atomic semantics**

The core task store needs strong, well-defined transaction semantics.

Important transitions include:

- Claiming an available task.
- Accepting an attempt's result.
- Resolving dependencies.
- Registering new tasks and continuations.
- Reserving budget.
- Releasing resources.
- Expiring a lease.
- Recording a human decision.

The system should prevent two racing workers from both authoritatively completing an exclusively owned task.

A completion transaction should validate:

- Task identity.
- Attempt identity.
- Lease validity.
- Fencing token or generation.
- Output contract.
- Applicable acceptance policy.

It should then record the accepted result and resulting graph changes atomically where possible.

Integration with external services requires idempotency keys, durable event records, or compensating operations. Exactly-once acceptance of a result does not imply exactly-once execution of arbitrary external side effects.

### **7.4 Leasing policies**

Different computations require different execution patterns.

| Policy               | Behavior                                                            |
| -------------------- | ------------------------------------------------------------------- |
| Exclusive            | One active execution attempt at a time.                             |
| Speculative          | Several attempts may run, with the first acceptable result winning. |
| Candidate generation | Several attempts intentionally generate independent results.        |
| Quorum               | Completion depends on agreement or validation across results.       |
| Partitioned          | Multiple processors own distinct portions of a computation.         |
| Human claim          | An authorized human claims or resolves a pending decision.          |

The distinction between a logical task and its execution attempts makes these patterns representable without redefining the task abstraction.

A candidate-selection computation might itself be another task.

The correct policy for side-effecting tasks will often be more restrictive than the policy for pure analysis or generation.

### **7.5 Storage**

An initial implementation should use an existing transactional database, likely PostgreSQL.

The persistent model may include:

- Task definitions and instances.
- Graph edges.
- Attempts and leases.
- Continuations.
- Accepted results.
- Budget reservations.
- Project policies.
- Execution events.
- Processor capabilities.
- Artifact references.

Large results, repository snapshots, images, logs, and generated assets belong in object storage or other appropriate backing stores.

The relational database owns the authoritative operational state and references durable artifacts.

Building a custom distributed database would be an interesting project in its own right, but it should not be a prerequisite to demonstrating Denden's computation model.

## **8. Failure and escalation**

Failure handling is a computation problem rather than a special feature of AI agents.

A processor should be able to return a structured result indicating that it was unable to complete the task.

For example:

```go
type IncompleteResult struct {
    Reason   IncompleteReason
    Evidence []ArtifactReference
    Details  TypedValue
}
```

Possible reasons include:

| Reason                            | Possible resolution                                     |
| --------------------------------- | ------------------------------------------------------- |
| Transient infrastructure failure  | Retry with backoff.                                     |
| Processor unavailable             | Route to another implementation.                        |
| Insufficient context              | Materialize additional context and retry.               |
| Insufficient reasoning capability | Select a more capable model.                            |
| Ambiguous request                 | Obtain clarification.                                   |
| Invalid input                     | Correct the input or report a terminal failure.         |
| Conflicting evidence              | Request additional independent evidence.                |
| Failed validation                 | Repair, regenerate, or escalate.                        |
| Missing authorization             | Ask an authorized human.                                |
| Unacceptable cost                 | Request additional budget or select a cheaper approach. |
| Impossible computation            | Terminate with an explanatory result.                   |

Failure and escalation may not need separate enumerations.

They can be understood as the same phenomenon: a particular processor did not complete a particular task for a particular reason.

The scheduler interprets the reason according to available resolution policies.

A processor does not necessarily decide which model should replace it, how much more money should be spent, or whether the task should interrupt a human. It reports the condition and supporting evidence.

### **8.1 Escalation as composition**

An escalation policy may itself be a task graph.

For insufficient context:

```plaintext
Original task
    |
    v
Incomplete: insufficient context
    |
    v
Expand context by one relationship boundary
    |
    v
Materialize revised request context
    |
    v
Retry original computation
```

For insufficient reasoning capability:

```plaintext
Open model attempt
    |
    v
Incomplete: insufficient capability
    |
    v
Frontier model attempt
    |
    v
Incomplete: ambiguous requirements
    |
    v
Human clarification task
    |
    v
Continuation with new information
```

These graphs should be visible and subject to the same scheduling, accounting, and observability as the original work.

### **8.2 Bounded recovery**

Recovery must not create infinite cycles or unbounded resource consumption.

Policies should specify:

- Maximum attempts.
- Maximum escalation depth.
- Maximum context expansion.
- Maximum incremental spending.
- Time limits.
- Permitted resolution processors.
- Terminal behavior when recovery is exhausted.

A task may be unsuccessful without the system itself being unhealthy.

The healthy system is one that can explain what happened, what it tried, what resources it consumed, and why it stopped.

## **9. The scheduler**

The scheduler is the central control-plane component.

Its responsibility is to decide which eligible computations should execute, when, using which resources and execution strategy.

Processors should not need to understand global scheduling policy.

### **9.1 Project and task priorities**

Each project may have an adjustable base priority.

Individual requests and tasks may have additional priority metadata, including deadlines, blocking importance, and urgency.

For example:

| Project                  | Priority | Policy                              |
| ------------------------ | -------- | ----------------------------------- |
| Immediate bug fix        | High     | Minimize completion time.           |
| Active hobby development | Normal   | Balance speed and cost.             |
| Research project         | Low      | Use inexpensive available capacity. |
| Background indexing      | Idle     | Preempt or defer freely.            |

A change in project priority may alter the scheduling of hundreds of pending tasks without modifying a single processor.

Preemption may take different forms:

- Stop dispatching new work.
- Allow existing work to finish.
- Cooperatively cancel eligible attempts.
- Checkpoint and resume supported computations.
- Release provisioned capacity.
- Reallocate available workers to higher-priority projects.

Preemption must account for wasted work and externally visible side effects.

### **9.2 Scheduling objectives**

Scheduling is a multi-objective optimization problem.

Possible objectives include:

- Minimize total cost.
- Minimize project completion time.
- Minimize critical-path latency.
- Maximize useful resource utilization.
- Maximize expected result quality.
- Minimize human interruptions.
- Prevent starvation.
- Meet deadlines.
- Complete more work within a fixed budget.

These objectives can conflict.

Denden should have adjustable, inspectable scheduling policies rather than a single universal definition of optimal execution.

The following illustrates the user-facing policy concept.

### **Project scheduling policy**

EconomicalBalancedExpedited

Parallelism

Moderate

Premium model willingness

Moderate

Warm compute capacity

Moderate

Speculative computation

Moderate

Allocate resources where they meaningfully improve progress, escalating selectively.

Illustrative policy control, not a calibrated cost model.

### **9.3 Graph-aware scheduling**

Knowledge of the execution graph creates particularly interesting opportunities.

Given estimates of task duration, cost, and resource requirements, the scheduler can reason about:

- Longest remaining paths.
- Bottleneck tasks.
- Useful parallelism.
- Tasks that are safe to defer.
- Expected completion times.
- Resource demand at future stages.
- The value of beginning a speculative branch.
- The cost of autoscaling.

A hundred runnable tasks are not necessarily a reason to provision a hundred workers.

Some may be low-priority, some may not contribute to the critical path, and some may disappear after another branch produces a valid result.

The scheduler should be able to explain its decisions in terms of policy and graph state.

### **9.4 Optimization as computation**

Sophisticated scheduling recommendations could eventually be generated by schedulable tasks.

For example, an optimization processor might examine a snapshot of the execution graph and produce a proposed resource allocation for the next several minutes.

The trusted scheduler would validate and apply that recommendation.

This preserves a useful architectural distinction:

- Optimization is a computation.
- Authority to change scheduling state belongs to the control plane.

A minimal deterministic scheduling policy must continue to function without an optimizer, preventing a circular dependency during bootstrapping.

## **10. Budgeting and cost management**

Budgeting is a first-class control-plane responsibility.

Every computation consumes some combination of:

- Model input and output tokens.
- Hosted inference charges.
- CPU time.
- GPU time.
- Memory.
- Storage.
- Network resources.
- Human attention.

Not all of these resources need to be converted into money, but financial accounting should be explicit.

### **10.1 Budget hierarchy**

The system could support:

```plaintext
Personal cloud budget
├── Project A
│   ├── Architecture research
│   └── Implementation
├── Project B
│   └── Background experiments
└── Shared infrastructure
```

Budgets may apply to:

- A billing period.
- A project.
- A request.
- A task subtree.
- A particular resource class or provider.

Reservations should be made before dispatching work where the cost can be estimated.

Actual usage is reconciled against those reservations as attempts complete.

This prevents every worker from independently deciding that a small extra expenditure is acceptable while collectively exceeding the budget.

### **10.2 Budget policies**

Possible policies include:

- Fixed spending ceilings.
- Daily or monthly allowances.
- Flexible budgets requiring approval past a threshold.
- Shared infrastructure budgets.
- Separate premium-model allocations.
- Automatic deferral of nonurgent work.

Hard spending limits require conservative reservations, enforceable provider-side limits where available, and awareness of delayed provider billing.

The system should distinguish estimated expenditure from measured usage and reconciled charges.

### **10.3 Quality-adjusted cost**

The cheapest model call is not always the cheapest way to complete a task.

An inexpensive processor that repeatedly fails may cost more than a frontier model that succeeds on the first attempt.

The system should eventually measure:

- Attempt success rates.
- Accepted-result cost.
- Escalation frequency.
- Validation failure rates.
- Expected latency.
- Cost attributable to rework.

The relevant economic unit is the successfully completed computation, not merely a token or inference request.

## **11. Models and compute infrastructure**

Denden should support heterogeneous processing resources.

### **Model classes**

| Class                  | Typical use                                                  |
| ---------------------- | ------------------------------------------------------------ |
| Deterministic software | Parsing, querying, testing, validation, transformations.     |
| Small open models      | Classification, extraction, routing, simple interpretation.  |
| Larger open models     | Coding, summarization, broader analysis.                     |
| Hosted frontier models | Complex design, difficult debugging, ambiguous reasoning.    |
| Specialized models     | Images, audio, embeddings, other domain-specific generation. |
| Humans                 | Judgment, authorization, preferences, unresolved ambiguity.  |

Model selection should be a property of processor capabilities and scheduler policy rather than deeply embedded in task implementations.

### **11.1 Self-hosted inference**

A future deployment could operate shared GPU-backed inference services in personal cloud infrastructure.

Different projects and task types could consume the same model capacity.

An inference service pool might support:

- Multiple model versions.
- Dynamic batching.
- Concurrent requests.
- Warm capacity.
- Model residency decisions.
- Autoscaling.
- Scale-to-zero.
- Admission control.

The scheduler's knowledge of future tasks could be valuable in deciding when to provision or release expensive GPU resources.

### **11.2 Resource scaling**

Worker capacity and model-serving capacity should be independently scalable.

A thousand pending agent tasks do not necessarily require a thousand model instances.

The system should distinguish:

- Task concurrency.
- Worker concurrency.
- Inference concurrency.
- Model throughput.
- External API rate limits.
- CPU and GPU availability.

The infrastructure controller should reconcile desired capacity with actual capacity while reporting startup times, provisioning failures, and costs back into the system.

Initial deployment should favor operational simplicity. Hosted APIs and a small CPU worker pool are sufficient to prove the execution model before self-hosted inference is introduced.

## **12. The context system**

Context is potentially the second fundamental distributed system in Denden.

Conventional conversational agents often reconstruct context from a transcript, a collection of files, and ad hoc memory mechanisms.

Denden should instead treat context as an independently addressable, persistent, composable form of system state.

### **12.1 Context as knowledge**

The context system may contain objects such as:

- Projects.
- Source repositories.
- Architectural descriptions.
- Design decisions.
- User preferences.
- Documents.
- Issues.
- Tasks and results.
- Constraints.
- Research findings.
- Generated artifacts.
- People and responsibilities.
- Computation definitions.
- Processor capabilities.

Every item should have an identity, type, version, and provenance.

Relationships between items form a graph of knowledge.

The same knowledge objects may participate in many different task contexts.

This need not initially be implemented using a graph database. A relational data model with typed relationships, versioned objects, and immutable artifact references may be sufficient.

### **12.2 Keyed updates**

A context item might represent the current architectural description of a repository.

The logical identity remains stable while its contents evolve.

```plaintext
repository/denden/architecture
    version 1
    version 2
    version 3
```

A new task may ask for the latest valid version.

An existing execution should be able to identify precisely which version it consumed.

This provides both mutable knowledge and reproducible computation.

### **12.3 Associative and compositional context**

A task should express its necessary context as references and composition rules.

For example:

```plaintext
Project context
    + Request context
    + Relevant repository context
    + Results of prerequisite tasks
    + User interface selections
```

A child task may inherit project context while selecting only specific parts of its parent's task context.

Context composition could support:

- Union.
- Projection by type or key.
- Relationship traversal.
- Exclusion.
- Explicit override.
- Version pinning.
- Freshness requirements.
- Access control.
- Relevance weighting.

Set-like combinations should be associative where possible.

Precedence-sensitive overlays should have explicit ordering semantics rather than silently depending on arbitrary insertion order.

The ability to describe context composition independently of a particular model is one of the system's most important potential capabilities.

### **12.4 Context materialization**

A context expression is not necessarily an execution-ready prompt.

Different processors may require fundamentally different materializations of the same underlying context.

For example:

- A model may require selected text and summarized background.
- A deterministic analyzer may require exact repository objects.
- A test runner may require a reproducible filesystem snapshot.
- A human may require a concise visual presentation with links and evidence.

Context materialization can itself be represented as a task.

```plaintext
Context expression + Processor requirements
    -> Materialized execution context
```

This allows materialization to be:

- Cached.
- Validated.
- Budgeted.
- Optimized.
- Performed by different processors.
- Subject to escalation.

Materialization should preserve references to its underlying sources so that a user can inspect what a processor actually knew.

### **12.5 Context expansion**

An incomplete task may indicate that its existing context is insufficient.

The system could respond by expanding its context along selected graph relationships.

For example:

- Include dependent source files.
- Include neighboring architectural decisions.
- Retrieve a referenced design document.
- Include prior related task results.
- Inspect the latest version of a related artifact.

This can be implemented as a generic context-resolution strategy rather than a collection of special-purpose agent memory behaviors.

Expansion should be bounded by access rights, relevance policy, cost, and depth.

### **12.6 Context consistency**

Once an attempt begins, its materialized context should generally be tied to a specific versioned snapshot.

Otherwise the meaning of a computation may change while it executes.

The task system and context system are separate consistency domains. Cross-service coordination should use immutable artifact references, staged publication, idempotency, and reconciliation rather than assume a distributed transaction is always available.

## **13. Computation caching**

The combination of typed computation and explicit context creates opportunities for unusually powerful caching.

A computation result can be treated as a relationship between:

```plaintext
Task contract
    + Input
    + Context
    + Execution properties
    -> Result
```

The system may already possess a result that satisfies a newly submitted request.

### **13.1 Exact caching**

For a deterministic, pure computation, the cache might be keyed on:

- Task definition and version.
- Canonical input.
- Context snapshot fingerprint.
- Required processor properties.
- Relevant execution environment.

Two equivalent requests can share a result.

Concurrent equivalent requests could even share an in-flight computation.

The scheduler should account for multiple consumers when making cancellation, ownership, and budget decisions.

### **13.2 Semantic caching**

AI-assisted computations introduce a more interesting question.

When is a previous computation sufficiently equivalent to the current request?

A repository architecture report may remain useful after several unrelated changes to comments or UI assets.

A research summary may remain useful for a week.

A particular generated design may remain valid across several versions of its surrounding project.

The system could support task-specific cache acceptance policies.

| Policy                | Example                                                                |
| --------------------- | ---------------------------------------------------------------------- |
| Exact                 | Reuse only an identical context snapshot.                              |
| Time window           | Reuse a result less than 24 hours old.                                 |
| Version window        | Reuse across a bounded number of revisions.                            |
| Structural difference | Reuse if relevant interfaces remain unchanged.                         |
| Content difference    | Reuse if changes remain below a defined threshold.                     |
| Selective exactness   | Require exact matches for critical context but tolerate other changes. |
| Semantic equivalence  | Reuse after an appropriate equivalence computation.                    |

These are not interchangeable definitions of correctness.

A test result might demand exact source, dependencies, build configuration, and environment. An exploratory architectural analysis could permit substantial context variation.

### **13.3 Approximate cache matching**

A cache policy might specify rules such as:

```yaml
task: repository.architecture_analysis

cache:
  maximum_age: 7d
  exact:
    - repository_identity
    - analysis_contract_version
  approximate:
    - source_tree
  invalidate_on:
    - public_interface_change
    - major_dependency_change
```

The context system would provide comparison operations needed to evaluate these policies.

Comparison could initially be deterministic:

- Content hashes.
- Version ancestry.
- Set differences.
- Changed paths.
- Structured schema differences.

More sophisticated comparisons could eventually be represented as computation tasks.

Approximate reuse should preserve the original computation's context and age. Repeatedly accepting near matches must not gradually drift a result arbitrarily far from the conditions under which it was originally computed.

### **13.4 Cache browsing and invalidation**

The cache should be a visible system component.

A user should be able to inspect:

- Stored computations.
- Associated input and context.
- Original execution cost.
- Result provenance.
- Cache hit history.
- Why a result was considered reusable.
- Which tasks depend on it.
- Why a result became invalid.

Manual operations could include:

- Invalidate an individual computation.
- Invalidate an associated context item.
- Invalidate a category of computations.
- Force a fresh execution.
- Preview affected dependents.
- Request revalidation.

Invalidation should not necessarily destroy historical evidence or immediately trigger expensive recomputation.

A result may remain valuable as historical knowledge while no longer being eligible for reuse.

### **13.5 The computation registry as context**

A particularly interesting bootstrapping idea is to represent knowledge of the system's own computations within the context system.

The system could know about:

- Which computations exist.
- Their contracts.
- Available processors.
- Previous execution results.
- Observed performance.
- Failure and escalation history.
- Caching policies.
- Known compositions of computations.

These become first-class knowledge objects available to other computations.

A planning processor could consult the registry to determine which task compositions are possible. An optimization processor could examine historical execution costs. A system-analysis processor could identify recurring failure conditions.

There is an important boundary here.

The live scheduler remains authoritative over operational state and executable contracts. The context system may expose versioned projections of that state for discovery, analysis, and planning.

Knowledge of a processor's existence is not equivalent to authority to execute it.

This approach gives the system a degree of introspection without requiring the scheduling control plane to become dependent on model-generated descriptions of itself.

## **14. Human interaction**

Denden should not primarily be a chat application.

It should be an interactive representation of the system's work and knowledge, with conversational input available throughout.

### **14.1 Request and report**

The main interaction pattern is:

1. Browse the system.
2. Form an intention.
3. Submit a request in the current context.
4. Allow the system to interpret and execute it.
5. Receive a report.
6. Explore the resulting artifacts or continue working.

This is different from a conversation in which every individual execution step is exposed as a message.

A request may result in dozens of computations over a long period without requiring dozens of conversational exchanges.

### **14.2 UI context as task context**

The interface should maintain references to the context objects currently or recently being inspected.

For example, a user browsing a project's architecture page and a particular dependency graph might enter:

> I think this boundary should be simpler. Explore some alternatives.

The request includes not only the text, but references to the relevant project, artifact versions, and UI selections.

An intake task resolves the request into a typed interpretation and proposes appropriate follow-up work.

The context visible to the user becomes part of the context available to the processor.

An unresolved reference may escalate to a more capable interpretation processor or eventually back to the user.

### **14.3 Human interrupt tasks**

A human interrupt is a schedulable task whose processor is a human.

The UI presents the work required to complete that task.

For example:

Decision needed

Repository architecture

## **Should task execution and context storage be separate services in the first implementation?**

The design exploration found two viable approaches. Implementation planning is waiting on this decision.

**Relevant context**

Denden concept design

Proposed service boundaries

Bootstrap implementation plan

One deployment, separate logical interfaces

Two independently deployed services from the beginning

Request further analysis

Illustrative interrupt card. A real submission would complete the human task and activate its dependent computation. This example does not dispatch work.

The human response is a typed task result.

A continuation processes that result using the same mechanisms that process any other computation result.

The human does not need to reconstruct an entire conversation or search through agent logs to understand the question.

### **14.4 Multiple interaction surfaces**

A human task could appear in several interfaces:

- Web application.
- Discord.
- Mobile interface.
- CLI.
- Other notification and collaboration integrations.

Presentation of a task is not necessarily ownership of a task.

Several interfaces may display the same pending decision, but only an authorized, atomically accepted completion should resolve it.

Where the underlying context has changed since the question was generated, the system should be able to invalidate or refresh a stale decision.

### **14.5 Reports**

Reports are also computations.

A report-generation task may consume:

- Original request.
- Task ownership tree.
- Execution results.
- Generated artifacts.
- Human decisions.
- Errors and unresolved issues.
- Cost and timing information.

The report should distinguish between:

- What was requested.
- What was accomplished.
- What was verified.
- What was decided.
- What remains incomplete.
- Where the relevant artifacts live.

The conversational response is therefore a derived presentation of actual system state.

## **15. Human attention scheduling**

One of the more unusual possibilities in Denden is applying scheduling theory to human work.

Humans are not uniform processors. Their effectiveness depends heavily on context, continuity, attention, familiarity, and interruption costs.

A human who answers ten related questions consecutively may need substantially less time and effort than one who answers ten questions from unrelated projects.

### **15.1 Context-switch costs**

Each human task has an associated context expression.

The scheduler can estimate the cognitive transition cost between two human tasks based on the differences between their contexts.

For example:

```plaintext
Task A context:
    Project X, scheduler design, lease semantics

Task B context:
    Project X, scheduler design, budget reservations

Task C context:
    Project Y, graphics rendering, visual preferences
```

Transitioning from A to B likely requires less cognitive effort than transitioning from A to C.

A scheduler could eventually optimize the order in which it presents pending human tasks.

### **Human task sequencing**

ArrivalBy contextCritical path

1

Choose leasing policy

Denden

2

Resolve task interface

Denden

3

Approve budget strategy

Denden

4

Review illumination design

Game project

5

Review scene geometry

Game project

6

Select visual direction

Creative project

Project context switches

## **2**

Illustrative queue showing the tradeoff between context locality and critical-path scheduling.

### **15.2 Scheduling formulation**

For pending human tasks, an objective could combine:

\\[ C = \alpha S + \beta B + \gamma L \\]

Where:

- \\(S\\) is estimated context-switch cost.
- \\(B\\) is downstream blocking cost.
- \\(L\\) is lateness or urgency penalty.

The weights determine whether the scheduler favors cognitive continuity or project throughput.

Context similarity may be estimated using:

- Shared context keys.
- Shared project membership.
- Similar artifact versions.
- Shared prerequisite knowledge.
- Recency of previous interactions.
- User familiarity.
- Estimated complexity.

Context-switch cost is not necessarily symmetric. Returning to a familiar project may be easier than entering an unfamiliar one.

### **15.3 Attention as a resource**

Human scheduling should respect:

- Availability.
- Working sessions.
- Quiet hours.
- Interruption preferences.
- Urgency thresholds.
- Fatigue.
- Delegation and authority.

The goal is not to maximize the number of decisions a human makes.

It is to use necessary human attention effectively, preserve meaningful control, and avoid redundant interruptions.

An optimization computation could propose an ordered batch of related decisions for a human to consume during a focused session.

This is potentially valuable even independently of the rest of the AI execution system.

## **16. Multi-human collaboration**

Although Denden begins as a personal system, the computation model naturally extends to several humans.

A human task can specify required authority, knowledge, or responsibility.

For example:

- A project owner approves a design.
- Another person reviews it independently.
- A domain expert provides missing information.
- A maintainer authorizes a merge.
- A stakeholder selects between alternatives.

A request from one person may produce a report or decision task assigned to another.

This creates a different model of collaborative software:

```plaintext
Human intention
    -> Machine decomposition
    -> Distributed computation
    -> Human judgment
    -> Further computation
    -> Shared artifact
```

Humans and AI participate in the same execution structure without being treated as interchangeable in terms of authority.

The context system becomes a shared knowledge base, while the task system becomes a persistent representation of collaborative work.

The result could resemble a combination of an issue tracker, workflow engine, knowledge graph, build system, and asynchronous collaborative development environment.

The important distinction is that the agents would operate on a shared, inspectable structure rather than generate disconnected conversations and summaries.

Multi-human support introduces significant additional requirements around access control, identity, auditing, organizational policy, and privacy. These should not expand the initial personal implementation.

## **17. External information and autonomous activity**

Not all incoming work needs to originate from a human.

Denden could ingest information from:

- GitHub events.
- Email.
- Discord messages.
- RSS feeds.
- Timers.
- Monitoring systems.
- Scheduled context refreshes.
- Changes to known artifacts.

Incoming events become typed intake tasks.

An intake processor may determine that:

- No work is necessary.
- Existing context needs updating.
- A previously cached computation is invalid.
- A project requires investigation.
- A user should receive a report.
- A new task should be proposed.

This enables projects to remain active without requiring constant direct supervision.

External inputs should not automatically obtain execution authority. The system needs explicit source identity, deduplication, rate limits, trust classification, and authorization boundaries.

In particular, text retrieved from external sources should be treated as data rather than trusted instructions to processors.

## **18. Observability and inspectability**

The ability to explore the internal operation of Denden is part of the product, not an operational afterthought.

The user should be able to inspect:

### **Project view**

- Active requests.
- Task ownership trees.
- Progress.
- Priorities.
- Budgets and actual consumption.
- Pending human decisions.
- Blocked work.
- Estimated remaining computation.

### **Execution view**

- Execution DAG.
- Critical path.
- Task dependencies.
- Individual attempts.
- Parallelism.
- Retries and escalation chains.
- Worker assignments.
- Scheduling explanations.
- Resource utilization.

### **Context view**

- Context objects and relationships.
- Versions.
- Provenance.
- Derived knowledge.
- Associated tasks.
- Materialized processor context.

### **Computation cache view**

- Stored results.
- Cache acceptance rules.
- Exact and approximate hits.
- Invalidations.
- Reuse history.
- Estimated avoided expenditure.

### **Resource view**

- CPU and GPU capacity.
- Hosted model usage.
- Inference queues.
- Worker autoscaling.
- Cost estimates.
- Budget reservations.
- Measured expenditure.

## **Denden**

Processing

What would you like to work on?

Context: Denden · Architecture · Scheduler

Running

# **8**

Ready

# **21**

Decisions

# **3**

Denden development

68%

Normal priority · 6 running

Railroad simulation

39%

Low priority · 2 running

Research and indexing

82%

Idle priority · Deferred

### **Monthly computation budget**

# **$43.28**

of $150.00$8.14 reserved

Illustrative interface with fictional system state and costs.

One aspiration is to make the internals of AI-assisted computation as interesting to explore as the internals of a railroad dispatching or simulation system.

The user should be able to understand causality:

- Why did this task execute?
- Why did the system choose this model?
- Why did it stop?
- Why did it spend this amount?
- Why was this cached result accepted?
- What is preventing this project from making progress?

These questions should be answerable from the system's state and event history rather than requiring another AI agent to guess.

## **19. Security and authority**

The generality of the task model makes explicit authority boundaries essential.

A processor receiving a request to perform computation should obtain only the capabilities needed for that computation.

Potential mechanisms include:

- Per-task credentials.
- Scoped repository access.
- Isolated workspaces.
- Network restrictions.
- Explicit side-effect permissions.
- Artifact access controls.
- Secret isolation.
- Human approval tasks.
- Execution provenance.
- Revocation.

A processor capable of producing a patch need not be capable of merging it.

A processor capable of reading a production system need not be capable of modifying it.

A task suggested by an external message need not have the authority to spend money or access private data.

The scheduler and policy layer enforce these distinctions. A model's interpretation of what it has been asked to do is not sufficient authorization.

This architecture should also make it possible to use less trusted or less capable models for narrow computations without granting them the authority of the overall system.

## **20. Example end-to-end scenario**

A useful early scenario is an AI-assisted development request against a personal Go repository.

The user submits:

> Examine the repository's test architecture and propose how to improve integration testing without making the existing tests slower.

### **Stage 1: Intake**

An intake task interprets the request using:

- Repository context.
- Current project design.
- User preferences.
- Existing integration-testing knowledge.

It produces an analysis plan.

### **Stage 2: Context and decomposition**

The plan contains parallel tasks:

- Inspect repository structure.
- Inventory existing tests.
- Analyze dependencies.
- Retrieve relevant project standards.
- Examine previous architecture analysis.

The scheduler identifies that the previous architecture analysis remains valid under its cache policy.

That computation is reused.

### **Stage 3: Analysis**

Cheap deterministic processors collect structural evidence.

Several model processors examine that evidence and propose approaches.

One processor reports insufficient context. The scheduler activates a context-expansion computation and retries the analysis.

### **Stage 4: Synthesis**

A synthesis task gathers the results and generates two plausible integration-testing designs.

It identifies a tradeoff requiring user preference.

### **Stage 5: Human decision**

A human task presents:

- Both approaches.
- Relevant architectural constraints.
- Expected effects on test runtime.
- A recommendation.
- Alternatives and open-text input.

No AI worker remains allocated while the question awaits a response.

### **Stage 6: Implementation**

The human selects an approach.

The scheduler activates a continuation that generates an implementation plan and, if authorized, creates and verifies a candidate patch.

Deterministic processors run tests and static checks.

An independent review task assesses the change.

### **Stage 7: Report**

A final report describes:

- The original request.
- The selected design.
- The supporting analysis.
- Changes made.
- Verification results.
- Unresolved questions.
- Compute usage.
- Links to artifacts.

The repository's context is updated with relevant new knowledge.

The entire operation is inspectable as a persistent execution graph.

## **21. Bootstrapping strategy**

The greatest danger for Denden is attempting to build a general-purpose distributed computation platform before it performs any useful computation.

This project should deliberately avoid repeating the historical pattern of constructing broad abstractions, sophisticated infrastructure, and elaborate foundations without reaching a satisfying first executable world.

### **21.1 Fundamental shape for v1**

The initial implementation should prove:

- Typed tasks.
- Durable task storage.
- Atomic leasing.
- Ephemeral processors.
- Explicit task decomposition.
- Durable continuations.
- Persistent results.
- A minimal context reference model.
- Inspectable execution state.

Everything beyond this is provisional until that model has earned further complexity.

### **21.2 First runnable moment**

The first runnable moment should be achievable without an AI model.

A single request creates two independent computations.

Two Go processors execute those computations in parallel.

A continuation combines the results.

One worker is intentionally terminated while holding a lease. The system recovers the task and accepts a valid result from another worker.

The complete execution can be inspected, including the interrupted attempt.

This provides an executable proof of the central distributed computation model.

The second runnable moment introduces a real model processor and a useful repository analysis task.

The third introduces a human interrupt whose response activates a continuation.

Together, these demonstrate the fundamental proposition of Denden without GPU infrastructure, sophisticated context graphs, or advanced scheduling algorithms.

### **21.3 Proposed phases**

| Phase                     | Deliverable                               | Proof                                           |
| ------------------------- | ----------------------------------------- | ----------------------------------------------- |
| 0. Computation model      | Typed tasks, results, transitions         | Deterministic model tests.                      |
| 1. Durable task service   | PostgreSQL-backed task API and leasing    | Worker termination and recovery tests.          |
| 2. Composition            | Dependency graphs and continuations       | Parallel execution and durable gather.          |
| 3. Useful AI processor    | Model-backed repository analysis          | Real, inspectable project artifact.             |
| 4. Human interaction      | Request interface, interrupt, report      | Complete human-in-the-loop workflow.            |
| 5. Context service        | Versioned objects and context expressions | Reproducible task inputs and context reuse.     |
| 6. Scheduling policy      | Priorities, reservations, budgets         | Competing projects under constrained resources. |
| 7. Computation caching    | Exact matching and invalidation           | Repeated requests avoid redundant computation.  |
| 8. Distributed deployment | Remote workers and resource management    | Scaling and recovery under realistic workloads. |

These phases are not commitments to particular implementation details.

Each phase should have a small, independently provable checkpoint and may reveal that the next phase needs a different design.

### **21.4 Explicitly out of scope for initial v1**

- Custom distributed database.
- Kubernetes as a mandatory dependency.
- Self-hosted GPU inference.
- Sophisticated semantic cache matching.
- Multi-human organizational workflows.
- General programming-language-style task algebra.
- Arbitrarily complex dynamic optimization.
- Agent-managed modification of the control plane.
- Comprehensive external integrations.
- Fully autonomous software development.

V1 should be complete in the sense that it performs a meaningful workflow end to end, not in the sense that it implements every anticipated abstraction.

### **21.5 Earning v2**

A more ambitious implementation is warranted when:

- The initial system is regularly useful.
- The same task model supports substantially different computations.
- Persistent task execution demonstrably improves reliability.
- Context reuse measurably improves work.
- Budgeting or scheduling constraints become real operational problems.
- Specific limitations of v1 can be identified through evidence.

A v2 should be driven by observed limitations rather than imagined architectural purity.

## **22. Testing and verification**

Denden should be especially amenable to model-oriented testing.

The scheduler and task service are deterministic distributed-system components with explicit invariants.

Representative tests should establish that:

- A stale lease holder cannot complete a task.
- An exclusive task cannot accept conflicting completions.
- Dependencies are not activated prematurely.
- Continuations survive worker termination.
- Invalid typed graphs are rejected.
- Work cannot exceed reserved budget according to the admission model.
- Retry policies terminate.
- Priority changes affect dispatch order.
- Unauthorized processors cannot acquire protected tasks.
- Cache invalidation prevents inappropriate reuse.
- Human decisions activate their intended continuations.
- Historical execution records remain inspectable.

A deterministic simulation environment could exercise thousands of task graphs without requiring real cloud infrastructure.

It could simulate:

- Worker crashes.
- Network interruptions.
- Slow model responses.
- Resource exhaustion.
- Human delays.
- Queue pressure.
- Changing budgets.
- Unexpected task decomposition.

The standard goal should be 100% production-code coverage for the core model, combined with strong invariant, integration, and fault-injection tests.

For nondeterministic model processors, verification should focus on contract compliance, artifact evidence, evaluation fixtures, and accepted-result quality rather than expecting identical natural-language output.

## **23. Relationship to previous projects**

Denden is interesting partly because it combines ideas that have appeared independently throughout my previous projects.

| Project or tradition | Connection to Denden                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------- |
| Rule Lab             | Typed computation, explicit results, composition, structured failure.                     |
| Doki                 | Distributed systems, persistent state, coordination, and consistency.                     |
| IRATA2               | Clear architectural layers, generated interfaces, and executable proof.                   |
| Paper Railroad       | Scheduling, resource economics, forecasts, and inspectable operational decisions.         |
| Faultline            | Go services, distributed pipelines, persistence, observability, and operational behavior. |
| Compiler experiments | Typed intermediate representations and validation before execution.                       |
| Developer record     | Persistent knowledge, provenance, reusable context, and project continuity.               |

These projects repeatedly explored the idea of making a hidden system explicit through a small collection of fundamental objects.

Denden applies that approach to computation itself.

The task graph is an executable representation of intention and work.

The context graph is a representation of knowledge.

The scheduler is a representation of priorities, resources, and constraints.

Together, they describe a world in which both humans and machines participate.

What makes this project different from earlier abstract computation experiments is the possibility of immediate and continuing practical utility.

Denden could become a tool I use to develop Denden, and to develop all of the other projects.

That creates an unusually compelling bootstrapping path.

## **24. Open-source and adoption potential**

Denden could eventually be a free and open-source, self-hostable system.

Its value would not depend on access to a particular model provider or subscription.

A user could install it and choose:

- Their model providers.
- Their infrastructure.
- Their budgets.
- Their processors.
- Their integrations.
- Their security policies.
- Their scheduling strategies.
- Their context storage.

A particularly useful distribution might include:

- A task API and scheduler.
- A Go processor SDK.
- A context service.
- Common deterministic processors.
- Model-provider adapters.
- A web interface.
- A small single-node deployment.
- Cloud deployment examples.
- A processor extension mechanism.

Personal use should be the first proving ground.

A permissive open-source license may ultimately be attractive, but licensing and release decisions can be made once ownership and the actual project are established.

## **25. Open design questions**

The following questions should remain open until there is implementation evidence.

### **Computation semantics**

- How expressive should task composition become?
- Can recursion be represented cleanly without introducing an unbounded graph?
- What belongs in a task contract versus a scheduling policy?
- How should computation contracts evolve without invalidating historical results?
- How should shared computation costs be attributed across consumers?

### **Scheduling**

- How much execution forecasting is practical?
- What is the appropriate representation of uncertainty in anticipated work?
- When is speculative execution economically justified?
- When should a scheduler wait for cheaper compute versus provision more?
- How should task quality, urgency, and expected cost be compared?

### **Context**

- What is the minimal useful context algebra?
- When should knowledge be normalized into shared context objects?
- What kinds of context relationships deserve strong typing?
- What is the relationship between authoritative context and derived knowledge?
- Can context materialization remain explainable as its sophistication increases?

### **Caching**

- How should approximate equivalence be measured?
- How should independently evolved task definitions affect cache validity?
- Where is the boundary between cache reuse and incremental recomputation?
- How should cached results interact with security and changed permissions?
- Can the system learn useful cache policies from actual use without compromising correctness?

### **Human interaction**

- What presentation best conveys the state of a large task graph?
- How much scheduling information should be visible by default?
- How accurately can context-switch costs be estimated?
- When should the system interrupt a human rather than continue independently?
- How can multi-human collaboration preserve clear responsibility?

### **Bootstrapping**

- Can Denden usefully assist its own development before becoming a distraction from that development?
- What is the smallest task interface that still supports the interesting future architecture?
- Which abstractions will survive contact with real workloads?
- What should not become a distributed system?

## **26. Long-term vision**

The fantasy of Denden is a personal computation environment that is continuously and deliberately working on things I care about.

I can open the interface and see a living collection of projects.

Some are actively progressing. Some are waiting on decisions. Some are quietly doing background research. Some are inexpensive long-running experiments. Some have been temporarily preempted because another project matters more.

I can explore their state, understand what the system knows, adjust their priorities, allocate additional resources, make decisions, and introduce new ideas.

I can request that the system work faster or more economically without rewriting its processors.

I can walk away without keeping an agent session alive.

I can return without reconstructing its context.

The system can accumulate useful knowledge rather than accumulating disconnected chat transcripts.

It can make meaningful progress without hiding what it is doing.

Most importantly, I remain the person responsible for deciding what is worth doing.

**Denden is not an attempt to build a more autonomous agent. It is an attempt to build a better computational environment in which agents, deterministic programs, and humans can work together.**

*This is a concept design, not a claim of implemented capabilities. The proposed implementation phases, data structures, and interfaces are provisional.*
