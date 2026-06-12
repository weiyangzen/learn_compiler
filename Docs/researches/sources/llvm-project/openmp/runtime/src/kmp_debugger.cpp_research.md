# Research: sources/llvm-project/openmp/runtime/src/kmp_debugger.cpp

## Purpose

`kmp_debugger.cpp` provides optional debugger support when `USE_DEBUGGER` is enabled. It exposes a stable runtime-structure description block that external debuggers can inspect, tracks whether the runtime is being debugged, and implements source-location matching for debugger-requested OpenMP thread-count overrides.

## Important APIs/Data Structures

The central exported data is `__kmp_omp_debug_struct_info`, a `kmp_omp_struct_info_t` filled with runtime version information, global addresses, function-name strings, pointer size, lock-size information, barrier/task constants, and offsets/sizes for major runtime structures. The file also defines `__kmp_debugging`, static function-name strings for debugger recognition, and a `kmp_omp_nthr_info_buffer`.

Important helpers are `__kmp_convert_to_ptr`, `kmp_location_match`, and `__kmp_omp_num_threads`. Macros `offset_and_size_of`, `offset_and_size_not_available`, and `addr_and_size_of` keep the metadata table concise.

## Control Flow

Compilation is gated by `USE_DEBUGGER`. At load time, `__kmp_omp_debug_struct_info` is statically initialized with addresses and layout metadata for runtime globals and structures. `__kmp_omp_num_threads` reads the debugger-provided nthr info through the debug-struct pointer, parses the call site's `ident_t::psource` into a `kmp_str_loc_t`, scans configured items, and returns the last matching `num_threads` value. `kmp_location_match` checks filename, optional function name or wildcard, and line range.

## Dependencies

The file includes `kmp_config.h`, then under `USE_DEBUGGER` includes `kmp.h`, `kmp_lock.h`, `kmp_omp.h`, and `kmp_str.h`. It depends on the exact layouts of runtime structures such as `kmp_base_info_t`, `kmp_base_team_t`, `kmp_base_root_t`, `kmp_base_task_team_t`, `kmp_taskdata_t`, lock structures, and debugger protocol structures from `kmp_omp.h`. It also depends on version globals and string-location helpers.

## Integration Points

External debugger tooling relies on the names and layout of `__kmp_omp_debug_struct_info` and related globals; the file explicitly warns not to rename variables known to the debugger. Runtime code can call `__kmp_omp_num_threads` to honor debugger-specified thread-count settings for source locations. The metadata table bridges debugger clients to internal runtime arrays such as `__kmp_threads`, `__kmp_root`, lock tables, task teams, and per-thread task/deque state.

## Risks

The debug struct must be kept in sync with runtime data-structure changes; stale offsets or sizes will mislead debuggers. Conditional fields such as monitor and lock-table metadata vary by build flags, so debugger clients must respect version and availability markers. Pointer addresses are stored as `kmp_uint64`, with conversion helpers suppressing compiler warnings on narrower pointer targets. Location matching depends on parsed `ident_t::psource` strings and filename/function spelling.

## Test/Build Signals

Build signals include successful compilation with `LIBOMP_USE_DEBUGGER` both enabled and disabled, across dynamic-lock and platform variants. Tests should validate `KMP_OMP_VERSION` and struct size fields, representative offset/size entries, debugger buffer address publication, Windows vs non-Windows thread descriptor selection, and `__kmp_omp_num_threads` matching by file, function wildcard, and line range.
