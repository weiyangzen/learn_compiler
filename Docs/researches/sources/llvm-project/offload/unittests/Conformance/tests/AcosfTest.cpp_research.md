# Research: sources/llvm-project/offload/unittests/Conformance/tests/AcosfTest.cpp

## Purpose
Host executable for single-precision `acosf` conformance.

## Important APIs/data structures
Specializes `FunctionConfig<acosf>` with kernel `acosfKernel` and ULP tolerance 4; uses `ExhaustiveGenerator<float>` over `[-1, 1]`.

## Control flow
Parse options, exhaustively enumerate the single-precision input range, run tests for selected configs, and return success when all supported configs pass.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as one conformance executable target that runs through the shared MathTest harness and provider binaries.

## Risks
Full exhaustive float range can be large; runtime cost is controlled by batching but still substantial. Provider kernels must use the exact `acosfKernel` name.

## Test/build signals
Conformance reports include test-case count, max ULP distance, failures, and final status.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/tests/AcosfTest.cpp` (55 source lines) from work item `group_006395`.
