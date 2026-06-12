# Research: sources/llvm-project/offload/unittests/Conformance/device_code/CUDAMath.cpp

## Purpose
CUDA-provider device binary source exposing conformance kernels that call NVIDIA `libdevice` math functions.

## Important APIs/data structures
Includes `DeviceAPIs.hpp` and `KernelRunner.hpp`; defines helper functions for `powfRoundedExponent` and sincos splits, then many `extern "C" __gpu_kernel` functions such as `acosKernel`, `acosfKernel`, and `expfKernel`.

## Control flow
Each exported kernel forwards to `runKernelBody` with the matching `__nv_*` function or helper, producing one output element per GPU thread.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Only functions declared and linked from CUDA device libraries are available; unlike HIP/LLVM-libm sources, this file has fewer float16 kernels.

## Test/build signals
Built as `cuda-math` device binaries when CUDA is available with device math libs; host conformance configs use provider name `cuda-math` on platform `cuda`.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/CUDAMath.cpp` (300 source lines) from work item `group_006395`.
