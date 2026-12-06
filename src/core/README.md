# Core

The reusable engine. App-specific code belongs in `src/features` and `src/server`, not here.

## Rules

- Imports nothing from `src/features` or `src/server`.
- Knows nothing about HTTP or any other transport.
- Holds no domain logic and no storage.
- `index.ts` is the public surface. Import the core only through it.

## Folders

| Folder       | Responsibility                              |
| ------------ | ------------------------------------------- |
| `config/`    | Config schema, env parsing, credential refs |
| `context/`   | Execution context: caller, tenant, request  |
| `models/`    | Model facade and profiles                   |
| `tools/`     | Tool definitions and executor               |
| `agent/`     | Bounded agent loop                          |
| `audit/`     | Audit event shape and sink interface        |
| `telemetry/` | Span and attribute helpers                  |
