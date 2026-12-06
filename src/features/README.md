# Features

One folder per feature: `src/features/<name>/`.

| Path        | Contents                                             |
| ----------- | ---------------------------------------------------- |
| `prompts/`  | Versioned prompt files                               |
| `schema.ts` | Input and output schemas                             |
| `rules.ts`  | Business rules                                       |
| `tools/`    | Tools the feature exposes to an agent                |
| `<name>.ts` | The feature function, independent of transport       |
| `route.ts`  | Thin HTTP adapter around `<name>.ts`                 |
| `README.md` | Requirements, inputs, failures, audit, how to verify |

## Rules

- Import the core only through `src/core/index.ts`.
- `<name>.ts` takes the execution context as an argument. Caller identity comes only from that context.
- `route.ts` holds no business logic.
