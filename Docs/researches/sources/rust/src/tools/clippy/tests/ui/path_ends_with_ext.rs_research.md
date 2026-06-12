# Research: sources/rust/src/tools/clippy/tests/ui/path_ends_with_ext.rs
## Purpose
- This source is a focused Clippy UI coverage for `path_ends_with_ext`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 12 expects `path_ends_with_ext` near `path.ends_with(".md");`; line 33 expects `path_ends_with_ext` near `path.ends_with(".md")`.

## Important APIs/Data Structures
- Primary lint surface: `path_ends_with_ext`.
- Imports and external crates: `use std::path::Path`.
- Defined functions, types, constants, or macros include `test`, `under_msv`, `main`, `arg`.
- Important APIs and operations exercised include `test`, `path.ends_with`, `arg!`, `map_or`, `under_msv`, `main`.

## Control Flow
- Top-level flow is organized around ``test`, `under_msv`, `arg`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::path::Path`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::path::Path`.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``path_ends_with_ext``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 2 `//~` expectation marker(s) for `path_ends_with_ext`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

