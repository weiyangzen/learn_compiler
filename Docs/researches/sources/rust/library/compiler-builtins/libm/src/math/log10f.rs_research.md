# Research: sources/rust/library/compiler-builtins/libm/src/math/log10f.rs

## Purpose
Implements f32 base-10 logarithm with fdlibm-style reduction and split constants.

## Important APIs/Data Structures
Public API is `log10f(x: f32) -> f32`. Constants include `IVLN10HI/LO`, `LOG10_2HI/LO`, and `LG1..LG4`.

## Control Flow
Handles zeros, negatives, subnormals, infinity, NaN, and one. It reduces the mantissa, computes polynomial log correction, splits the high term by masking low bits, and combines base-10 conversion pieces.

## Dependencies
No explicit imports.

## Integration Points
Exported by `mod.rs` as `log10f`.

## Risks
Single-precision masking with `0xfffff000` is central to accuracy. Domain signaling uses arithmetic that must not be optimized away incorrectly.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
