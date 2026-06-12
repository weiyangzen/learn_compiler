# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_join.rs

## Purpose
Clippy UI regression fixture for `unnecessary_join` with supporting coverage for `uninlined_format_args`, `useless_vec`. The file is 38 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_join`, `uninlined_format_args`, `useless_vec`.
- Crate attributes/directives include: `warn(clippy::unnecessary_join)`, `allow(clippy::uninlined_format_args, clippy::useless_vec)`.
- Functions: `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `iter`, `map`, `to_uppercase`, `join`.
- Macro-call surface includes: `vec`, `println`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples.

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
