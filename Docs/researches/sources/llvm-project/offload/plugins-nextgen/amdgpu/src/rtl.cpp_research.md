# Research: sources/llvm-project/offload/plugins-nextgen/amdgpu/src/rtl.cpp

## Purpose
`rtl.cpp` implements the next-generation OpenMP offload plugin for AMDGPU targets. It bridges libomptarget's generic plugin interface to ROCm HSA runtime concepts: agents, memory pools, executable code objects, kernel dispatch packets, queues, signals, streams, events, interop handles, device information, JIT post-processing, and GPU memory fault reporting.

## Important APIs/Data Structures
- `AMDGPUPluginTy` owns HSA initialization, agent discovery, host-device memory resources, image compatibility checks, RPC doorbell setup, and plugin factory construction through `createPlugin_amdgpu()`.
- `AMDGPUDeviceTy` specializes `GenericDeviceTy` for an HSA GPU agent, including grid values, memory allocation, async data movement, event operations, interop, virtual memory mapping, JIT linker post-processing, and device info reporting.
- `AMDGPUDeviceImageTy` wraps a target image loaded as an HSA executable and caches AMDGPU metadata, ELF ABI version, and kernel metadata.
- `AMDGPUKernelTy` resolves `.kd` kernel symbols, stores dispatch metadata such as kernarg size, group/private segment sizes, dynamic stack use, kernel object handle, and emits HSA dispatches through streams.
- `AMDGPUMemoryPoolTy`, `AMDGPUMemoryManagerTy`, `AMDGenericDeviceTy`, and `AMDHostDeviceTy` classify HSA memory pools and provide coarse-grained device memory, fine-grained host/shared memory, kernel argument buffers, and pinned staging buffers.
- `AMDGPUQueueTy`, `AMDGPUStreamTy`, `AMDGPUEventTy`, `AMDGPUStreamManagerTy`, and `AMDGPUSignalTy` implement asynchronous execution with HSA queues, barrier/dispatch packets, dependency signals, stream slots, host callbacks, and event timing.
- `AMDGPUGlobalHandlerTy` implements global symbol lookup by querying HSA executable symbols for variable address and size.
- Environment variables such as `LIBOMPTARGET_AMDGPU_NUM_HSA_QUEUES`, `LIBOMPTARGET_AMDGPU_HSA_QUEUE_SIZE`, `LIBOMPTARGET_AMDGPU_MAX_ASYNC_COPY_BYTES`, `LIBOMPTARGET_AMDGPU_NUM_INITIAL_HSA_SIGNALS`, `LIBOMPTARGET_AMDGPU_STREAM_BUSYWAIT`, `LIBOMPTARGET_AMDGPU_USE_MULTIPLE_SDMA_ENGINES`, `OMPX_APU_MAPS`, and `LIBOMPTARGET_AMDGPU_HSA_QUEUE_BUSY_TRACKING` tune runtime behavior.

## Control Flow
Plugin startup calls `hsa_init()`, registers an HSA system event handler, iterates agents, separates GPU kernel agents from CPU host agents, and initializes an aggregated `AMDHostDeviceTy`. Each `AMDGPUDeviceTy` then initializes memory pools, queries HSA attributes, derives OpenMP grid values from wavefront size, sizes queues and stream/event/signal pools, detects XNACK/APU status, and records local memory capacity.

Image loading creates an HSA code object reader from the target image buffer, creates and freezes an executable for the device agent, validates it, destroys the reader, and reads AMDGPU ELF metadata. Kernel initialization looks up `<kernel>.kd`, queries symbol metadata, sets static LDS size, computes implicit argument size, and stores optional code object metadata for launch diagnostics.

Kernel launch allocates a kernarg buffer from the host args memory manager, copies explicit launch parameters, writes COV5-style implicit arguments when present, computes total group segment size, obtains an async stream, and submits a kernel dispatch packet to the stream's HSA queue. The stream chains operations with signals: each consumed slot has an output signal, optional post-completion callbacks, and a dependency on the previous slot's signal. Synchronization waits on the last signal, runs callbacks, releases signals and staging buffers, and returns the stream to the pool when requested.

