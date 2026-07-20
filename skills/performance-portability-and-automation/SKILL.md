---
name: performance-portability-and-automation
description: Use when performance, memory, portability, compatibility, data interchange, platform-specific behavior, or repetitive code generation matters. Requires measurement before optimization and isolation of environmental assumptions.
---

# Performance, Portability, and Automation

## Performance begins with a requirement

Do not optimize merely because code could be faster. Establish the actual workload, latency or throughput target, memory limit, and user impact. A fast incorrect program is not an improvement.

Keep a simple correct implementation or baseline when optimizing a complex path. It provides both a correctness oracle and a performance comparison.

## Optimization workflow

### 1. Establish a reproducible baseline

Use representative inputs and a stable benchmark. Record environment, data size, configuration, and metrics. Run enough iterations to distinguish a real change from noise.

For Go, start with:

```sh
go test -bench=. -benchmem ./...
```

Keep benchmark setup outside the timed loop where appropriate and report allocations when memory behavior matters.

### 2. Profile the real workload

Find where time or memory is actually spent. Do not infer the hot path from code appearance.

A typical Go CPU profile flow is:

```sh
go test -run=^$ -bench=BenchmarkName -cpuprofile=cpu.out ./path/to/package
go tool pprof cpu.out
```

Use heap, mutex, block, trace, and production profiles when they match the problem. Profiling overhead and synthetic workloads can distort results, so interpret profiles as evidence rather than absolute truth.

### 3. Improve algorithms and data layout first

A better algorithm, index, batching strategy, or data representation usually matters more than statement-level tuning. Reconsider the loops around the hot function, not only the function itself.

Examples of high-leverage changes include avoiding repeated full scans, replacing linear lookup with indexed lookup when scale requires it, batching I/O, precomputing stable values, and eliminating redundant serialization.

### 4. Concentrate on hot spots

Change the small part responsible for most cost. Do not make the whole codebase harder to read for a path that does not affect the measured workload.

Change one factor at a time. Run correctness tests and the benchmark after each change. Keep only changes that produce a meaningful benefit without unacceptable complexity.

### 5. Stop when the requirement is met

Do not over-engineer. Optimization has maintenance cost and often reduces portability or clarity. Document non-obvious tuned code, the benchmark that justifies it, and the invariant that makes it safe.

## Code-level tuning rules

Apply these only after profiling:

- move loop-invariant work outside loops;
- remove repeated parsing, allocation, conversion, or lookup;
- cache values only with a clear invalidation rule;
- buffer I/O where batching matches durability requirements;
- precompute stable data when the memory tradeoff is justified;
- avoid retaining large backing arrays through small slices;
- reduce allocations before introducing object pools;
- handle common special cases separately only when measurement supports it;
- use lower-level or platform-specific code only as a last resort behind a tested interface.

Do not trade correctness for an approximate result unless approximation is explicitly allowed and bounded.

## Portability rules

Use standard language behavior and standard libraries where they meet the requirement. Avoid relying on unspecified evaluation order, machine word size, filesystem case behavior, local timezone, locale, path separators, or shell-specific syntax.

Isolate unavoidable operating-system or architecture dependencies behind a small interface and keep platform-specific code in dedicated files. Use Go build constraints only when a runtime abstraction cannot express the difference cleanly.

Test on the environments the repository claims to support. For Go libraries, keep `GOOS` and `GOARCH` assumptions explicit in tests and CI rather than scattered through business logic.

## Data interchange

Prefer documented, stable, tool-friendly formats. Text formats are often easier to inspect, migrate, and debug; binary formats may be justified by size or latency but require an explicit schema.

For binary data, specify byte order, integer widths, versioning, and validation. In Go, use `encoding/binary` with an explicit `binary.LittleEndian` or `binary.BigEndian`; never use native machine order as an implicit protocol.

Treat text as Unicode. Do not assume one byte equals one character, ASCII ordering, English case rules, or English-only messages and identifiers. Define normalization and case-folding behavior when it affects identity.

## Compatibility and evolution

Existing programs and stored data are part of the system. Preserve documented behavior when upgrading dependencies or refactoring internals.

When a specification changes incompatibly, introduce a new version, name, endpoint, field, or migration. Do not silently give an existing name new semantics.

Readers should tolerate unknown additive fields when the format permits evolution. Writers should produce a deliberate version and avoid unnecessary variation.

## Automation and notation

When a task becomes repetitive and mechanical, represent it as data or a compact specification and generate the result. Keep one source of truth.

Good candidates include protocol tables, mocks with stable schemas, database access boilerplate, parsers, command registries, error catalogs, configuration documentation, and repetitive test cases.

Generated files must be reproducible and clearly marked. Check in generated output only when repository policy requires it. Verify that generation is deterministic and include the generation command near the source or in repository tooling.

For Go, use `go generate` when it improves discoverability, but remember that it is not run automatically by `go build` or `go test`. CI or repository scripts must verify generated files when freshness matters.

Automate formatting, tests, linting, migrations, benchmarks, and release checks. Scripts should be idempotent, non-interactive in CI, fail on errors, and print enough context for reproduction.

## Review checklist

- A real performance or memory requirement is stated.
- A representative baseline exists.
- Profiling identifies the hot path.
- Algorithmic and data-layout improvements were considered before tuning.
- Correctness tests pass after every optimization.
- The measured gain justifies added complexity.
- Platform assumptions are isolated.
- Interchange formats specify encoding, byte order, and version behavior.
- Compatibility is preserved or migrated explicitly.
- Repetitive derived artifacts come from one source of truth.
- Generated output and automation are reproducible.
