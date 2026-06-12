# Research: sources/llvm-project/offload/unittests/Conformance/device_code/CMakeLists.txt

## Purpose
CMake rules for provider-specific math device binaries used by conformance tests.

## Important APIs/data structures
Calls `add_offload_test_device_code` for `CUDAMath.cpp`, `HIPMath.cpp`, and `LLVMLibm.cpp`; creates `conformance_device_binaries`; exports `OFFLOAD_CONFORMANCE_DEVICE_BINARY_DIR`.

## Control flow
Each provider source is compiled for available GPU backends with optimization and math-library flags, then grouped into one dependency target consumed by host tests.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Provider/device combinations depend on CUDA/ROCm/libc availability. Missing binary variants can make selected test configurations unsupported at runtime.

## Test/build signals
Successful build emits provider binaries such as `.nvptx64.bin` or `.amdgpu.bin` in the conformance device-code binary directory.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/CMakeLists.txt` (10 source lines) from work item `group_006395`.
