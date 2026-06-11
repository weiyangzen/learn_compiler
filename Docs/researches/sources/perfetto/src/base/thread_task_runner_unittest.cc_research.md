# Research: sources/perfetto/src/base/thread_task_runner_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/thread_task_runner_unittest.cc`
Tests that `ThreadTaskRunner` starts live, keeps all tasks on one dedicated thread, preserves runner identity across moves, and destroys queued tasks on the worker thread. Integration role is regression coverage for ownership and destructor-thread affinity. Study point: the destructor-thread test relies on delayed task destruction semantics of `MaybeLockFreeTaskRunner`, which is a subtle lifecycle contract.
