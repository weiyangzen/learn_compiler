# Research: sources/rust/src/tools/clippy/tests/ui/int_plus_one.rs

## Purpose
This Clippy UI test fixture exercises integer comparisons expressible without +/- one arithmetic. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: When the suggestion replaces `<=`/`>=` with `<`, an `as` cast on; the LHS must be parenthesized to avoid parser ambiguity; (e.g., `x as usize < y` is parsed as `x as usize<y>`)..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::int_plus_one`.
- Callable entry points and helpers include `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (14 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 33 lines, 28 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::no_effect`, `clippy::unnecessary_operation`, `clippy::int_plus_one`.
- Inline annotations provide 14 local diagnostic expectations for stderr comparison.
