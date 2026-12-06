# evalrun

A small command-line tool, written in Rust, that tests prompts against AI models and tells you whether a change made things better or worse.

It is a learning project: the first Rust build, done after the TypeScript work in [PLAN.md](../PLAN.md).

## What it does

1. You write a set of test cases: inputs plus what a good answer looks like.
2. You pick a prompt and one or more models.
3. `evalrun` sends every case to every model, scores each answer, and records the results.
4. It shows a summary: how many passed, how fast it was, and what it cost.
5. Later, after you change a prompt or model, you run it again and compare. It shows exactly which cases got better or worse.

## What it looks like end to end

**Write test cases.** For example, a handful of invoices and the vendor and total you expect from each. Include a few tricky ones, such as a missing total or a document with injected instructions.

**Check the setup** without calling any model:

```
evalrun validate --config suites/invoices.toml
```

**Run it:**

```
evalrun run --config suites/invoices.toml
```

```
model         pass   score  p50 ms  cost    failures
candidate-a   27/30  0.91   840     $0.18   2 schema, 1 timeout
candidate-b   29/30  0.96   1300    $0.52   1 refused
```

**Change something and compare.** For example, edit the prompt or swap a model:

```
evalrun compare runs/<before>/ runs/<after>/
```

```
fixed      inv-007, inv-021
regressed  inv-014   (was: abstained correctly, now: invented a total)
unchanged  27 cases
```

A regression makes the command fail, so it can block a change in CI.

## What you learn

- **AI engineering:** designing test cases, scoring answers, refusals vs. truncation vs. bad output, comparing models on quality, speed and cost, and why one good run proves little.
- **Rust:** reading files and JSON, calling HTTP APIs, async code, running many requests at once safely, timeouts and retries, and modelling every possible outcome as a type.

## Not decided yet

The detailed design: file formats, internal structure, and which providers and scorers come first. That gets written when the build starts.
