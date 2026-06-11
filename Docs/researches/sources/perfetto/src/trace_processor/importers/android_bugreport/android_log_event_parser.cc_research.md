# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event_parser.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event_parser.cc`
- Purpose: terminal parser stage for `AndroidLogEvent`; inserts parsed events into `android_log` storage.
- Important symbols: `Parse` fills `tables::AndroidLogTable::Row`, resolves `utid` through `process_tracker`, and copies priority/tag/message.
- Dependencies/integration: depends on `TraceProcessorContext::process_tracker` and `storage`; meant to run under `TraceSorter`.
- Risks/study notes: thread/process identity is inferred only from `(tid,pid)` at parse time, so upstream parsing errors directly affect log table linkage.
