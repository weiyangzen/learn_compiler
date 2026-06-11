# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_impl.h

Source group: `group-007401-a8505ebcf2e6`
Grouped report: `Docs/researches/groups/group-007401-a8505ebcf2e6_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_impl.h`
- Purpose: core flow-graph runtime definitions. It introduces `graph`, `graph_node`, `graph_task`, task prioritization, reset flags, and graph iterators.
- Important symbols: `SUCCESSFULLY_ENQUEUED` is a sentinel `graph_task*`; `graph_task` wraps TBB `task` plus graph reference, priority, allocator, and wait-tree reference counting; `trackable_messages_graph_task` extends that for message wait-context propagation; `graph_task_list` is a simple intrusive FIFO; `graph` owns node list, `task_group_context`, wait context, `task_arena`, and priority queue.
- Configuration/hooks: `reset_flags` control body reset and edge clearing. `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` enables message tracking. `__TBB_PREVIEW_CRITICAL_TASKS` affects submit flags. Priorities use `node_priority_t` with `no_priority == 0`.
- Dependencies: `_task.h`, `task_group`, `task_arena`, `flow_graph_abstractions`, and `concurrent_priority_queue`. Runtime hooks call `submit`, `wait`, `get_thread_reference_vertex`, and arena slot APIs from lower TBB layers.
- Integration role: every higher-level node/task type plugs into these primitives. `spawn_in_graph_arena` and `enqueue_in_graph_arena` centralize how node-generated tasks enter the scheduler, including non-preemptive priority handling via `priority_task_selector`.
- Risks: `SUCCESSFULLY_ENQUEUED` is a magic invalid pointer sentinel, so misuse can become hard-to-debug UB. `graph::prepare_task_arena` uses raw `new` ownership. `wait_for_all()` contains a comment admitting broken cancellation/exception behavior in concurrent-wait mode. Reference counting around `graph_task::finalize` and message waiters is sensitive to correct task lifetime.
