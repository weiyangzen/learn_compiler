# Research: sources/llvm-project/openmp/runtime/src/ompt-internal.h

## Purpose
This header defines internal OMPT data structures, callback storage, state helpers, and initialization/finalization declarations used by libomp's OMPT implementation. It bridges external `omp-tools.h` types with runtime task/team/thread metadata.

## Important APIs/data structures
Key structures are `ompt_callbacks_internal_t`, `ompt_callbacks_active_t`, `ompt_task_info_t`, `ompt_team_info_t`, `ompt_lw_taskteam_t`, and `ompt_thread_info_t`. Important macros include `OMPT_VERSION`, `_OMP_EXTERN`, `OMPT_INVOKER`, `ompt_callback(e)`, `TASK_TYPE_DETAILS_FORMAT`, frame flag macros, `OMPT_NOINLINE`, and OMPT dependency allocation macros. It declares `ompt_pre_init`, `ompt_post_init`, `ompt_fini`, `__kmp_control_tool`, `ompt_enabled`, and `ompt_callbacks`.

## Control flow
This header does not implement control flow, but its macros define how code builds callback tables and task type bitmasks. The `FOREACH_OMPT_EVENT` macro expansion generates both callback function-pointer fields and active-bit fields.

## Dependencies
It includes `ompt-event-specific.h` and `omp-tools.h`. The task type macro depends on `kmp_taskdata_t` flag layout available in runtime code that includes this header after core declarations. Optional dependency allocation macros depend on `OMPT_SUPPORT`, `OMPT_OPTIONAL`, `USE_FAST_MEMORY`, and libomp allocation helpers.

## Integration points
`kmp.h` and OMPT implementation files embed these structures in task, team, and thread records. `ompt-general.cpp` uses callback storage and enabled bits for registration and dispatch, while `ompt-specific.cpp` uses task/team/thread info structures for inquiry implementations.

## Risks
Changing struct layout affects OMPD metadata and all OMPT instrumentation sites. Bitfield callback enablement assumes every `FOREACH_OMPT_EVENT` entry maps to a stable member name. `TASK_TYPE_DETAILS_FORMAT` must stay consistent with runtime task flag semantics and OMPT task type definitions.

## Test/build signals
OMPT-enabled builds validate event macro expansion and structure visibility. Tooling tests should verify task type flags, frame data, callback registration state, and active-bit behavior. OMPD builds provide an additional signal because they export offsets for many of these structures.
