---
name: design-data-and-interfaces
description: Use for new features, packages, APIs, data models, storage changes, or substantial refactors. Starts design from data and required operations, then builds small predictable interfaces with explicit ownership and error contracts.
---

# Design, Data, and Interfaces

## Objective

Shape the solution around the problem's data, invariants, and operations. A sound data model makes algorithms and code simpler. A sound interface keeps implementation choices replaceable and limits the damage caused by change.

## Start from the data

Before choosing classes, interfaces, packages, or frameworks, describe:

- entities and identifiers;
- valid and invalid states;
- lifecycle transitions;
- relationships and cardinality;
- ordering and uniqueness requirements;
- ownership and mutability;
- expected data size and growth;
- persistence and compatibility constraints;
- operations and their expected frequency.

For stateful domains, write the legal transitions explicitly. Enforce important invariants in one place through constructors, validation, database constraints, or private mutation methods.

Do not let an API design conceal an unresolved data model.

## Choose algorithms and structures from operations

List the required operations before choosing the representation. Consider lookup, ordered traversal, insertion, deletion, random access, range scans, deduplication, and concurrency.

Use the simplest structure that performs adequately at the expected scale. A slice is often better than a tree for small or ordered data. A map is appropriate for keyed lookup but does not provide meaningful order. A database index may be more important than an in-memory structure when persistence dominates the workload.

Use a standard library or proven repository component before implementing a custom algorithm. If a specialized structure is necessary, document the operation that justifies it and its complexity assumptions.

Do not optimize for hypothetical millions of items when the contract bounds the data to dozens. Do not use a linear scan when unbounded growth is a known requirement and keyed access is central.

## Build small, orthogonal interfaces

An interface should expose the smallest coherent set of operations needed by its consumers. Each operation should have one clear purpose. Avoid multiple overlapping ways to perform the same task unless compatibility requires them.

Make interfaces regular and predictable:

- use consistent terminology and argument order;
- return errors in a consistent form;
- apply the same ownership rules everywhere;
- avoid surprising mutation;
- keep defaults and zero values deliberate;
- distinguish absence, emptiness, and failure when they have different meanings.

Do not add methods merely because the implementation can support them. Public surface area becomes a maintenance obligation.

## Hide implementation details

Expose behavior and stable data, not internal representation. Keep fields private when callers should not mutate them. Do not return internal slices, maps, buffers, or pointers when caller mutation would violate invariants; return a copy or a read-only view by convention.

Avoid mutable global variables. Pass dependencies and state explicitly so multiple instances can operate independently and tests can control behavior.

### Go adaptation

- Define small interfaces near the consumer that needs substitution.
- Prefer concrete types when there is no real abstraction boundary.
- Do not create an interface only to mirror every method of a concrete implementation.
- Use constructors when initialization must validate invariants or acquire dependencies.
- Make the zero value useful when that does not weaken invariants.
- Avoid exporting struct fields that commit callers to a representation unnecessarily.

## Make ownership explicit

For every resource, decide who acquires it, who may use it, and who releases it. The same layer that opens or allocates a resource should normally close or release it unless ownership transfer is explicit in the contract.

In Go, call `defer` soon after successful acquisition when the lifetime matches the function:

```go
f, err := os.Open(path)
if err != nil {
    return fmt.Errorf("open %q: %w", path, err)
}
defer f.Close()
```

When returning a resource to the caller, document that the caller owns cleanup. Do not both close a resource and return it.

Be equally explicit about goroutine lifetime, channel ownership, cancellation, transactions, locks, temporary files, and cached data.

## Detect errors low; handle them high

Low-level code should detect and return precise failures with enough context for callers. Higher layers should decide retry, fallback, logging, user messages, or process termination.

Do not terminate the process from a reusable package. Do not use panic for expected malformed input, missing files, network errors, or validation failures.

In Go:

- wrap errors with operation context and `%w` when identity matters;
- use sentinel or typed errors only when callers need programmatic branching;
- avoid string matching on errors;
- avoid logging an error at every layer;
- preserve partial-success semantics explicitly rather than accidentally.

## Prototype deliberately; harden before reuse

A prototype may use fixed limits, global state, narrow input assumptions, or a combined interface to learn about the problem. Record those compromises. Before turning it into a reusable package, revisit:

- arbitrary input sizes;
- malformed and partial data;
- concurrency and reentrancy;
- ownership and cleanup;
- absence versus error;
- stable public contracts;
- observability;
- security boundaries;
- backward compatibility.

Do not let an internal prototype become a public dependency without this review.

## Preserve compatibility deliberately

Existing callers and stored data are part of the design. Before changing an interface or format, identify who consumes it and how migration will occur.

When semantics change incompatibly, use explicit versioning, a new method or endpoint, a migration, or a renamed format. Do not silently reuse an old name for a different contract.

## Design review checklist

- The data model and invariants are written down.
- Expected scale and access patterns justify the structure.
- Standard facilities were considered first.
- The public interface is smaller than the implementation.
- Absence, empty values, and errors are distinguished appropriately.
- Mutation and side effects are visible.
- Ownership and cleanup are explicit.
- Errors are detected near the source and handled at the correct boundary.
- Existing callers and stored data remain compatible or have a migration path.
- Tests can exercise the component without hidden process-wide state.
