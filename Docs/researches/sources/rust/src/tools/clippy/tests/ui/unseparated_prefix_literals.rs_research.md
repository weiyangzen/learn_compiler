# Research: sources/rust/src/tools/clippy/tests/ui/unseparated_prefix_literals.rs

## Purpose
Clippy UI regression fixture for `unseparated_literal_suffix` with supporting coverage for `dead_code`. The file is 50 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unseparated_literal_suffix`, `dead_code`.
- Crate attributes/directives include: `warn(clippy::unseparated_literal_suffix)`, `allow(dead_code)`, `@aux-build:proc_macro_derive.rs`.
- Functions: `main`.
- Types and traits: `Foo`.
- Modules/macros: `lit_from_macro`.
- Macro-call surface includes: `macro_rules`, `lit_from_macro`, `line`, `assert`, `assert_eq`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; macros `lit_from_macro` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `proc_macro_derive`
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
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
