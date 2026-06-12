# Research: sources/rust/tests/ui/generic-associated-types/gat-bounds-not-checked-with-right-substitutions.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `gat-bounds-not-checked-with-right-substitutions.rs` narrows the scenario to `gat-bounds-not-checked-with-right-substitutions`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `lengthen`, `main`.
- traits: `Lengthen`, `Gat`.
- type aliases: `Gat`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, associated type projections, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `ERROR: implementation of `Lengthen` is not general enough`.
