# Research: sources/rust/tests/ui/function-pointer/unsized-ret.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for function pointer typing, comparison, ABI, and return-type constraints.
- The filename `unsized-ret.rs` narrows the scenario to `unsized-ret`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `foo`, `main`.
- The test also depends on nightly-only surface area through `fn_traits`, `unboxed_closures`, `tuple_trait`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `fn_traits`, `unboxed_closures`, `tuple_trait`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 2 diagnostic marker(s), including `ERROR the size for values of type `str` cannot be known at compilation time`; `ERROR the size for values of type `(dyn std::fmt::Display + 'a)` cannot be known at compilation time`.
- crate attributes observed: `feature(fn_traits)`, `feature(unboxed_closures)`, `feature(tuple_trait)`.
