# Research: sources/llvm-project/openmp/runtime/src/kmp_global.cpp

## Purpose

`kmp_global.cpp` centralizes storage definitions for the OpenMP runtime's global state. It owns initialization flags, runtime configuration defaults, scheduling and barrier settings, affinity state, tasking defaults, allocator/memspace handles, thread/team pools, global locks, signal handling knobs, pause-resource state, nesting configuration, and optional taskgraph experiment state.

The file is mostly definitions rather than algorithms. Other runtime modules declare these globals elsewhere and mutate/read them during initialization, environment parsing, scheduling, tasking, affinity setup, and API calls.

## Important APIs and Data Structures

Important global groups include:

- Initialization flags: `__kmp_init_serial`, `__kmp_init_gtid`, `__kmp_init_common`, `__kmp_need_register_serial`, `__kmp_init_middle`, `__kmp_init_parallel`, hidden-helper initialization flags, monitor initialization, and user-lock initialization.
- Counters and identity: `__kmp_init_counter`, `__kmp_root_counter`, `__kmp_team_counter`, `__kmp_task_counter`, `__kmp_gtid_threadprivate_key`, optional thread-local `__kmp_gtid`, and `__kmp_gtid_mode`.
- Runtime configuration: stack size/padding/offset, malloc pool increment, warning level, processor counts, max thread counts, dispatch buffer count, active-level defaults, hot-team settings, library/schedule defaults, blocktime, yield/pause defaults, cancellation, teams limits, default device, task priority, taskloop minimums, target-offload kind, and pause status.
- Barrier configuration: default gather/release branch factors and patterns, per-barrier arrays, and string names for environment parsing and diagnostics.
- Affinity configuration under `KMP_AFFINITY_SUPPORTED`: dispatch object, hwloc state, Windows processor-group function pointers, mask size, topology method, regular and hidden-helper affinity settings, CPU info file, place count, display-affinity flag, and affinity format.
- Allocator and memspace handles: `omp_default_mem_alloc`, `omp_thread_mem_alloc`, target host/shared/device handles, `__kmp_def_allocator`, default/large/high-bandwidth memspaces, and max sentinel handles.
- Global runtime containers: `__kmp_threads`, `__kmp_root`, `__kmp_thread_pool`, `__kmp_team_pool`, `__kmp_thread_pool_active_nth`, and `__kmp_global`.
- Synchronization locks: `__kmp_initz_lock`, `__kmp_forkjoin_lock`, `__kmp_exit_lock`, optional `__kmp_monitor_lock`, `__kmp_tp_cached_lock`, and `__kmp_global_lock`.
- Debug/statistics state guarded by `KMP_STATS_ENABLED`, `KMP_DEBUG`, `DEBUG_SUSPEND`, and related macros.

## Control Flow

There is almost no executable control flow. The file initializes globals at load time with compile-time constants and feature-dependent defaults. Conditional compilation selects platform-specific defaults, such as the initial `__kmp_gtid_mode`, the Darwin AArch64 yield default, optional monitor state, optional affinity state, and optional taskgraph state.

The only local functions are `get_suspend_count_` and `set_suspend_count_` under `DEBUG_SUSPEND`, which expose and reset/update `__kmp_suspend_count`.

## Dependencies

This file includes:

- `kmp.h` for most runtime types, macros, constants, and lock initializers.
- `kmp_affinity.h` for affinity configuration types.
- `kmp_dispatch_hier.h` when hierarchical scheduling is enabled.
- `kmp_stats.h` when statistics collection is enabled.

It is compiled under many feature macros: architecture, OS, monitor, affinity, hwloc, grouped Windows affinity, dynamic/adaptive locks, taskgraph, ITT, stats, debug, and signal-handling options.

## Integration Points

This file is the storage owner for globals consumed by the rest of the runtime. For example, `kmp_ftn_entry.h` reads `__kmp_stksize`, `__kmp_dflt_blocktime`, `__kmp_blocktime_units`, `__kmp_threads`, `__kmp_affinity_format`, `__kmp_omp_cancellation`, `__kmp_default_device`, and task/team limits. `kmp_gsupport.cpp` reads `__kmp_threads`, uses team taskgroup reduction slots, and interacts with global locks and runtime initialization state indirectly.

Environment parsing and initialization code elsewhere are expected to mutate many of these defaults before or during runtime startup. Worker creation, dispatch, affinity, tasking, allocator, and teardown code all rely on these symbols being uniquely defined here.

## Risks

- Global initialization order and false sharing are acknowledged concerns; comments note that padding globals individually is not a fully reliable layout strategy.
- Many values are read frequently and mutated rarely. Missing synchronization or incorrect volatile/atomic usage in consumers can create data races.
- Feature-guarded globals must match declarations and uses under the same macro conditions. Macro drift can cause link failures or undefined references only on specific platforms.
- Allocator and memspace handle constants are ABI-like values; changing them can break API compatibility.
- Defaults such as blocktime, max active levels, tasking mode, and affinity settings affect observable runtime behavior before environment overrides are applied.

## Test/Build Signals

- Link failures for `__kmp_*` globals usually point to macro-guard mismatches between this file and users.
- Runtime initialization tests should exercise serial, middle, parallel, monitor, hidden-helper, and teardown paths that depend on these flags and locks.
- Environment variable tests should confirm defaults from this file are overridden correctly.
- ABI tests should confirm exported allocator/memspace handles retain expected numeric identities.
- Threading stress tests are important for globals used in thread/team pools, task counters, taskgroup reduction state, and global locks.
