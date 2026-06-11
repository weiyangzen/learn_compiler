# Research: sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table_unittest.cc`
Purpose: validates class/member translation and default-package fallback behavior.

Important symbols/configuration:
- Covers empty table, single-package translation, multiple-package ambiguity, and member lookup.

Dependencies/integration:
- Uses interned strings from `TraceStorage`, but otherwise isolates the table.

Risks/study notes:
- The multiple-insert test documents that package-less translation uses only the first inserted package.
- There is no coverage for duplicate insertion rejection beyond implicit behavior.
