# Research: sources/perfetto/src/android_internal/statsd_logging.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/statsd_logging.cc`
Thin wrappers around generated statslog atoms. `StatsdLogUploadEvent` writes `PERFETTO_UPLOADED`; `StatsdLogTriggerEvent` writes `PERFETTO_TRIGGER`, both carefully matching expected field order. Integration role is logging Perfetto-specific telemetry into Android statsd. Risk: atom field order is manual and must stay synchronized with generated atom definitions.
