# Research: sources/llvm-project/openmp/runtime/src/kmp_omp.h

## Purpose

`kmp_omp.h` defines debugger-facing OpenMP runtime structure metadata when `USE_DEBUGGER` is enabled. Its main product is `kmp_omp_struct_info_t`, a versioned descriptor that records addresses, sizes, and field offsets for key runtime globals and structures so an external debugger/interface library can inspect OpenMP runtime state without compiling directly against private runtime layouts.

The file is explicitly maintained in the OpenMP runtime and copied to an interface library, so it acts as a compatibility contract rather than normal internal implementation code.

## Important APIs and Data Structures

- `KMP_OMP_VERSION` is the version marker for the structure layout contract; it must change when the described runtime structures or traversal algorithms change after release.
- `offset_and_size_t` stores a field offset and size as `kmp_int32` values.
- `addr_and_size_t` stores an address, size, and padding, using `kmp_uint64` for the address field so debugger consumers can represent target addresses.
- `kmp_omp_nthr_item_t` describes an observed `num_threads` directive or region with source file/function pointers, source line range, flags, and requested thread count.
- `kmp_omp_nthr_info_t` describes an array of `kmp_omp_nthr_item_t` entries.
- `kmp_omp_struct_info_t` is the top-level metadata block. It includes version/sanity fields, OpenMP runtime version string descriptors, global pointers, address width, lock/indexing flags, barrier and deque metadata, and offset/size descriptors for thread, descriptor, team, root, ident, lock, lock table, task team, taskdata, task dependency, and thread deque structures.

## Control Flow

The file has no executable control flow. All declarations are compiled only inside `#if USE_DEBUGGER`. Within `kmp_omp_struct_info_t`, some fields are conditionally present based on runtime configuration, including monitor metadata under `KMP_USE_MONITOR` and lock table metadata when dynamic locks are disabled.

Consumers use the structure by comparing `lib_version` and `sizeof_this_structure`, then reading the address and offset descriptors to traverse runtime memory. The `last_field` marker indicates the end of the stable-version field set.

## Dependencies

The header assumes integer typedefs such as `kmp_int32`, `kmp_uint64`, and configuration macros such as `USE_DEBUGGER`, `KMP_USE_MONITOR`, and `KMP_USE_DYNAMIC_LOCK` have already been defined by surrounding runtime includes. It does not include other headers itself in the shown file, because it is intended to be consumed in a controlled include context by the runtime and debugger interface code.

The names documented by comments, such as `__kmp_threads`, `__kmp_root`, `__kmp_threads_capacity`, `__kmp_monitor`, and `__kmp_lock_table`, are defined elsewhere in the OpenMP runtime.

## Integration Points

This header integrates the OpenMP runtime with debugger tooling, notably the interface library mentioned in the file comments. It exposes enough metadata for tools to inspect threads, teams, roots, identifiers, locks, barriers, tasks, task dependencies, taskwait/taskgroup state, and per-thread task deques.

It also integrates with runtime evolution policy: when private runtime structures change, this descriptor must be updated in the runtime and copied to the interface library, with `KMP_OMP_VERSION` changed when compatibility requires it.

## Risks

The main risk is metadata drift. If a runtime field moves, changes size, is removed, or gains different semantics without updating this descriptor, debugger traversal can report incorrect state or read invalid memory. Conditional fields also create compatibility risk if `KMP_USE_MONITOR` or `KMP_USE_DYNAMIC_LOCK` differs between producer and consumer assumptions.

Versioning mistakes are especially costly because comments describe `sizeof_this_structure` as both a sanity check and a backward-compatibility mechanism. Incorrect version or size handling can make the debugger treat incompatible layouts as compatible.

Address-size handling must remain target-aware. The structure uses 64-bit address fields and has an `address_width` member, so debugger consumers need to handle 32-bit and 64-bit targets carefully.

## Test/Build Signals

Build signals include compiling the runtime and debugger/interface-library paths with `USE_DEBUGGER` enabled and disabled, with both dynamic-lock and non-dynamic-lock configurations, and with monitor support toggled.

Functional test signals should validate that generated/populated `kmp_omp_struct_info_t` values match actual `sizeof` and `offsetof` results for runtime structures. Debugger integration tests should inspect live OpenMP programs with parallel regions, teams, locks, barriers, tasks, taskwaits, taskgroups, dependencies, and task deques, confirming that the interface library can traverse state using only the reported offsets and addresses.
