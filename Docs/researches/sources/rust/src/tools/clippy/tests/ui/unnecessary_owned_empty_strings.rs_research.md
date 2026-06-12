# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_owned_empty_strings.rs

## Purpose
Clippy UI regression fixture for `unnecessary_owned_empty_strings` with supporting coverage for `ptr_arg`, `manual_string_new`. The file is 23 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_owned_empty_strings`, `ptr_arg`, `manual_string_new`.
- Crate attributes/directives include: `warn(clippy::unnecessary_owned_empty_strings)`.
- Functions: `ref_str_argument`, `ref_string_argument`, `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `ref_str_argument`, `ref_string_argument` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 2 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
