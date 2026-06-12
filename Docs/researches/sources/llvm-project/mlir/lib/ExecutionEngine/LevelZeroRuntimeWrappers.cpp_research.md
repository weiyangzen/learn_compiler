# Research: sources/llvm-project/mlir/lib/ExecutionEngine/LevelZeroRuntimeWrappers.cpp

## Purpose
This file implements the C-linkage GPU runtime ABI used by MLIR-generated code when targeting Intel Level Zero. It translates generic `mgpu*` entry points for modules, kernels, streams, events, memory allocation, copies, memset, and device selection into Level Zero driver calls.

## Important APIs/data structures
The public ABI is the `extern "C"` family: `mgpuStreamCreate`, `mgpuStreamSynchronize`, `mgpuEventCreate`, `mgpuMemAlloc`, `mgpuMemcpy`, `mgpuMemset32`, `mgpuModuleLoad`, `mgpuModuleLoadJIT`, `mgpuModuleGetFunction`, `mgpuLaunchKernel`, `mgpuModuleUnload`, and `mgpuSetDefaultDevice`. `L0RTContextWrapper` owns the driver, device, shared context, and immediate command lists for copy and compute. `DynamicEventPool` amortizes Level Zero event-pool allocation and tracks available/taken events. `StreamWrapper` serializes asynchronous operations through implicit events.

## Control Flow
Runtime state is lazily initialized through `getRtContext()` and `getDynamicEventPool()`, both thread-local. Stream operations enqueue copy, fill, or kernel commands with a newly acquired event and wait on the previous implicit event when needed. Explicit synchronization waits on either the latest implicit event or a caller-supplied event, then returns implicit events to the pool. Module loading wraps `zeModuleCreate`, reports build logs on failure, and kernel launch sets arguments, group size, dispatch counts, and appends the launch to the compute command list.

## Dependencies
The file depends directly on `level_zero/ze_api.h` plus the C++ standard library for RAII wrappers, containers, errors, and diagnostics. It does not include MLIR headers, which keeps the ABI side isolated from compiler internals. It assumes the Level Zero GPU driver API is available at build and run time.

## Integration Points
The symbol names match the GPU-to-LLVM runtime call convention used by MLIR execution-engine tests and JIT runners. `mgpuModuleLoadJIT` accepts SPIR-V IL payloads emitted by MLIR embedding paths, while `mgpuLaunchKernel` consumes the generic packed kernel argument array. `mgpuSetDefaultDevice` lets callers switch the thread-local runtime context, provided outstanding streams and events have already been drained.

## Risks
`L0RTContextWrapper(const uint32_t driverIdx, const int32_t devIdx)` initializes `device(getDevice(devIdx))`, so the driver index is not forwarded to `getDevice` as named, which can matter for multi-driver systems. `getContext` caches one thread-local context regardless of driver argument, so cross-driver switching can reuse a stale context. Most failures abort the process, which is acceptable for runner utilities but harsh for embedded use. Event-pool correctness depends on callers destroying explicit events and synchronizing streams before device switches.

## Test/build signals
Build success requires Level Zero headers and libraries. Useful runtime signals are successful MLIR GPU runner tests that load SPIR-V/native blobs, allocate/copy device memory, launch kernels, and verify event ordering. Negative coverage should include invalid module build logs, multi-operation stream sequencing, explicit event wait/destroy, shared-memory kernel argument handling, and default-device switching.
