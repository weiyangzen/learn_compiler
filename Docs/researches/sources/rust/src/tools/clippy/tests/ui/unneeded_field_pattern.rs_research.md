# Research: sources/rust/src/tools/clippy/tests/ui/unneeded_field_pattern.rs

## Purpose
Clippy UI regression fixture for `unneeded_field_pattern` with supporting coverage for `single_match`, `dead_code`, `unused`. The file is 35 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unneeded_field_pattern`, `single_match`, `dead_code`, `unused`.
- Crate attributes/directives include: `warn(clippy::unneeded_field_pattern)`, `allow(dead_code, unused, clippy::single_match)`, `@aux-build:proc_macros.rs`.
- Functions: `main`.
- Types and traits: `Foo`.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `external`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples.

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

## Test/build signals
- Compiletest directives: `@aux-build:proc_macros.rs`.
- Expected diagnostics are encoded with 2 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
