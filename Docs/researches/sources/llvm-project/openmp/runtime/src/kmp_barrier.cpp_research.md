# Research: sources/llvm-project/openmp/runtime/src/kmp_barrier.cpp

## Purpose

`kmp_barrier.cpp` implements the OpenMP runtime's barrier machinery. It provides multiple gather/release algorithms, the common barrier dispatcher, fork/join barrier handling, split-barrier completion, reduction integration, cancellation-aware GOMP barriers, tasking coordination, OMPT/ITT/debug instrumentation, affinity post-fork handling, and ICV propagation across implicit tasks.

## Important APIs/Data Structures

- `distributedBarrier` methods implement the distributed barrier state declared in `kmp_barrier.h`: topology computation, resizing, initialization, go release/reset, and deallocation.
- Algorithm-specific helpers include `__kmp_dist_barrier_gather/release`, `__kmp_linear_barrier_gather/release`, `__kmp_tree_barrier_gather/release`, `__kmp_hyper_barrier_gather/release`, and `__kmp_hierarchical_barrier_gather/release`.
- `__kmp_barrier_template<cancellable>` is the central dispatcher used by `__kmp_barrier` and the GOMP cancellation variant.
- Public runtime entry points in this file include `__kmp_barrier`, `__kmp_end_split_barrier`, `__kmp_join_barrier`, `__kmp_fork_barrier`, `__kmp_setup_icv_copy`, and conditionally `__kmp_barrier_gomp_cancel`.
- `kmp_bstate_t` per-thread barrier state holds `b_arrived`, `b_go`, hierarchical metadata, fixed ICV copies, parent linkage, and wait mode state.
- Runtime arrays `__kmp_barrier_gather_pattern`, `__kmp_barrier_release_pattern`, and branch-bit arrays select algorithm and fanout per `barrier_type`.
- Wait/release coordination is expressed through `kmp_flag_64`, `kmp_atomic_flag_64`, and `kmp_flag_oncore`.

## Control Flow

Plain barrier flow goes through `__kmp_barrier_template`:

1. Identify `gtid`, `tid`, current thread, and team; emit OMPT begin/wait callbacks and optional offload progress callback.
2. If the team is non-serialized, run tasking pre-barrier setup when needed and cache blocktime settings in the thread.
3. Store reduction data if a reduction callback is provided.
4. Run the selected gather algorithm. Cancellable barriers use the linear cancellable gather path.
5. The primary thread waits for task-team completion, resets loop/sections cancellation flags, and emits midpoint instrumentation; workers report status as non-primary.
6. If this is not the primary half of a split barrier, run the selected release algorithm. Cancellable barriers use linear cancellable release.
7. Synchronize task-team state and emit OMPT/ITT end callbacks. Return primary/worker status for normal barriers or cancellation status for cancellable barriers.

Fork/join control is split:

- `__kmp_join_barrier` gathers all team threads at the end of a parallel region, waits for tasks, records affinity/display state, and then treats team data as unsafe for workers after gather.
- `__kmp_fork_barrier` releases workers into a new parallel region, propagates ICVs, handles OMPT implicit-task callbacks, exits early during shutdown, synchronizes task teams, and performs affinity binding/display work.
- `__kmp_end_split_barrier` lets the primary thread complete the release half of a split barrier.

## Dependencies

- Includes `kmp_wait_release.h` for wait/release flag templates.
- Includes `kmp_barrier.h` for `distributedBarrier`.
- Includes `kmp_itt.h`, `kmp_stats.h`, and `ompt-specific.h` for instrumentation.
- Includes `kmp_os.h` for fences, atomics, cache prefetch, and platform macros.
- Includes `kmp_affinity.h` when affinity support is available.
- Uses runtime globals and structures such as `__kmp_threads`, `__kmp_global`, `__kmp_topology`, `__kmp_tasking_mode`, `__kmp_dflt_blocktime`, `kmp_team_t`, `kmp_info_t`, and `kmp_task_team_t`.

## Integration Points

- Compiler-lowered barriers enter through runtime APIs that ultimately call `__kmp_barrier` or fork/join barrier entry points.
- Reduction barriers pass a `reduce` callback and per-thread `reduce_data`; gather algorithms combine child or worker reduction buffers into parent buffers.
- Tasking is integrated by `__kmp_tasking_barrier`, `__kmp_task_team_setup`, `__kmp_task_team_wait`, `__kmp_task_team_sync`, and task execution while waiting in the distributed gather path.
- Cancellation integrates in the common barrier template by checking `team->t.t_cancel_request`, and GOMP compatibility uses `__kmp_barrier_gomp_cancel`.
- OMPT and ITT callbacks wrap barrier begin/wait/end phases and reduction regions.
- ICV propagation is coordinated through `__kmp_setup_icv_copy`, `copy_icvs`, barrier fixed ICV buffers, and compile-time push/pull modes.
- Affinity and display-affinity hooks run after fork release when the team is known to be valid.

## Risks

- Barrier code intentionally allows worker team pointers to become unsafe after some gather releases; any new access in that window can race with team deallocation.
- Multiple algorithms must maintain identical semantics. A bug in branch bits, release order, or per-thread state reset can deadlock only under a specific barrier pattern.
- Memory ordering depends on explicit `KMP_MB`, `KMP_MFENCE`, flag abstractions, atomic stores, and cache-line layout. Removing a fence can create rare visibility failures.
- Distributed and hierarchical barriers have special sleeping/on-core paths; finite blocktime, shutdown, team resizing, and nested teams all exercise different wakeup logic.
- Reduction callbacks run inside gather paths while OMPT reduction callbacks may also fire, so callback ordering and data ownership are sensitive.
- Cancellable barriers are restricted to linear gather/release in this file; changing that contract requires cancellation-aware waits in other algorithms.
- Instrumentation and tasking hooks are heavily conditional, making feature-combination build coverage important.

## Test/Build Signals

- Build coverage should include representative macro combinations: OMPT, ITT, affinity, tasking modes, stats, monitor/blocktime, and ICV push/pull settings.
- Runtime tests should exercise explicit barriers, implicit fork/join barriers, split barriers, reductions, serialized teams, nested teams, team resizing, and shutdown/reaping.
- Stress tests are needed for all configured barrier patterns (`dist`, `linear`, `tree`, `hyper`, `hierarchical`) and branch factors.
- Cancellation tests should include GOMP compatibility, loop/sections cancellation reset, and cancellation during barrier waits.
- Tasking tests should cover proxy/hidden-helper tasks and task execution while waiting at barriers.
- Affinity/display-affinity tests are relevant after fork barriers, especially when team size changes.
