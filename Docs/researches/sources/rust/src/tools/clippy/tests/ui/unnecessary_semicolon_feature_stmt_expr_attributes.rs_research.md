# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_semicolon_feature_stmt_expr_attributes.rs

## Purpose
Clippy UI regression fixture for `unnecessary_semicolon`. The file is 13 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_semicolon`.
- Crate attributes/directives include: `warn(clippy::unnecessary_semicolon)`, `feature(stmt_expr_attributes)`.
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
- Expected diagnostics are encoded with 1 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
