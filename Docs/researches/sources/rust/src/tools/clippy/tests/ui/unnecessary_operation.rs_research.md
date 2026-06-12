# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_operation.rs

## Purpose
Clippy UI regression fixture for `deref_addrof` with supporting coverage for `no_effect`, `uninlined_format_args`, `unnecessary_struct_initialization`. The file is 165 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `deref_addrof`, `no_effect`, `uninlined_format_args`, `unnecessary_struct_initialization`, `unnecessary_operation`, `redundant_closure_call`, `dead_code`, `unused`.
- Crate attributes/directives include: `warn(clippy::unnecessary_operation)`.
- Functions: `drop`, `get_number`, `get_struct`, `get_drop_struct`, `shl`, `main`, `one`, `issue15173`, `issue15173_original`.
- Types and traits: `Tuple`, `Struct`, `DropStruct`, `DropTuple`, `FooString`, `Cout`, `Enum`, `DropEnum`.
- Modules/macros: `use_expr`.
- Method-call surface under test includes: `get_struct`, `get_number`, `get_drop_struct`, `clone`.
- Macro-call surface includes: `println`, `macro_rules`, `use_expr`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `drop`, `get_number`, `get_struct`, `get_drop_struct`, `shl`, and 3 more isolate individual cases; macros `use_expr` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::fmt::Display`
- `std::ops::Shl`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 20 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
