# Research: sources/llvm-project/offload/cmake/Modules/LibomptargetGetDependencies.cmake

## Purpose
This CMake module discovers build-time inputs needed by libomptarget and records detected GPU architecture information for testing and configuration.

## Important APIs and Data Structures
It populates `LIBOMPTARGET_LLVM_INCLUDE_DIRS`, `LIBOMPTARGET_OFFLOAD_ARCH`, `LIBOMPTARGET_FOUND_NVIDIA_GPU`, `LIBOMPTARGET_NVPTX_DETECTED_ARCH_LIST`, `LIBOMPTARGET_FOUND_AMDGPU_GPU`, `LIBOMPTARGET_AMDGPU_DETECTED_ARCH_LIST`, `LIBOMPTARGET_FOUND_INTELGPU_GPU`, `LIBOMPTARGET_INTELGPU_DETECTED_ARCH_LIST`, and `OFFLOAD_PTHREAD_LIB`.

## Control Flow
The module appends LLVM source/binary include directories, finds the `offload-arch` tool from an existing target or executable search, then invokes it three times for `--only=nvptx`, `--only=amdgpu`, and `--only=intel`. Non-empty output is split into CMake lists and converted into found flags.

## Dependencies
It depends on LLVM CMake variables, `offload-arch`, and `LLVM_PTHREAD_LIB`. It includes `FindPackageHandleStandardArgs`, although this file does not use its high-level helper directly in the shown logic.

## Integration Points
The top-level offload CMake includes this module before testing setup. Detected architecture lists can be consumed by tests, plugin checks, or downstream configuration to decide which offload targets are available on the build host.

## Risks
If `offload-arch` is missing, all hardware-detection variables remain unset without a fatal error. Detection depends on the runtime environment of the configure host, so cross-builds or containerized builders may produce misleading results.

## Test and Build Signals
Useful configure output includes the LLVM include directory status line. Presence of populated `*_DETECTED_ARCH_LIST` variables is the direct signal that `offload-arch` found devices.
