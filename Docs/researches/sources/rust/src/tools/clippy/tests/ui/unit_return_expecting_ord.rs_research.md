# Research: sources/rust/src/tools/clippy/tests/ui/unit_return_expecting_ord.rs

## Purpose
Clippy UI regression fixture for `unit_return_expecting_ord` with supporting coverage for `needless_return`, `unused_unit`, `useless_vec`. The file is 43 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unit_return_expecting_ord`, `needless_return`, `unused_unit`, `useless_vec`.
- Crate attributes/directives include: `warn(clippy::unit_return_expecting_ord)`, `allow(clippy::needless_return)`, `allow(clippy::unused_unit)`, `allow(clippy::useless_vec)`.
- Functions: `double`, `unit`, `main`.
- Types and traits: `Struct`.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `sort_by_key`, `is_sorted_by_key`.
- Macro-call surface includes: `vec`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `double`, `unit` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 4 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
