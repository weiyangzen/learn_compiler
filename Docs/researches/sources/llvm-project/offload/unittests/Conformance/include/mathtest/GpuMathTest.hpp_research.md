# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/GpuMathTest.hpp

## Purpose
Template harness that runs one math function on the GPU provider and compares results with a host reference checker.

## Important APIs/data structures
Defines `GpuMathTest<Func, Checker>`, `create`, `run`, `getKernel`, buffer creation helpers, `processBatch`, and `check`.

## Control flow
Create loads a provider binary and kernel; `run` allocates input/output managed buffers, fills batches from a generator, launches the kernel, and accumulates checker results until inputs are exhausted.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Batch size, group size, kernel signature, and managed-memory visibility must align. Failures can come from provider math, launch plumbing, or host checker tolerance.

## Test/build signals
Every conformance test using `runTests` routes through this class; reports include max ULP, failure count, and worst failing case.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/GpuMathTest.hpp` (188 source lines) from work item `group_006395`.
