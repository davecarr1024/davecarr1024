# Hardware-ish composition: Loom inception

On 2026-09-10, the IRATA2 and Rule Lab discussion produced
[Loom](https://github.com/davecarr1024/loom), with its active design in
`/home/davecarr1024/projects/loom/docs/design.md`.

The reusable lesson is to separate structural flexibility from simulation
fidelity. Supporting more assemblies does not require electrical propagation
simulation. Pure combinational functions, explicit storage, and a precise
discrete-time contract can preserve the hardware-ish learning model while
allowing independently testable components and different operation latencies.

IRATA2 supplies the hardware structure and microcode discipline. Rule Lab
supplies concrete typed composition, structural adapters, and propagated
facts. Hardware must use instance/port identity rather than payload-type
identity. Behavioral timing promises still require tests; a trait declaration
alone does not prove them.

The initial learning destination was an explainable pipelined register machine.
The construction-plan revision below supersedes that framing. Keep the active
roadmap in Loom rather than duplicating it in this record.

The first Loom implementation exposed a reusable CI lesson: selecting a C++
compiler version does not select the matching `gcov`. The runner compiled
with GCC 12 but lcov found gcov 11, so tests passed and coverage capture failed.
Pair compiler and coverage reader explicitly in CI, and retain an override
for local environments rather than weakening coverage checks.

## Component construction and contract families: 2026-09-11

The Loom discussion sharpened the learning objective: build upward from a small
explicit atom floor, prove each component independently and inside a parent,
and preserve local reasoning as machine complexity grows. This is an intentional
project-specific alternative to vertical slices. The reusable principle is to
choose a development unit that directly proves the project's central question;
do not impose one delivery shape on every kind of executable model.

Separate what a component contains from the contract families it satisfies.
Concepts describe useful consumer capabilities; structural traits derive facts;
specialization requires preserving meaning, timing, valid uses, and promised
observations. Similar shape alone does not establish substitutability. Explicit
adapters and shared contract tests make the relationships inspectable without
requiring a deep runtime inheritance tree. Controls should preserve the identity
of their resources and effects through composition.

For failures, retain the revealing assembly case, locate the first incorrect
boundary value, reduce to a component or integration contract, and add a local
regression. Rerun the original case and affected parents after repair. Derive
hierarchical explanations from the same execution and ownership provenance,
rather than maintaining a second behavioral narrative.

Loom's active atom policy and construction order live in its design and roadmap.
These lessons do not require other projects to adopt a digital-gate floor.
