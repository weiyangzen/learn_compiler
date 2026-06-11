# Research: sources/perfetto/src/base/unix_task_runner.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/unix_task_runner.cc`
- Purpose: event loop implementation for `UnixTaskRunner`, multiplexing immediate tasks, delayed tasks, and file-descriptor watches over `poll()` or `WaitForMultipleObjects()`.
- Important symbols/config: `Run()` drives the main loop; `WakeUp()` uses internal `event_`; `UpdateWatchTasksLocked()` rebuilds `poll_fds_`; `PostFileDescriptorWatches()` posts callbacks and suppresses duplicate readiness; `RunFileDescriptorWatch()` re-enables watched descriptors after callback scheduling.
- Dependencies/integration: uses `perfetto/ext/base/unix_task_runner.h`, `watchdog` guard hooks, platform blocking annotations, `MaybeRtMutex`, and the `TaskRunner` interface contract.
- Risks/study notes: correctness depends on thread affinity (`PERFETTO_DCHECK_THREAD`), careful lock boundaries, and OS-specific pending-watch handling. On Unix, negative fds temporarily disable `poll`; on Windows, fairness is manual because wait APIs surface only one signaled handle.
