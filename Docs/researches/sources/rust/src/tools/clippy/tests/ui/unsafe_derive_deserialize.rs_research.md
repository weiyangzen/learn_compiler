# Research: sources/rust/src/tools/clippy/tests/ui/unsafe_derive_deserialize.rs

## Purpose
Clippy UI regression fixture for `unsafe_derive_deserialize` with supporting coverage for `missing_safety_doc`, `unused`. The file is 113 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unsafe_derive_deserialize`, `missing_safety_doc`, `unused`.
- Crate attributes/directives include: `warn(clippy::unsafe_derive_deserialize)`, `allow(unused, clippy::missing_safety_doc)`.
- Functions: `new`, `unsafe_method`, `unsafe_block`, `inner_unsafe_fn`, `inner`, `main`, `foo`, `bar`.
- Types and traits: `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `Foo`, `Bar`.
- Modules/macros: `issue15120`, `uns`.
- Macro-call surface includes: `macro_rules`, `pin`, `uns`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `new`, `unsafe_method`, `unsafe_block`, `inner_unsafe_fn`, `inner`, and 2 more isolate individual cases; modules `issue15120` group issue regressions or special environments; macros `uns` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `serde`
- `serde::Deserialize`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Expected diagnostics are encoded with 5 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
