# modelport — Plan

A provider-agnostic TypeScript backend template for generative and agentic AI features, built to production standards. A team forks modelport, adds its use case, and configures it instead of rebuilding the foundation. Favor small composable pieces and existing libraries over a home-grown AI framework.

**Status (2026-12-06):** design only. No package manifest, code, or tests exist yet. This document covers the core system only; use cases are decided when we reach them. Verify library versions and hosting details against current docs when implementing.

## 1. Goals

- Support multiple model providers without coupling business logic to one vendor.
- Cover structured generation first, then a bounded tool-using agent.
- Make providers, models, prompts, and tools replaceable without broad application changes.
- Keep the reusable core separate from use-case and deployment-specific code, so another team can adopt and verify it in their own context.
- Build in observability, audit, evaluation, reliability, security, and cost control.
- Keep optional complexity (RAG, memory, durable workflows, multi-agent, gateway) out until a concrete need appears.

Provider agnosticism means _controlled replaceability_, not identical behavior. Every provider/model combination still needs capability checks and evaluation.

## 2. Decisions

**Confirmed by the user**

| Area                 | Decision                                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Language             | TypeScript-first                                                                                                               |
| First workloads      | Structured generation + a bounded tool-using agent                                                                             |
| Deployment           | Standard cloud app using hosted model APIs                                                                                     |
| Reuse model          | Template: teams fork the repo, add use cases in it, and configure it. Not published to npm; not a shared service              |
| Agent authority      | Read-only tools first                                                                                                          |
| Scope                | Backend only; frontend deferred                                                                                                |
| AI evaluation        | LangSmith (replaces the earlier Promptfoo recommendation)                                                                      |
| Model integration    | AI SDK Core + **direct** provider adapters from the start (no hand-written HTTP adapter first), behind a thin app-owned facade |
| First provider       | OpenAI                                                                                                                         |

**Recommended, not yet approved**

| Technology                                         | Role                                                                        |
| -------------------------------------------------- | --------------------------------------------------------------------------- |
| Node.js (current LTS)                              | Runtime                                                                     |
| Zod                                                | Config, output, and tool-input schemas; business rules validated separately |
| Plain functions                                    | Predictable workflow sequencing                                             |
| OpenTelemetry                                      | Portable traces/metrics; content capture **off** by default                 |
| Vitest                                             | Deterministic backend tests (fakes, no credentials)                         |

A dedicated vendor SDK is justified only if a required feature fails qualification through AI SDK.

**Open**

| Question                                | Why it matters                                                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Second provider                         | Provider agnosticism is untested until a second provider passes the same eval suite                                |
| Add an MCP server?                      | A second entry point beside the HTTP server, with its own auth and audit                                           |
| Provider credential identity            | One service credential vs per-tenant credentials changes credential references and audit records                   |
| Audit sink failure behavior             | Recommended: a tool call fails if its audit record cannot be written                                               |

## 3. Packaging

**Principles**

- **Reusable core, separate specifics.** The core holds no use-case prompts, schemas, or deployment settings.
- **Forks stay mergeable.** Forks never edit `src/core`; they change features, server wiring, and config. Core changes go upstream, so forks can keep merging updates.
- **Parameterize what varies** between deployments (§5), each with a documented default. Safety invariants are not settings.
- **Package while the design is fresh.** Docs, eval cases, and config defaults change in the same change as the code they describe. Significant decisions get a short record in `docs/decisions/` that says why.
- **Balance effort against reuse.** Build now what is expensive to retrofit: module boundaries, the config schema, the audit event shape, the eval dataset format. Defer what is cheap to add when a team needs it: an MCP server, multi-tenant config tooling.

**Layout** (one app, one deployable)

| Path                    | Contents                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| `src/core/`             | Model facade, profiles, tool executor, agent loop, config schema, audit events            |
| `src/features/<name>/`  | One use case: prompts, schema, business rules, tools, and a transport-agnostic function with thin route adapters; added by the forking team |
| `src/server/`           | HTTP server: routes, authentication → execution context, OTel and audit sink wiring       |
| `evals/<name>/`         | Dataset, rubric, scorers, thresholds for one use case                                     |
| `docs/decisions/`       | Short decision records                                                                    |

Deployment settings come from the environment, documented in `.env.example`, never from code.

