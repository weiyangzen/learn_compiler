# Research: sources/rust/src/tools/clippy/tests/ui/use_debug.rs

## Purpose
Clippy UI regression fixture for `use_debug`. The file is 50 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `use_debug`.
- Crate attributes/directives include: `warn(clippy::use_debug)`.
- Functions: `fmt`, `main`, `issue15942`.
- Types and traits: `Foo`, `Bar`, `Baz`.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `write`, `print`, `assert_eq`, `vec`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `fmt`, `issue15942` isolate individual cases.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::fmt::{Debug, Display, Formatter, Result}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 3 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
