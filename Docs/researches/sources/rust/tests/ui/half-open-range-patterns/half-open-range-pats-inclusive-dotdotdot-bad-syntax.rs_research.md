# Research: sources/rust/tests/ui/half-open-range-patterns/half-open-range-pats-inclusive-dotdotdot-bad-syntax.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for half-open range pattern syntax, exhaustiveness, type checking, and feature gating.
- The filename `half-open-range-pats-inclusive-dotdotdot-bad-syntax.rs` narrows the scenario to `half-open-range-pats-inclusive-dotdotdot-bad-syntax`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`, `syntax`, `syntax2`.
- macros: `mac`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, range patterns.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 6 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 6 diagnostic marker(s), including `ERROR range-to patterns with `...` are not allowed`; `ERROR range-to patterns with `...` are not allowed`; `ERROR range-to patterns with `...` are not allowed`; `ERROR range-to patterns with `...` are not allowed`; `ERROR range-to patterns with `...` are not allowed`; `ERROR refutable pattern in local binding`.
