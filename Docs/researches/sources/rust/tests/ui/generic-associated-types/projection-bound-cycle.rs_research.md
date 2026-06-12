# Research: sources/rust/tests/ui/generic-associated-types/projection-bound-cycle.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `projection-bound-cycle.rs` narrows the scenario to `projection-bound-cycle`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `print`, `foo`, `bar`, `main`.
- traits: `Print`, `Foo`, `Bar`.
- structs: `Number`, `OnlySized`.
- type aliases: `Item`, `Assoc`.
- The test also depends on nightly-only surface area through `trivial_bounds`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `trivial_bounds`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `ERROR overflow evaluating the requirement `<Number as Foo>::Item == _``.
- crate attributes observed: `feature(trivial_bounds)`.
