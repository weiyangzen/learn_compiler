# Research: sources/rust/src/tools/clippy/tests/ui/integer_division_remainder_used.rs

## Purpose
This Clippy UI test fixture exercises integer division cases where remainder use affects diagnostics. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: should trigger; should not trigger on custom Div and Rem.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::integer_division_remainder_used`, `clippy::op_ref`.
- Rust lint/feature attributes also shape compilation: `unused_variables`.
- Local data types include `CustomOps`.
- Implementation blocks cover `std::ops::Div for CustomOps`, `std::ops::Rem for CustomOps`.
- Callable entry points and helpers include `div`, `rem`, `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (9 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 50 lines, 44 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::integer_division_remainder_used`, `clippy::op_ref`.
- Inline annotations provide 9 local diagnostic expectations for stderr comparison.
