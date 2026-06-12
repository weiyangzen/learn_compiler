# Research: sources/rust/src/tools/clippy/tests/ui/unknown_clippy_lints.rs

## Purpose
Clippy UI regression fixture for `pedantic` with supporting coverage for `All`, `CMP_OWNED`, `if_not_els`, focused on unknown lint/attribute diagnostics. The file is 27 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `pedantic`, `All`, `CMP_OWNED`, `if_not_els`, `UNNecsaRy_cAst`, `useles_transute`, `dead_cod`, `unused_colle`, `const_static_lifetim`, `missing_docs`.
- Crate attributes/directives include: `warn(clippy::pedantic)`, `allow(clippy::All)`, `warn(clippy::CMP_OWNED)`.
- Functions: `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.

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
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
