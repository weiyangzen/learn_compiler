# Research: sources/llvm-project/offload/unittests/Conformance/lib/TestConfig.cpp

## Purpose
Defines the available and default provider/platform combinations for math conformance tests.

## Important APIs/data structures
Implements `getAllTestConfigs()` and `getDefaultTestConfigs()` returning static `SmallVector<TestConfig,4>` values.

## Control flow
All configs include `llvm-libm` on AMDGPU/CUDA plus vendor providers. Default configs filter to provider `llvm-libm` and platforms currently reported by `DeviceContext`.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
New providers or platforms must be added here and must match binary names/platform strings. Default filtering can silently skip tests if no platform is available.

## Test/build signals
`--test-configs=all` exposes all entries; default test execution depends on available platform detection.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/lib/TestConfig.cpp` (56 source lines) from work item `group_006395`.
