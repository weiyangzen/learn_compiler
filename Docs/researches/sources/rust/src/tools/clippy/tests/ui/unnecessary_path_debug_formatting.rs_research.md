# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_path_debug_formatting.rs

## Purpose
Clippy UI regression fixture for `unnecessary_debug_formatting` with supporting coverage for `uninlined_format_args`. The file is 50 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_debug_formatting`, `uninlined_format_args`.
- Crate attributes/directives include: `warn(clippy::unnecessary_debug_formatting)`, `allow(clippy::uninlined_format_args)`.
- Functions: `deref`, `main`, `issue_14345`.
- Types and traits: `DerefPath`.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `to_path_buf`, `to_os_string`, `display`, `ends_with`.
- Macro-call surface includes: `println`, `format`, `assert`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `deref`, `issue_14345` isolate individual cases.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::ffi::{OsStr, OsString}`
- `std::ops::Deref`
- `std::path::{Path, PathBuf}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
