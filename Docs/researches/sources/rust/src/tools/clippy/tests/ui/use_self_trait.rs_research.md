# Research: sources/rust/src/tools/clippy/tests/ui/use_self_trait.rs

## Purpose
Clippy UI regression fixture for `use_self` with supporting coverage for `should_implement_trait`, `boxed_local`, `dead_code`. The file is 167 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `use_self`, `should_implement_trait`, `boxed_local`, `dead_code`.
- Crate attributes/directives include: `warn(clippy::use_self)`, `allow(dead_code)`, `allow(clippy::should_implement_trait, clippy::boxed_local)`.
- Functions: `refs`, `ref_refs`, `mut_refs`, `nested`, `vals`, `mul`, `clone`, `new`, `bar`, `custom`, `main`.
- Types and traits: `Bad`, `Good`, `Foo`, `SelfTrait`, `NameTrait`, `FooTrait`, `Error`.
- Modules/macros: `impl_in_macro`, `full_path_replacement`, `parse_ip_impl`.
- Macro-call surface includes: `macro_rules`, `parse_ip_impl`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `refs`, `ref_refs`, `mut_refs`, `nested`, `vals`, and 5 more isolate individual cases; modules `impl_in_macro`, `full_path_replacement` group issue regressions or special environments; macros `parse_ip_impl` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::ops::Mul`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 16 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
