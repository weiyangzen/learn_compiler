# Research: sources/llvm-project/offload/plugins-nextgen/cuda/src/rtl.cpp

## Purpose
This file implements the next-generation libomptarget CUDA plugin. It adapts the generic plugin interface to the CUDA Driver API, covering plugin initialization, device discovery, CUDA context management, image/module loading, kernel lookup and launch, memory allocation, asynchronous copies, stream/event resources, global symbol access, device info reporting, and OpenMP interop objects.

## Important APIs/Data Structures
Key types are `CUDAPluginTy`, `CUDADeviceTy`, `CUDADeviceImageTy`, `CUDAKernelTy`, `CUDAStreamRef`, `CUDAEventRef`, and `CUDAGlobalHandlerTy`. `CUDADeviceImageTy` owns a `CUmodule`; `CUDAKernelTy` owns a `CUfunction`, computed argument size, and dynamic shared-memory limit; `CUDADeviceTy` owns the primary `CUcontext`, `CUdevice`, stream/event resource managers, compute capability, hardware parallelism, and a virtual-memory reservation tracker. The file relies on `GenericPluginTy`, `GenericDeviceTy`, `GenericKernelTy`, `DeviceImageTy`, `GenericGlobalHandlerTy`, `AsyncInfoWrapperTy`, `KernelArgsTy`, and `KernelLaunchParamsTy` from the common offload runtime.

## Control Flow
`createPlugin_cuda` constructs `CUDAPluginTy`. `initImpl` calls `cuInit`, checks the driver version against `OFFLOAD_MIN_CUDA_VERSION`, and returns the CUDA device count. Per-device initialization gets the CUDA device, UUID, primary context state, retains the primary context, initializes stream/event pools, and queries grid, warp, compute capability, multiprocessor, and shared-memory limits. Loading a binary allocates `CUDADeviceImageTy` and calls `cuModuleLoadDataEx`; kernel initialization calls `cuModuleGetFunction`, function attributes, and `cuFuncGetParamInfo`. Kernel launch obtains a stream from `AsyncInfoWrapper`, validates argument-buffer size, adjusts dynamic shared-memory limits, optionally notifies the RPC server, and calls `cuLaunchKernelEx`. Data paths map OpenMP target allocations and transfers onto `cuMemAlloc`, `cuMemAllocHost`, `cuMemAllocManaged`, `cuMemcpy*Async`, `cuMemset*Async`, and stream synchronization/query APIs.

## Dependencies
The implementation depends on CUDA Driver API declarations from `cuda.h`, common plugin headers, ELF utilities, OpenMP grid constants, LLVM support libraries for temporary files/process execution, and target build macros including `OFFLOAD_MIN_CUDA_VERSION`, `TARGET_NAME`, and `DEBUG_PREFIX`. JIT post-processing shells out to `ptxas`.

## Integration Points
The file integrates with libomptarget through `createPlugin_cuda`, generic device/kernel/global handler virtual overrides, OpenMP interop records, OMPT callback infrastructure, RPC server wake/finish notifications, `InfoTreeNode` device-info reporting, and the common asynchronous-info queue contract. `CUDAGlobalHandlerTy` bridges generic global metadata to `cuModuleGetGlobal`.

## Risks
Context state is central: most CUDA operations assume `setContext()` has selected the retained primary context. `doJITPostProcessing` depends on `ptxas` being discoverable and on temporary-file cleanup. Peer-copy state is cached and protected by a mutex, but fallback semantics depend on CUDA peer-access behavior. Event and stream ownership must match `AsyncInfoWrapper` release decisions, otherwise reused queues may observe unrelated work. `callGlobalCtorDtorCommon` constructs CUDA-side constructor/destructor arrays manually and depends on symbol naming and priority parsing.

## Test/Build Signals
Build requires CUDA headers/libraries and a definition for `OFFLOAD_MIN_CUDA_VERSION`. Runtime smoke signals include successful `cuInit`, compatible driver version, nonzero device count, module load/unload success, kernel symbol lookup, async copy/kernel launch completion, and `cuModuleGetGlobal` global metadata resolution. Tests should exercise data transfer, data fill with multiple pattern sizes, interop `targetsync`, cooperative launch capability checks, JIT post-processing with `ptxas`, and global constructor/destructor execution.
