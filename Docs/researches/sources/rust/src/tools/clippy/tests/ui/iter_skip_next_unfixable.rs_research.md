# Research: sources/rust/src/tools/clippy/tests/ui/iter_skip_next_unfixable.rs

## Purpose
This Clippy UI test fixture exercises skip(...).next() patterns equivalent to nth. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The `unfixable` variant is especially about keeping suggestions conservative when spans, macro expansion, comments, or formatting make an automatic fix unsafe. Source comments/directives highlight cases such as: Checks implementation of `ITER_SKIP_NEXT` lint; fix #8128.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::iter_skip_next`, `clippy::iter_out_of_bounds`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Callable entry points and helpers include `main`, `check`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (3 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- A major risk is accidentally upgrading a suggestion to machine-applicable when the fixture is meant to prove it should remain unfixable.

## Test/Build Signals
- Source size: 23 lines, 22 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::iter_skip_next`, `clippy::iter_out_of_bounds`.
- Inline annotations provide 3 local diagnostic expectations for stderr comparison.
