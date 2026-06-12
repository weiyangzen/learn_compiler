# Research: sources/rust-clippy/tests/ui/uninlined_format_args.rs

## Purpose

This UI test covers `clippy::uninlined_format_args` across printing, formatting, named arguments, macro forwarding, proc-macro spans, format_args nesting, and cases where inlining should not be suggested.

## Important APIs/Data Structures

Primary lint surface: `clippy::uninlined_format_args`, `clippy::eq_op`, `clippy::format_in_format_args`, `clippy::print_literal` and related diagnostics. Functions: `tester`, `main`, `_under_msrv`, `_meets_msrv`, `_do_not_fire`, `tester2`, `user_format`, `nested_format_args_user`. Macros: `no_param_str`, `my_println`, `my_println_args`, `_internal`, `my_println2`, `my_println2_args`, `my_concat`, `my_good_macro`, and 5 more. Imports and extern crates include `proc_macros`, `proc_macros::with_span`.

## Control Flow

`main` drives the primary positive and negative examples; macros `no_param_str`, `my_println`, `my_println_args`, `_internal`, and 9 more create expansion-boundary cases. Expected diagnostics are encoded with 75 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`. Code dependencies are local/std paths or listed extern crates: `proc_macros`, `proc_macros::with_span`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/uninlined_format_args.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; 75 expected diagnostic annotations. Most common expected diagnostics: `uninlined_format_args` (75). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
