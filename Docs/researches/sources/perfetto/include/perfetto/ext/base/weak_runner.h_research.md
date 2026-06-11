# Research: sources/perfetto/include/perfetto/ext/base/weak_runner.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/weak_runner.h`
Purpose: task-posting helper that invalidates posted closures when the owner is destroyed. Important symbols: `WeakRunner`, `PostTask`, `PostDelayedTask`, `task_runner()`, and internal shared `destroyed_` flag. Integration role: lighter-weight alternative to hand-rolling weak-post wrappers for self-owned async tasks. Risks/study: destruction only guards execution, not concurrent calls to `PostTask` itself; caller must keep the `WeakRunner` alive while posting.
