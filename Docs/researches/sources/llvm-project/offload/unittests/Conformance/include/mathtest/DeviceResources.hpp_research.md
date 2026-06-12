# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/DeviceResources.hpp

## Purpose
RAII wrappers for device memory, loaded device programs, and typed kernel handles in the conformance framework.

## Important APIs/data structures
Defines `ManagedBuffer<T>`, `DeviceImage`, and `DeviceKernel<KernelSignature>` plus `detail::freeDeviceMemory`.

## Control flow
`ManagedBuffer` owns managed memory and frees it on destruction/move assignment; `DeviceImage` owns an `ol_program_handle_t`; `DeviceKernel` ties a symbol handle to the image lifetime.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Copying buffers/images is disabled to prevent double frees, but moved-from objects must be nulled correctly. Kernel handles rely on the shared image staying alive.

## Test/build signals
`DeviceResources.cpp` implements offload frees/destroys; resource leaks or double frees show up as conformance runtime failures.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/DeviceResources.hpp` (144 source lines) from work item `group_006395`.
