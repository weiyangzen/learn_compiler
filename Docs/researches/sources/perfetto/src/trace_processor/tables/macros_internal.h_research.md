# Research: sources/perfetto/src/trace_processor/tables/macros_internal.h

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/macros_internal.h`
Purpose: defines the C++ base type used for strongly typed table IDs. Important symbols: `struct BaseId` with explicit `uint32_t value`, equality/ordering operators, and `PerfettoHashValue` support; trivial destruction is enforced with `static_assert`. Dependencies: only standard headers and Perfetto namespace conventions. Integration role: underpins typed column/id machinery used by generated table code, allowing derived IDs to behave like compact POD values in columns and hash tables. Risks/study notes: ordering is purely by numeric value, and the trivial-destruction contract suggests inheritance is used broadly and must remain cheap/ABI-stable.
