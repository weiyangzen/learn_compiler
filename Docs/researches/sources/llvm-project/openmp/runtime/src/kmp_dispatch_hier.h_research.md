# Research: sources/llvm-project/openmp/runtime/src/kmp_dispatch_hier.h

## Purpose

`kmp_dispatch_hier.h` defines the optional hierarchical loop scheduling layer used when `KMP_USE_HIER_SCHED` is enabled. It lets OpenMP runtime scheduling operate over hardware/topology layers such as threads, cache levels, NUMA domains, and the whole loop rather than assigning work only at the flat team-thread level.

The file is mostly template implementation. It defines the hierarchy data model, per-unit barriers, scheduling recursion, and initialization routine that maps team threads onto topology units and initializes per-layer dispatch algorithms.

## Important APIs and Data Structures

- `kmp_hier_layer_e` enumerates hierarchy levels: `LAYER_THREAD`, `LAYER_L1`, `LAYER_L2`, `LAYER_L3`, `LAYER_NUMA`, `LAYER_LOOP`, and `LAYER_LAST`.
- `__kmp_get_hier_str` converts layer enum values to diagnostic strings.
- `kmp_hier_sched_env_t` stores parsed hierarchical `OMP_SCHEDULE` entries as parallel arrays of schedule kinds, 32-bit chunks, 64-bit chunks, and layers. It supports `append`, `sort`, and `deallocate`.
- Global declarations include `__kmp_dispatch_hand_threading`, `__kmp_hier_scheds`, `__kmp_hier_max_units`, `__kmp_hier_threads_per`, and topology mapping helpers.
- `kmp_hier_shared_bdata_t<T>` holds double-buffered barrier values, chunk status, bounds, strides, and nested dispatch shared state for a hierarchy unit.
- `core_barrier_impl<T>` implements a byte-lane barrier for units with two to eight active participants.
- `counter_barrier_impl<T>` implements a counter-based barrier for arbitrary participant counts.
- `kmp_hier_top_unit_t<T>` represents one topology unit in a layer and owns its per-unit private dispatch state, parent pointer, shared barrier data, active count, and barrier methods.
- `kmp_hier_layer_info_t<T>` stores per-layer metadata: active count, layer type, schedule, chunk, and allocated array length.
- `kmp_hier_t<T>` owns the full hierarchy as arrays of topology units and layer-info records. It implements allocation/reuse, recursive next-chunk acquisition, and public `next`.
- `__kmp_dispatch_init_hierarchy<T>` initializes the hierarchy for a loop and registers each team thread with the topology units it participates in.

## Control Flow

Configuration starts with `kmp_hier_sched_env_t`, which accumulates layer schedule entries and sorts them by topology layer. During dispatch initialization, `__kmp_dispatch_init_hierarchy<T>` ensures the runtime is initialized, identifies the calling thread and team, chooses the current dispatch private/shared buffers, and exits back to normal dispatch if the team is serialized.

The primary thread allocates or reuses `sh->hier` through `kmp_hier_t<T>::allocate_hier`. Allocation validates that each requested layer has detected topology units in `__kmp_hier_max_units`, creates arrays of `kmp_hier_top_unit_t<T>`, and marks each unit's private dispatch state as hierarchical.

All threads then register themselves with units at each requested layer. Registration increments active counts, sets parent pointers, assigns hierarchical ids relative to parent units, tracks top-level active units, and allocates per-thread private barrier data if needed. Barriers ensure all threads see completed registration before shared per-unit barrier state and top-layer loop dispatch state are initialized.

Chunk acquisition starts in `kmp_hier_t<T>::next`. At the lowest level, a thread tries to get work from its parent unit's current shared buffer using `__kmp_dispatch_next_algorithm<T>`. If the unit is exhausted, it calls `next_recurse`, where the primary participant of a unit climbs to the parent layer, obtains a larger range, initializes the lower-level dispatch algorithm for that range, and publishes the next bounds/status through double-buffered barrier data. Other participants synchronize through the per-unit barrier and consume the published status.

When hand threading is enabled, all threads in the lowest unit cooperate on the same iteration range. The primary thread gets or refreshes work, publishes it with `set_next_hand_thread`, and peers copy the published bounds after the barrier.

## Dependencies

The header includes `kmp.h` and `kmp_dispatch.h`. It relies on the dispatch templates for private/shared buffers, algorithm initialization, next-chunk selection, atomic waits, schedule flags, and typed traits.

It depends on runtime topology helpers declared here and defined elsewhere: `__kmp_dispatch_get_index`, `__kmp_dispatch_get_id`, `__kmp_dispatch_get_t1_per_t2`, `__kmp_hier_max_units`, and `__kmp_hier_threads_per`.

It also depends on team/thread descriptors, `th_hier_bar_data`, `__kmp_barrier`, `__kmp_allocate`, `__kmp_free`, atomic increment/compare-and-store macros, tracing, warnings, and consistency of `kmp_hier_private_bdata_t`.

## Integration Points

`kmp_dispatch.cpp` integrates by calling `__kmp_dispatch_init_hier_runtime<T>` when `schedule(runtime)` selects a hierarchical schedule and by routing `__kmp_dispatch_next<T>` through `sh->hier->next` when `pr->flags.use_hier` is true.

The OpenMP schedule parser integrates through the global `__kmp_hier_scheds`, which stores the hierarchy requested by the environment. Hardware topology detection integrates by filling max-unit and threads-per-layer arrays used during allocation and id mapping.

Team cleanup integrates through `__kmp_dispatch_free_hierarchies(kmp_team_t *team)`, declared here and implemented in `kmp_dispatch.cpp`, which deallocates per-dispatch-buffer hierarchy objects.

## Risks

- Barrier correctness is central. The double-buffered `index`, `wait_val`, status, and bounds fields must stay synchronized across all participants in a topology unit.
- Active-count registration uses atomics and early breaks once a unit is already active. Incorrect registration can undercount active units, assign wrong hierarchy ids, or make parent pointers inconsistent.
- Topology arrays are indexed with `layer + 1` because `LAYER_THREAD` is `-1`. Changing enum values or array sizing can create out-of-bounds accesses.
- Recursive work acquisition has special statuses, including `2` for retry after an upper layer produced no immediate lower-layer chunk. Mishandling this can spin, lose ranges, or terminate early.
- Ordered loops are explicitly disabled for hierarchical scheduling in the dispatch initializer; enabling both without more work would risk incorrect ordered semantics.
- The feature is optional, so ordinary builds may not instantiate the templates or validate the code.

## Test and Build Signals

Build signals should include `KMP_USE_HIER_SCHED` enabled for 32-bit and 64-bit signed/unsigned dispatch types. Builds should exercise both normal and hand-threading configuration paths.

Runtime tests should cover hierarchical schedules over available topology layers, fallback when a requested layer has zero detected units, serialized teams, multiple nested or repeated dispatch loops reusing the hierarchy, and cleanup at team teardown.

Correctness tests should compare hierarchical and non-hierarchical execution for static, dynamic, and guided schedules, including small trip counts, uneven chunking, oversubscribed teams, and last-iteration detection.

No build or test command was run for this report; the file was inspected directly.
