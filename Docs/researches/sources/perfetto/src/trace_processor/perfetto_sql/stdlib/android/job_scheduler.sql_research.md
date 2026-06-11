# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/job_scheduler.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/job_scheduler.sql`
Purpose: extracts job scheduler slices from `system_server` ATrace into a typed table. Key symbols: `android_job_scheduler_events`, with job metadata parsed from `slice.name` and `process_track.name = 'JobScheduler'`. Integration role: provides a legacy/ATRace-based job view distinct from statsd-atom state tracking. Risks/study: all semantics are string-derived from `*job*` slices, so format drift or missing ATrace categories directly breaks coverage.
