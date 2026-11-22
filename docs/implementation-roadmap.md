# Implementation Roadmap and Acceptance Criteria

Status: proposed delivery sequence; no implementation has started. See [handoff](../HANDOFF.md) for confirmed user choices and [architecture](reference-architecture.md) for behavior.

## Phase 1 — Smallest useful generation foundation

- Initialize the TypeScript shared package and development tooling.
- Implement model profiles, generation, schema output, streaming, cancellation, normalized errors, and telemetry hooks.
- Connect two distinct provider vendors through direct AI SDK integrations.
- Implement one useful structured-generation example through the public use-case boundary.
- Establish representative evaluation data and baseline measurements.

Acceptance:

- Changing the configured model profile does not change business logic.
- Both vendors pass the same applicable contract suite and are behaviorally evaluated.
- Unsupported capabilities fail explicitly.
- Invalid or incomplete output is never returned as validated domain data.
- Buffered and streamed calls expose consistent terminal meaning.
- Default telemetry excludes sensitive content and credentials.

## Phase 2 — Read-only agent module

- Add validated tool definitions and authorized execution.
- Reuse model and execution-context primitives for the bounded loop.
- Supply one practical read-only example.
- Apply the proposed five-turn default, sequential tool execution, and independently configured call/data/deadline limits.

Acceptance:

- Every tool call passes schema and caller-authorization checks.
- Unknown/disallowed tools never execute.
- Invalid arguments cannot bypass authorization or inject caller identity.
- Complete arguments are required before execution during streaming.
- Cancellation, deadlines, and turn/tool limits stop further scheduling.
- Exhaustion or incomplete work is reported explicitly.

## Phase 3 — Production qualification

- Add behavioral regressions, provider contract checks, and failure injection.
- Configure operational dashboards, concurrency/rate limits, and release gates.
- Establish workload-specific quality, latency, and cost thresholds from measured baselines.
- Use deterministic scoring where possible and calibrated model grading for subjective criteria.
- Include human review where failures have consequential outcomes.

Required scenarios:

| Area | Scenarios |
| --- | --- |
| Model responses | Refusal, truncation, malformed JSON/schema output, business-rule failure, unsupported model capabilities. |
| Reliability | Rate limits, transient provider errors, bounded retries, timeout, cancellation, and interrupted streams. |
| Tools | Unauthorized calls, invalid arguments, unknown tools, oversized results, repeated unsuccessful calls, and untrusted instructions in tool results. |
| Telemetry | Trace correlation, requested/resolved model identity, prompt version, stop reason, usage, privacy defaults, and missing/partial usage handling. |
| Portability | Equivalent task success across providers; do not require identical wording. |
| Economics | Latency and cost distributions alongside quality; include retries and judge costs. |

CI should separate fast deterministic tests from billable live checks and evaluations. Avoid flaky requirements based on exact free-form output strings. Any paid runs require available credentials and execution controls; do not assume the existing `.env` contains the needed configuration.

Rollout:

- Version prompts, schemas, model profiles, and package dependencies.
- Qualify changes against the same baseline dataset.
- Roll out changes gradually and retain the previous configuration for rollback.
- Monitor task success, failures, latency, limit exhaustion, and expenditure.
- Choose an actual monitoring backend when deployment requirements are known; OpenTelemetry instrumentation alone is not a deployed observability system.

## Phase 4 — Requirement-driven expansion

| Trigger | Addition |
| --- | --- |
| External knowledge materially improves the task | Permission-aware RAG with source/version evidence and separate retrieval/grounding evaluations. |
| Conversations must continue across requests | Application-owned conversation persistence with retention and access rules. |
| Runs must survive restarts or wait for people | Durable orchestration, persisted state, and explicit resume behavior. |
| External changes are required | Authorization/approval policy, idempotency, action records, audit, and reconciliation before exposing write tools. |
| Shared model governance becomes necessary | Central gateway and possibly distributed rate/budget controls. |
| Existing integrations use MCP | Adapter with protocol security and lifecycle handling. |
| Specialization or parallelism demonstrates improvement | Bounded multi-agent composition; evaluate against simpler baselines first. |

Do not add speculative infrastructure merely to reserve an extension point. Preserve focused interfaces and introduce new modules when concrete capabilities are needed.

## Open implementation choices

The prior discussion settled architectural direction, not a complete package specification. Resolve these during the first implementation slice:

- Package name, package manager, supported Node.js version, build/export layout, and compatible pinned library versions.
- Two initial provider vendors and concrete model IDs, based on access and baseline evaluation. No provider or model has been selected.
- Real first generation and agent use cases, representative fixtures, quality thresholds, and evaluation ownership.
- Exact request/result/event types and failure representation.
- Deadline durations, tool timeout, total tool-call ceiling, output/context limits, and budget/concurrency settings.
- Identity/authorization integration and approved read-only tool implementations.
- Promptfoo versus LangSmith adoption if the user changes the current recommendation.
- Monitoring backend, production hosting, CI platform, and any HTTP/job adapter.
- Data classification, retention, and whether conversation persistence is actually needed.

Do not read or print secrets to answer these questions. Inspect only safe configuration metadata when necessary, and obtain credentials through an appropriate secret mechanism.

## Practical first deliverable

A small shared package, one structured-generation example, one bounded read-only agent example, and a reusable test/evaluation suite. No frontend, central gateway, vector database, or durable orchestration service is part of this initial deliverable.