Dependencies point inward: `src/core` imports nothing from `src/features` or `src/server`; features import core; the server wires both. A lint rule enforces this.

## 4. Architecture

```mermaid
flowchart TD
    App["Server: API routes, jobs"] --> UseCases["Use-case functions"]
    Config["Validated config"] -.-> UseCases
    UseCases --> Agent["Optional bounded agent"]
    UseCases --> Models["Model facade"]
    Agent --> Models
    Agent --> Tools["Authorized tool executor"]
    Tools --> Services["App services / external APIs"]
    Models --> SDK["AI SDK direct adapters"]
    SDK --> Providers["Model endpoints"]
    Policy["Execution context, limits, telemetry"] -.-> Models
    Policy -.-> Agent
    Policy -.-> Tools
    Models -.-> Audit["Audit sink"]
    Tools -.-> Audit
```

These are module boundaries in one deployment, not services.

| Component          | Responsibility                                                                                            |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| Use-case functions | Prompts, domain schemas, business rules, sequencing                                                       |
| Model facade       | `generate` / `stream`; normalized results, model identity, usage, failure categories                      |
| Model profiles     | Logical names (e.g. `structured-extraction`, `tool-assistant`) → explicit adapter, model ID, capabilities |
| Tool executor      | Validate args, allowlist, caller authorization, timeouts, size limits, concurrency                        |
| Agent module       | Bounded model→tool→observation loop; optional entry point                                                 |
| Execution context  | Trusted user/tenant, deadline, cancellation, trace correlation, limits                                    |
| Audit events       | Versioned event shape emitted by the facade and tool executor to a configured sink                        |
| Evaluation suite   | Portable dataset, rubric, and scorers, separate from the runtime code                                     |

AI SDK already handles provider differences; the facade must not duplicate it. The facade exists to add what AI SDK does not: profiles, outcome categories, limits, explicit content-capture settings, and audit events.

Use cases own domain logic. The server owns authentication, API/job delivery, and wiring to storage and the audit sink. Use plain functions and factory arguments for DI — no DI container, plugin system, or workflow DSL.

**Conceptual public API** (not final signatures)

- `generate(request, context)` — returns content, validated output, completion status, usage, resolved model.
- `stream(request, context)` — same, as an async event stream with one explicit terminal outcome.
- `Tool<Input, Output>` — name, description, schema, execute fn, authorization requirement, audit description of the data it touches.
- `runAgent(request, context)` — instructions, profile, allowed tools, limits → result + execution summary.
- `AuditSink` — receiver for audit events, chosen per deployment.

Keep SDK types inside the integration layer; don't build a universal canonical schema or one interface for every modality.

## 5. Configuration

One config object, validated with Zod at startup; invalid config fails fast. Every parameter has a documented default or is explicitly required.

| Parameter             | Covers                                                                       | Default                                                     |
| --------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Model profiles        | Profile → adapter, model ID, declared capabilities                           | Required                                                    |
| Prompts               | Versioned prompt files; ID + version recorded in telemetry and audit         | Bundled with the use case                                   |
| Limits                | Turns, total tool calls, returned bytes, model output, deadline, concurrency | 5 turns, sequential tool execution; others set per use case |
| Tool scopes           | Allowlist per profile and tenant                                             | Read-only tools; provider-executed tools excluded           |
| Retries               | Which layer retries, and how often                                           | AI SDK's 2 retries, or 0 if an outer layer retries           |
| Credential references | Env var or secret-manager name, never the secret itself                      | `OPENAI_API_KEY`                                            |
| Telemetry             | Content capture                                                              | Off                                                         |
| Audit sink            | Where audit events go                                                        | Required; running without one is an explicit opt-out        |
| Eval thresholds       | Pass threshold per metric                                                    | Defined in the eval suite                                   |

**Not configurable:** caller/tenant identity comes only from the trusted execution context; tool arguments are validated before every call; only complete, locally validated output reaches the app as domain data; unknown usage is reported as unknown.

## 6. Runtime rules

**Model profiles**

- Each profile resolves to an explicit direct adapter (never a bare model string that may route through a gateway).
- Resolve once per run. Never switch providers mid-agent-loop.
- Declare support per model + feature combination; reject unsupported requirements before transport. A "dropped setting" warning is a failure, not a pass.
- Keep provider continuation state (e.g. thought signatures) private and intact.
- Record requested profile and resolved provider/model.

