# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/ThreadPool.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ThreadPool.h`
- Purpose: minimal FIFO worker pool built on `WorkQueue<std::function<void()>>`.
- Important symbols/deps: constructor spawns `numThreads` workers; destructor calls `tasks_.finish()` then joins; `add()` pushes jobs.
- Risks/study notes: jobs cannot be move-only because they are type-erased as `std::function<void()>`. Shutdown semantics allow pending queued jobs to finish, but tasks added after/during teardown are dropped via queue `finish()` behavior.
