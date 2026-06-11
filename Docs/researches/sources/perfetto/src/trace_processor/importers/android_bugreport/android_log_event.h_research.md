# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.h`
- Purpose: defines the normalized `AndroidLogEvent` payload sent through `TraceSorter`.
- Important symbols: `Format` enum, `DetectFormat`, `IsAndroidLogcat`, and equality operator used by deduplication; payload stores `pid`, `tid`, priority enum value, and interned `tag`/`msg`.
- Integration role: this is the ABI-like event object shared between tokenizer/reader, sorter, deduper, and parser.
- Risks/study notes: equality deliberately ignores timestamp, which is required for same-ms dedupe logic elsewhere.
