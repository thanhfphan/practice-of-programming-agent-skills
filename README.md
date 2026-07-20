# The Practice of Programming — AI Agent Skills

This repository pack turns the language-independent engineering ideas from Brian W. Kernighan and Rob Pike's *The Practice of Programming* into operational instructions for an AI coding agent.

The text is an original adaptation rather than a reproduction of the book. It is written to work across languages, with explicit guidance for Go repositories.

## Included files

- `AGENTS.md` — a compact, ready-to-use repository policy.
- `skills/programming-practice-core/SKILL.md` — the default workflow for every coding task.
- `skills/code-style-and-clarity/SKILL.md` — naming, control flow, constants, comments, and idiomatic code.
- `skills/design-data-and-interfaces/SKILL.md` — data-first design, algorithms, API boundaries, ownership, and errors.
- `skills/debugging-and-testing/SKILL.md` — reproducible debugging, boundary tests, regression tests, stress tests, and Go tooling.
- `skills/performance-portability-and-automation/SKILL.md` — evidence-driven optimization, portability, compatibility, and generation.

## Installation

For agents that read a root instruction file, copy or merge `AGENTS.md` into the repository root.

For agents that support skill directories, copy the folders under `skills/` into the agent's configured skill location. Keep each `SKILL.md` beside its front matter and do not flatten the directory unless the agent requires it.

Repository-specific instructions, documented architecture, public contracts, and explicit user requirements take precedence over these defaults.

## Recommended activation

Use `programming-practice-core` for every code change.

Add `code-style-and-clarity` whenever code is written, edited, or reviewed. Add `design-data-and-interfaces` for new features, packages, data models, public APIs, or substantial refactors. Add `debugging-and-testing` for defects, regressions, test work, concurrency failures, or uncertain behavior. Add `performance-portability-and-automation` only when performance, compatibility, platform behavior, data interchange, or repetitive generation is relevant.

## Design intent

These instructions deliberately favor small, understandable, testable changes over impressive-looking abstractions. They direct the agent to start from behavior and data, preserve established repository conventions, verify boundary conditions, measure before optimizing, and automate repeatable work.
