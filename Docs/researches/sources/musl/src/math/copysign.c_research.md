# Research: sources/musl/src/math/copysign.c

## Purpose
This double-precision source implements sign-bit transfer without changing the magnitude payload of the first operand.

## Important APIs/Data Structures
Functions/symbols: `copysign`. Precision/family: double-precision `copysign`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
Control flow is intentionally small: evaluate NaN or ordering edge cases first, perform the required comparison or bit manipulation, and return the C/POSIX-specified result without allocating state.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `copysign`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
Bit-field mistakes can break signed zero, subnormal normalization, infinity/NaN classification, or ABI-visible legacy behavior.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run cross-precision conformance checks against the neighboring float/double/long-double implementation. Source size signal: 8 lines, so review depth should match the concentrated numerical surface rather than raw file size.
