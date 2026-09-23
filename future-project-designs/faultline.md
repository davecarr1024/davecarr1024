# Faultline Design Doc

## Core Question

Can a small distributed data platform make the operational life of a real-time pipeline visible and understandable?

Faultline ingests public earthquake data, builds a queryable event store, and presents earthquakes on a map and timeline. The earthquake explorer is the concrete world; the deeper subject is how data moves through independently operated services, how failures affect it, and how observability and tests explain what happened.

## Point of View

I want to build a hobbyist microservice system with the care of a production SRE exercise. Service contracts, failure semantics, telemetry, integration tests, deployment, and scaling behavior are part of the design rather than cleanup work.

The goal is not to recreate a large cloud platform or invent a generic microservice framework. It is to build one understandable data pipeline whose important state, delays, decisions, and failures can be inspected through the UI, APIs, traces, metrics, logs, and tests.

## Fundamental Object

`EarthquakeEvent`.

An event begins as a record from an external feed, passes through validation and normalization, becomes a durable stored fact, and is eventually returned by a user query. Its identity and provenance should remain traceable across each boundary.

`PipelineRun` is the operational record for a source poll or backfill attempt. It records source, attempt, outcome, timing, and error details. Each source event keeps its stable provider ID and links to the run that most recently observed it. Since USGS may revise or retract an event, the event store should distinguish the current event view from its observation history rather than treating every fetched record as an immutable earthquake fact.

## First Runnable Moment

Run a local stack against a fixed USGS GeoJSON fixture. The ingestion service translates fixture records into the canonical event contract, writes them through the store service, and the query service returns events that appear in a browser map and timeline. This first slice proves the complete data path; tracing and the operator console arrive in later layers. Stored run provenance connects an event displayed on the map to the ingestion attempt that last observed it. An individual ingestion trace ends with that ingestion operation; a later map query has its own trace and can link to the persisted run record by ID.

The same scenario should run in an integration test and in Docker Compose. A local fixture server keeps the proof deterministic and independent of the live USGS service.

## Initial Service Shape

Keep service ownership explicit from the beginning, but limit the first version to the smallest useful path:

```text
USGS GeoJSON / fixture server
          |
          v
   Ingestion service
          | protobuf RPC
          v
    Event store service ----> PostgreSQL
          ^
          | protobuf RPC
     Query service <---- browser map and admin UI
```

- **Ingestion service:** polls or reads a source, validates and normalizes records, and reports source/run status.
- **Event store service:** owns event persistence and query access; PostgreSQL uses indexed columns for time and geographic filtering.
- **Query service:** implements user-facing filters, map bounds, pagination, and later aggregation jobs.
- **Web UI:** provides a public map/timeline and an operator console for source health, freshness, ingestion runs, failures, and retries.
- **Background workers and queue:** add when backfills or enrichment create independently schedulable work; workers must be idempotent and safe to retry.

Use Protocol Buffers as the source of truth for service contracts and generate Go clients/servers from them. The external USGS interface remains GeoJSON and is translated at the ingestion edge. Use a protobuf-based Connect RPC transport for browser-to-query communication and generate the TypeScript client from the same contracts. Database rows remain queryable relational data rather than opaque serialized message blobs.

## Operational Contract

Every service should provide:

- structured logs with service, operation, request/run, and trace identifiers;
- request and pipeline traces propagated across RPC and asynchronous work;
- metrics for request rate, errors, latency, queue depth, processing age, source freshness, retries, and storage health;
- health and readiness endpoints with clear dependency semantics;
- bounded timeouts, cancellation, retry policy, and graceful shutdown;
- versioned protobuf APIs with compatibility checks;
- resource requests/limits and deployment configuration suitable for local and cluster environments.

Define measurable SLOs for ingestion freshness and query availability/latency before operating the first persistent deployment. Dashboards and alerts should derive from those user-visible promises. Avoid high-cardinality labels such as event IDs in metrics; put per-event context in logs and traces.

