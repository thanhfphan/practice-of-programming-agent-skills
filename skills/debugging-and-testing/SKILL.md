---
name: debugging-and-testing
description: Use for bugs, regressions, flaky behavior, test design, concurrency failures, or uncertain correctness. Requires reproducible failures, hypothesis-driven diagnosis, boundary testing, regression automation, stress testing, and Go race/fuzz tools when relevant.
---

# Debugging and Testing

## Distinguish the activities

Debugging begins with evidence that behavior is wrong and seeks the cause. Testing is a systematic attempt to reveal failures in behavior believed to be correct. Use both: diagnose defects methodically, then preserve the diagnosis as an automated test.

## Debugging workflow

### 1. Make the failure reproducible

Record the exact input, command, configuration, environment, version, seed, timing conditions, and observed output. Reduce manual setup to a script or test when possible.

For intermittent failures, determine what increases or decreases the probability. Control time, randomness, concurrency, external services, and environment variables where possible.

Do not begin with broad code edits while the failure cannot be reproduced or observed reliably.

### 2. Read evidence before changing code

Inspect the complete error, stack trace, logs, recent changes, and relevant state. Look for familiar signatures such as nil access, off-by-one boundaries, stale references, wrong units, incorrect error handling, races, uninitialized state, or resource leaks.

Start with the most recent relevant change, but do not assume it is the only cause. A new change may expose an older defect.

### 3. Form a specific hypothesis

State what must be true for the observed failure to occur. Design the smallest experiment that confirms or rejects that claim.

Add temporary output, assertions, counters, or invariant checks at decisive points. Keep diagnostics compact, uniquely identifiable, and safe for the data involved.

Avoid random edits, multiple simultaneous fixes, and speculative refactors. They destroy evidence.

### 4. Divide and conquer

Reduce the failing input, execution path, data set, or change set. Remove half, retest, and continue. Find the smallest case that still fails.

For large systems, isolate layers with a test scaffold, fake boundary, recorded response, or direct call to the suspected component.

Patterns in failure values are evidence. Repeated distances, powers of two, fixed time intervals, particular Unicode characters, or failures at exact capacity often identify the class of bug.

### 5. Correct the root cause

Fix the earliest violated invariant or incorrect contract, not only the final crash. Keep the fix focused. Do not mask corruption with a default value unless fallback is the intended contract.

After fixing one instance, search for the same error pattern elsewhere.

### 6. Add a regression test

The test must fail against the broken behavior and pass with the fix. Keep it after the defect is resolved. A bug that escaped the current suite should permanently improve the suite.

Remove temporary diagnostics or convert useful ones into supported assertions, metrics, or structured logs.

## Test while writing

Exercise boundaries as each loop, parser, state transition, and API is built. Typical cases are not enough. Consider:

- empty input and no records;
- one item and two items;
- exact capacity and one beyond capacity;
- first and last valid values;
- zero, negative, maximum, and overflow-adjacent numbers;
- missing, duplicate, out-of-order, and malformed data;
- end of file and partial reads;
- Unicode, combining characters, and non-English text;
- very long strings and large collections;
- cancellation, timeout, and partial failure;
- repeated calls and cleanup;
- concurrent access and shutdown ordering.

Test preconditions, postconditions, and invariants. Check every relevant error return.

## Know the expected result

Each test needs either a known result or a property that must hold. Useful properties include:

- round trips preserve data;
- counts before and after operations are conserved;
- output is sorted, unique, bounded, or normalized;
- every inserted item can be retrieved;
- a parser and formatter agree;
- two independent implementations produce equivalent results.

Do not approve output merely because it looks plausible.

## Test incrementally and automatically

Test simple components before complex integration. Run tests after small changes so a new failure has a small search area.

Make regression suites easy to run with one command and quiet on success. Keep tests self-contained and deterministic. Do not depend on test order, a developer's machine, ambient time, or live external services unless the test is explicitly an integration test.

Use coverage to find unexercised logic, not as a substitute for meaningful cases.

## Stress, fuzz, and hostile input

Machine-generated input explores cases humans avoid. Use large volumes, long fields, empty values, random combinations, invalid encodings, repeated elements, and resource failures to exercise defensive code.

For parsers and public boundaries, test that malformed input returns a controlled error rather than panicking, hanging, exhausting memory without limit, or corrupting state.

## Go testing practices

Use table-driven tests when many inputs share the same behavior. Give each case a descriptive name and use subtests.

```go
func TestParseLimit(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    int
        wantErr bool
    }{
        {name: "empty", input: "", wantErr: true},
        {name: "minimum", input: "1", want: 1},
        {name: "maximum", input: "100", want: 100},
        {name: "above maximum", input: "101", wantErr: true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := ParseLimit(tt.input)
            if (err != nil) != tt.wantErr {
                t.Fatalf("ParseLimit() error = %v, wantErr %v", err, tt.wantErr)
            }
            if !tt.wantErr && got != tt.want {
                t.Fatalf("ParseLimit() = %d, want %d", got, tt.want)
            }
        })
    }
}
```

Use `t.Helper` for assertion helpers and `t.Cleanup` for resources. Avoid arbitrary sleeps in concurrency tests; coordinate with channels, wait groups, contexts, or observable state.

Run, as applicable:

```sh
go test ./...
go test -race ./...
go vet ./...
go test -fuzz=FuzzName -fuzztime=30s ./path/to/package
```

Control random seeds or print them on failure. For fuzz defects, retain the minimized corpus case.

## Completion criteria for a defect

- The failure is reproducible or its evidence is captured adequately.
- The root cause is identified.
- The fix is focused and preserves intended contracts.
- A regression test fails before the fix and passes after it.
- Similar code was checked for the same error class.
- Relevant ordinary, boundary, race, or fuzz checks were run.
- The report separates verified facts from remaining uncertainty.
