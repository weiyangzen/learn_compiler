# Research: sources/rust/tests/ui/generics/lifetime-before-type-params.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `lifetime-before-type-params.rs` narrows the scenario to `lifetime-before-type-params`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `first`, `second`, `third`, `fourth`, `main`.

## Control flow
- The observable control/data-flow emphasis is generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 4 diagnostic marker(s), including `ERROR lifetime parameters must be declared prior to type and const parameters`; `ERROR lifetime parameters must be declared prior to type and const parameters`; `ERROR lifetime parameters must be declared prior to type and const parameters`; `ERROR lifetime parameters must be declared prior to type and const parameters`.
- crate attributes observed: `allow(unused)`.
