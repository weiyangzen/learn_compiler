# Research: sources/rust/tests/ui/for-loop-while/dont-suggest-break-from-unbreakable-loops.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for loop, `for`, `while`, `break`, `continue`, and loop-value semantics.
- The filename `dont-suggest-break-from-unbreakable-loops.rs` narrows the scenario to `dont-suggest-break-from-unbreakable-loops`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `returns_i32`, `suggest_breaking_from_loop`, `dont_suggest_breaking_from_for`, `dont_suggest_breaking_from_while`, `dont_suggest_breaking_from_for_nested_in_loop`, `main`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `while` conditions, `loop` expressions, `break` exits, range patterns.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 9 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 9 diagnostic marker(s), including `ERROR mismatched types`; `SUGGESTION ;`; `SUGGESTION break`; `ERROR mismatched types`; `SUGGESTION ;`; `ERROR mismatched types`.
