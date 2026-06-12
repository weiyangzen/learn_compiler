# Research: sources/rust/tests/ui/generic-const-items/basic.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic const item feature behavior, evaluation, inference, and bounds.
- The filename `basic.rs` narrows the scenario to `basic`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`, `usage`.
- traits: `Main`, `Inhabited`.
- type aliases: `Output`.
- constants/statics: `NULL`, `NOTHING`, `IDENTITY`, `COUNT`, `AMOUNT`, `NUMBER`, `CREATE`, `REGION_POLY`, `MAKE`, `PROOF`.
- The test also depends on nightly-only surface area through `generic_const_items`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, associated type projections, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `generic_const_items`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `check-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `feature(generic_const_items)`, `allow(incomplete_features)`.