Data transfers prefer one-step async copies when host memory is already pinned. Smaller unpinned transfers use pinned staging buffers and stream callbacks to sequence host-to-host and HSA async copies. Larger transfers synchronize existing queue work, lock host memory, issue a direct HSA async copy, wait on a temporary signal, and unlock. Device-to-device copies use the same HSA async copy wrapper with source and destination agents. Fill operations use `hsa_amd_memory_fill` for compatible patterns or a repeated host-to-device staging copy otherwise.

Events either record a lightweight stream slot reference or, for profiling, enqueue a real barrier packet with a retained timing signal. Waiting on events adds stream barriers between queues when needed, and elapsed time is computed from HSA dispatch timestamps and the HSA system timestamp frequency.

## Dependencies
- ROCm HSA and AMD extension APIs from `hsa.h` and `hsa_ext_amd.h`.
- Generic plugin infrastructure from `PluginInterface.h`, `GlobalHandler.h`, `OffloadAPI.h`, `omptarget.h`, and shared debug/environment/ref-count utilities.
- AMDGPU ELF utilities and offloading metadata parsing from `Utils/ELF.h`, `UtilitiesRTL.h`, and `llvm/Frontend/Offloading/Utility.h`.
- LLVM support libraries for ELF parsing, memory buffers, temp files, process execution, errors, strings, and info trees.
- `ErrorReporting.h` is used for GPU memory faults and trap diagnostics.

## Integration Points
- Exposes `createPlugin_amdgpu()` as the C factory consumed by the offload runtime.
- Implements libomptarget device hooks for binary load/unload, allocation/free, data submit/retrieve/exchange/fill, events, async synchronization/query, global constructors/destructors, interop, and information queries.
- Uses the common `GenericGlobalHandlerTy` contract through `AMDGPUGlobalHandlerTy`.
- Uses the common JIT hook by running `lld -flavor gnu -shared -plugin-opt=mcpu=<gfx>` as AMDGPU post-processing.
- Feeds RPC support by exposing a doorbell signal layout to the generic RPC server and sizing RPC lanes from loaded-image wavefront metadata.
- Converts HSA failures to generated offload error codes through `Plugin::check`.

## Risks
- Many operations assume usable memory pools exist, especially `CoarseGrainedMemoryPools[0]`, host fine-grained pools, and kernel-argument pools; missing or unusual HSA topology can trip assertions or initialization failures.
- Queue packet publication is serialized with a mutex, but stream callbacks run on HSA handler threads and rely on fences plus stable deque storage; ordering or lifetime mistakes can become difficult async failures.
- Several error paths after partial HSA virtual-memory setup do not visibly unwind all earlier steps before returning, so allocation failures in the middle of `allocateWithVirtualAddress` require careful auditing.
- Async copy with multiple SDMA engines depends on ROCm interface version and uses a simple shared round-robin atomic.
- Large unpinned transfers intentionally become synchronous after draining stream work, which can affect latency and ordering expectations.
- The RPC doorbell decodes an internal HSA signal layout that the comments acknowledge is not a public interface.
- GPU memory faults and queue exceptions are fatal; recovery is not attempted.

## Test/Build Signals
- Build requires AMDGPU plugin configuration, HSA headers/libraries, generated offload API/error headers, and LLVM AMDGPU components when JIT is enabled.
- Compile-time compatibility is sensitive to ROCm extension macros such as `HSA_AMD_INTERFACE_VERSION_MAJOR/MINOR`.
- Runtime smoke signals include successful `hsa_init`, discovery of GPU and CPU agents, HSA executable validation, queue creation, and memory pool classification.
- Functional testing should cover kernel launch, small and large H2D/D2H/D2D transfers, pinned-memory paths, event record/wait/sync/elapsed-time paths, global symbol movement, target interop creation, and `LIBOMPTARGET_AMDGPU_*` environment tuning.
- Diagnostics are observable through OpenMP plugin info/debug output, fatal queue callback messages, and `ErrorReporter` output for traps or memory faults.
