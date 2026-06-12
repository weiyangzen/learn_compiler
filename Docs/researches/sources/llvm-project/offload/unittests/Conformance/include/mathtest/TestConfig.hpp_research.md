# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestConfig.hpp

## Purpose
Configuration model for selecting provider/platform pairs in conformance tests.

## Important APIs/data structures
Defines `TestConfig { Provider, Platform }` and declarations for `getAllTestConfigs` and `getDefaultTestConfigs`.

## Control flow
Command-line parsing and test runners pass small vectors of `TestConfig` to decide which provider binary and platform to use.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Provider names must match device binary names; platform names must match liboffload-reported platform strings case-insensitively.

## Test/build signals
Implemented by `TestConfig.cpp`; `--test-configs` and default selection use these values.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/TestConfig.hpp` (38 source lines) from work item `group_006395`.
