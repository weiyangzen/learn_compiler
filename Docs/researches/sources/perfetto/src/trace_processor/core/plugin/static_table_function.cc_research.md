# Research: sources/perfetto/src/trace_processor/core/plugin/static_table_function.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/plugin/static_table_function.cc`
Purpose: provides out-of-line virtual destructors for `StaticTableFunction` and `StaticTableFunction::Cursor`. This keeps vtable emission centralized and the interface header lighter.

Dependencies are only `registration.h`. Integration role: minor linkage support for the plugin target. Risks are negligible. Study notes: presence of this file confirms `StaticTableFunction` is intended as a stable polymorphic boundary.
