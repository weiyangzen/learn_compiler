# Research: sources/llvm-project/offload/unittests/Conformance/tests/AcosTest.cpp

## Purpose
Host executable for double-precision `acos` conformance.

## Important APIs/data structures
Specializes `FunctionConfig<acosd>` with name `acos`, kernel `acosKernel`, and ULP tolerance 4; uses `RandomGenerator<double>` over `[-1, 1]` with 2^32 samples.

## Control flow
Parse command-line options, build the random generator, retrieve selected configs and device binary directory, call `runTests<acosd>`, and return process success/failure.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as one conformance executable target that runs through the shared MathTest harness and provider binaries.

## Risks
Uses random rather than exhaustive double coverage; host `acos` is the reference and provider kernels must expose `acosKernel`.

## Test/build signals
Conformance report status and process exit code are the build/test signals.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/tests/AcosTest.cpp` (65 source lines) from work item `group_006395`.
