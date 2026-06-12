# Research: sources/rust/library/compiler-builtins/libm/src/math/log2.rs

## Purpose
Implements f64 base-2 logarithm with extra precision around powers and cancellation points.

## Important APIs/Data Structures
Public API is `log2(x: f64) -> f64`. Constants `IVLN2HI`, `IVLN2LO`, and `LG1..LG7` support conversion from natural-log polynomial pieces.

## Control Flow
Handles invalid/special inputs, scales subnormals, reduces `x` to `2^k*(1+f)`, evaluates the log polynomial, splits the log result into high/low parts, converts to base 2, and adds integer exponent `k` with compensated addition.

## Dependencies
No explicit imports.

## Integration Points
Exported by `mod.rs` as `log2`.

## Risks
The high/low split and addition of `k` protect accuracy near exact powers. Masking and exponent arithmetic must stay aligned with IEEE f64 layout.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
