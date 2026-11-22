# Reference Architecture

See [handoff and decision status](../HANDOFF.md) before interpreting this proposal as an implementation specification.

## Recommended shape

A shared TypeScript package wraps existing model integration machinery and provides a small set of application-owned operations. The consuming application owns domain logic, caller identity, business data, storage, and API/UI delivery.

```mermaid
flowchart TD
    App["Application: API, jobs, workers"] --> UseCases["Use-case functions and workflows"]
    UseCases --> Agent["Optional bounded agent runtime"]
    UseCases --> Models["Model facade"]
    Agent --> Models
    Agent --> Tools["Authorized tool executor"]
    Tools --> Services["Application services and external APIs"]
    Models --> SDK["AI SDK provider integrations"]
    SDK --> Providers["Hosted or private model endpoints"]
    Retrieval["Optional retrieval module"] --> UseCases
    Retrieval --> Tools
    Policy["Execution context, limits, telemetry"] -.-> Models
    Policy -.-> Agent
    Policy -.-> Tools
```

These are module boundaries, not service boundaries. No central AI service is required initially.

## Components and responsibilities

| Component | Responsibility |
| --- | --- |
| Use-case functions | Prompts, domain input/output schemas, business rules, and predictable sequencing. Examples: invoice extraction, document summarization, support answers. |
| Model facade | Buffered generation and streaming; normalize useful results, model identity, usage, and actionable failure categories. |
| Model profiles | Map logical use-case names to explicit model IDs, provider integrations, capabilities, defaults, and qualified alternatives. |
| Tool executor | Validate complete arguments; enforce allowlists, caller authorization, timeouts, result-size limits, and concurrency rules; invoke existing service functions. |
| Agent module | Run a bounded model–tool–observation loop, delegating integration and execution to the shared primitives. |
| Execution context | Trusted user/tenant context, deadline, cancellation, trace correlation, and execution limits. |
| Evaluation harness | Exercise complete use cases and compare changes; run outside production request execution. |

Use plain functions and constructor/factory arguments for dependency injection. Static configuration maps are sufficient for model and tool registration. Avoid a custom dependency-injection container, plugin marketplace, or workflow configuration language.

## Proposed public operations

The names below are conceptual contracts, not finalized TypeScript signatures.

| Operation | Minimum contract |
| --- | --- |
| `generate(request, context)` | Instructions/messages, logical model profile, optional output schema. Return content, validated output where requested, completion status, usage, and resolved model identity. |
| `stream(request, context)` | Equivalent operation as an asynchronous event stream with an explicit terminal result or failure. |
| `Tool<Input, Output>` | Name, description, validation, execution function, and authorization requirements. |
| `runAgent(request, context)` | Instructions, model profile, allowed tools, and execution limits. Return a final result and execution summary. Expose through an optional package entry point. |

Use SDK-native types inside the integration module when useful. Keep SDK objects out of domain-service contracts, public application responses, and persisted business records. Avoid duplicating every SDK type in an attempted universal canonical schema.

Do not create one universal provider interface for language generation, embeddings, image/audio generation, realtime sessions, and hosted agents. Introduce separate capability interfaces only when needed.

## Model profiles and portability

- Use logical profiles such as `structured-extraction` and `tool-assistant`.
- Resolve the profile once per run; retain that configuration for the run.
- Declare support per concrete model configuration, including combinations such as tools plus structured output plus streaming.
- Reject unsupported requirements explicitly. Do not silently drop options or weaken validation.
- Keep provider-specific tuning inside typed integration configuration.
- Start with deterministic selection. Introduce dynamic routing only after measured benefit.
- Record the requested profile and resolved provider/model for debugging and evaluation.

Provider compatibility is behavioral as well as syntactic. An API-compatible endpoint does not establish identical tool semantics, output-schema support, cancellation, or streaming behavior.

