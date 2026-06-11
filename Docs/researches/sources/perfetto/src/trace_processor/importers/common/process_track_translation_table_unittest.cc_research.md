# Research: sources/perfetto/src/trace_processor/importers/common/process_track_translation_table_unittest.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/process_track_translation_table_unittest.cc`
Tests identity-on-miss and correct mapped-name lookup using a standalone `TraceStorage`. Integration role is narrow regression protection for the translation table contract. Study note: tests cover only single-rule behavior, not overwrite or lifetime edge cases.
