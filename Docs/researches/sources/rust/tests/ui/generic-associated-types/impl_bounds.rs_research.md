# Research: sources/rust/tests/ui/generic-associated-types/impl_bounds.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `impl_bounds.rs` narrows the scenario to `impl_bounds`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `d`, `main`.
- traits: `Foo`.
- structs: `Fooy`.
- type aliases: `A`, `B`, `C`.
- The test also depends on nightly-only surface area through `associated_type_defaults`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `associated_type_defaults`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 4 diagnostic marker(s), including `ERROR impl has stricter requirements than trait`; `ERROR impl has stricter requirements than trait`; `ERROR the trait bound `T: Copy` is not satisfied`; `ERROR the trait bound `T: Copy` is not satisfied`.
- crate attributes observed: `feature(associated_type_defaults)`.
