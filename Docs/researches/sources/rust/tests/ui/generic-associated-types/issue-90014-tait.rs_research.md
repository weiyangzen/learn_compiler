# Research: sources/rust/tests/ui/generic-associated-types/issue-90014-tait.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `issue-90014-tait.rs` narrows the scenario to `issue-90014-tait`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `make_fut`, `main`.
- structs: `Foo`.
- type aliases: `Fut`.
- The test also depends on nightly-only surface area through `impl_trait_in_assoc_type`, `inherent_associated_types`.

## Control flow
- The observable control/data-flow emphasis is associated type projections, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `impl_trait_in_assoc_type`, `inherent_associated_types`.
- imports: `std::future::Future`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `known-bug: unknown`; `edition:2018`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `feature(impl_trait_in_assoc_type, inherent_associated_types)`, `allow(incomplete_features)`.
