# Research: sources/perfetto/src/base/test/test_task_runner.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/test_task_runner.cc`
Implements `TestTaskRunner`, a higher-level testing wrapper around `MaybeLockFreeTaskRunner` that can run until idle, until checkpoints, or after simulated time advance. Key symbols are `RunUntilIdle`, `QuitIfIdle`, `RunUntilCheckpoint`, `CreateCheckpoint`, and `AdvanceTimeAndRunUntilIdle`. Risks/study notes: `Run()` is intentionally non-returning because it loops forever over underlying `Run()`, checkpoint failures are fatal, and all methods enforce single-threaded use via `ThreadChecker`.
