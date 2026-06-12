# Research: sources/musl/src/math/fmaxl.c

## Purpose
This long-double source implements maximum selection with C/libm NaN behavior.

## Important APIs/Data Structures
Functions/symbols: `fmaxl`. Precision/family: long-double `fmax`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
Control flow is intentionally small: evaluate NaN or ordering edge cases first, perform the required comparison or bit manipulation, and return the C/POSIX-specified result without allocating state.

## Dependencies
Direct includes: `math.h, float.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `fmaxl`

## Risks
NaN ordering, signed-zero behavior, and consistency across float, double, and long-double variants are the primary compatibility risks.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run cross-precision conformance checks against the neighboring float/double/long-double implementation. Source size signal: 21 lines, so review depth should match the concentrated numerical surface rather than raw file size.