Preserve provider-specific continuation information privately. Do not flatten an active transcript into text and assume it can resume losslessly elsewhere. Google documents thought blocks/signatures that matter for stateless continuation: [thinking documentation](https://ai.google.dev/gemini-api/docs/thinking).

Initially, choose a different provider for a new run. Do not transparently switch providers midway through an active agent loop. Future handover requires an explicit tested strategy, not forwarding opaque state to an unrelated vendor.

## Structured outputs

Use Zod schemas through the model SDK's structured-output support. Prefer native constraints where supported, then validate locally. Treat JSON validity, schema validity, business validity, and factual correctness as different concerns.

Represent these outcomes distinctly:

- Validated result.
- Refusal.
- Incomplete/truncated generation.
- Schema failure.
- Transport/provider failure.

Apply separate business validation to identifiers, authorization, arithmetic, or other domain constraints. Repair attempts must be explicit, bounded, and included in latency and cost measurements.

Do not treat partial streamed objects as validated domain data. [AI SDK structured-output documentation](https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data)

## Tools and bounded agents

Treat model-generated tool calls as untrusted proposals. Before execution:

1. Assemble and validate the complete arguments.
2. Check tool allowlist and trusted caller permissions.
3. Apply deadline, timeout, concurrency, and output-size policies.
4. Execute the existing application service function.
5. Return bounded results and record execution metadata.

Never accept caller or tenant identity from model-generated arguments as authority. Read-only tools still require access controls and network restrictions where appropriate.

Initial defaults and requirements:

- Read-only tools only.
- Five model turns by default.
- Sequential tool execution initially.
- Independently bounded total tool calls, returned data, and model output.
- Required overall deadline and bounded tool operations; concrete durations remain to be chosen per workload.
- Stop when limits are exhausted or behavior repeatedly fails.
- Return an explicit incomplete/limit/failure outcome rather than claiming task success.

Reuse the SDK's multi-step mechanisms and wrap execution with application policies. Step-count stopping is not a replacement for deadline and tool-call limits. [AI SDK tool calling](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling)

Provider-executed tools need separate review because local tool execution controls may not govern them.

Before write tools are introduced, add appropriate authorization/approval, durable action records, idempotency, audit behavior, and reconciliation for ambiguous outcomes. Neither a checkpoint nor a retry guarantees exactly-once external effects.

## Streaming

Normalize a small event vocabulary: text deltas, tool lifecycle events, and terminal success/failure/incomplete outcomes. Keep HTTP/SSE transport in an application adapter rather than requiring a web framework in the package.

- Do not execute incomplete streamed tool arguments.
- Propagate cancellation to provider calls and tools where supported.
- Stop scheduling new work after cancellation.
- Bound buffering and respect backpressure.
- Mark interrupted streams incomplete.
- Do not transparently retry after output has reached the caller.
- Preserve unknown or partial usage as such; do not report missing usage as zero.

## Reliability, security, observability, and cost

| Area | Baseline |
| --- | --- |
| Retries | One owner for retries; bounded exponential backoff with jitter for transient failures; respect provider guidance and deadlines. Prevent retries multiplying across SDK, application, and any future gateway. |
| Timeouts | Overall execution deadline plus bounded model and tool operations. |
| Errors | Normalize authentication, rate limit, timeout, unsupported capability, invalid output, provider failure, and tool failure; retain private underlying causes. |
| Fallbacks | Opt-in between runs initially; qualify capability, quality, and data-processing compatibility. |
| Security | Server-side credentials, least privilege, safe output rendering, network destination controls, retention rules, and authorization outside prompts. Treat retrieved/tool content as untrusted. |
| Telemetry | Trace request → model step → tool; capture model/profile, prompt version, stop reason, retries, latency, usage, and estimated spend. Avoid content capture by default. |
| Cost | Bound context, output, turns, tool calls, and concurrency; estimate before scheduling more work and reconcile returned usage afterward. An in-flight call may overshoot an estimated monetary budget. |

Use OpenTelemetry/OTLP and isolate evolving GenAI convention mappings. Explicitly configure input/output capture off rather than assuming SDK defaults are private. Sources: [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md), [AI SDK telemetry](https://ai-sdk.dev/docs/ai-sdk-core/telemetry).

## Core versus optional capabilities

| Placement | Capability |
| --- | --- |
| Core primitives | Model facade/profiles, schema validation, streaming, execution context, errors, telemetry hooks, and safe reusable tool contracts/execution. |
| Optional module shipped initially | Bounded read-only agent runtime; generation-only consumers should not require it. |
| Application-owned | Domain schemas, prompts, business rules, authorization integration, storage, API routes, and background-job delivery. |
| Optional later | RAG, conversation persistence, long-term memory, durable execution, approvals/writes, MCP adapters, multi-agent coordination, gateway, distributed quotas, semantic caching. |

### Memory

Separate current execution state, conversation history, and durable user knowledge. Initially keep current-run state in memory. Persist conversations through application storage only when required. Long-term memories need provenance, access control, retention, correction, and deletion; a vector database is not a universal memory layer.

### RAG

Separate ingestion from request-time retrieval. Return permission-filtered evidence with source identifiers and versions. Evaluate retrieval relevance and answer grounding separately. Start with existing search, then add vectors or reranking when measured results justify them. Changing embedding models generally requires re-embedding the corpus. PostgreSQL plus pgvector is a candidate if PostgreSQL already fits the application: [pgvector](https://github.com/pgvector/pgvector).

### Durable and multi-agent execution

Use durable orchestration when runs must survive restarts, wait for humans, or outlive request handling. Add multi-agent behavior only for demonstrated specialization, useful parallelism, or independently operated agents; compare against a single agent and ordinary parallel functions under the same quality, latency, and cost budget.

MCP is an optional tool/context interoperability adapter; A2A addresses independently operated agents. Neither should define internal application architecture. Remote integrations retain authentication, audience validation, and network-security requirements. [MCP security](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices), [A2A specification](https://a2a-protocol.org/latest/specification/)
