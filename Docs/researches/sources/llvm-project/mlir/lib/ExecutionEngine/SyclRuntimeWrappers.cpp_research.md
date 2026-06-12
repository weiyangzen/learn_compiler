# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SyclRuntimeWrappers.cpp

## Purpose
This file implements C-linkage MLIR GPU runtime wrappers on top of SYCL with a Level Zero backend. It exposes the generic `mgpu*` ABI while using SYCL queues, USM allocation, and Level Zero module/kernel interop.

## Important APIs/data structures
The exported APIs include `mgpuStreamCreate`, `mgpuStreamDestroy`, `mgpuMemAlloc`, `mgpuMemFree`, `mgpuModuleLoad`, `mgpuModuleGetFunction`, `mgpuLaunchKernel`, `mgpuStreamSynchronize`, `mgpuModuleUnload`, and `mgpuMemcpy`. Internal helpers include `getDefaultDevice`, `getDefaultContext`, `allocDeviceMemory`, `loadModule`, `getKernel`, and `launchKernel`. The code uses `sycl::queue`, `sycl::kernel`, `sycl::nd_range<3>`, `ze_module_handle_t`, and Level Zero native backend conversions.

## Control Flow
Device selection scans SYCL platforms for a name containing `Level-Zero` and selects the first device. Module loading creates a Level Zero module from SPIR-V IL using native SYCL device/context handles. Kernel lookup creates a Level Zero kernel and wraps it as a SYCL kernel bundle/kernel. Launch builds global and local 3D ranges from grid and block dimensions, sets each kernel argument from the packed pointer array, and submits `parallel_for` to the queue.

## Dependencies
The file depends on `<sycl/sycl.hpp>`, `sycl/ext/oneapi/backend/level_zero.hpp`, and `level_zero/ze_api.h`. It uses Level Zero calls for module and kernel creation/destruction while relying on SYCL for queues, memory, and dispatch.

## Integration Points
MLIR GPU lowering can link this runtime when targeting SPIR-V execution through a SYCL Level Zero stack. The ABI mirrors the Level Zero/HIP wrappers closely enough for common GPU-to-LLVM runtime call lowering. `mgpuMemcpy` is synchronous because it waits after queue memcpy.

## Risks
The runtime only supports Level Zero SYCL platforms and selects the first matching device. `mgpuMemAlloc` ignores its `isShared` parameter and always requests shared allocation through `allocDeviceMemory(..., true)`. Kernel argument setup assumes every packed parameter is a pointer-sized kernel argument. `sharedMemBytes` is accepted but unused. Exceptions are caught and terminate the process with an error.

## Test/build signals
Build success requires a SYCL compiler/runtime with oneAPI Level Zero backend interop and Level Zero headers. Runtime tests should load SPIR-V, allocate/copy USM memory, launch kernels with 3D grid/block shapes, synchronize queues, and unload modules. Device-discovery tests should cover the failure mode when no Level Zero SYCL platform is present.
