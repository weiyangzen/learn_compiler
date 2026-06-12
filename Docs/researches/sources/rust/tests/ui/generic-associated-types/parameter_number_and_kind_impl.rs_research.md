# Research: sources/rust/tests/ui/generic-associated-types/parameter_number_and_kind_impl.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `parameter_number_and_kind_impl.rs` narrows the scenario to `parameter_number_and_kind_impl`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `Foo`.
- structs: `Fooy`, `Fooer`.
- type aliases: `A`, `B`, `C`.
- The test also depends on nightly-only surface area through `associated_type_defaults`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `associated_type_defaults`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 6 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 6 diagnostic marker(s), including `ERROR lifetime parameters or bounds on associated type `A` do not match the trait declaration`; `ERROR type `B` has 1 type parameter but its trait declaration has 0 type parameters`; `ERROR lifetime parameters or bounds on associated type `C` do not match the trait declaration`; `ERROR type `A` has 1 type parameter but its trait declaration has 0 type parameters`; `ERROR lifetime parameters or bounds on associated type `B` do not match the trait declaration`; `ERROR type `C` has 1 type parameter but its trait declaration has 0 type parameters`.
- crate attributes observed: `feature(associated_type_defaults)`.
