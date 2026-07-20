---
name: programming-practice-core
description: Apply to every software task. Guides an AI coding agent through a small, clear, data-aware, testable implementation workflow based on simplicity, clarity, generality, and automation.
---

# Programming Practice Core

## Purpose

Use this skill as the default operating method for implementation, maintenance, refactoring, and defect repair. The goal is not to produce the most abstract or compact code. The goal is to produce code that is correct, understandable, appropriately general, and easy to verify.

## Governing values

### Simplicity

Choose the least complicated design that meets the real requirements at the expected scale. Simplicity applies to algorithms, data structures, control flow, interfaces, error handling, dependencies, and deployment.

Do not confuse simplicity with lack of rigor. A simple solution must still define its boundaries, errors, ownership, and compatibility behavior.

### Clarity

Write for the next reader. Make important states and decisions visible. Prefer code whose behavior can be understood by reading it once over code that requires reconstructing hidden assumptions.

### Generality

Handle the range of situations required by the contract without hard-coding accidental properties of one example. Do not generalize speculatively. Generality must be justified by known variation, likely evolution, or a simpler design.

### Automation

Use formatters, tests, static analysis, generators, scripts, and profilers to make repeatable work mechanical. Do not rely on memory or manual repetition when the repository can enforce the rule.

## Required operating sequence

### 1. Establish context

Read the repository instructions and the relevant package, tests, documentation, configuration, and call sites. Identify existing conventions before proposing new ones.

For maintenance work, determine current observable behavior. Tests are evidence, but they are not the entire contract; also inspect public APIs, stored data, command behavior, and external integrations.

### 2. Define the problem before writing code

State the required behavior in operational terms:

- What inputs are accepted?
- What outputs or state changes are required?
- What errors are possible?
- What side effects occur?
- Who owns resources and mutable data?
- Which behavior must remain compatible?
- What are the important boundary cases?
- What scale and latency actually matter?

When a requirement is ambiguous and affects public behavior or irreversible data, ask for clarification or make the most conservative documented assumption. Do not invent a new contract silently.

### 3. Model the data and operations

Identify entities, invariants, relationships, lifecycle states, cardinality, ordering, identity, and mutation. Then list the operations the program must perform and their expected frequency.

Select data structures from those needs. Prefer ordinary slices, maps, records, queues, trees, or database constraints before custom structures. Use standard library implementations where they are adequate.

### 4. Plan the smallest coherent change

Keep the change local to the problem. Preserve existing public contracts unless a change is explicitly required. Separate required changes from optional cleanup.

A prototype may be useful to clarify an uncertain design, but do not confuse a working prototype with production code. Before shipping, revisit limits, malformed input, resource ownership, errors, concurrency, and observability.

### 5. Implement in the language's natural style

Use the repository's established idioms. Prefer readable statements, conventional control flow, accurate names, small focused functions, and explicit side effects.

Do not force patterns from another language into the current one. A language-independent principle should be expressed through native language mechanisms.

### 6. Verify continuously

Test small pieces as they are built. Exercise boundaries, invariants, error paths, and integration points. Add a regression test for a defect before or with the fix.

Use automated formatting and static checks. For Go repositories, the normal baseline is:

```sh
gofmt -w <changed-go-files>
go test ./...
go vet ./...
```

Run the race detector when concurrent access may be affected. Run repository-specific linters and generators when their configuration is present.

### 7. Report evidence, not confidence

Summarize the behavior changed, the design choice, checks run, and remaining assumptions. Distinguish observed facts from inferences. Never state that a test, benchmark, migration, or command succeeded unless it was executed successfully.

## Decision rules

- When a standard library facility satisfies the contract, use it instead of reimplementing it.
- When two designs both work, choose the one with fewer concepts and a smaller public surface.
- When a data structure decision is unclear, compare the required operations and expected data size rather than choosing by habit.
- When an abstraction has only one speculative implementation, defer it unless it clarifies the domain or protects a real boundary.
- When a change breaks compatibility, make the break explicit through versioning, migration, or a renamed contract.
- When performance is merely suspected, benchmark or profile before changing the design.
- When a manual process will recur, automate it and keep one source of truth.
- When a comment is needed to explain confusing mechanics, first attempt to simplify the mechanics.

## Anti-patterns

Do not perform broad rewrites to solve narrow defects. Do not introduce hidden global state. Do not swallow errors. Do not add concurrency to make code appear scalable. Do not add caching without invalidation and measurement. Do not copy configuration or constants into multiple places. Do not depend on undocumented behavior when a stable interface exists.

## Definition of done

A task is complete when the required behavior is implemented, the important boundaries are covered, public contracts and ownership are clear, code follows repository idioms, relevant checks pass, and the final report accurately states what was and was not verified.
