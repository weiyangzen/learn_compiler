# Research: sources/rust/src/tools/clippy/tests/ui/inline_fn_without_body.rs

## Purpose
This Clippy UI test fixture exercises inline attributes on declarations without function bodies. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::inline_fn_without_body`, `clippy::inline_always`.
- Local data types include `Foo`.
- Callable entry points and helpers include `default_inline`, `always_inline`, `never_inline`, `has_body`, `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (3 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 21 lines, 16 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::inline_fn_without_body`, `clippy::inline_always`.
- Inline annotations provide 3 local diagnostic expectations for stderr comparison.
