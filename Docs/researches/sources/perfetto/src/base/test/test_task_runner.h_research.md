# Research: sources/perfetto/src/base/test/test_task_runner.h

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/test_task_runner.h`
Declares the `TestTaskRunner` utility and its testing-oriented extensions over the `TaskRunner` interface. Integration role is providing deterministic harness control for units that depend on asynchronous scheduling. Study point: implementation choice is `MaybeLockFreeTaskRunner`, so tests using this wrapper inherit whichever backend that typedef resolves to.
