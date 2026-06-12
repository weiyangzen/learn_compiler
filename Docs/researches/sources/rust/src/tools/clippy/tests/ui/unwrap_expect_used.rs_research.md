# Research: sources/rust/src/tools/clippy/tests/ui/unwrap_expect_used.rs

## Purpose
Clippy UI regression fixture for `unwrap_used` with supporting coverage for `expect_used`, `unnecessary_literal_unwrap`. The file is 97 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unwrap_used`, `expect_used`, `unnecessary_literal_unwrap`.
- Crate attributes/directives include: `warn(clippy::unwrap_used, clippy::expect_used)`, `allow(clippy::unnecessary_literal_unwrap)`, `feature(never_type)`.
- Functions: `unwrap_err`, `expect_err`, `main`, `test`, `issue16484`.
- Types and traits: `OptionExt`.
- Modules/macros: `with_expansion`, `open`.
- Method-call surface under test includes: `unwrap`, `expect`, `unwrap_err`, `expect_err`.
- Macro-call surface includes: `panic`, `world`, `none`, `error`, `macro_rules`, `open`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `unwrap_err`, `expect_err`, `test`, `issue16484` isolate individual cases; modules `with_expansion` group issue regressions or special environments; macros `open` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::convert::Infallible`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 16 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
