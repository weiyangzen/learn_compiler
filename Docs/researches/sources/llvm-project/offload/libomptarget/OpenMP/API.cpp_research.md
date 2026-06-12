# Research: sources/llvm-project/offload/libomptarget/OpenMP/API.cpp

## Purpose
This file implements OpenMP target runtime API functions exposed to host code, including device enumeration, target allocation/free/locking wrappers, pointer presence/accessibility queries, memory copy/fill APIs, asynchronous helper-task variants, pointer association/disassociation, mapped-pointer lookup, and target-sync integration for implicit interop objects.

## Important APIs/Data Structures
- Device APIs: `omp_get_num_devices`, `omp_get_device_num`, `omp_get_initial_device`, `omp_get_device_from_uid`, `omp_get_uid_from_device`, and `omp_get_gprivate_limit`.
- Allocation APIs: `omp_target_alloc`, `omp_target_free`, `llvm_omp_target_alloc_*`, `llvm_omp_target_free_*`, `llvm_omp_target_lock_mem`, and `llvm_omp_target_unlock_mem`.
- Query APIs: `omp_target_is_present`, `omp_target_is_accessible`, and `omp_get_mapped_ptr`.
- Transfer APIs: `omp_target_memcpy`, `omp_target_memcpy_async`, `omp_target_memcpy_rect`, `omp_target_memcpy_rect_async`, `omp_target_memset`, and `omp_target_memset_async`.
- Association APIs: `omp_target_associate_ptr` and `omp_target_disassociate_ptr`.
- Helper-task machinery: `TargetMemcpyArgsTy`, `TargetMemsetArgsTy`, `libomp_helper_task_creation`, and task callbacks for async copy/fill.
- `__tgt_target_sync` bridges libomp sync points to implicit interop synchronization.

## Control Flow
Device queries read the global `PM` plugin manager and treat the initial device as `omp_get_num_devices()`. Allocation/free/lock functions delegate to target helper functions declared here and implemented elsewhere. Presence and mapped-pointer queries use each `DeviceTy` mapping table.

`omp_target_memcpy` validates arguments, applies offsets, then dispatches host-host with `memcpy`, host-device with `submitData`, device-host with `retrieveData`, and device-device with `dataExchange` when possible or host staging as a fallback. Rectangular copies recurse dimension by dimension until they reduce to linear copies. Async copy/fill creates hidden helper tasks in libomp, attaches arguments to `Task->shareds`, converts dependency objects, and executes the blocking API from the helper task.

Pointer association APIs reject host-device associations on the initial device, create OMPT callback scopes, and call `MappingInfoTy::associatePtr` or `disassociatePtr`. `__tgt_target_sync` checks `RTLAlive`, tracks ongoing syncs, and calls `syncImplicitInterops`.

## Dependencies
The file depends on `PluginManager.h`, `device.h`, `omptarget.h`, `rtl.h`, OpenMP internal/interop/mapping/OMPT headers, libomp task APIs, shared profiling, LLVM `SmallVector`, and C memory routines. It relies on global `PM`, `RTLAlive`, and `RTLOngoingSyncs`.

## Integration Points
This is the public OpenMP host API layer over `DeviceTy`, mapping tables, plugin data-transfer methods, OMPT callbacks, and libomp helper task scheduling. It also coordinates with `InteropAPI.cpp` through `syncImplicitInterops`.

## Risks
`omp_target_memcpy` allocates a staging buffer for fallback device-device transfers but does not explicitly check `malloc` failure in the shown path before retrieval. `omp_target_memset` on devices uses a slow host shadow allocation/copy path and silently does nothing if the shadow allocation fails because the API has no failure return. Async APIs rely on hidden helper task creation; if task allocation fails, arguments are deleted for copy but memset async ignores the helper result. Device numbering treats the initial device as the current number of target devices, so invalid-device handling must stay consistent with `PluginManager`.

## Test/Build Signals
Tests should cover zero-length and null transfer behavior, host-host copies, H2D/D2H/D2D direct and fallback paths, rectangular recursion, async dependency conversion, device memset slow path, pointer association rejection on host, mapped-pointer lookup, UID lookups, and `__tgt_target_sync` behavior during teardown. Build coverage requires libomp task symbols and OMPT conditionals to match headers.
