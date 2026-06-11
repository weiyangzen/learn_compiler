# Research: sources/mold/third-party/tbb/include/oneapi/tbb/task_arena.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_arena.h`
Defines `task_arena` and related helpers for isolating and constraining execution arenas. Key pieces are `task_arena_base`, `task_arena_function`, `enqueue_task`, `task_arena`, free helpers like `isolate`, `current_thread_index`, `max_concurrency`, and exported runtime hooks in `r1`. Depends on task internals, attach/init helpers, small-object allocation, task handles, and optionally NUMA/core binding via `info.h`. Integration role: user-facing control plane for arena creation, attaching, enqueueing, scoped execution, and optional parallel phases. Risks/study notes: much behavior is out-of-line in runtime; initialization/termination state machine and backward-compatibility layout constraints matter; `terminate()` is not thread-safe against concurrent use.
