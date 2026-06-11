# Research: sources/perfetto/src/trace_processor/core/common/sort_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/sort_types.h`
- Declares sort-state tags and sort direction enum for column metadata.
- Important symbols: `IdSorted`, `SetIdSorted`, `Sorted`, `Unsorted`, `SortState`, `SortDirection`.
- Dependencies: `TypeSet`, `<cstdint>`.
- Integration role: metadata contract for optimizer/planner/storage specialization.
- Risks/study notes: `SetIdSorted` has a nontrivial invariant (“first occurrence at index == value”) that downstream algorithms must understand precisely.
