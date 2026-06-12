# Research: sources/rust/tests/ui/generic-associated-types/parse/trait-path-type-error-once-implemented.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `trait-path-type-error-once-implemented.rs` narrows the scenario to `trait-path-type-error-once-implemented`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `f2`, `main`.
- traits: `X`.
- type aliases: `Y`.
- constants/statics: `_`.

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
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 2 diagnostic marker(s), including `ERROR associated type takes 1 lifetime argument but 0 lifetime arguments`; `ERROR associated type takes 0 generic arguments but 1 generic argument`.
