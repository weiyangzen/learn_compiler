# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/test/ThreadPoolTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/ThreadPoolTest.cpp`
- Purpose: tests thread-pool ordering, completion-on-destruction, and behavior when a task adds work during shutdown.
- Important symbols/deps: single-thread FIFO ordering check; multi-thread completion count; `AddJobWhileJoining` asserts a late-added task does not execute.
- Risks/study notes: the last test documents an important shutdown contract: tasks enqueued after `finish()` may be silently discarded.
