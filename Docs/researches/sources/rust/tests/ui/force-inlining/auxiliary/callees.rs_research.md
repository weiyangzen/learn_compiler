# Research: sources/rust/tests/ui/force-inlining/auxiliary/callees.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `callees.rs` narrows the scenario to `callees`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `forced_with_reason`, `forced`.
- The test also depends on nightly-only surface area through `rustc_attrs`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib`.
- feature gates: `rustc_attrs`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- As an auxiliary crate, this file supplies definitions to one or more UI tests rather than acting as the primary compiletest input itself.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `compile-flags: --crate-type=lib`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `feature(rustc_attrs)`.
