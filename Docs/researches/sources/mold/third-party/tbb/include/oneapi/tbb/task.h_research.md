# Research: sources/mold/third-party/tbb/include/oneapi/tbb/task.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/task.h`
Thin public namespace adapter for task-related APIs. It re-exports `suspend_point`, `resume`, `suspend` when resumable tasks are enabled, plus `current_context`. Depends entirely on `detail/_task.h` and `_config.h`. Integration role: compatibility/public façade rather than implementation. Risks/study notes: behavior surface here is compile-time gated by `__TBB_RESUMABLE_TASKS`.
