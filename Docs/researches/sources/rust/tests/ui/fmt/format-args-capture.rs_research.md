# Research: sources/rust/tests/ui/fmt/format-args-capture.rs

## Purpose
This UI test targets Rust formatting machinery in `format-args-capture`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main, named_argument_takes_precedence_to_captured, capture_raw_strings_and_idents, panic_with_single_argument_does_not_get_formatted, panic_with_multiple_arguments_is_formatted, formatting_parameters_can_be_captured, and 1 more; attributes: cfg(panic = "unwind"), allow(non_fmt_panics)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-args-capture.rs`; edition coverage 2015..2021

## Risks
cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ edition:2015..2021; //@ run-pass
