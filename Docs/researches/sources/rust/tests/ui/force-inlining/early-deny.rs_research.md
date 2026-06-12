# Research: sources/rust/tests/ui/force-inlining/early-deny.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `early-deny.rs` narrows the scenario to `early-deny`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `rustc_attr`, `cold`, `variadic`.
- The test also depends on nightly-only surface area through `c_variadic`, `rustc_attrs`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks, range patterns.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib`.
- feature gates: `c_variadic`, `rustc_attrs`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 3 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `check-fail`; `compile-flags: --crate-type=lib`.
- inline expectations define 3 diagnostic marker(s), including `ERROR `rustc_attr` is incompatible with `#[rustc_force_inline]``; `ERROR `cold` is incompatible with `#[rustc_force_inline]``; `ERROR `variadic` is incompatible with `#[rustc_force_inline]``.
- crate attributes observed: `feature(c_variadic)`, `feature(rustc_attrs)`.
