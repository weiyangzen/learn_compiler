# Research: sources/rust/src/tools/clippy/tests/ui/uninlined_format_args.rs

## Purpose
Clippy UI regression fixture for `uninlined_format_args` with supporting coverage for `eq_op`, `format_in_format_args`, `print_literal`. The file is 389 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `uninlined_format_args`, `eq_op`, `format_in_format_args`, `print_literal`, `unnecessary_literal_unwrap`, `msrv`, `format_args`, `named_arguments_used_positionally`, `unused`.
- Crate attributes/directives include: `warn(clippy::uninlined_format_args)`, `allow(named_arguments_used_positionally, unused)`, `@aux-build:proc_macros.rs`.
- Functions: `tester`, `main`, `_under_msrv`, `_meets_msrv`, `_do_not_fire`, `tester2`, `user_format`, `nested_format_args_user`.
- Types and traits: none declared in this file.
- Modules/macros: `no_param_str`, `my_println`, `my_println_args`, `_internal`, `my_println2`, `my_println2_args`, `my_concat`, `my_good_macro`, `my_bad_macro`, `my_bad_macro2`, `used_twice`, `usr_println`, and 1 more.
- Method-call surface under test includes: `unwrap`, `clone`.
- Macro-call surface includes: `macro_rules`, `println`, `format_args`, `format`, `my_println`, `my_println_args`, `concat`, `no_param_str`, `with_span`, `panic`, `_internal`, `my_println2_args`, and 8 more.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `tester`, `_under_msrv`, `_meets_msrv`, `_do_not_fire`, `tester2`, and 2 more isolate individual cases; macros `no_param_str`, `my_println`, `my_println_args`, `_internal`, `my_println2`, and 8 more exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `proc_macros`
- `proc_macros::with_span`
- `proc_macros.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- MSRV-gated cases require stable version thresholds in the lint implementation.
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Compiletest directives: `@aux-build:proc_macros.rs`.
- Expected diagnostics are encoded with 75 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