**Structured output — distinct outcomes**
Validated result · refusal · truncation · schema failure · business-rule failure · cancellation · transport failure · unknown. Only a complete, locally validated result reaches the app as domain data. Partial streamed objects are never validated data. Repairs must be explicit and bounded.

**Tools and agent**

- Model tool calls are untrusted proposals. Before **each** call: complete args validated, allowlist + trusted-tenant authorization, remaining budget, cancellation check. Bound the result before returning it to the model.
- Never take caller/tenant identity from model arguments.
- Return an explicit incomplete/limit/failure outcome instead of claiming success.
- Before any write tools: approvals, idempotency, action records, reconciliation.

**Streaming**
Small event vocabulary (text deltas, tool lifecycle, terminal outcome). HTTP/SSE stays in the app. Don't run incomplete tool args, propagate cancellation, respect backpressure, mark interrupted streams incomplete, never replay after output reached the caller, and report unknown usage as unknown (not zero).

**Reliability, security, cost**

- **One retry owner.** Retries never outlive the deadline.
- Normalize errors: auth, rate limit, timeout, unsupported capability, invalid output, provider failure, tool failure.
- Fallbacks are opt-in between runs only.
- Credentials server-side, least privilege, authorization outside prompts, retrieved/tool content treated as untrusted.
- Telemetry: request → model step → tool; profile, prompt version, stop reason, retries, latency, usage, estimated spend. The core sets content capture off explicitly; the server registers the OTel SDK/exporters.
- Bound context, output, turns, tool calls, and concurrency.

## 7. Audit logging

Audit is separate from telemetry. Telemetry serves debugging and performance and may be sampled. Audit serves accountability: never sampled, and durably stored by the deployment.

Each record answers:

- **Which identity:** caller, tenant, and the credential reference used to reach the provider (never the secret).
- **What data:** IDs of records the run touched, not their content; a digest of tool arguments.
- **What actions:** model calls (profile, resolved model, prompt version, outcome), tool calls (name, outcome, result size), authorization denials, and limit hits.

`core` owns the versioned event shape; each deployment owns storage and retention. Content is excluded by default, consistent with telemetry. Audit covers read-only tools from the start, since reads can touch sensitive data.

## 8. Testing and evaluation

- **Vitest (every PR, offline):** fake models and tool fixtures; error mapping, retries/deadlines, invalid output, authorization, limits, cancellation, audit events emitted.
- **Portable eval suite:** another team must be able to confirm modelport works in their context.
  - Dataset in a neutral format (JSONL: input, expected, tags) that a team can extend with its own cases.
  - Written rubric plus code scorers, with a pass threshold per metric.
  - LangSmith runs and reports the suite but does not own the format. The same dataset can later feed `evalrun`.
  - A local mode that runs scorers without uploading, so a team can try it on its own data under its own credentials. LangSmith's Vitest integration uploads inputs/outputs regardless of runtime trace settings — verify current behavior before relying on any opt-out.
- **Live runs (separate CI job):** the real use-case functions against every configured provider; triggered by changes to prompts, profiles, or agent behavior.
- **Metrics:** generation — field accuracy, business validity, refusal handling, latency, cost. Agent — completion, tool selection, unnecessary calls, missing-evidence behavior. Prefer code-based scoring; calibrate LLM judges. No exact-text matching on free-form answers.
- **Data egress:** before the first live run, name an evaluation owner who sets fixture eligibility, destination, access, retention, and max run cost. Start with approved synthetic fixtures. If eval data must stay in your cloud, LangSmith BYOC/self-host requires the Enterprise plan.
- Include curated adversarial cases (untrusted instructions in user input and tool results). Revisit Promptfoo only if automated red-teaming becomes a requirement.

## 9. Documentation

The root README and each use case's README have the same sections:

- **Requirements:** Node version, env vars, provider accounts, network egress.
- **Inputs:** accepted schemas, size limits, formats.
- **Handled failures:** each outcome and error category, and what the caller should do.
- **Audit:** what data it touches, which identity it uses, what actions it performs.
- **Verify:** the commands that prove it works, with expected results and eval thresholds.
