# Research: sources/perfetto/include/perfetto/ext/base/periodic_task.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/periodic_task.h`
Purpose: helper for recurring or one-shot scheduled tasks on a `TaskRunner`. Important symbols: `PeriodicTask`, `Args`, `Start`, `Reset`, optional suspend-aware timerfd mode, `generation_` cancellation token, and `WeakPtrFactory` for safe reposting. Dependencies/integration: uses `ScopedPlatformHandle`, `ThreadChecker`, and task-runner-delayed scheduling. Risks/study: lifetime/cancellation correctness is the main concern; one-shot mode and suspend-aware behavior are platform-dependent.
