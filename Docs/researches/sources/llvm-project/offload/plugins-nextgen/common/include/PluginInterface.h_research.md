# Research: sources/llvm-project/offload/plugins-nextgen/common/include/PluginInterface.h

## Purpose
This header defines the target-independent OpenMP offload plugin interface used by next-generation device plugins. It provides the common abstractions for plugins, devices, kernels, device images, async queues, pinned-memory tracking, device-resource pools, RPC integration, record/replay integration, information reporting, and C ABI entry points exposed back to libomptarget.

## Important APIs/data structures
- `Plugin::success`, `Plugin::error`, and `Plugin::check` centralize common error construction and plugin-specific error checking.
- `AsyncInfoWrapperTy` wraps `__tgt_async_info`, creates a local async info for synchronous calls, exposes queue accessors, synchronizes, and tracks device allocations to free after synchronization.
- `InfoTreeNode` stores hierarchical device information with ordered children and optional `DeviceInfo` keys for liboffload queries.
- `DeviceImageTy` owns the memory buffer for a loaded image and ties it to a `GenericDeviceTy`.
- `GenericKernelTy` defines kernel initialization, launch preparation, launch implementation hooks, execution-mode helpers, dynamic block memory fallback handling, and kernel launch environment allocation.
- `PinnedAllocationMapTy` tracks host pinned allocations, overlap rules, external locks, reference counts, and host-to-device-accessible pointer translation.
- `GenericDeviceTy` is the main target-independent device base class. It requires plugin implementations for context, memory, transfers, events, image loading, kernel construction, and info queries.
- `GenericPluginTy` is the plugin base class. It manages initialization, devices, global handler, JIT engine, RPC server, compatibility checks, and the public libomptarget-facing methods.
- `GenericDeviceResourceRef` and `GenericDeviceResourceManagerTy` implement a reusable pool for device resources such as streams or events.
- `VMemTrackerTy` records virtual-address reservations and handles, supporting plugins that implement VA management.

## Control flow
Plugin initialization starts in `GenericPluginTy::init`, which calls plugin-specific `initImpl`, records the number of devices, creates the global handler, and constructs the shared RPC server. Device initialization uses `initDevice`, which creates a concrete `GenericDeviceTy` and calls its `init`; device initialization then reads environment variables, configures stack/heap settings, optional memory manager state, grid limits, OMPT callbacks, and plugin resources.

Binary loading flows through `GenericDeviceTy::loadBinary`: bitcode images go through the shared `JITEngine`, other images are copied to a `MemoryBuffer`, then the concrete `loadBinaryImpl` loads it. The device may set up an RPC server for images containing RPC symbols, sends OMPT load callbacks, and calls device global constructors.

Kernel launches enter through `GenericPluginTy::launch_kernel`, then `GenericDeviceTy::launchKernel`, then `GenericKernelTy::launch`. The generic layer computes effective block/thread counts, handles dynamic shared-memory fallback, prepares ABI-specific argument arrays, optionally synchronizes for record/replay, records prologue/epilogue snapshots, and delegates actual launch to `launchImpl`.

Data operations enter through C-style plugin methods and forward to `GenericDeviceTy` methods. Those wrap concrete implementations in `AsyncInfoWrapperTy` so synchronous calls finalize by synchronizing a local queue, while async calls preserve user queues.

## Dependencies
The header depends on offload shared types (`Shared/APITypes.h`, `omptarget.h`), global handling, JIT, memory manager, offload errors, RPC, record/replay, and LLVM support utilities such as `Error`, `SmallVector`, `Triple`, hashing, allocators, and OpenMP grid constants. Optional OMPT support adds `omp-tools.h` and callback state.

## Integration points
Concrete CUDA, AMDGPU, CPU, or other plugins derive from `GenericPluginTy`, `GenericDeviceTy`, and `GenericKernelTy` to provide target-specific runtime behavior. `GenericGlobalHandlerTy` supplies symbol/global movement, `JITEngine` compiles bitcode images, `RPCServerTy` provides GPU-to-host services, and `RecordReplayTy` intercepts allocations and kernel launches when enabled. The public methods in `GenericPluginTy` are the bridge used by libomptarget's plugin ABI.

## Risks
The header establishes many ownership contracts that concrete plugins must obey: async queues must be returned or released correctly, associated allocations must survive until finalization, loaded images must remain valid for kernels, and resource pools must be deinitialized before destruction. Partial failures during device/image/RPC setup can leave plugin-specific state to clean up. Pinned-allocation overlap rules are strict and can reject partial overlaps. The raw pointer API and `reinterpret_cast` use around kernels, images, queues, and CUDA-style launch parameters require ABI consistency across libomptarget and plugin code.

## Test/build signals
Good build signals include successful compilation of all nextgen plugins deriving from this interface, because this header is template-heavy and virtual-interface-heavy. Runtime signals include OpenMP target allocation/copy/launch tests, async queue tests, event tests, pinned-memory tests, device-info queries, JIT bitcode loading, record/replay initialization, and RPC-using device images. Environment-variable tests should cover stack/heap settings, memory-manager thresholding, mapped host buffer locking, and launch grid limits.
