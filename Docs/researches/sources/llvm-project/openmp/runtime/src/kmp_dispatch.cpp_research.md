# Research: sources/llvm-project/openmp/runtime/src/kmp_dispatch.cpp

## Purpose

`kmp_dispatch.cpp` implements the LLVM OpenMP runtime's dynamic worksharing dispatch machinery. It backs compiler-emitted `__kmpc_dispatch_init_*`, `__kmpc_dispatch_next_*`, and `__kmpc_dispatch_fini_*` calls for `omp for` loops with dynamic, guided, runtime, static-chunked, static-steal, SIMD, ordered, and distribute variants.

The file also implements the runtime support for OpenMP `sections`, ordered-loop entry/exit handling, distribute loop bound partitioning across teams, OMPT/ITT/statistics notifications, and GOMP-compatible auxiliary dispatch entrypoints when enabled.

## Important APIs and Data Structures

- `__kmp_dispatch_init_algorithm<T>` normalizes schedule modifiers, computes trip counts, initializes `dispatch_private_info_template<T>`, and records schedule-specific parameters in `parm1` through `parm4`.
- `__kmp_dispatch_next_algorithm<T>` is the schedule-specific chunk allocator. It computes the next lower bound, upper bound, stride, and last-chunk flag from private and shared dispatch state.
- `__kmp_dispatch_init<T>` is the common compiler-facing setup path. It selects active versus serialized behavior, chooses dispatch buffers, waits for reusable shared buffers, calls the algorithm initializer, and installs ordered callbacks.
- `__kmp_dispatch_next<T>` is the common compiler-facing next path. It handles serialized regions, active parallel regions, hierarchical scheduling handoff, loop completion, buffer release, OMPT dispatch callbacks, and statistics.
- Exported C ABI entrypoints include `__kmpc_dispatch_init_4`, `__kmpc_dispatch_init_4u`, `__kmpc_dispatch_init_8`, `__kmpc_dispatch_init_8u`, matching `next` and `fini` variants, and `__kmpc_dist_dispatch_init_*`.
- `__kmpc_sections_init`, `__kmpc_next_section`, and `__kmpc_end_sections` reuse dispatch shared buffers to assign section indices.
- `__kmp_dist_get_bounds<T>` partitions a distribute iteration space across teams before normal dispatch begins.
- `__kmp_wait_4`, `__kmp_wait_4_ptr`, and predicate helpers such as `__kmp_eq_4` expose non-template wait helpers used by other runtime code.
- Static-steal builds use `steal_flag` states `UNUSED`, `CLAIMED`, `READY`, and `THIEF`, plus per-buffer locks for 64-bit induction variables.

## Control Flow

Dispatch initialization starts in a typed `__kmpc_dispatch_init_*` wrapper. The wrapper stores OMPT return-address state when enabled and calls `__kmp_dispatch_init<T>`. That function initializes the runtime if needed, resumes from soft pause, records the source location in the thread descriptor, selects a dispatch buffer, and waits until the corresponding shared buffer's `buffer_index` indicates reuse is safe.

`__kmp_dispatch_init_algorithm<T>` strips monotonic, nonmonotonic, nomerge, and ordered modifiers; maps `schedule(runtime)` through the team's runtime schedule; maps `auto`, `guided`, and `runtime(simd)` to concrete internal schedules; checks zero increments under consistency checking; computes the trip count; and fills schedule-specific state. Static schedules compute per-thread bounds up front, dynamic schedules compute total chunk count, guided schedules compute iterative or analytical parameters, trapezoidal scheduling computes decreasing cycle sizes, and static-steal scheduling initializes per-thread chunk ownership and optional hybrid-core weighting.

Workers repeatedly call a typed `__kmpc_dispatch_next_*` wrapper, which delegates to `__kmp_dispatch_next<T>`. Serialized teams either return the whole range once or emulate chunked `nomerge` dispatch locally. Active teams call `__kmp_dispatch_next_algorithm<T>` unless hierarchical scheduling is active, in which case `sh->hier->next` provides the next range. When a worker sees no more work, it increments `num_done`; the last worker resets shared iteration counters, ordered state, and `buffer_index`, and clears current dispatch callbacks.

Ordered-loop flow uses `__kmp_dispatch_deo<UT>` to wait until `ordered_iteration` reaches the current chunk's ordered lower bound and `__kmp_dispatch_dxo<UT>` or `__kmp_dispatch_finish<UT>` to bump ordered progress. GOMP-compatible chunk finalization can advance by a whole chunk when ordered sections were skipped.

