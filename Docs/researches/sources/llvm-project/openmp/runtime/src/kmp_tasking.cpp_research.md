# Research: sources/llvm-project/openmp/runtime/src/kmp_tasking.cpp

## Purpose

`kmp_tasking.cpp` implements libomp's OpenMP task runtime. It allocates explicit and implicit task records, schedules deferred tasks onto per-thread and priority deques, executes and steals work, implements `taskwait`, `taskyield`, `taskgroup`, task reductions, detached/proxy tasks, taskloop partitioning, target-nowait task polling, hidden-helper task dispatch, and the experimental taskgraph recording/replay path.

The file is the main owner of task lifetime rules. It tracks parent/child counters, taskgroup counters, dependency release, task-team lifetime across barriers, and when completed tasks and ancestors can be freed.

## Important APIs/Data Structures

- `__kmp_task_alloc`, `__kmpc_omp_task_alloc`, and `__kmpc_omp_target_task_alloc` allocate `kmp_taskdata_t`, `kmp_task_t`, and shared storage in one block, initialize flags, parent links, taskgroups, ICVs, dependency state, detached events, and hidden-helper/target metadata.
- `__kmp_push_task`, `__kmp_push_priority_task`, `__kmp_remove_my_task`, `__kmp_get_priority_task`, and `__kmp_steal_task` implement task queues and work stealing.
- `__kmp_invoke_task`, `__kmp_task_start`, `__kmp_task_finish`, `__kmp_free_task`, and `__kmp_free_task_and_ancestors` implement execution, completion, dependency release, destructor thunks, detachable completion, target async requeueing, and deallocation.
- `__kmpc_omp_task`, `__kmp_omp_task`, `__kmpc_omp_task_parts`, `__kmpc_omp_task_begin_if0`, and `__kmpc_omp_task_complete_if0` are compiler-facing task scheduling and serialized-task entry points.
- `__kmpc_omp_taskwait`, `__kmpc_omp_taskyield`, `__kmpc_taskgroup`, and `__kmpc_end_taskgroup` implement task synchronization.
- `kmp_taskred_input_t`, `kmp_task_red_input_t`, and `kmp_taskred_data_t` describe task reduction items, private copies, combiner/init/fini thunks, lazy allocation, and `omp_orig` support.
- `__kmpc_task_reduction_init`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, and modifier init/fini variants implement taskgroup, parallel, and worksharing task reductions.
- `kmp_task_team_t`, `kmp_thread_data_t`, and `kmp_task_pri_t` hold task-team state, per-thread deques, priority queues, unfinished-thread counters, and locks.
- `__kmp_taskloop`, `__kmp_taskloop_linear`, `__kmp_taskloop_recur`, `__kmp_task_dup_alloc`, and `kmp_taskloop_bounds_t` implement taskloop chunk creation and recursive splitting.
- `kmp_event_t`, `__kmpc_task_allow_completion_event`, and `__kmp_fulfill_event` implement detached task completion.
- Under `OMP_TASKGRAPH_EXPERIMENTAL`, `kmp_tdg_info_t`, `kmp_node_info_t`, `__kmpc_start_record_task`, `__kmpc_end_record_task`, and `__kmp_exec_tdg` record and replay task dependency graphs.

## Control Flow

Task creation starts in `__kmpc_omp_task_alloc`, which normalizes compiler flags and calls `__kmp_task_alloc`. Allocation ensures middle runtime initialization, optionally starts hidden-helper support, propagates `final` state from the parent, enables tasking early for proxy/detachable/hidden-helper tasks, lays out `kmp_taskdata_t`, `kmp_task_t`, and shareds with pointer alignment, initializes counters to one allocated child, and increments the parent's incomplete-child and taskgroup counters when the task must be tracked.

Scheduling normally enters `__kmpc_omp_task`, which emits OMPT task-create metadata when enabled and calls `__kmp_omp_task`. `__kmp_omp_task` records taskgraph nodes when applicable, tries to defer the task with `__kmp_push_task`, and executes immediately through `__kmp_invoke_task` if the task is proxy, serialized, throttled by a full deque, or otherwise not pushed. Passive-waiting worker threads may be resumed after a successful push.

