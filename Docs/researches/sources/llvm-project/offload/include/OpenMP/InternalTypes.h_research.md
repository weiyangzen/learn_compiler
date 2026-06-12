# Research: sources/llvm-project/offload/include/OpenMP/InternalTypes.h

## Purpose
This header declares private OpenMP runtime types and libomp entry points used by libomptarget, especially for dependencies, tasking, and asynchronous target operations.

## Important APIs and Data Structures
Key structures include `kmp_depend_info_t`, `kmp_tasking_flags_t`, `kmp_task_t`, `TargetMemcpyArgsTy`, and `TargetMemsetArgsTy`. It declares libomp functions such as `__kmpc_global_thread_num`, `__kmpc_omp_has_task_team`, `__kmpc_omp_get_target_async_handle_ptr`, `__kmpc_get_target_offload`, task allocation, task-with-deps, and wait-deps APIs.

## Control Flow
The header itself defines no algorithms, but its constructors distinguish one-dimensional and rectangular target memcpy argument bundles. Runtime code uses the declared libomp calls to create dependency-aware target tasks and to store async handles in task data.

## Dependencies
It uses C-compatible definitions inside `extern "C"` and depends on `ident_t` from included runtime headers in consumers. It relies on ABI compatibility with libomp's internal task and dependency layouts.

## Integration Points
`omptarget.h` uses these declarations for `TaskAsyncInfoWrapperTy`; nowait target APIs use dependency packs and async handles; target memcpy/memset helpers use the argument carrier structs.

## Risks
The bitfield layouts and function signatures must remain ABI-compatible with libomp. Comments indicate exact size expectations for task flags; drift can break tasking behavior across runtime boundaries.

## Test and Build Signals
Nowait target tests, dependency tests, asynchronous memcpy/memset tests, and task-based offload tests validate this integration.
