# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/false_positive.yml

## Purpose
Defines a specialized bug form for Clippy warnings that should not have been emitted.

## Important APIs/data structures
Applies labels `C-bug` and `I-false-positive`. Fields collect required summary, lint name, reproducer, observed Clippy output, expected behavior, version, and optional rustbot labels.

## Control flow
GitHub applies the labels and formats user input into the issue body. Maintainers use the reproducer and output to add regression tests or tune lint logic.

## Dependencies
Depends on GitHub issue forms, Clippy label names, and rustbot label command syntax.

## Integration points
Feeds lint correctness triage, especially warning suppression and suggestion-safety work.

## Risks
The lint name is optional despite being important. Reports can omit the exact command or configuration that produced the warning.

## Test/build signals
Signals include correct GitHub rendering and labels, plus downstream reproduction in Clippy UI tests.
