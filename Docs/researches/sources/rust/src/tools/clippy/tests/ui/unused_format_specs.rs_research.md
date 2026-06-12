# Research: sources/rust/src/tools/clippy/tests/ui/unused_format_specs.rs

## Purpose
Clippy UI regression fixture for `unused_format_specs` with supporting coverage for `format_args`, `unused`. The file is 71 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unused_format_specs`, `format_args`, `unused`.
- Crate attributes/directives include: `warn(clippy::unused_format_specs)`, `allow(unused)`.
- Functions: `main`, `should_not_lint`, `should_lint_user`, `should_not_lint_user`.
- Types and traits: none declared in this file.
- Modules/macros: `format_args_from_macro`, `usr_println`.
- Macro-call surface includes: `macro_rules`, `format_args`, `println`, `format_args_from_macro`, `usr_println`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `should_not_lint`, `should_lint_user`, `should_not_lint_user` isolate individual cases; macros `format_args_from_macro`, `usr_println` exercise expansion/span handling.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 8 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
