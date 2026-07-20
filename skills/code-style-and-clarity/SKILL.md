---
name: code-style-and-clarity
description: Use when writing, refactoring, or reviewing code. Enforces accurate naming, natural expressions, straightforward control flow, meaningful constants, useful comments, and idiomatic Go.
---

# Code Style and Clarity

## Objective

Make the program easy to read, modify, debug, and test. Style is not decoration. Unclear code hides defects, encourages inconsistent fixes, and increases maintenance cost.

## Names

Choose names according to role and scope.

Widely visible names must provide enough context to remain meaningful away from their declaration. Narrow local variables may be short when their purpose is conventional and obvious. Do not make every local name verbose merely to satisfy a naming rule.

Use active verbs for operations and accurate nouns for data. Boolean names should make the meaning of `true` unambiguous. Related concepts should use related terminology; do not alternate between synonyms for the same domain concept.

A name must agree with behavior. When behavior changes, update the name or redesign the operation rather than leaving a misleading label.

### Go adaptation

- Follow Go package naming and avoid stuttering such as `user.UserService` when `user.Service` is clear.
- Keep receiver names short and consistent for the type.
- Conventional local names such as `i`, `n`, `r`, `w`, `ctx`, and `err` are acceptable in tight scope.
- Exported identifiers require useful documentation and should expose stable domain concepts, not incidental implementation details.

## Expressions and control flow

Write expressions in their natural, positive form. Avoid unnecessary negation and deeply nested conditions. Use parentheses or intermediate variables when grouping is not immediately obvious.

Break complex expressions into named steps. A few explicit statements are better than a dense expression whose evaluation order or side effects must be reconstructed mentally.

Keep decisions close to their consequences. Use early returns to handle invalid input and errors when this leaves the main path clear. Use a consistent multi-way decision structure rather than a mixture of nested branches and hidden fallthrough.

Do not optimize for the fewest lines. Optimize for ease of correct understanding.

### Go adaptation

Prefer:

```go
if err != nil {
    return fmt.Errorf("load account: %w", err)
}

return buildAccount(data), nil
```

instead of deeply nesting the success path.

Use `switch` when it expresses a real multi-way decision more clearly than repeated conditions. Do not use `fallthrough` unless the shared behavior is deliberate and clearer than an alternative.

## Side effects

Make mutation, I/O, time dependence, randomness, logging, and external calls visible. Avoid expressions that both compute a value and mutate state in a surprising way.

Functions that look like queries should not secretly update unrelated state. If mutation is essential, reflect it in the name, contract, or type boundary.

In Go, do not hide significant work in package initialization. Avoid mutable package globals unless the package contract requires process-wide state and synchronization is explicit.

## Consistency and idioms

Follow the existing repository's formatting, naming, error, and package conventions. Consistency reduces the amount of code a reader must actively interpret.

Use the language's familiar idioms. Do not imitate C macros, Java inheritance hierarchies, or functional combinator chains in Go when ordinary Go statements are clearer.

Always use `gofmt`. Treat formatter output as the baseline rather than manually aligning code.

## Constants and derived values

Give names to values that carry domain meaning, policy, units, protocol semantics, or repeated constraints. The name should explain the role, not merely restate the literal.

Prefer typed constants and unit-aware expressions:

```go
const retryDelay = 250 * time.Millisecond
```

Do not duplicate values whose relationship must remain synchronized. Derive sizes, lengths, and counts from the actual data or type where possible.

A literal `0` or `1` is acceptable when it has its ordinary mathematical or indexing meaning. Do not mechanically name every number.

## Comments

Comments should add information that code cannot express well by itself:

- why a decision exists;
- a contract or invariant;
- ownership or lifetime;
- a non-obvious algorithm;
- compatibility constraints;
- a workaround and the condition that permits its removal;
- the source of a formula or protocol rule.

Do not comment obvious syntax. Do not leave comments that contradict code. Update or remove comments whenever behavior changes.

When a long comment is required to explain a small block, first ask whether the code, names, or data model should be rewritten.

For Go, exported declarations should have concise documentation that explains behavior and constraints, not merely repeats the identifier name.

## Error messages

Make errors actionable and meaningful out of context. Include the failed operation and relevant identity, but do not leak secrets or dump unbounded input.

Wrap lower-level Go errors with context using `%w` when callers may need `errors.Is` or `errors.As`:

```go
return fmt.Errorf("read config %q: %w", path, err)
```

Avoid vague messages such as `failed`, `invalid`, or `something went wrong` without the failed operation or invalid field.

## Review checklist

Before completing a change, verify:

- Names are accurate at their scope.
- The main path is easy to see.
- Complex expressions have been decomposed.
- Side effects are visible and intentional.
- Domain values are named and units are clear.
- Comments explain reasons or contracts rather than syntax.
- Error messages include useful context.
- The code matches repository idioms and is formatted.
