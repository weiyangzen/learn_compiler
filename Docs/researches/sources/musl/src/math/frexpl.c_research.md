# Research: sources/musl/src/math/frexpl.c

## Purpose
This long-double source implements decomposition into normalized fraction and binary exponent.

## Important APIs/Data Structures
Functions/symbols: `frexpl`. Precision/family: long-double `frexp`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
The function reads exponent fields directly, normalizes subnormal inputs by scaling, returns specified zero/infinity/NaN results, and writes or applies the unbiased exponent.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `frexpl`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
Bit-field mistakes can break signed zero, subnormal normalization, infinity/NaN classification, or ABI-visible legacy behavior.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run cross-precision conformance checks against the neighboring float/double/long-double implementation. Source size signal: 29 lines, so review depth should match the concentrated numerical surface rather than raw file size.
