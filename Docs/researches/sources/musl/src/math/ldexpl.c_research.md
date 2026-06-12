# Research: sources/musl/src/math/ldexpl.c

## Purpose
This long-double source implements multiplication by a power of two through `scalbn`/`scalbnl` style scaling.

## Important APIs/Data Structures
Functions/symbols: `ldexpl`. Precision/family: long-double `ldexp`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
The function reads exponent fields directly, normalizes subnormal inputs by scaling, returns specified zero/infinity/NaN results, and writes or applies the unbiased exponent.

## Dependencies
Direct includes: `math.h`. Internal/helper references observed: scalbnl.

## Integration Points
exports or defines `ldexpl`

## Risks
Bit-field mistakes can break signed zero, subnormal normalization, infinity/NaN classification, or ABI-visible legacy behavior.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run cross-precision conformance checks against the neighboring float/double/long-double implementation. Source size signal: 6 lines, so review depth should match the concentrated numerical surface rather than raw file size.
