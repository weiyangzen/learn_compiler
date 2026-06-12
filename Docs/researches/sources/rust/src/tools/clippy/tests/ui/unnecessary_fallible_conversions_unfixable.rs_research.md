# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_fallible_conversions_unfixable.rs

## Purpose
Clippy UI regression fixture for `unnecessary_fallible_conversions`, focused on unfixable or intentionally non-rustfixable cases, machine-applicable rustfix suggestions. The file is 43 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_fallible_conversions`.
- Crate attributes/directives include: `warn(clippy::unnecessary_fallible_conversions)`, `@aux-build:proc_macros.rs`, `@no-rustfix`.
- Functions: `try_from`, `from`, `main`.
- Types and traits: `Foo`.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `try_into`.
- Macro-call surface includes: `external`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `try_from`, `from` isolate individual cases.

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
- Rustfix output is intentionally disabled; accidental suggestion-applicability changes may not be caught by `.fixed` output.
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.

## Test/build signals
- Compiletest directives: `@aux-build:proc_macros.rs`; `@no-rustfix`.
- Expected diagnostics are encoded with 6 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
