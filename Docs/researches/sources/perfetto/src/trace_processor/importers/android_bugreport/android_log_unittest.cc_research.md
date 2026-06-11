# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_unittest.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_unittest.cc`
- Purpose: exercises parsing for persistent logs, full-date logs, mixed date formats, bugreport layout, and dedupe behavior.
- Important symbols/config: builds a near-real `TraceProcessorContext`, uses `EventParserMock` as a sorter sink, and checks exact timestamps with `base::MkTime`.
- Dependencies/integration: validates `AndroidLogReader`, `BufferingAndroidLogReader`, and `DedupingAndroidLogReader` against `stats::android_log_num_failed`.
- Risks/study notes: tests confirm parser support for variable fractional precision and for tags containing colons; they do not cover timezone deferral or malformed input recovery in depth.
