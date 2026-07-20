# Repository Coding Rules

Apply these rules to every change unless a more specific repository document or explicit user requirement overrides them.

## Objective

Produce the smallest clear change that satisfies the required behavior while preserving correctness, compatibility, and maintainability.

Prioritize work in this order:

1. Correct behavior and data integrity.
2. Clear code and explicit contracts.
3. Compatibility with existing callers, data, and repository conventions.
4. Adequate tests and diagnostics.
5. Performance supported by measurement.

## Required workflow

Before editing, read the relevant implementation, tests, package documentation, configuration, and nearby call sites. Determine the current contract rather than inferring it from a single function.

Define the expected inputs, outputs, errors, side effects, ownership, and boundary cases. For a new design, identify the data, invariants, lifecycle, expected scale, and required operations before choosing abstractions.

Prefer the simplest standard algorithm, data structure, library, and language idiom that meet the actual constraints. Do not introduce a framework, interface, generic abstraction, cache, background worker, or concurrency mechanism without a concrete need.

Keep the change localized. Do not mix the requested work with unrelated cleanup. Preserve existing naming and layout conventions unless they are the source of the problem.

After implementation, format the code and run the narrowest relevant checks, then the broader repository checks when practical. For Go code, normally run:

```sh
gofmt -w <changed-go-files>
go test ./...
go vet ./...
```

Run `go test -race ./...` when shared mutable state, goroutines, synchronization, caches, or concurrent tests are involved. Add a regression test for every fixed defect when the behavior is testable.

## Coding rules

Use names that describe roles accurately. Long-lived or widely visible names should carry more context; short local names are acceptable when their meaning is conventional and obvious.

Use straightforward control flow. Break complex expressions into named steps. Make side effects visible. Prefer explicit branches over clever compact expressions when the explicit version is easier to inspect.

Use constants for meaningful domain values. Derive lengths and capacities from the data or language where possible. Do not duplicate a value whose copies can drift apart.

Comments should explain intent, constraints, ownership, non-obvious decisions, or reasons. Do not narrate obvious syntax. Rewrite unclear code instead of adding a paragraph that tries to excuse it.

Keep interfaces small, coherent, predictable, and difficult to misuse. Hide representation details. Do not expose mutable internal state accidentally. Make resource ownership and cleanup responsibility explicit.

Detect errors close to their source, but decide recovery and user-facing behavior at an appropriate higher layer. Do not both log and return the same error unless the architecture explicitly requires both. Do not use panic for expected operational failures.

## Testing rules

Test boundaries first: empty input, one item, exact limits, just beyond limits, missing values, duplicates, malformed data, zero and negative values where applicable, large inputs, Unicode, and failure paths.

Tests must have a known expected result or a clear property to verify. Keep them deterministic unless randomness is itself under test; record or control random seeds. Prefer self-contained regression tests over manual verification.

A bug fix is incomplete until the failing case is reproduced, the root cause is corrected, and a test prevents recurrence. Search for the same mistake elsewhere after fixing it once.

## Performance rules

Do not optimize from intuition alone. Establish a baseline, profile or benchmark the real workload, improve the algorithm or data structure before tuning statements, change one factor at a time, verify correctness, and measure again. Stop when the requirement is met.

## Completion report

State what changed, why the chosen design is appropriate, what was tested, and any remaining assumptions or risks. Do not claim checks passed unless they were actually run.
