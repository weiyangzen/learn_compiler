# Research: sources/rust/src/tools/clippy/tests/ui/unit_cmp.rs

## Purpose
Clippy UI regression fixture for `unit_cmp` with supporting coverage for `no_effect`, `unnecessary_operation`, `derive_partial_eq_without_eq`. The file is 87 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unit_cmp`, `no_effect`, `unnecessary_operation`, `derive_partial_eq_without_eq`, `needless_ifs`.
- Crate attributes/directives include: `warn(clippy::unit_cmp)`.
- Functions: `main`, `issue15559`, `foo`.
- Types and traits: `ContainsUnit`.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `assert_eq`, `debug_assert_eq`, `assert_ne`, `debug_assert_ne`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `issue15559`, `foo` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 8 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
