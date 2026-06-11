# Research: sources/perfetto/src/android_stats/statsd_logging_helper.h

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_stats/statsd_logging_helper.h`
- Purpose: declares the statsd logging helper API and documents that it is active only for in-tree Android builds.
- Important symbols: `MaybeLogUploadEvent` with default empty `trigger_name`, and `MaybeLogTriggerEvent`.
- Dependencies/integration/risks/study notes: callers can invoke these unconditionally because the implementation is platform-gated to no-op elsewhere; that simplifies integration but can hide missing Android-tree linkage during testing.
