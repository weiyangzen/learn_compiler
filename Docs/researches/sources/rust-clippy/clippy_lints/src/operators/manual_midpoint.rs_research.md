# Research: sources/rust-clippy/clippy_lints/src/operators/manual_midpoint.rs

## Purpose
Detects manual midpoint calculations such as `(x + y) / 2`, `(x + y) >> 1`, and floating variants, suggesting the standard `midpoint` function.

## Important APIs/Data Structures
`check` is the entry point. `add_operands` extracts addition operands. `is_midpoint_implemented` checks type and MSRV support.

## Control Flow
The lint identifies division by two, multiplication by `0.5`, or unsigned right shift by one. It then requires a simple addition of two same-typed operands, avoids likely `div_ceil` forms involving `1`, checks implementation availability, and emits `T::midpoint(a, b)`.

## Dependencies
Uses MSRV constants, literal helpers, `Sugg`, adjusted expression types, and `span_lint_and_sugg`.

## Integration Points
Called from `operators/mod.rs` on non-expanded binary expressions.

## Risks
Nested additions are skipped to avoid changing semantics. Shift handling requires unsigned types because signed shifts are not equivalent midpoint calculations.

## Test/Build Signals
Tests should cover integer, unsigned shift, float division, float multiplication, MSRV thresholds, literal-one exclusions, nested additions, and macro-expanded operands.
