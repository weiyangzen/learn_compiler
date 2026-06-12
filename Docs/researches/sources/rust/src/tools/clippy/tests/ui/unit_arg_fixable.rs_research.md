# Research: sources/rust/src/tools/clippy/tests/ui/unit_arg_fixable.rs

## Purpose
Clippy UI regression fixture for `unit_arg` with supporting coverage for `no_effect`, `uninlined_format_args`, `unused_must_use`, focused on machine-applicable rustfix suggestions. The file is 69 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unit_arg`, `no_effect`, `uninlined_format_args`, `unused_must_use`, `unused_variables`.
- Crate attributes/directives include: `warn(clippy::unit_arg)`, `allow(unused_must_use, unused_variables)`, `allow(clippy::no_effect, clippy::uninlined_format_args)`.
- Functions: `foo`, `foo3`, `bad`, `taking_two_units`, `taking_three_units`, `main`, `issue14857`, `some_other_fn`, `def`.
- Types and traits: none declared in this file.
- Modules/macros: `another_mac`, `mac`.
- Macro-call surface includes: `println`, `macro_rules`, `another_mac`, `mac`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `foo`, `foo3`, `bad`, `taking_two_units`, `taking_three_units`, and 3 more isolate individual cases; macros `another_mac`, `mac` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::fmt::Debug`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 10 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
