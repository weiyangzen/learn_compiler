# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/src/L0Kernel.cpp

## Purpose
Implements Level Zero kernel creation, property discovery, argument setup, launch sizing, indirect access flags, cooperative launch validation, and immediate-command-list submission.

## Important APIs/Data Structures
- `L0KernelTy::buildKernel`, `readKernelProperties`, `initImpl`
- `setKernelGroups`, `setIndirectFlags`, `launchImpl`, `getMaxCooperativeGroupCount`
- `KernelPropertiesTy` stores subgroup width, argument count/sizes, and maximum group size.
- `L0LaunchEnvTy` carries async/cooperative launch state, group counts, event queue, and locking.

## Control Flow
Initialization locates the module for a kernel name, creates a `ze_kernel_handle_t`, caches properties, and registers the kernel with its program. Launch rejects dynamic shared memory, resolves async queue state, validates cooperative support and group count, locks kernel preparation, sets group sizes, serializes arguments from `LaunchParams.Data`, updates indirect access flags, and appends a normal or cooperative kernel launch. Synchronous launches wait and release the event; asynchronous launches save the event on the queue.

## Dependencies
- Level Zero kernel APIs including `zeKernelCreate`, `zeKernelGetProperties`, `zeKernelSetGroupSize`, `zeKernelSetArgumentValue`, and launch append APIs.
- `L0DeviceTy` for queues/events/allocator flags and `L0ProgramTy` for module lookup.

## Integration Points
- Constructed by `L0DeviceTy::constructKernel` and used for all target entry launches.
- Receives generic `KernelArgsTy`, `KernelLaunchParamsTy`, and `AsyncInfoWrapperTy` from libomptarget.

## Risks
- Argument-size handling assumes the launch parameter blob has no unexpected padding.
- Dynamic shared memory is unsupported in this plugin.
- The cooperative-launch error path appears to unlock `KernelPR.Mtx` after locking `KEnv.Lock`, which is a mutex mismatch risk.
- Shared kernel handles rely on the preparation lock being released on all paths.

## Test/Build Signals
Relevant lit coverage includes kernel launch, indirect call, dynamic shared memory, and async copy tests.
