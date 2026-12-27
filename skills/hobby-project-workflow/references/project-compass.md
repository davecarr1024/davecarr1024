# Project Compass

Dave builds small, deterministic worlds where hidden systems become visible.

Use this reference when brainstorming, naming, scoping, or evaluating whether an implementation is drifting away from the project thesis.

## Core Preference

Prefer executable models: intentionally small versions of serious systems where simple rules create interesting behavior, every important state can be inspected, and surprising events have understandable causes.

The goal is not production software. The goal is understanding systems from the inside.

## Good Project Shape

Strong projects tend to have:

- one concrete world instead of a generic framework,
- one fundamental object that organizes the design,
- deterministic behavior that can be replayed,
- inspectable state and readable diagnostics,
- tests that prove the model rather than only checking output,
- a first runnable moment small enough to reach quickly.

## Design Principles

- Build executable models before utilities or generic platforms.
- Preserve causality with proofs, traces, timelines, occupancy diagrams, state transitions, or readable diagnostics.
- Compress rather than generalize: use the smallest rule set that generates rich behavior.
- Encode important truth once and derive docs, tests, generated code, diagnostics, and UI from it where practical.
- Make invalid states unrepresentable when doing so clarifies the model.
- Treat tests as the deliverable and the proof of the world.
- Earn the next layer through a concrete version that teaches specific design lessons.

## Productive First Moments

The first runnable moment should make the project feel alive:

- one map analysis,
- one route proof,
- one switching move,
- one rendered frame,
- one compiled program,
- one AI match,
- one proof chain,
- one replicated write.

## Failure Modes To Watch

Challenge work that:

- turns a concrete world into a generic framework too early,
- starts future-phase concepts before the current phase is verified,
- hides design choices inside implementation,
- skips tests because a demo appears to work,
- spreads across too many concepts without a stable artifact,
- restarts before the current version has taught a specific lesson.

## Current Project Themes

- Virtual computers: language design, assembly, microcode, HDL, simulation, tests, demos, and debug tooling.
- Logic and proof: constraints, search, propagation, rollback, and explanations.
- Operations worlds: dispatching, routing, load movement, scheduling, resource pressure, and local decisions creating global behavior.
- Games and feedback loops: deterministic systems with something alive early.

The current strongest direction is a railroad-world family: Paper Railroad, Janney, and Tower.
