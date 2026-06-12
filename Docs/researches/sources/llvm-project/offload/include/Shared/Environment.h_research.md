# Research: sources/llvm-project/offload/include/Shared/Environment.h

## Purpose
This header defines host/device-shared environment structures used by OpenMP GPU kernels and launch setup.

## Important APIs and Data Structures
Important types include `DeviceDebugKind`, `DeviceEnvironmentTy`, `DynamicEnvironmentTy`, `ConfigurationEnvironmentTy`, `KernelEnvironmentTy`, `DynCGroupMemFallbackType`, and `KernelLaunchEnvironmentTy`.

## Control Flow
There is no executable control flow. The structures carry debug flags, device identifiers, memory sizes, clock/hardware data, kernel configuration bounds, reduction metadata, and dynamic cgroup memory fallback state.

## Dependencies
It depends on fixed-width integer types and a forward declaration of `IdentTy`. Comments warn that some member orders are consumed by the compiler middle end.

## Integration Points
`Shared/APITypes.h` embeds `KernelLaunchEnvironmentTy` in async info. Device runtime and compiler-generated kernel environments use these layouts to communicate launch configuration and runtime state.

## Risks
Field ordering is ABI-sensitive for middle-end-generated accesses. Changing defaults in `ConfigurationEnvironmentTy` can affect kernel execution mode and nested parallelism behavior.

## Test and Build Signals
Kernel launch tests, reduction tests, debug-on-device tests, and dynamic shared memory fallback tests validate these layouts indirectly.
