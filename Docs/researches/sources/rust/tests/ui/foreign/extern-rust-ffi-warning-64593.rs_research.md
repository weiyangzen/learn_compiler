# Research: sources/rust/tests/ui/foreign/extern-rust-ffi-warning-64593.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for foreign item and FFI declaration checking.
- The filename `extern-rust-ffi-warning-64593.rs` narrows the scenario to `extern-rust-ffi-warning-64593`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `foo`, `main`.
- structs: `Error`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks, associated type projections, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `check-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `deny(improper_ctypes)`.