Autoscaling should follow the bottleneck: query replicas can respond to request load or resource pressure; processing workers should scale against queued work and oldest-item age. Keep PostgreSQL scaling and availability claims modest and explicit rather than pretending a single database container is highly available.

## Testing And Evidence

Tests are the proof that each service boundary preserves event identity, meaning, and failure behavior:

1. **Source adapter:** fixed GeoJSON fixtures, malformed records, empty results, and upstream timeout/rate-limit responses.
2. **Ingestion to store:** run real Connect RPC clients and servers using protobuf messages; verify valid writes, duplicate delivery, cancellation, and error mapping.
3. **Store to database:** use a disposable PostgreSQL instance to verify durability across service restart, indexes/filters, and transaction behavior.
4. **Query service:** assert time, magnitude, and geographic boundary semantics against known stored events.
5. **Browser journey:** seed fixture data, query it through the deployed service path, and assert that map markers and event details correspond to the expected records.
6. **Whole pipeline:** start the container stack, run ingestion, query the resulting events, inspect run status, and verify a trace crosses service boundaries.
7. **Failure and resilience:** inject upstream failures, store unavailability, worker termination, duplicate messages, and delayed work; assert recovery, bounded retries, and observable outcomes.
8. **Scaling:** use a synthetic load generator or historical replay fixture to create a repeatable backlog; verify the worker scale signal responds and added replicas increase completed work without duplicate effects. Live USGS event volume is not a useful autoscaling load test.

Keep fast deterministic checks separate from slower container integration, browser, load, and chaos-style suites. Each suite should have a named command and produce inspectable failure evidence.

## Growth Path

### Layer 1: Event To Map

Fixture-backed ingestion, protobuf contracts, event-store API, relational persistence, query service, map/timeline UI, and a full-path integration test.

### Layer 2: Operational Baseline

Structured logs, metrics, distributed traces, health/readiness, request budgets, dashboards, and freshness/query SLOs. Add tests proving trace propagation and health semantics.

### Layer 3: Reliable Pipeline

Add a durable work queue for backfills or enrichment, idempotency keys, bounded retries, dead-letter inspection, graceful worker shutdown, and replayable jobs. The admin UI should make each run's causal history visible.

### Layer 4: Cluster Operations

As an optional operational capstone, deploy the same container images to a local Kubernetes cluster. Add resource policies, disruption behavior, rollout checks, autoscaling based on replayed backlog and synthetic query load, and repeatable load/failure scenarios. Docker Compose remains sufficient for the core multi-process model and most integration tests.

### Layer 5: Historical Queries And Derived Views

Add bounded query jobs, aggregation/read models, and optional additional public feeds only when the original map and operational model remain clear.

## Non-Goals

- Do not begin with a generic data platform, service mesh, or reusable framework.
- Do not add a broker before queued work has a concrete delivery and retry contract.
- Do not use microservices merely to maximize service count; each service needs an ownership or scaling boundary that can be tested.
- Do not claim high availability from replicas when the store or external feed remains a single point of failure.
- Do not make the live USGS service a test dependency.
- Do not make automatic scaling, chaos testing, or a production-sized observability stack prerequisites for the first map.
- Do not expand into earthquake prediction or hazard advice; this is a data systems and operations project.

## Main Design Risk

The likely failure mode is letting infrastructure become the project and delaying the first visible event. Keep every operational layer attached to the same end-to-end event journey. A new service or platform feature earns its place by improving ownership, resilience, scale, inspectability, or a testable operational promise.

## What Would Make A V2 Worth Starting

Start a v2 only after a complete v1 has taught a specific architectural limit: for example, event revisions prove difficult to audit in the current store, the query model cannot meet a measured latency target, or the work queue cannot express the retry and replay behavior the project needs. A desire to use a different framework or add more services is not enough. Preserve the v1 tests and operational evidence as the behavior v2 must explain or improve.
