# Research: sources/rust/src/tools/clippy/tests/ui/unreadable_literal.rs

## Purpose
Clippy UI regression fixture for `unreadable_literal`. The file is 53 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unreadable_literal`.
- Crate attributes/directives include: `warn(clippy::unreadable_literal)`.
- Functions: `main`.
- Types and traits: `Foo`, `Bar`.
- Modules/macros: `foo`, `bar`.
- Macro-call surface includes: `macro_rules`, `foo`, `bar`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; macros `foo`, `bar` exercise expansion/span handling.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 10 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
