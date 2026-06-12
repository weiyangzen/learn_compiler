# Research: sources/rust/src/tools/clippy/tests/ui/format_args_unfixable.rs

## Purpose
This Clippy UI test fixture exercises format_args!-family simplifications that can be machine-applicable. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The `unfixable` variant is especially about keeping suggestions conservative when spans, macro expansion, comments, or formatting make an automatic fix unsafe. Source comments/directives highlight cases such as: here be dragons, do not enter (or lint); negative tests; None of these should be linted without the config change.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::format_in_format_args`, `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::eq_op`, `clippy::uninlined_format_args`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Imports/modules used by the fixture: `use std::io::{Error, Write, stdout};`, `use std::ops::Deref;`, `use std::panic::Location;`.
- Callable entry points and helpers include `main`, `test2`, `user_format`.
- Notable macro calls include `format`, `println`, `usr_println`, `macro_rules`, `format_args`, `_internal`, `my_println2`, `my_println2_args`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::io::{Error, Write, stdout}`, `std::ops::Deref`, `std::panic::Location`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (25 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- A major risk is accidentally upgrading a suggestion to machine-applicable when the fixture is meant to prove it should remain unfixable.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 171 lines, 135 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::format_in_format_args`, `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::eq_op`, `clippy::uninlined_format_args`.
- Inline annotations provide 25 local diagnostic expectations for stderr comparison.
