# Research: sources/rust/tests/ui/generic-associated-types/generic-associated-types-where.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `generic-associated-types-where.rs` narrows the scenario to `generic-associated-types-where`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `Foo`.
- structs: `Bar`.
- type aliases: `Assoc`, `Assoc2`, `Assoc3`, `WithDefault`, `NoGenerics`.
- The test also depends on nightly-only surface area through `associated_type_defaults`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, associated type projections, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `associated_type_defaults`.
- imports: `std::fmt::{Display, Debug}`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 2 diagnostic marker(s), including `ERROR `T` doesn't implement `std::fmt::Display``; `ERROR impl has stricter requirements than trait`.
- crate attributes observed: `feature(associated_type_defaults)`.
