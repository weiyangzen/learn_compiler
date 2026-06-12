# Research: sources/rust/tests/ui/foreign/foreign2.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for foreign item and FFI declaration checking.
- The filename `foreign2.rs` narrows the scenario to `foreign2`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `write`, `WriteFile`, `main`.
- type aliases: `BOOL`, `HANDLE`.
- The test also depends on nightly-only surface area through `rustc_private`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `rustc_private`.
- extern crates: `libc`.
- imports: `self::libc::{c_int, c_void, size_t, ssize_t}`, `std::ffi::c_void`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `run-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `allow(dead_code)`, `feature(rustc_private)`, `allow(non_snake_case)`.
