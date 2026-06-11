# Research: sources/perfetto/protos/perfetto/trace/translation/translation_table.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/translation/translation_table.proto`
Purpose: defines rule tables for dehashing/deobfuscating names during trace analysis. Important symbols: `TranslationTable` oneof with `ChromeHistorgramTranslationTable`, `ChromeUserEventTranslationTable`, `ChromePerformanceMarkTranslationTable`, `SliceNameTranslationTable`, `ProcessTrackNameTranslationTable`, `ChromeStudyTranslationTable`. Integration role: `TracePacket.translation_table`. Risks/study: oneof means each packet carries one table type; note the typo in `ChromeHistorgramTranslationTable` is part of the visible ABI.
