# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/InputGenerator.hpp

## Purpose
Abstract interface for batched input generation in conformance tests.

## Important APIs/data structures
Defines virtual `reset()` and `fill(MutableArrayRef<InTypes>...)` returning the number of generated elements.

## Control flow
`GpuMathTest` depends only on this interface, so exhaustive and random generators can provide batches through the same contract.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Implementations must return consistent batch sizes across all buffers and zero only when exhausted; violating this can corrupt checking loops.

## Test/build signals
Compile-time integration through `RangeBasedGenerator`; runtime signal is correct test-case count in reports.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/InputGenerator.hpp` (33 source lines) from work item `group_006395`.
