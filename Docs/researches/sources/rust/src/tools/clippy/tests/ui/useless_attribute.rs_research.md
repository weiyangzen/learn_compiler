# Research: sources/rust/src/tools/clippy/tests/ui/useless_attribute.rs

## Purpose
Clippy UI regression fixture for `duplicated_attributes` with supporting coverage for `useless_attribute`, `almost_swapped`, `wildcard_imports`. The file is 172 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `duplicated_attributes`, `useless_attribute`, `almost_swapped`, `wildcard_imports`, `enum_glob_use`, `redundant_pub_crate`, `module_name_repetitions`, `single_component_path_imports`, `unused`, `unreachable_pub`.
- Crate attributes/directives include: `allow(unused, clippy::duplicated_attributes)`, `warn(clippy::useless_attribute)`, `warn(unreachable_pub)`, `feature(rustc_private)`, `@aux-build:proc_macro_derive.rs`.
- Functions: `test_indented_attr`, `main`.
- Types and traits: `Bar`, `Baz`, `C`, `MyCoolTypeInternal`, `MyType`, `SomeType`.
- Modules/macros: `foo`, `a`, `b`, `c`, `split`, `module`, `hidden_glob_reexports`, `my_prelude`, `my_uncool_type`, `ambiguous_glob_exports`, `my_type`, `unknown_namespace`, and 6 more.
- Macro-call surface includes: `macro_rules`, `empty`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `test_indented_attr` isolate individual cases; modules `foo`, `a`, `b`, `c`, `split`, and 12 more group issue regressions or special environments; macros `empty` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `regex`
- `proc_macro_derive`
- `std::collections`
- `std::option`
- `{}`
- `module::{Struct}`
- `std::collections as puppy_doggy`
- `proc_macro_derive.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.

## Test/build signals
- Compiletest directives: `@aux-build:proc_macro_derive.rs`.
- Expected diagnostics are encoded with 3 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
