# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/Numerics.hpp

## Purpose
Numeric traits and ULP-distance utilities for the conformance framework.

## Important APIs/data structures
Defines `FPBits`, `Sign`, `IsFloatingPoint`, `StorageTypeOf`, `getMinOrNegInf`, `getMaxOrInf`, and `computeUlpDistance`.

## Control flow
Floating-point values are mapped to ordered unsigned representations; ULP distance handles signed zero, NaNs, infinities, and normal ordered differences.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
The ULP policy is central to pass/fail semantics. Treating +0 and -0 as distance 1 is intentional and may surprise tests expecting equality.

## Test/build signals
Used by `HostRefChecker`, `IndexedRange`, and reports; math-test failures often need interpreting through these numeric rules.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/Numerics.hpp` (147 source lines) from work item `group_006395`.
