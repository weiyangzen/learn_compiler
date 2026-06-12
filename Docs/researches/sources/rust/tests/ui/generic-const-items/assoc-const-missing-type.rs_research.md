# Research: sources/rust/tests/ui/generic-const-items/assoc-const-missing-type.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic const item feature behavior, evaluation, inference, and bounds.
- The filename `assoc-const-missing-type.rs` narrows the scenario to `assoc-const-missing-type`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `Trait`.
- constants/statics: `K`, `Q`.
- The test also depends on nightly-only surface area through `generic_const_items`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `generic_const_items`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 4 diagnostic marker(s), including `ERROR missing type for `const` item`; `ERROR mismatched types`; `ERROR missing type for `const` item`; `ERROR lifetime parameters or bounds on associated constant `Q` do not match the trait declaration`.
- crate attributes observed: `feature(generic_const_items)`, `allow(incomplete_features)`.
