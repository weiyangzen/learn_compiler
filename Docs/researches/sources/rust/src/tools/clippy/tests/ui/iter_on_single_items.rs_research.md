# Research: sources/rust/src/tools/clippy/tests/ui/iter_on_single_items.rs

## Purpose
This Clippy UI test fixture exercises iteration over a single item. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Don't trigger on non-iter methods; Don't trigger on match or if branches; Don't trigger on a `Some` that isn't std's option.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_on_single_items`, `clippy::iter_next_slice`, `clippy::redundant_clone`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Imports/modules used by the fixture: `mod custom_option { #[allow(unused)] enum CustomOption { Some(i32), None, } impl CustomOption { fn iter(&self) {} fn iter_mut(&mut self) {} fn into_iter(self) {} } use CustomOption::*;`, `mod issue14981 { use std::option::IntoIter;`.
- Local data types include `CustomOption`.
- Implementation blocks cover `CustomOption`, `IntoIterator<Item = i32>)`.
- Callable entry points and helpers include `array`, `iter`, `iter_mut`, `into_iter`, `custom_option`, `main`, `takes_into_iter`, `let_stmt`, `fn_ptr`, `some_func`.
- Notable macro calls include `assert_eq`, `macro_rules`, `x`, `todo`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod custom_option { #[allow(unused)] enum CustomOption { Some(i32), None, } impl CustomOption { fn iter(&self) {} fn iter_mut(&mut self) {} fn into_iter(self) {} } CustomOption::*`, `mod issue14981 { std::option::IntoIter`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 88 lines, 75 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_on_single_items`, `clippy::iter_next_slice`, `clippy::redundant_clone`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
