# Research: sources/llvm-project/offload/unittests/Conformance/device_code/DeviceAPIs.hpp

## Purpose
Device-side declaration header for vendor math library entry points and GPU builtins used by conformance device kernels.

## Important APIs/data structures
Declares CUDA `__nv_*` math functions, AMD OCML `__ocml_*` functions, float16 helpers, and OpenCL control globals such as `__oclc_unsafe_math_opt`.

## Control flow
Provider device sources include this header, then call the declared device functions from `__gpu_kernel` wrappers.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Declarations must match vendor bitcode/device library ABI exactly. Conditional availability of CUDA/HIP math libraries controls which provider kernels can link.

## Test/build signals
Device binary compilation for `cuda-math` and `hip-math` is the primary build signal; missing symbols indicate declaration/library mismatch.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/DeviceAPIs.hpp` (172 source lines) from work item `group_006395`.
