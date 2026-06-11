# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/array.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/array.h`
- Purpose: minimal aliases for typed arrays exchanged between SQL and C++.
- Important symbols: `IntArray`, `DoubleArray`, `StringArray`.
- Dependencies: only STL containers/types.
- Integration role: reused by higher-level container types such as `RowDataframe`.
- Risks/study notes: no wrapper metadata or type tag here, so type identity is compile-time only; callers need external agreement on semantics.
