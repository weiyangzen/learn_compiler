# Research: sources/rust/src/tools/clippy/tests/ui/large_enum_variant_no_std.rs

## Purpose
This Clippy UI test fixture exercises enum variants whose size imbalance may cause layout bloat. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The crate-level environment is restricted so the lint is checked without the normal standard-library surface.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::large_enum_variant`.
- Local data types include `Myenum`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- There is little executable flow; module-level declarations and attributes provide the lint input.

## Dependencies
- The fixture uses `no_std`, so it depends only on core/alloc-compatible APIs made available in the file.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (1 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Library availability is deliberately constrained; adding standard-library assumptions would weaken the test.

## Test/Build Signals
- Source size: 8 lines, 7 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::large_enum_variant`.
- Inline annotations provide 1 local diagnostic expectations for stderr comparison.
