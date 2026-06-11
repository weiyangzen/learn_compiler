# Research: sources/lttng-modules/include/instrumentation/events/workqueue.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/workqueue.h`
- Purpose: traces workqueue queuing, activation, and execution.
- Important symbols: event class `workqueue_work`; events `workqueue_queue_work`, `workqueue_activate_work`, `workqueue_execute_start`, `workqueue_execute_end`.
- Version/config logic: `workqueue_queue_work` changes `req_cpu` type from `unsigned int` to `int` at `5.19+`; `workqueue_execute_end` gains explicit `function` parameter at `5.6+`, otherwise reuses the simple work-only class.
- Dependencies: `linux/workqueue.h`, `work_struct`, `pool_workqueue`, `work_func_t`, and `work->func`.
- Integration role: lets LTTng reconstruct work item lifecycle and match queue time against execution time.
- Risks/study notes: most fields are pointer identities rather than resolved names, so higher-level symbolization is needed downstream for human-readable analysis.
