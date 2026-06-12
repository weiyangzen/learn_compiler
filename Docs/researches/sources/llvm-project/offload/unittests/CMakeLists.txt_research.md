# Research: sources/llvm-project/offload/unittests/CMakeLists.txt

## Purpose
Top-level CMake orchestration for offload unit tests and conformance tests, including device-code binary generation.

## Important APIs/data structures
Defines targets/functions `OffloadUnitTests`, `add_offload_test_device_code`, `add_offload_unittest`, and `add_conformance_test`; uses CUDA, AMDGPU, SPIR-V, GoogleTest, and liboffload plugin variables.

## Control flow
Skips unsupported cross/GTest builds, defines helpers to compile device binaries for configured targets, defines helpers for host unit/conformance executables, adds cache variables for forced GPU architectures, then descends into `OffloadAPI` and `Conformance`.

## Dependencies
Depends on parent CMake variables and LLVM/offload CMake helper functions.

## Integration points
Integrated during CMake configuration to create build targets, dependencies, and paths used by offload tools/tests.

## Risks
Device-code compilation depends on local GPU toolchains and `native` architecture detection. The helper function creates multiple custom targets whose names must align with conformance CMake files.

## Test/build signals
Successful configuration creates `OffloadUnitTests`, device binary targets, `offload.conformance`, and host test executables linked to plugin/common libraries.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/CMakeLists.txt` (174 source lines) from work item `group_006395`.
