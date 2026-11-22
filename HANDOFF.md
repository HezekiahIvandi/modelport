# AI Backend Foundation — Handoff

Prepared: 2026-11-03 (Asia/Bangkok)

## Purpose

Design a lean, production-ready, provider-agnostic backend foundation for generative AI and agentic AI applications. Favor small, composable components and existing libraries over creating a universal AI framework.

This handoff consolidates the architecture proposal, the user's explicit preferences, stack explanations, testing-tool comparisons, and implementation roadmap from the conversation. It is a design record, not a claim that the foundation has been implemented.

## Read next

1. [Reference architecture](docs/reference-architecture.md): components, interfaces, runtime behavior, security, and extension boundaries.
2. [Technology and evaluation choices](docs/technology-and-evaluation.md): stack rationale, Vitest, Promptfoo, LangSmith, and alternatives.
3. [Implementation roadmap](docs/implementation-roadmap.md): staged delivery, acceptance criteria, and unresolved choices.

## Original requirements

- Support multiple model providers without coupling business logic to one vendor.
- Support both ordinary LLM-powered features and model-directed tool workflows.
- Address structured outputs, tool calling, streaming, orchestration, memory, RAG, and multi-agent execution where justified.
- Make providers, models, tools, and capabilities replaceable without broad application changes.
- Include observability, evaluation, reliability, security, and cost management.
- Distinguish essential primitives from optional modules and premature complexity.
- Compare existing libraries and standards, explain trade-offs, and provide a practical implementation roadmap.

## User-confirmed direction

| Decision | User preference |
| --- | --- |
| Language | TypeScript-first. |
| Initial workloads | Structured generation plus a bounded tool-using agent. |
| Deployment assumption | Standard cloud application using hosted model APIs. |
| Reuse model | Shared package embedded in consuming applications. |
| Initial agent authority | Read-only tools first. |
| Current scope | Design the backend base first; defer frontend work. |

The user subsequently asked why Vitest belongs in a backend stack, whether Vitest and Promptfoo are commonly paired, and how LangSmith compares with Promptfoo for this foundation.

## Current recommendations, not explicit user selections

- TypeScript and Node.js for the backend/shared package.
- AI SDK Core behind a narrow application-owned model facade.
- Zod for output and tool-input schemas, plus separate business validation.
- Plain functions for predictable workflows.
- An optional agent module reusing SDK tool-loop machinery with application-enforced policies.
- OpenTelemetry for portable instrumentation, with sensitive content capture disabled by default.
- Vitest for backend correctness and policy tests.
- Promptfoo as the initial evaluation candidate, with LangSmith as the stronger alternative when shared tracing, datasets, review, and production feedback are required together.

Do not describe these package choices as irrevocably approved. The user has explored them; no implementation or installation was requested before this documentation handoff.

## Architectural position

Provider agnosticism means controlled replaceability, not identical behavior across models. Business logic should remain stable when a profile changes, but each provider/model combination still needs capability checks and evaluation.

Start in one application or worker deployment. The boundaries in the architecture are logical modules, not separate services. A central gateway, vector database, graph engine, long-term memory subsystem, and multi-agent coordinator are optional additions.

## Workspace status

- Workspace: `C:\Users\Hezek\Desktop\PROJECT\chatbot-usecase`.
- At handoff, the workspace contained an existing `.env`; there was no application code or package manifest.
- No applicable `AGENTS.md` was found in the workspace or inspected ancestor locations.
- No packages have been installed and no application has been implemented or tested.
- The `.env` contents were not read. Preserve the file and never copy secrets into documentation, test fixtures, or logs.
- This handoff adds Markdown documents only.

## Guidance for the next engineer or agent

Read the linked documents, preserve the user-confirmed preferences, and distinguish recommendations from open choices. Recheck the workspace before implementing because it may have changed since this export.

If asked to implement, begin with the smallest generation slice and then the read-only agent. Choose and pin compatible dependency versions using current official documentation. Keep evaluation tools outside runtime contracts, and do not create a frontend or install optional orchestration infrastructure merely because it appears in the roadmap.

## Source freshness

The linked official sources were consulted during the preceding architecture discussion, principally on 2026-10-28. This export preserves that discussion and does not revalidate dependency versions, commercial plans, or documentation on 2026-11-03. Version and hosting details must be verified before implementation or purchase.
