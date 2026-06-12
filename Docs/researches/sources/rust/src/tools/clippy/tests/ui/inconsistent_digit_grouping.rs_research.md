# Research: sources/rust/src/tools/clippy/tests/ui/inconsistent_digit_grouping.rs

## Purpose
This Clippy UI test fixture exercises numeric literals with inconsistent underscore grouping. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Test padding; Test suggestion when fraction has no digits; Test UUID formatted literal.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::inconsistent_digit_grouping`, `clippy::unreadable_literal`, `clippy::excessive_precision`.
- Rust lint/feature attributes also shape compilation: `unused_variables`.
- Callable entry points and helpers include `main`.
- Notable macro calls include `macro_rules`, `mac1`, `mac2`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (10 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 56 lines, 50 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::inconsistent_digit_grouping`, `clippy::unreadable_literal`, `clippy::excessive_precision`.
- Inline annotations provide 10 local diagnostic expectations for stderr comparison.
