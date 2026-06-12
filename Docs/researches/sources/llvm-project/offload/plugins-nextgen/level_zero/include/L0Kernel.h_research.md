# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/include/L0Kernel.h

## Purpose
This header declares the Level Zero kernel wrapper. It adapts `GenericKernelTy` to `ze_kernel_handle_t`, tracks kernel properties, and describes launch-time state needed for command-list submission.

## Important APIs/Data Structures
`KernelPropertiesTy` stores width, SIMD width, max group size, argument count, argument sizes, indirect access flags, and a mutex. `L0LaunchEnvTy` stores async/cooperative flags, the `AsyncQueueTy`, `ze_group_count_t`, a reference to kernel properties, launch tuning flags, and a deferred unique lock. `L0KernelTy` owns `ze_kernel_handle_t` and mutable `KernelPropertiesTy`, with methods for initialization, launch, deinitialization, cooperative group-count query, and internal kernel build/property/group/indirect-access setup.

## Control Flow
Implementation is outside this header, but the declared flow is clear: `initImpl` builds the kernel from an `L0ProgramTy` and reads properties; `launchImpl` prepares launch environment, sets arguments/groups/indirect flags, and appends a Level Zero kernel launch; `deinit` destroys the kernel handle. Cooperative group-count queries go through Level Zero kernel capabilities.

## Dependencies
The header depends on `AsyncQueue.h`, `L0Defs.h`, `L0Trace.h`, and `PluginInterface.h`. It forward-declares `L0DeviceTy` and `L0ProgramTy` and uses Level Zero kernel/group types from included Level Zero API headers.

## Integration Points
`L0ProgramTy` records `L0KernelTy` instances and maps kernel names to modules. `L0DeviceTy::constructKernel` creates kernels, and generic libomptarget launch paths call `L0KernelTy::launchImpl`. `AsyncQueueTy` carries events and deferred copies tied to launches.

## Risks
Kernel properties are mutable and protected by a mutex, so launch code must lock consistently around changes to group size or indirect access flags. `maxGroupSize` is currently unimplemented, which can limit occupancy-based tuning. `deinit` assumes `zeKernel` is valid. The optional argument-size extension in `L0ContextTy` likely affects `ArgSizes`, so null-extension handling is important.

## Test/Build Signals
Build signals include successful source compilation against these declarations. Runtime tests should cover kernel creation from module maps, argument setting, group-size selection, async and synchronous launch, cooperative launch group-count queries, indirect-access flags after implicit allocations, and kernel destruction during image unload.
