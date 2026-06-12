# Research: sources/rust/src/tools/clippy/tests/ui/used_underscore_binding.rs

## Purpose
Clippy UI regression fixture for `used_underscore_binding` with supporting coverage for `disallowed_names`, `eq_op`, `uninlined_format_args`. The file is 153 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `used_underscore_binding`, `disallowed_names`, `eq_op`, `uninlined_format_args`.
- Crate attributes/directives include: `feature(rustc_private)`, `warn(clippy::used_underscore_binding)`, `allow(clippy::disallowed_names, clippy::eq_op, clippy::uninlined_format_args)`, `@aux-build:proc_macro_derive.rs`.
- Functions: `prefix_underscore`, `in_macro_or_desugar`, `in_struct_field`, `non_prefix_underscore`, `unused_underscore_simple`, `unused_underscore_complex`, `multiple_underscores`, `_fn_test`, `non_variables`, `await_desugaring`, `foo`, `uses_i`, and 3 more.
- Types and traits: `Baz`, `StructFieldTest`, `UnderscoreInStruct`, `_StructTest`, `PhantomField`, `AllowedField`, `ExpectedField`, `_EnumTest`.
- Modules/macros: `test_macro`.
- Method-call surface under test includes: `debug_struct`, `field`, `finish`.
- Macro-call surface includes: `macro_rules`, `println`, `assert_eq`, `test_macro`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `prefix_underscore`, `in_macro_or_desugar`, `in_struct_field`, `non_prefix_underscore`, `unused_underscore_simple`, and 9 more isolate individual cases; macros `test_macro` exercise expansion/span handling.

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
- Expected diagnostics are encoded with 6 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
