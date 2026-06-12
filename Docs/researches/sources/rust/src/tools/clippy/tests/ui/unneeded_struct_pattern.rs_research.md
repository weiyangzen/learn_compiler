# Research: sources/rust/src/tools/clippy/tests/ui/unneeded_struct_pattern.rs

## Purpose
Clippy UI regression fixture for `manual_unwrap_or_default` with supporting coverage for `manual_unwrap_or`, `redundant_pattern_matching`, `unneeded_struct_pattern`. The file is 190 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `manual_unwrap_or_default`, `manual_unwrap_or`, `redundant_pattern_matching`, `unneeded_struct_pattern`.
- Crate attributes/directives include: `warn(clippy::unneeded_struct_pattern)`, `@aux-build:non-exhaustive-enum.rs`.
- Functions: `noop`, `main`, `pat_in_fn_param_1`, `pat_in_fn_param_2`, `external_crate`.
- Types and traits: `Custom`, `Refutable`.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `panic`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `noop`, `pat_in_fn_param_1`, `pat_in_fn_param_2`, `external_crate` isolate individual cases.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `non_exhaustive_enum`
- `non_exhaustive_enum::*`
- `non-exhaustive-enum.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.

## Test/build signals
- Compiletest directives: `@aux-build:non-exhaustive-enum.rs`.
- Expected diagnostics are encoded with 33 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
