# Research: sources/rust/tests/ui/force-inlining/deny-async.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `deny-async.rs` narrows the scenario to `deny-async`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `callee`, `callee_justified`, `async_caller`.
- The test also depends on nightly-only surface area through `rustc_attrs`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib`.
- feature gates: `rustc_attrs`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `compile-flags: --crate-type=lib`; `edition: 2021`.
- inline expectations define 4 diagnostic marker(s), including `ERROR `callee` is incompatible with `#[rustc_force_inline]``; `ERROR `callee_justified` is incompatible with `#[rustc_force_inline]``; `ERROR `callee` could not be inlined`; `ERROR `callee_justified` could not be inlined`.
- crate attributes observed: `allow(internal_features)`, `feature(rustc_attrs)`.
