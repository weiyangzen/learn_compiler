# Research: sources/mold/third-party/tbb/include/oneapi/tbb/task_scheduler_observer.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_scheduler_observer.h`
Defines `task_scheduler_observer`, an opt-in callback interface for arena/scheduler entry and exit. Important symbols are `observe(bool)`, `on_scheduler_entry`, `on_scheduler_exit`, and internal proxy/busy counters. Depends on `task_arena.h` and runtime observer support. Integration role: instrumentation/extensibility hook for scheduler lifecycle. Risks/study notes: observation toggling is not thread-safe for concurrent callers; destructor disables observation to avoid callbacks into partially destroyed subclasses.