Deque scheduling uses per-thread LIFO behavior for a thread's own work and FIFO-like stealing from victim heads. Priority tasks are stored in team-shared deques sorted by priority. Before a task is removed, `__kmp_task_is_allowed` enforces task scheduling constraints for tied tasks and attempts to acquire `mutexinoutset` dependency locks. If untied tasks have been encountered, stealing paths can scan deeper in a deque for an allowed candidate.

Execution runs through `__kmp_invoke_task`. It switches current-task state, handles OMPT/OMPD/ITT/statistics instrumentation, checks cancellation, executes the compiler thunk or target async query, and calls `__kmp_task_finish` for full non-proxy tasks. Completion may run destructor thunks, transform unfinished detachable tasks into proxy tasks, requeue target async tasks, release dependencies, decrement parent incomplete-child and taskgroup counters, decrement hidden-helper outstanding counts, restore the resumed task, and free the task plus eligible ancestors.

`taskwait` and `taskgroup` wait by repeatedly calling flag `execute_tasks` helpers while child or taskgroup counters remain nonzero. They also give target offload callbacks a chance to create progress/proxy tasks. `taskyield` executes at most available work without requiring all child counters to reach zero.

Task reductions are initialized when a taskgroup starts reduction work. The runtime allocates per-thread private reduction slots or pointer arrays for lazy slots, initializes them with compiler thunks, returns per-thread storage through `__kmpc_task_reduction_get_th_data`, and combines/finalizes all private slots at `__kmpc_end_taskgroup`. Parallel/worksharing modifier reductions share common reduction metadata through team fields and use finish counters so only the last participating thread performs the final combine.

Task teams are allocated or recycled by `__kmp_task_team_setup`, enabled lazily by `__kmp_enable_tasking`, propagated to worker threads by `__kmp_task_team_sync`, waited on by the primary thread in `__kmp_task_team_wait`, and eventually reaped by `__kmp_reap_task_teams`. This lets workers continue executing tasks after the associated `kmp_team_t` may no longer be safe to inspect.

Taskloop flow computes trip count, number of tasks, grainsize, extras, and last chunk. Small or `if(0)` taskloops are expanded linearly into duplicated tasks. Large non-GOMP taskloops recurse by scheduling an auxiliary task for the second half and continuing with the first half. The pattern task is never executed as user code; it is started and finished only to drive bookkeeping and freeing.

Proxy and detached tasks split completion into top and bottom halves. Out-of-team completion marks the proxy complete, queues it back to a team thread for dependency release/freeing, and uses an artificial child flag to keep top-half and bottom-half work from racing.

## Dependencies

- Includes `kmp.h` for thread, team, task, taskgroup, task-team, dependency, ICV, target async, hidden-helper, lock, atomic, tracing, and allocation definitions.
- Includes `kmp_i18n.h`, `kmp_itt.h`, `kmp_stats.h`, `kmp_wait_release.h`, and `kmp_taskdeps.h` for diagnostics, instrumentation, task execution during waits, and dependency release/dephash handling.
- Includes `ompt-specific.h` when `OMPT_SUPPORT` is enabled.
- Uses target offload hooks under `ENABLE_LIBOMPTARGET`, including `kmp_target_sync_cb`, `kmp_target_task_alloc`, and dynamically resolved `__tgt_target_nowait_query`.
- Uses hidden-helper globals and helpers such as `__kmp_enable_hidden_helper`, shadow GTIDs, hidden-helper task teams, worker signaling, and `__kmp_unexecuted_hidden_helper_tasks`.
- Uses many compile-time gates: `OMPT_SUPPORT`, `OMPT_OPTIONAL`, `OMPD_SUPPORT`, `USE_ITT_BUILD`, `KMP_STATS_ENABLED`, `KMP_GOMP_COMPAT`, `OMP_TASKGRAPH_EXPERIMENTAL`, `ENABLE_LIBOMPTARGET`, and architecture-specific OMPT frame handling.

