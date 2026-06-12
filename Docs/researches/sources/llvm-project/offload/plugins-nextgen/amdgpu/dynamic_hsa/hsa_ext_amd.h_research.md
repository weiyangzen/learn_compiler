# Research: sources/llvm-project/offload/plugins-nextgen/amdgpu/dynamic_hsa/hsa_ext_amd.h

## Purpose
This header declares the AMD-specific HSA extension subset used by the AMDGPU plugin in dynamic HSA mode. Like `hsa.h`, it is a local partial ABI mirror, but for ROCm AMD extension APIs: memory pools, agent properties, memory locking, async copies, events, pointer information, profiling, and virtual memory management.

The file lets the plugin compile AMD extension calls without directly depending on ROCm extension headers at build time.

## Important APIs and Data Structures
Version and utility:

- `HSA_AMD_INTERFACE_VERSION_MAJOR` and `HSA_AMD_INTERFACE_VERSION_MINOR`, defaulted to 1.0.
- `hsa_flag_isset64()`, a small helper that tests a bit in a byte array.

Memory pool and agent extension types:

- `hsa_amd_memory_pool_t`.
- Pool flags `HSA_AMD_MEMORY_POOL_GLOBAL_FLAG_KERNARG_INIT`, `FINE_GRAINED`, and `COARSE_GRAINED`.
- Segment and info enums: `hsa_amd_segment_t`, `hsa_amd_memory_pool_info_t`, `hsa_amd_agent_memory_pool_info_t`, and `hsa_amd_memory_pool_access_t`.
- Agent info enum values for chip ID, cacheline size, compute units, clock rates, product name, wave/SIMD properties, cooperative queues, UUID, timestamp frequency, and memory properties.
- `HSA_AMD_MEMORY_PROPERTY_AGENT_IS_APU`.

Memory operations:

- `hsa_amd_memory_pool_get_info()`.
- `hsa_amd_agent_iterate_memory_pools()`.
- `hsa_amd_memory_pool_allocate()` and `hsa_amd_memory_pool_free()`.
- `hsa_amd_memory_async_copy()`.
- `hsa_amd_agent_memory_pool_get_info()`.
- `hsa_amd_agents_allow_access()`.
- `hsa_amd_memory_lock()` and `hsa_amd_memory_unlock()`.
- `hsa_amd_memory_fill()`.

Events and pointer info:

- GPU memory fault event types and structs: `hsa_amd_event_t`, `hsa_amd_gpu_memory_fault_info_t`, and fault reason enum bits.
- `hsa_amd_register_system_event_handler()`.
- `hsa_amd_pointer_info_t`, `hsa_amd_pointer_type_t`, and `hsa_amd_pointer_info()`.

Profiling:

- `hsa_amd_profiling_dispatch_time_t`.
- `hsa_amd_profiling_get_dispatch_time()` and `hsa_amd_profiling_set_profiler_enabled()`.

Virtual memory:

- `hsa_amd_vmem_alloc_handle_t`, `hsa_amd_memory_access_desc_t`, and `hsa_amd_memory_type_t`.
- `hsa_amd_vmem_address_reserve()`, `address_free()`, `handle_create()`, `handle_release()`, `map()`, `unmap()`, and `set_access()`.

## Control Flow
The header declares types and functions only. Control flow is limited to the inline `hsa_flag_isset64()` helper, which computes a byte index and bit index and returns whether the requested bit is set.

All declared functions are implemented either by the real HSA runtime in direct-link mode or by dynamic wrappers generated in `hsa.cpp` for dynamic mode.

## Dependencies
The header includes local `hsa.h` for base HSA types such as `hsa_status_t`, `hsa_agent_t`, `hsa_signal_t`, `hsa_queue_t`, and access permission enums.

It depends on the AMDGPU plugin and `hsa.cpp` wrapper list staying synchronized with these declarations. Every extension function declared here and used by plugin code must be resolvable from the real HSA runtime in dynamic mode.

## Integration Points
The AMDGPU plugin uses these declarations to discover and select memory pools, allocate device and kernarg memory, perform async memory copies, lock host memory, enable agent access, register event handlers, query pointer ownership, collect profiling timestamps, and manage virtual memory used by record/replay or advanced allocation paths.

`hsa.cpp` includes this header and wraps the extension functions with `DLWRAP`, making these APIs available to plugin code without direct HSA linkage.

The event callback typedef integrates plugin error handling with AMD GPU memory fault reporting.

The profiling and virtual memory APIs integrate with optional plugin capabilities beyond basic kernel dispatch.

## Risks
This header mirrors extension ABI values manually. Incorrect enum values for agent or memory-pool queries can silently request the wrong property from the runtime.

The local version defaults to AMD interface 1.0 because the build does not know the linked runtime version. Newer runtime features may be present but are not represented unless manually added.

Pointer and memory structs use raw `void *`, `size_t`, and handle fields. Prototype mismatches with ROCm headers would be dangerous in dynamic mode because symbols can resolve while call ABI is wrong.

The virtual memory APIs are all-or-nothing in the dynamic shim's symbol resolution. If the real HSA runtime lacks one virtual memory symbol listed in `hsa.cpp`, `hsa_init()` fails even if the current workload would not use virtual memory.

## Test and Build Signals
Build signals include successful compilation of dynamic AMDGPU plugin code that includes AMD extension declarations without ROCm extension headers.

Runtime tests should validate:

- Memory-pool enumeration and property queries.
- Device/kernarg allocation and free.
- Async host/device and device/device copies with completion signals.
- Host memory lock/unlock and agent access permission setup.
- Memory fill and pointer-info queries.
- GPU memory fault callback registration.
- Dispatch profiling enablement and timestamp retrieval.
- Virtual memory reserve/map/access/unmap/free flows when supported by the runtime.

The strongest integration signal is successful AMDGPU offload execution through the dynamic HSA build, because allocation, copy, queue, and code-object paths must all cooperate.
