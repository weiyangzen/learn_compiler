# Research: sources/llvm-project/openmp/runtime/src/kmp_taskdeps.h

## Purpose

`kmp_taskdeps.h` declares and inlines key cleanup and release operations for OpenMP task dependency nodes. It provides lock macros, depnode reference release, dependency hash cleanup, and the inline `__kmp_release_deps` path used when a task completes and may unblock successor tasks.

## Important APIs and Data Structures

- `KMP_ACQUIRE_DEPNODE` and `KMP_RELEASE_DEPNODE` wrap dependency-node lock acquire/release.
- `__kmp_node_deref` decrements a depnode reference count and frees heap nodes when no references remain.
- `__kmp_depnode_list_free` releases every node in a successor/list chain and frees list nodes.
- `__kmp_dephash_free_entries` frees each hash bucket entry's `last_set`, `prev_set`, `last_out`, mutex lock, and `last_all`.
- `__kmp_dephash_free` frees entries and then frees the hash table itself.
- `__kmpc_give_task` is declared for pushing tasks to a specific start thread.
- `__kmp_release_deps` releases mutexinoutset locks, frees a completed task's dependency hash, marks the depnode task as finished, decrements successor predecessor counts, and schedules successors whose counts reach zero.

## Control Flow

When a task completes, `__kmp_release_deps(gtid, task)` first handles the experimental taskgraph path if active and not recording. In that path it decrements recorded successor predecessor counters and schedules successor tasks whose counters reach zero.

For normal dependency nodes, it retrieves the current thread and `task->td_depnode`. If the node recorded acquired mutexinoutset locks using a negative `mtx_num_locks`, it restores the positive count and releases those locks in reverse order. If the task owns a dependency hash, it frees all entries and clears `task->td_dephash`.

If there is no depnode, release is complete. Otherwise, the function locks the depnode, sets `node->dn.task = NULL` so future dependency processing no longer links new successors to the finished task, and unlocks it. It then walks `node->dn.successors`. For each successor it decrements `successor->dn.npredecessors`; when the result reaches zero and a task pointer is present, it schedules the task. Hidden helper threads use special routing: regular successor tasks are handed to the encountering thread's queue with `__kmpc_give_task`, while hidden-helper successors can be executed through `__kmp_omp_task`. Each successor list element is dereferenced and freed, and finally the completed node is dereferenced.

## Dependencies

The header includes `kmp.h` and relies on task, dependency, lock, allocator, atomic, ITT, hidden-helper, and taskgraph definitions from that header. It calls `__kmp_acquire_lock`, `__kmp_release_lock`, `__kmp_destroy_lock`, `__kmp_free`, fast or thread memory allocation/free helpers, `__kmp_omp_task`, `__kmp_tid_from_gtid`, and optional ITT/taskgraph helpers.

## Integration Points

`kmp_taskdeps.cpp` builds the dependency graph that this header releases. Task execution code should call `__kmp_release_deps` when tasks finish so successor tasks can become runnable. The dependency hash cleanup functions integrate with task cleanup paths and the `td_dephash` field. Hidden helper task scheduling integrates through the special successor handoff path. OMPT/ITT integration is indirect here through ITT sync release/acquire/destroy calls.

## Risks

- Refcount decrement uses steps of two and relies on the low bit to identify stack nodes; incorrect initial counts or dereference imbalance can leak, double-free, or spin forever.
- Marking `node->dn.task` null under lock prevents new successor links to completed tasks; removing that lock would create races with dependency processing.
- The successor walk frees list nodes while scheduling tasks; scheduling code must not assume the predecessor's successor list remains valid.
- Mutex lock release depends on negative `mtx_num_locks` meaning all locks were acquired.
- Hidden helper routing depends on correct `hidden_helper` flags and allocation-thread metadata.
- Because many functions are inline in a header, changes can affect every including translation unit and are harder to isolate.

## Test and Build Signals

Tests should cover completion of tasks with no depnode, regular successors, multiple successors, successor tasks with null task pointers, dependency hash cleanup, mutexinoutset lock release, stack-node waits, hidden helper to regular task handoff, and experimental taskgraph release when enabled. Build signals should include fast-memory and non-fast-memory configurations plus ITT/taskgraph feature combinations. This research pass inspected the listed source file only; no build or test command was run.
