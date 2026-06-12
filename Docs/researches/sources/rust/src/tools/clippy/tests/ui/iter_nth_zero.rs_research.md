# Research: sources/rust/src/tools/clippy/tests/ui/iter_nth_zero.rs

## Purpose
This Clippy UI test fixture exercises nth(0) calls equivalent to next. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Don't lint in implementations of `next`, as calling `next` in `next` is incorrect.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_nth_zero`.
- Imports/modules used by the fixture: `use std::collections::HashSet;`.
- Local data types include `Foo`, `Issue9820`.
- Implementation blocks cover `Foo`, `Iterator for Issue9820`.
- Callable entry points and helpers include `nth`, `main`, `next`.
- Notable macro calls include `todo`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::HashSet`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (3 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 47 lines, 37 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_nth_zero`.
- Inline annotations provide 3 local diagnostic expectations for stderr comparison.
