# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dfsqrt.s

## Purpose
Implements Hexagon double-precision square root entry points `__hexagon_sqrtdf2` and `__hexagon_sqrt`, plus QDSP and fast-math aliases. It provides runtime support for `f64` square root.

## Important APIs/Data Structures
The input and output use `r1:0`. The implementation relies on `dfclass`, fixed-point significand manipulation, square-root approximation/refinement instructions, conversion helpers, and `USR` flag updates. Labels separate denormal restart, abnormal input, NaN, and invalid negative cases.

## Control Flow
Normal positive values are classified, exponent and significand are prepared, an iterative reciprocal/square-root style sequence refines the root, and rounding creates the final double. Denormal inputs are normalized and loop back through `.Ldenormal_restart`. `.Lsqrt_abnormal` handles zero, infinity, NaN, and negative values; `.Lsqrt_invalid_neg` returns an invalid quiet NaN for negative nonzero inputs.

## Dependencies
Depends on Hexagon floating classification/conversion and packetized arithmetic instructions. The file is standalone and does not call other listed routines.

## Integration Points
Exports both compiler-rt and libm-like `sqrt`-style Hexagon symbols, allowing LLVM lowering and target libraries to resolve the same implementation.

## Risks
Square-root edge cases include negative zero preservation, negative finite invalid results, subnormal normalization, exact/inexact rounding, and status flag updates. Dual labels at the same entry point make symbol-size and alias handling important.

## Test/Build Signals
Build should export all `sqrt` aliases. Tests should include perfect squares, values near rounding midpoints, subnormals, `+0.0`, `-0.0`, infinities, NaNs, and negative finite inputs.
