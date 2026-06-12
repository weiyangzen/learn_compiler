# Research: sources/llvm-project/openmp/libompd/src/omp-icv.cpp

## Purpose
This source implements OMPD Internal Control Variable (ICV) enumeration, numeric/string ICV reads, and OMPT tool-data retrieval for LLVM's host OpenMP runtime. It translates OMPD API requests into target-memory walks through libomp runtime data structures.

## Important APIs/Data Structures
- `FOREACH_OMPD_ICV` defines the supported ICV set, debugger-facing names, required scope, and display metadata.
- `enum ompd_icv`, `ompd_icv_string_values`, and `ompd_icv_scope_values` are generated from that macro list.
- `__ompd_init_icvs` installs the callback table.
- `ompd_enumerate_icvs` returns the next ICV id, allocated name, scope, and continuation flag.
- Numeric readers cover dynamic adjustment, stack size, cancellation, max task priority, debug, display affinity, default device, tool mode, nesting level, active level, thread limit, max active levels, proc bind, processor count, thread number, final/implicit task flags, and team size.
- String readers cover run schedule, nthreads list, proc-bind list, affinity format, tool libraries, and tool verbose-init.
- `ompd_get_icv_from_scope` and `ompd_get_icv_string_from_scope` dispatch public OMPD requests by scope and ICV id.
- `ompd_get_tool_data` dispatches to task, parallel, or thread OMPT data readers and returns `ompt_data_t.value` plus `ompt_data_t.ptr`.

## Control Flow
The file validates handle presence, scope compatibility, and host device kind before reading target data. It uses `TValue` chains to cast target addresses/symbols to runtime structs such as `kmp_base_info_t`, `kmp_taskdata_t`, `kmp_internal_control_t`, `kmp_base_team_t`, `ompt_task_info_t`, and `ompt_team_info_t`. List-valued ICVs first read current nesting metadata and return `ompd_rc_incomplete` for numeric APIs when remaining list elements cannot be represented as one integer; the string variants allocate and append comma-separated values. Unsupported or mismatched numeric/string forms return `ompd_rc_incompatible` or `ompd_rc_unsupported`.

## Dependencies
The implementation depends on `omp-debug.h`, `ompd-private.h`, generated `omp.h`, `TargetValue.h`, and libomp internals from `kmp.h`. It deliberately includes `kmp.h` with `OMPD_SKIP_HWLOC` to avoid hwloc declarations in this debugger library context. It uses callback allocation/free operations and target debug metadata understood by `TValue`.

## Integration Points
This is the backing implementation for API tests such as `test_ompd_enumerate_icvs.c`, `test_ompd_get_icv_from_scope.c`, `test_ompd_get_icv_string_from_scope.c`, `test_ompd_get_display_control_vars.c`, and `test_ompd_get_tool_data.c`. It is tightly integrated with libomp runtime symbols (`__kmp_*`, `ompd_state`) and with OMPT callback-populated `ompt_data_t` fields used by the libompd test plugin.

## Risks
The largest risk is runtime-layout drift: field names and types in `kmp.h` must match the target process, debug info, and `TValue` expectations. Several helper functions assume non-null output pointers after limited validation. Fixed-size allocations for formatted schedules and list elements rely on bounded integer formatting. String-returning functions allocate through callbacks; callers must release memory appropriately. Host-only handling returns unsupported for other device kinds.

## Test/Build Signals
The file is compiled only when libompd support is enabled, which depends on OMPT and Linux support in the runtime CMake. Direct behavioral signals are OMPD ICV API tests and openmp examples that set `OMP_SCHEDULE`, nested team sizes, active levels, and tool data, then validate GDB/plugin output with FileCheck.
