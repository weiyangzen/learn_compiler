# Research: sources/perfetto/src/trace_processor/core/common/op_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/op_types.h`
- Declares type tags for supported filter operations in dataframe/query planning.
- Important symbols: `Eq`, `Ne`, `Lt`, `Le`, `Gt`, `Ge`, `Glob`, `Regex`, `IsNotNull`, `IsNull`, `In`, `Op`.
- Dependencies: `core::TypeSet`.
- Integration role: operation taxonomy for templated filter/planner code.
- Risks/study notes: purely declarative; semantic implementation lives elsewhere.
