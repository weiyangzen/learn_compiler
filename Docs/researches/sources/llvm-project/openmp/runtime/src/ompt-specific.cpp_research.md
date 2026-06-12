# Research: sources/llvm-project/openmp/runtime/src/ompt-specific.cpp

## Purpose
This file implements libomp's internal OMPT helper functions for thread, task, team, state, lightweight task team, unique ID, and barrier-kind queries. It is the runtime-facing support layer beneath the public OMPT interface in `ompt-general.cpp`.

## Important APIs/data structures
Important functions include `__ompt_force_initialization()`, `__ompt_get_teaminfo()`, `__ompt_get_task_info_object()`, `__ompt_get_scheduling_taskinfo()`, `__ompt_get_thread_data_internal()`, `__ompt_thread_assign_wait_id()`, `__ompt_get_state_internal()`, `__ompt_get_parallel_info_internal()`, lightweight task team init/link/unlink routines, `__ompt_get_task_data()`, `__ompt_get_target_task_data()`, `__ompt_get_task_info_internal()`, `__ompt_get_task_memory_internal()`, `__ompt_team_assign_id()`, `__ompt_get_unique_id_internal()`, and `__ompt_get_barrier_kind()`.

## Control flow
Hierarchy walkers traverse heavyweight teams, lightweight serialized teams, task parents, and scheduling parents according to the requested ancestor depth. Lightweight task team link/unlink swaps current team/task OMPT data with saved lightweight-team data and optionally fires OMPD breakpoints. Task inquiry validates the current thread, ancestor level, current task, and team before filling requested outputs. Unique ID generation uses a process-global counter plus thread-local high bits.

## Dependencies
The file includes `kmp.h` and `ompt-specific.h`, and `<dlfcn.h>` on Unix. It depends on runtime thread/task/team fields, allocation helpers, atomic increment macros, OMPT state/frame macros, OMPD support state, and barrier metadata from `kmp.h`.

## Integration points
`ompt-general.cpp` calls these helpers for public inquiry APIs and initialization. Runtime task/team/barrier code uses the declarations in `ompt-specific.h` to maintain OMPT metadata and states. OMPD hooks are triggered here when debugger breakpoint support is active.

## Risks
The task/team hierarchy traversal must stay consistent across `__ompt_get_teaminfo`, `__ompt_get_task_info_object`, and task info APIs; inconsistency can report wrong ancestors to tools. Lightweight task team link/unlink swaps state in place, so leaks or missed unlinking can corrupt nested serialized parallel metadata. `__ompt_get_target_task_data()` indexes `__kmp_threads[__kmp_get_gtid()]` directly and assumes a valid runtime thread.

## Test/build signals
OMPT tests should cover nested parallel regions, serialized teams, explicit and implicit tasks, scheduling parents, task memory queries, target task data, and barrier kind classification. OMPD-enabled builds should verify breakpoint calls around lightweight task teams. Stress tests should validate unique ID monotonicity and per-thread partitioning.
