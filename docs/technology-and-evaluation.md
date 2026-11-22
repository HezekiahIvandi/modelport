# Technology Stack and Evaluation Decisions

## Scope and decision status

The user chose a TypeScript-first shared package and then narrowed the current scope to the backend base. The products below are recommendations discussed in the conversation, not installed dependencies or final procurement decisions.

## Recommended initial backend stack

| Technology | Purpose and justification |
| --- | --- |
| TypeScript + Node.js | Shared language for the reusable backend package, application services, asynchronous model calls, streaming, and tool integrations. |
| AI SDK Core + direct provider adapters | Reuse model integration, streaming, structured output, and tool machinery behind a thin application-owned facade. Avoid rewriting provider request translation. |
| Zod | Define runtime schemas and infer TypeScript types for outputs and tool arguments. Add domain validation separately. |
| Plain functions | Predictable workflow sequencing, explicit data flow, and straightforward debugging. |
| SDK tool-loop support behind an optional agent module | Bounded model-directed tool use with application-enforced authorization and execution policies. |
| OpenTelemetry | Portable traces and metrics without choosing one monitoring backend as a core dependency. |
| Vitest | Development-time correctness, adapter-contract, and execution-policy tests. |
| Promptfoo | Initial evaluation candidate for provider comparisons, output/agent quality, regression checks, and adversarial cases. |

