# Research: sources/llvm-project/offload/unittests/Conformance/device_code/LLVMLibm.cpp

## Purpose
LLVM-libc/libm provider device binary source exposing math conformance kernels implemented through standard/libc math functions.

## Important APIs/data structures
Includes `<math.h>`, `KernelRunner.hpp`, and `TypeExtras.hpp`; exports broad `__gpu_kernel` coverage for double, float, and float16 functions including pi variants.

## Control flow
Small helpers split `sincos` results and round `powf` exponents; exported kernels forward each function through `runKernelBody`.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Freestanding device compilation and libc availability vary by backend. This provider is the default test configuration, so missing binary support makes many tests unsupported.

## Test/build signals
Built as `llvm-libm` device binaries for enabled backends; default conformance configs prefer provider `llvm-libm` on available platforms.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/LLVMLibm.cpp` (422 source lines) from work item `group_006395`.
