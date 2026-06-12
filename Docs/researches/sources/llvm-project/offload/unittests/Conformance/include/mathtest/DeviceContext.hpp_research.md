# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/DeviceContext.hpp

## Purpose
Host-side abstraction over liboffload device selection, program loading, kernel lookup, managed allocation, and kernel launch.

## Important APIs/data structures
Defines `DeviceContext`, `getPlatforms`, `createManagedBuffer`, `loadBinary`, `getKernel`, `launchKernel`, and private `getKernelHandle`/`launchKernelImpl` helpers.

## Control flow
A test creates a context by global device id or platform, loads a provider binary, obtains a typed `DeviceKernel`, allocates managed buffers, and launches kernels with packed arguments.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Template launch code enforces signature compatibility, but runtime failures still depend on backend binary extension inference and liboffload symbol lookup.

## Test/build signals
Implemented by `DeviceContext.cpp`; all `GpuMathTest` runs depend on successful binary loading and `olLaunchKernel` execution.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/DeviceContext.hpp` (137 source lines) from work item `group_006395`.