AI SDK sources: [overview](https://ai-sdk.dev/docs/introduction), [provider management](https://ai-sdk.dev/docs/ai-sdk-core/provider-management).

## Why Vitest belongs in a backend stack

Vitest supports Node.js testing and defaults to the Node environment. Its Vite origins do not require a frontend application. Useful features include asynchronous tests, mocks, fake timers, and TypeScript support. It is development tooling, not a production execution requirement. [Environment documentation](https://vitest.dev/config/environment), [getting started](https://vitest.dev/guide/)

Examples for this foundation:

- Provider failures map to useful error categories.
- Retries and deadlines follow policy.
- Invalid model outputs do not become validated domain results.
- Unauthorized tool calls never execute.
- Agent limits and cancellation stop further work.

Most of these checks should use fake responses and deterministic service substitutes. Live provider contract tests and behavioral evaluations need separate execution controls because they can be slow, variable, and billable.

Alternatives discussed:

| Runner | Selection criterion |
| --- | --- |
| Vitest | Recommended for a new TypeScript backend with convenient developer tooling. |
| `node:test` | Reasonable when minimizing dependencies is the primary preference. [Node documentation](https://nodejs.org/api/test.html) |
| Jest | Reasonable when a team already has established Jest conventions and infrastructure. |

The runner is replaceable and should not affect runtime architecture.

## Vitest and Promptfoo together

The conversation did not establish reliable adoption statistics for the specific pairing. Do not claim it is the industry-standard combination merely because it is supported.

Promptfoo explicitly documents use with Vitest/Jest. They are complementary and can run as separate CI suites without tight integration. [Promptfoo FAQ](https://www.promptfoo.dev/docs/faq/)

| Tool | Main question |
| --- | --- |
| Vitest | Does application code implement the expected behavior and enforce its policies? |
| Promptfoo | How well does the AI application perform across representative and adversarial inputs? |

These categories are not exclusive: evaluations can include deterministic assertions, and live integration tests can use Vitest. The separation concerns test purpose, repeatability, credentials, cost, and execution cadence.

Evaluate actual application functions, not a parallel copy of prompts and provider code inside the evaluation system. Promptfoo supports custom JavaScript adapters for this: [custom-provider documentation](https://www.promptfoo.dev/docs/providers/custom-api/).

## LangSmith versus Promptfoo for this foundation

| Criterion | Promptfoo | LangSmith | Implication for us |
| --- | --- | --- | --- |
| Primary role | Local-first evaluation and adversarial testing. | Integrated observability and evaluation platform. | Promptfoo covers the initial evaluation scope with fewer platform commitments. |
| TypeScript workflow | Custom adapters call application functions; configuration/CLI or library usage. | TypeScript SDK and dedicated Vitest integration. | LangSmith offers a cohesive code-based Vitest evaluation experience. |
| Provider comparison | Run cases across configured providers/models. | Compare experiments using different application/model configurations. | Both work; keep provider selection in the foundation. |
| Agent evaluation | Assert output, tool behavior, and instrumented traces. | Inspect runs and evaluate agent behavior with datasets/evaluators. | Both can assess the first bounded agent. |
| Production feedback | Connect evals with the chosen observability and feedback workflow. | Integrated route from production traces to datasets and regression experiments. | LangSmith is attractive when this workflow is required. |
| CI | CLI evaluations and threshold gates. | SDK/Vitest evaluations with tracked experiments. | Both satisfy the baseline. |
| Hosting | Start with local runner and CI artifacts; cloud features are optional choices. | Managed Cloud; BYOC/self-hosting were documented as Enterprise offerings. | Verify current commercial terms before selection. |

Sources: [Promptfoo FAQ](https://www.promptfoo.dev/docs/faq/), [custom adapters](https://www.promptfoo.dev/docs/providers/custom-api/), [tracing](https://www.promptfoo.dev/docs/tracing/), [CI](https://www.promptfoo.dev/docs/integrations/ci-cd/), [LangSmith Vitest](https://docs.langchain.com/langsmith/vitest-jest), [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation), [LangSmith hosting](https://docs.langchain.com/langsmith/platform-setup).

### Current recommendation

Start with Vitest plus Promptfoo and use OpenTelemetry for backend instrumentation. Do not adopt both Promptfoo and LangSmith evaluation systems initially.

For structured generation, evaluate field accuracy, domain validity, refusals, latency, and cost across model profiles. For the read-only agent, evaluate completion, correct tool selection, unnecessary calls, and missing-evidence behavior. Include malicious instructions in user input and tool results.

Select LangSmith instead if shared trace inspection, production-to-regression feedback, shared datasets, human annotation, and experiment history are near-term requirements. A broader integrated platform may simplify the total system when all those functions are needed.

LangSmith can integrate with the proposed AI SDK backend without requiring adoption of LangChain or LangGraph: [AI SDK tracing guidance](https://support.langchain.com/articles/9620089182-how-do-i-trace-vercel-ai-sdk-calls-with-langsmith).

Keep datasets and scoring logic portable. No evaluation vendor belongs in the core runtime contract. Model-based judges also consume inference budget and need calibration; a passing assertion is not proof of overall factual quality or safety.

### Other alternatives considered

- **Braintrust:** candidate when production traces, datasets, evaluations, and human review should share a team platform. It represents a broader platform choice than a standalone runner. [Documentation](https://www.braintrust.dev/docs)
- **Langfuse:** candidate for combined observability, production scoring, and offline experiments, particularly when self-hosting matters. Self-hosting brings operating responsibilities. [Evaluation documentation](https://langfuse.com/docs/evaluation/overview)
- Neither was chosen. Avoid collecting multiple overlapping platforms without a concrete requirement.

## Optional runtime and infrastructure choices

| Option | When justified | Trade-off |
| --- | --- | --- |
| Direct provider SDK | A narrow capability the shared integration cannot express. | Place behind a dedicated adapter; prevent vendor details leaking into business logic. |
| PostgreSQL + pgvector | Application storage plus measured need for vector retrieval. | No database is required merely to perform generation. [pgvector](https://github.com/pgvector/pgvector) |
| LangGraph | Graph state, interruptions, and checkpointed agent execution become first-class needs. | Extra orchestration concepts; unnecessary for the first small loop. [Persistence](https://docs.langchain.com/oss/javascript/langgraph/persistence) |
| Temporal TypeScript SDK | Durable business processes, timers, approvals, external actions, and recovery. | Additional infrastructure and workflow constraints; put nondeterministic calls in activities. [Documentation](https://docs.temporal.io/develop/typescript) |
| LiteLLM gateway | Multiple applications/languages need centralized credentials, routing, quotas, and spending controls. | Another operational dependency and translation layer. [Architecture](https://docs.litellm.ai/docs/proxy/architecture) |
| MCP | Needed integrations already expose MCP or interoperability provides concrete value. | Ordinary internal tools can remain functions; protocol adoption does not replace authorization. |

Avoid running competing orchestration engines initially. Keep dependencies and concrete model IDs pinned where possible, and qualify upgrades through contract tests and evaluations.

## Frontend discussion, now deferred

The proposed foundation is primarily backend: model access, tools, agent execution, validation, authorization, and operational controls stay server-side.

React/TypeScript, AI SDK UI, and Next.js were mentioned only as possible future application-layer options. They are not selected dependencies for the backend foundation. No HTTP framework has been selected either. The package should remain usable from different servers, workers, and future frontends.
