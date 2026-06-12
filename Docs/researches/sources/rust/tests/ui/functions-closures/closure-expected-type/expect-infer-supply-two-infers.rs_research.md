# Research: sources/rust/tests/ui/functions-closures/closure-expected-type/expect-infer-supply-two-infers.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for function items, bare function pointers, closures, capture, coercion, and call typing.
- The filename `expect-infer-supply-two-infers.rs` narrows the scenario to `expect-infer-supply-two-infers`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `with_closure`, `expect_free_supply_free`, `main`.

## Control flow
- The observable control/data-flow emphasis is closure calls, range patterns, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.

## Test/build signals
- harness directives include `run-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `allow(dead_code)`, `allow(unused_variables)`.
