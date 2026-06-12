# Research: sources/rust/src/tools/clippy/tests/ui/iter_next_slice.rs

## Purpose
This Clippy UI test fixture exercises next calls on slice iterators where first/last can be clearer. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: test code goes here; Should be replaced by s.first(); Should be replaced by s.get(2).

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_next_slice`, `clippy::useless_vec`.
- Callable entry points and helpers include `main`.
- Notable macro calls include `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (4 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 28 lines, 22 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_next_slice`, `clippy::useless_vec`.
- Inline annotations provide 4 local diagnostic expectations for stderr comparison.
