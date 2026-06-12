# Research: sources/rust/src/tools/clippy/tests/ui/repeat_vec_with_capacity_nostd.rs
## Purpose
- This source is a focused Clippy UI coverage for `repeat_vec_with_capacity`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `repeat_vec_with_capacity` near `let _: Vec<Vec<u8>> = iter::repeat(Vec::with_capacity(42)).take(123).collect();`.

## Important APIs/Data Structures
- Primary lint surface: `repeat_vec_with_capacity`.
- Suppressed helper lints: `manual_repeat_n`.
- Imports and external crates: `use core::iter`, `extern crate alloc`, `use alloc::vec::Vec`.
- Defined functions, types, constants, or macros include `nostd`.
- Important APIs and operations exercised include `nostd`, `iter::repeat`, `Vec::with_capacity`, `take`, `collect`.

## Control Flow
- Top-level flow is organized around ``nostd`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use core::iter`, `extern crate alloc`, `use alloc::vec::Vec`.
- Uses a no-std environment and therefore depends on `core`/`alloc` where explicitly imported.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use core::iter`, `extern crate alloc`, `use alloc::vec::Vec`.

## Risks
- No-std fixtures must avoid accidentally adding standard-library dependencies or panic/runtime assumptions.
- Expected behavior is tied to ``repeat_vec_with_capacity``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 1 `//~` expectation marker(s) for `repeat_vec_with_capacity`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

