# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_struct_initialization.rs

## Purpose
Clippy UI regression fixture for `non_canonical_clone_impl` with supporting coverage for `unnecessary_struct_initialization`, `unused`. The file is 156 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `non_canonical_clone_impl`, `unnecessary_struct_initialization`, `unused`.
- Crate attributes/directives include: `allow(clippy::non_canonical_clone_impl, unused)`, `warn(clippy::unnecessary_struct_initialization)`.
- Functions: `clone`, `main`, `references`, `shorthand`.
- Types and traits: `S`, `T`, `U`, `V`, `W`, `S1`.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `assert_eq`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `clone`, `references`, `shorthand` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Expected diagnostics are encoded with 11 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
