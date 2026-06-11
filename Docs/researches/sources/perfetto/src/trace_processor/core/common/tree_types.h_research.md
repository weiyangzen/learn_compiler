# Research: sources/perfetto/src/trace_processor/core/common/tree_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/tree_types.h`
- Small header for tree-related shared constants and aggregation op enums.
- Important symbols: `kNullParent`, `PropagateAggOp`.
- Dependencies: standard integer/limits headers.
- Integration role: common vocabulary for tree-based dataframe/core structures.
- Risks/study notes: enum includes order-sensitive ops like `kFirst`/`kLast`, unlike commutative aggregations elsewhere.
