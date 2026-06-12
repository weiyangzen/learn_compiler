# Research: sources/rust/tests/ui/foreign/foreign-safe-fn-arg-mismatch.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for foreign item and FFI declaration checking.
- The filename `foreign-safe-fn-arg-mismatch.rs` narrows the scenario to `foreign-safe-fn-arg-mismatch`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `test`, `main`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- inline expectations define 2 diagnostic marker(s), including `ERROR function is expected to take 1 argument, but it takes 0 arguments`; `ERROR type mismatch in function arguments`.
