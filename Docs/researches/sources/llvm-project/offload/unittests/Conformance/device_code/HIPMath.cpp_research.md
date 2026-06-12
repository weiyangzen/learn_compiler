# Research: sources/llvm-project/offload/unittests/Conformance/device_code/HIPMath.cpp

## Purpose
HIP/OCML-provider device binary source exposing conformance kernels that call AMD OCML math functions.

## Important APIs/data structures
Includes OCML declarations from `DeviceAPIs.hpp`, `KernelRunner.hpp`, and `TypeExtras.hpp`; exports many `__gpu_kernel` wrappers including float and float16 variants.

## Control flow
Helper functions adapt OCML sincos return conventions and rounded exponent behavior; each kernel calls `runKernelBody` with the relevant `__ocml_*` function or helper.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Depends on AMDDeviceLibs/OCML being found and linked. Float16 coverage relies on OCML half-precision functions with exact ABI names.

## Test/build signals
Built as `hip-math` device binaries when AMDGPU support and OCML are available; host configs use provider `hip-math` on `amdgpu`.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/HIPMath.cpp` (395 source lines) from work item `group_006395`.
