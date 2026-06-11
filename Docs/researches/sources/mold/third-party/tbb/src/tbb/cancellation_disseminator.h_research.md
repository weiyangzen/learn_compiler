# Research: sources/mold/third-party/tbb/src/tbb/cancellation_disseminator.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/cancellation_disseminator.h`
- Purpose: global propagator for task-group cancellation/state changes across all registered threads.
- Important symbols/configuration: `propagate_task_group_state`, `register_thread`, `unregister_thread`, `my_threads_list`, `my_threads_list_mutex`.
- Dependencies/integration role: coordinates `thread_data` instances when task-group trees span arenas/external threads.
- Risks/study notes: propagation takes a coarse mutex over the whole thread list; it intentionally rechecks the source state under lock to avoid racing concurrent propagations.
