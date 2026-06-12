# Research: sources/rust/src/tools/clippy/tests/ui/floating_point_rad.rs

## Purpose
This Clippy UI test fixture exercises floating-point angle conversion calls and their preferred standard-library alternatives. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Allow suboptimal_flops in constant context; let _ = 90.5 * 80. * std::f32::consts::PI / 180f32;; Cases where the lint shouldn't be applied.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::suboptimal_flops`.
- Callable entry points and helpers include `const_context`, `issue9391`, `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (8 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 36 lines, 33 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::suboptimal_flops`.
- Inline annotations provide 8 local diagnostic expectations for stderr comparison.
