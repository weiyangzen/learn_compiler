# Research: sources/perfetto/include/perfetto/ext/base/thread_task_runner.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/thread_task_runner.h`
Purpose: owns a dedicated thread running a `MaybeLockFreeTaskRunner`. Important symbols: `ThreadTaskRunner::CreateAndStart`, `PostTaskAndWaitForTesting`, `GetThreadCPUTimeNsForTesting`, `GetThreadIdForTesting`, and `get()`. Dependencies/integration: proxies the `TaskRunner` interface while ensuring runner construction/destruction happen on the task thread. Risks/study: callers must not call `Quit()` on the exposed underlying runner pointer; shutdown ownership is centralized in this wrapper.
