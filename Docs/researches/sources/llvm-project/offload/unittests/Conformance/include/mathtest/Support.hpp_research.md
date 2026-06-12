# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/Support.hpp

## Purpose
Metaprogramming support for deriving function signatures, kernel signatures, kernel argument packs, and default buffer sizes.

## Important APIs/data structures
Defines `FunctionTraits`, `KernelSignatureOf_t`, `KernelArgsPack`, `makeKernelArgsPack`, `FunctionConfig`, and `DefaultBufferSizeFor_v`.

## Control flow
Templates inspect a host reference function, derive the device kernel signature `void(const In*..., Out*, size_t)`, and build packed argument storage for `olLaunchKernel`.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
The type transformations are compile-time contracts between host tests and device kernels. Signature drift produces static assertions or wrong launch argument layout.

## Test/build signals
Compilation of each conformance test and provider kernel lookup through `GpuMathTest` validates these template contracts.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/Support.hpp` (155 source lines) from work item `group_006395`.
