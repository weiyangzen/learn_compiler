# Research: sources/rust/src/tools/clippy/tests/ui/useful_asref.rs

## Purpose
Clippy UI regression fixture for `useless_asref` with supporting coverage for `needless_lifetimes`. The file is 16 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `useless_asref`, `needless_lifetimes`.
- Crate attributes/directives include: `deny(clippy::useless_asref)`, `allow(clippy::needless_lifetimes)`, `@ check-pass`.
- Functions: `as_ptr`, `main`.
- Types and traits: `Trait`.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `as_ref`, `as_ptr`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `as_ptr` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Compiletest directives: `@ check-pass`.
- No `//~` expected-diagnostic annotations appear in this file; the signal is successful compilation or harness-side behavior.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
