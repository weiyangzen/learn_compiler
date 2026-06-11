# Research: sources/mold/third-party/tbb/src/tbb/co_context.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/co_context.h`
- Purpose: platform abstraction for resumable-task coroutines, implemented with helper threads, Windows fibers, or POSIX `ucontext` depending on configuration.
- Important symbols/configuration: `coroutine_type`, `co_context`, `create_coroutine`, `swap_coroutine`, `destroy_coroutine`, `co_local_wait_for_all`.
- Dependencies/integration role: gated by `__TBB_RESUMABLE_TASKS`; uses `governor` thread-data handoff, OS threading APIs, or guarded mmap stacks.
- Risks/study notes: behavior and performance vary sharply by backend; `ucontext` is deprecated on macOS, thread-backed coroutines are much heavier, and the code is sensitive to thread-data ownership during swaps.
