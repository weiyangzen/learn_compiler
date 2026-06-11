# Research: sources/perfetto/src/base/thread_task_runner.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/thread_task_runner.cc`
Implements `ThreadTaskRunner`, which owns a dedicated worker thread running a `MaybeLockFreeTaskRunner`, with synchronous startup handshake and RAII shutdown/join. Important symbols are constructor startup synchronization, `RunTaskThread`, `PostTaskAndWaitForTesting`, and forwarding methods. Risks/study points: destructor always joins, move operations null out the source runner pointer, and initialization depends on posting an initializer task into the newly created runner before main thread proceeds.
