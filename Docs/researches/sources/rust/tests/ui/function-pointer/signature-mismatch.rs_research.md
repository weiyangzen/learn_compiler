# Research: sources/rust/tests/ui/function-pointer/signature-mismatch.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for function pointer typing, comparison, ABI, and return-type constraints.
- The filename `signature-mismatch.rs` narrows the scenario to `signature-mismatch`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `ERROR: mismatched types`.
