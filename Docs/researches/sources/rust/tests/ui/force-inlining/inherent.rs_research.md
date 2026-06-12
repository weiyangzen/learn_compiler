# Research: sources/rust/tests/ui/force-inlining/inherent.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `inherent.rs` narrows the scenario to `inherent`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `bar`, `bar_caller`, `main`.
- structs: `Foo`.
- The test also depends on nightly-only surface area through `rustc_attrs`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `rustc_attrs`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `check-fail`.
- inline expectations define 1 diagnostic marker(s), including `ERROR: `Foo::bar` is incompatible with `#[rustc_force_inline]``.
- crate attributes observed: `feature(rustc_attrs)`.
