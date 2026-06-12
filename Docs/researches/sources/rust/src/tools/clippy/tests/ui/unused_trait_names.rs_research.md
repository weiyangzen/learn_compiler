# Research: sources/rust/src/tools/clippy/tests/ui/unused_trait_names.rs

## Purpose
Clippy UI regression fixture for `unused_trait_names` with supporting coverage for `msrv`, `unused`. The file is 296 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unused_trait_names`, `msrv`, `unused`.
- Crate attributes/directives include: `allow(unused)`, `warn(clippy::unused_trait_names)`, `feature(decl_macro)`, `@aux-build:proc_macros.rs`.
- Functions: `main`, `bad`, `good`, `used_good`, `multi_bad`, `multi_good`, `renamed_bad`, `multi_renamed_bad`, `foo`, `mod_import_bad`, `bar`, `baz`, and 7 more.
- Types and traits: `MyStruct`, `MyTrait`, `Foo`.
- Modules/macros: `pub_good`, `used_mod_good`, `mod_import_bad`, `nested_mod_used_good1`, `foo`, `nested_mod_used_good2`, `nested_mod_used_good3`, `nested_mod_used_bad`, `nested_mod_used_bad1`, `nested_mod_used_good5`, `bar`, `simple_trait`, and 6 more.
- Method-call surface under test includes: `type_id`, `do_things`, `bar`.
- Macro-call surface includes: `println`, `macro_rules`, `foo`, `Foo`, `external`, `with_span`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `bad`, `good`, `used_good`, `multi_bad`, `multi_good`, and 13 more isolate individual cases; modules `pub_good`, `used_mod_good`, `mod_import_bad`, `nested_mod_used_good1`, `foo`, and 12 more group issue regressions or special environments; macros `foo` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `proc_macros`
- `proc_macros.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- MSRV-gated cases require stable version thresholds in the lint implementation.

## Test/build signals
- Compiletest directives: `@aux-build:proc_macros.rs`.
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
