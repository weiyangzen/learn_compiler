# Research: sources/rust/tests/ui/force-inlining/cross-crate.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `cross-crate.rs` narrows the scenario to `cross-crate`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `caller`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- auxiliary crates/directives: `aux-build:callees.rs`.
- compile flags: `compile-flags: --crate-type=lib`.
- extern crates: `callees`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- The auxiliary build directive means this file is coupled to a sibling crate and should be considered with that crate when updating symbols or ABIs.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `aux-build:callees.rs`; `build-pass`; `compile-flags: --crate-type=lib`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
