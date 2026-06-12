# Research: sources/rust/tests/ui/generic-const-items/compare-impl-item.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic const item feature behavior, evaluation, inference, and bounds.
- The filename `compare-impl-item.rs` narrows the scenario to `compare-impl-item`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `Trait`.
- constants/statics: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
- The test also depends on nightly-only surface area through `generic_const_items`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `generic_const_items`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 7 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 7 diagnostic marker(s), including `ERROR constant `A` has 1 type parameter but its trait declaration has 0 type parameters`; `ERROR constant `B` has 1 const parameter but its trait declaration has 2 const parameters`; `ERROR constant `C` has 0 type parameters but its trait declaration has 1 type parameter`; `ERROR constant `D` has an incompatible generic parameter for trait `Trait``; `ERROR lifetime parameters or bounds on associated constant `E` do not match the trait declaration`; `ERROR impl has stricter requirements than trait`.
- crate attributes observed: `feature(generic_const_items)`, `allow(incomplete_features)`.
