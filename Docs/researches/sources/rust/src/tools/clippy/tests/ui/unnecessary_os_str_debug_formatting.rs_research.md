# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_os_str_debug_formatting.rs

## Purpose
Clippy UI regression fixture for `unnecessary_debug_formatting` with supporting coverage for `uninlined_format_args`, `msrv`. The file is 36 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_debug_formatting`, `uninlined_format_args`, `msrv`.
- Crate attributes/directives include: `warn(clippy::unnecessary_debug_formatting)`, `allow(clippy::uninlined_format_args)`.
- Functions: `main`, `msrv_1_86`, `msrv_1_87`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `to_os_string`, `display`.
- Macro-call surface includes: `println`, `format`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `msrv_1_86`, `msrv_1_87` isolate individual cases.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::ffi::{OsStr, OsString}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- MSRV-gated cases require stable version thresholds in the lint implementation.

## Test/build signals
- Expected diagnostics are encoded with 7 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
