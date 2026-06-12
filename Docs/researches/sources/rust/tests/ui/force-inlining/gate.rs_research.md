# Research: sources/rust/tests/ui/force-inlining/gate.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `gate.rs` narrows the scenario to `gate`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `bare`, `justified`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 6 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `compile-flags: --crate-type=lib`.
- inline expectations define 6 diagnostic marker(s), including `ERROR use of an internal attribute [E0658]`; `NOTE the `#[rustc_force_inline]` attribute is an internal implementation detail that will never be stable`; `NOTE `#[rustc_force_inline]` forces a free function to be inlined`; `ERROR use of an internal attribute [E0658]`; `NOTE the `#[rustc_force_inline]` attribute is an internal implementation detail that will never be stable`; `NOTE `#[rustc_force_inline]` forces a free function to be inlined`.
- crate attributes observed: `allow(internal_features)`.
