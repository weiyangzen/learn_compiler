# Research: sources/perfetto/src/base/task_runner_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/task_runner_unittest.cc`
Large typed test suite for both task-runner implementations, covering immediate/delayed ordering, cross-thread posting, fd watches, fairness, idleness, rerun behavior, stress, and several lock-free-runner-specific allocator/hash properties. This file effectively defines the required TaskRunner contract for alternate implementations. Risks/study points: tests assume deterministic FIFO semantics for same-time queued tasks, fd-watch behavior is expected to be fair and non-starving, and `IsIdleForTesting` must account for pending fd events as well as queued closures.