## Integration Points

Compiler-lowered OpenMP task constructs call the `__kmpc_*` entry points in this file for task allocation, scheduling, if0 begin/complete, taskwait, taskyield, taskgroup, task reductions, taskloop, detached completion events, and target async handle access.

The barrier implementation integrates through `__kmp_execute_tasks_*`, `__kmp_task_team_setup`, `__kmp_task_team_sync`, `__kmp_task_team_wait`, and `__kmp_tasking_barrier`. Wait/release flags can execute tasks while spinning so barriers, taskwaits, and taskgroups make task progress instead of only blocking.

Dependency handling is delegated to `kmp_taskdeps` helpers. This file owns when dependencies are released and when implicit-task dephashes can be cleaned after all children complete.

OMPT and OMPD tools observe task creation, scheduling, dispatch chunks, sync regions, cancellation, and task begin/end events here. ITT and stats code also times and labels task execution in waits and barriers.

Target offload integrates in three places: target tasks are allocated as untied and often hidden-helper tasks, target async handles are queried instead of re-running the task routine, and taskwait/taskgroup/execute loops call the target sync callback so offload can create proxy tasks.

## Risks

Task lifetime depends on several counters agreeing: `td_incomplete_child_tasks`, `td_allocated_child_tasks`, taskgroup `count`, priority-task counts, and task-team unfinished-thread counts. A missed increment or decrement can cause hangs, premature frees, or taskgroup/taskwait returning early.

Deque operations are lock-sensitive. Owner removal, victim stealing, priority-queue reservation, deque resize, and `__kmpc_give_task` must preserve head/tail/count consistency under races with proxy task insertion and worker stealing.

Task scheduling constraints and mutex dependency locks are checked during task removal. If a lock is acquired and later code fails to run or release dependencies, future tasks can be blocked indefinitely.

Detached and proxy tasks have unusual lifetime rules. The top/bottom-half split intentionally permits completion from non-team threads, but any change to the artificial child flag or ordering around queueing can let a task be freed while still referenced.

Taskgraph code reuses task structures and resets fields in `__kmp_free_task`; this path is conditional and easy to break when normal task lifetime assumptions change.

Task reductions rely on compiler-provided function pointer signatures. Old and new interfaces differ in initializer arguments, and lazy-private storage must recognize both shared and already-private addresses.

Hidden-helper tasks use shadow threads and alternate task teams. Incorrect GTID/tid translation can enqueue work to the wrong team or leave hidden-helper tasks unexecuted.

## Test/Build Signals

Build coverage should include configurations with and without `OMPT_SUPPORT`, `OMPT_OPTIONAL`, `ENABLE_LIBOMPTARGET`, `KMP_GOMP_COMPAT`, hidden-helper support, and `OMP_TASKGRAPH_EXPERIMENTAL`. The source has many conditional entry points and frame-address paths.

Behavioral tests should cover tied and untied tasks, final and serialized tasks, nested taskgroups, taskwait with child dependencies, `taskyield`, priority tasks, full-deque throttling, task stealing with scheduling constraints, `mutexinoutset`, cancellation-discarded tasks, detached tasks fulfilled early and late, proxy completion from in-team and out-of-team threads, and hidden-helper target tasks.

Task reduction tests should cover old and new reduction interfaces, lazy and eager private allocation, parallel/worksharing modifier reductions, single-thread teams, hidden-helper-enabled single-thread cases, and nested taskgroups.

Taskloop tests should cover zero-trip loops, `if(0)`, `nogroup`, `grainsize`, `num_tasks`, strict modifier behavior, positive and negative strides, lastprivate, GOMP/native loop-bound layout, and recursive versus linear expansion.

Runtime debug builds provide strong assertions for task flags, current-task restoration, deque bounds, child counters, taskgroup counts, dependency hashes, and task-team state. Useful dynamic signals include no hangs at barriers/taskwaits, no stale task-team pointers after team reuse, and correct OMPT callback ordering in tool-enabled builds.
