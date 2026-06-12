# Research: sources/rust/src/tools/clippy/tests/ui/unknown_attribute.rs

## Purpose
Clippy UI regression fixture for `unknown` with supporting coverage for `cognitive_complexity`, focused on unknown lint/attribute diagnostics. The file is 6 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unknown`, `cognitive_complexity`.
- Crate attributes/directives include: `@compile-flags: -Zdeduplicate-diagnostics=yes`.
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
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Compiletest directives: `@compile-flags: -Zdeduplicate-diagnostics=yes`.
- Expected diagnostics are encoded with 1 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