Sections flow starts with `__kmpc_sections_init`, which reserves a dispatch shared buffer and initializes current dispatch state without private loop data. `__kmpc_next_section` atomically increments `sh->u.s.iteration` to hand out section indices; once all sections are exhausted, it follows the same `num_done` and buffer-release pattern used by loops.

## Dependencies

The file includes runtime-local headers `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, `kmp_itt.h`, `kmp_stats.h`, `kmp_str.h`, `kmp_lock.h`, and `kmp_dispatch.h`. It includes `kmp_dispatch_hier.h` when `KMP_USE_HIER_SCHED` is enabled and `ompt-specific.h` when OMPT support is compiled.

It relies heavily on runtime globals and macros from `kmp.h`: `__kmp_threads`, team and thread descriptors, dispatch buffer counts, initialization flags, consistency checking, schedule constants, atomic primitives, memory barriers, tracing, allocation, locks, affinity and hybrid-core metadata, and OMPT/ITT/statistics hooks.

Platform dependencies include optional x87 FPU control for guided analytical scheduling and Windows-specific `last_upper` maintenance.

## Integration Points

The compiler integrates through the exported `__kmpc_dispatch_*` ABI functions for 32-bit signed, 32-bit unsigned, 64-bit signed, and 64-bit unsigned induction variables. Composite `distribute parallel for` constructs integrate through the `__kmpc_dist_dispatch_init_*` wrappers.

The internal dispatch layout integrates with `kmp_dispatch.h` and with fields embedded in `kmp_info_t`, `kmp_team_t`, `kmp_disp_t`, `dispatch_private_info_t`, and `dispatch_shared_info_t`. The implementation enforces structure-size compatibility with `KMP_BUILD_ASSERT`.

Hierarchical scheduling integrates through `__kmp_dispatch_init_hier_runtime`, `__kmp_dispatch_free_hierarchies`, and `sh->hier->next`. Ordered construct checking integrates with `kmp_error.cpp` through `__kmp_push_sync`, `__kmp_pop_sync`, and workshare stack state.

Tool integrations include OMPT work and dispatch callbacks, ITT metadata for loop schedules and ordered regions, and runtime statistics counters. GOMP compatibility integrates through `__kmp_aux_dispatch_init_*` and `__kmp_aux_dispatch_fini_chunk_*`.

## Risks

- The dispatch paths are hot and highly concurrent. Incorrect atomic width, memory ordering, or buffer-index release logic can produce duplicate chunks, missed chunks, hangs, or use-after-reuse of shared buffers.
- Schedule normalization is subtle. Ordered, nomerge, runtime, SIMD, monotonic, and nonmonotonic modifiers interact, and older OpenMP versions default differently from OpenMP 5.0 or later.
- Trip-count arithmetic crosses signed and unsigned types and supports negative strides. Overflow-sensitive loops are explicitly handled, so changing casts can break edge cases near integer limits.
- Static-steal is complex and feature-gated. It uses per-thread private buffers, victim selection, optional locks for wide induction variables, and hybrid-core chunk weighting.
- Guided analytical scheduling depends on floating-point precision and platform-specific x87 control. Small changes can fail analytical schedule tests or produce zero-sized chunks.
- Ordered-loop correctness depends on `ordered_lower`, `ordered_upper`, `ordered_bumped`, and shared `ordered_iteration` being updated in exactly the right places.
- OMPT callbacks may be emitted from both successful dispatch and loop-end paths; missed callbacks can break tool expectations even when loop execution is correct.

## Test and Build Signals

Useful build signals include OpenMP runtime builds with and without `KMP_STATIC_STEAL_ENABLED`, `KMP_USE_HIER_SCHED`, `KMP_GOMP_COMPAT`, `OMPT_SUPPORT`, `USE_ITT_BUILD`, `KMP_STATS_ENABLED`, and Windows/x86 x87-control paths.

Runtime tests should cover dynamic, static chunked, static balanced, guided iterative, guided analytical, guided SIMD, runtime, auto, trapezoidal, ordered, nomerge, zero-trip, negative-stride, large trip-count, and chunk-size edge cases for all four exported induction widths. Static-steal tests should include stealing from active and inactive victims and hybrid-core weighting when supported.

Integration tests should cover `sections`, `distribute parallel for`, nested loops with dispatch buffer reuse, OMPT work/dispatch callbacks, GOMP auxiliary dispatch, and consistency-check errors for invalid loop increments or ordered misuse.

No build or test command was run for this report; the file was inspected directly.
