# Research: sources/llvm-project/openmp/runtime/src/kmp_taskdeps.cpp

## Purpose

`kmp_taskdeps.cpp` implements OpenMP task dependency graph construction and waiting for tasks with `depend` clauses. It creates dependency nodes, tracks the last producers/readers/sets per dependence address, links predecessor-successor relationships, handles `omp_all_memory`, mutexinoutset locks, OMPT callbacks, and taskgraph recording hooks.

## Important APIs and Data Structures

- `__kmp_init_node` initializes a `kmp_depnode_t`, lock, task pointer, successor list, mutex lock slots, refcount, optional graph id, and optional ITT sync object.
- `__kmp_node_ref` increments depnode references by two, preserving the low bit as the stack-node marker.
- `__kmp_dephash_create`, `__kmp_dephash_extend`, and `__kmp_dephash_find` manage `kmp_dephash_t` tables keyed by dependence base address.
- `__kmp_add_node` prepends a referenced depnode to a `kmp_depnode_list_t`.
- `__kmp_track_dependence` emits optional taskgraph, graph-output, and OMPT dependence records.
- `__kmp_depnode_link_successor` overloads link a new node as successor of a predecessor node or predecessor list.
- `__kmp_process_dep_all` handles `omp_all_memory` dependencies.
- `__kmp_process_deps<filter>` handles regular, noalias, in/out/inout/set/mutex dependencies.
- `__kmp_check_deps` filters duplicate dependencies, initializes predecessor count, processes dependencies, publishes the task pointer, and returns whether blocking predecessors remain.
- Exported entrypoints include `__kmpc_omp_task_with_deps`, `__kmpc_omp_wait_deps`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_task_get_depnode`, and `__kmpc_task_get_successors`.

## Control Flow

Task submission enters `__kmpc_omp_task_with_deps`. It validates the global thread id, gets the current task, optionally records taskgraph metadata, emits OMPT task-create and dependence callbacks, and checks whether the current context serializes tasking. If dependencies should be tracked, it creates the current task's dephash if needed, allocates and initializes a heap depnode for the new task, and calls `__kmp_check_deps`. If predecessors remain, the task is left blocked and the current task is not queued. If no predecessors remain, the task is passed to `__kmp_omp_task`.

`__kmp_check_deps` first filters aliased dependencies in `dep_list`, coalescing same-address mixed flags into `OUT` and limiting mutex dependencies to `MAX_MTX_DEPS`. It treats either `KMP_DEP_ALL` or `base_addr == KMP_SIZE_T_MAX` as all-memory. It temporarily sets `npredecessors` to `-1` so releasing tasks cannot queue the sink before processing finishes. It then processes regular or all-memory dependencies, stores `node->dn.task`, executes a memory barrier, adds back the fake predecessor, and atomically updates the true predecessor count.

Regular dependency processing updates the dephash entry for each address. `OUT`/`INOUT` dependencies link against the previous sets or last output, clear old sets, and become the new `last_out` unless processing a dependency barrier. `IN`, `SET`, and `MTX` dependencies link against the last output and prior incompatible set, then join the current `last_set`. Mutex dependencies allocate per-address locks and store them in descending pointer order to avoid livelock.

Waiting enters `__kmpc_omp_taskwait_deps_51`. It emits OMPT taskwait callbacks, ignores the wait if no relevant dephash exists, otherwise creates a stack depnode and processes dependencies as a barrier. If predecessors remain, it waits on `node.dn.npredecessors` while executing available tasks, then spins until external references to the stack node are released.

## Dependencies

The file includes `kmp.h`, `kmp_io.h`, `kmp_wait_release.h`, `kmp_taskdeps.h`, and optionally `ompt-specific.h`. It depends on task structures, locks, atomics, fast/thread allocators, task queues (`__kmp_omp_task`, `__kmpc_give_task`), hidden helper thread macros, OMPT callback state, ITT support, taskgraph experimental types, wait flags, memory barriers, and debug tracing/assertion macros.

## Integration Points

Compiler-generated OpenMP task code calls `__kmpc_omp_task_with_deps` for tasks with dependencies and `__kmpc_omp_wait_deps` or `__kmpc_omp_taskwait_deps_51` for dependent waits. Task completion integrates through `__kmp_release_deps` in the header, which consumes the successor lists built here. OMPT tools integrate through task-create, dependences, task-dependence, and task-schedule callbacks. Hidden helper tasks integrate through special scheduling logic when a hidden helper task releases a regular dependent task. Experimental taskgraph recording integrates by filling successor/predecessor arrays instead of only relying on runtime depnodes.

## Risks

- Dependency correctness relies on delicate refcount semantics where heap nodes use even counts and stack nodes use odd counts.
- `node->dn.npredecessors = -1` plus later atomic add is a race-avoidance protocol; reordering or removing barriers can allow premature scheduling.
- Dephash extension reuses existing entries while freeing only the old table shell; ownership assumptions must remain exact.
- Duplicate dependency filtering mutates `dep_list` in place by zeroing base addresses and changing flags.
- Mutex lock ordering compares lock pointer values; changes to storage or ordering can reintroduce deadlock/livelock risk.
- OMPT dependence conversion has several parallel branches and must stay consistent for aliased and noalias lists.
- Stack depnodes in waits require spinning until references drop; missing dereferences in release paths can hang.

## Test and Build Signals

Useful tests include tasks with `in`, `out`, `inout`, `inoutset`, `mutexinoutset`, duplicate same-address dependencies, noalias dependencies, `omp_all_memory`, taskwait with dependencies, taskwait nowait paths, serialized/final task contexts, hidden helper dependency release, and many-address workloads that trigger dephash growth. Tooling builds should cover OMPT enabled/disabled and optional callbacks. Experimental builds should cover taskgraph recording if enabled. This research pass inspected the listed source file only; no build or test command was run.
