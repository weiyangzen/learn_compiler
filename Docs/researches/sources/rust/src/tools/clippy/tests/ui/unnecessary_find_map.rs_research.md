# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_find_map.rs

## Purpose
Clippy UI regression fixture for `unnecessary_find_map`. The file is 34 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_find_map`.
- Crate attributes/directives include: none declared in this file.
- Functions: `main`, `find_map_none_changes_item_type`, `issue11260`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `find_map`, `chars`, `then_some`, `find`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `find_map_none_changes_item_type`, `issue11260` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 5 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
