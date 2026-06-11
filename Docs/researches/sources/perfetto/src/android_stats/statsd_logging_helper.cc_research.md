# Research: sources/perfetto/src/android_stats/statsd_logging_helper.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_stats/statsd_logging_helper.cc`
- Purpose: conditionally forwards Perfetto upload/trigger events into Android internal statsd logging functions.
- Important symbols: `MaybeLogUploadEvent` and `MaybeLogTriggerEvent`; Android builds use `PERFETTO_LAZY_LOAD` to resolve `android_internal::StatsdLog*` functions at runtime, non-Android builds compile no-op versions.
- Dependencies/integration/risks/study notes: depends on build flags plus lazy-loaded internal symbols, so failure to load just drops logs without surfacing errors. This keeps non-Android builds linkable but makes observability best-effort.
