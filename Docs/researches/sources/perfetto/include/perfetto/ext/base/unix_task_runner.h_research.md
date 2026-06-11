# Research: sources/perfetto/include/perfetto/ext/base/unix_task_runner.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/unix_task_runner.h`
Purpose: current-thread task runner with immediate tasks, delayed tasks, and FD watch integration. Important symbols: `UnixTaskRunner`, `Run`, `Quit`, `PostTask`, `PostDelayedTask`, `AddFileDescriptorWatch`, `AdvanceTimeForTesting`, `QuitCalled`, and `MaybeRtMutex`-protected queues/maps. Dependencies/integration: uses `EventFd`, `thread_utils`, `thread_checker`, and platform-specific `poll`/wait handles. Risks/study: task/thread affinity assumptions are documented, and this is the non-lock-free scheduler implementation behind `MaybeLockFreeTaskRunner` fallback.
