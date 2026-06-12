# Research: sources/rust/tests/ui/functional-struct-update/functional-struct-update-noncopyable.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for functional struct update typing, moves, and privacy checks.
- The filename `functional-struct-update-noncopyable.rs` narrows the scenario to `functional-struct-update-noncopyable`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `drop`, `main`.
- structs: `A`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, range patterns, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- imports: `std::sync::Arc`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `ERROR cannot move out of type `A``.
