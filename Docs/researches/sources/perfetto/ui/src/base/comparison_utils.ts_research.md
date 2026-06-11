# Research: sources/perfetto/ui/src/base/comparison_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/comparison_utils.ts`
- Purpose: comparison and sorting helpers for generic and heterogeneous values.
- Important symbols: `ComparisonFn`, `SortDirection`, `comparingBy`, `withDirection`, `SortableValue`, `compareUniversal`.
- Dependencies: `isString` from `object_utils`.
- Integration role: standardized sorting behavior for table/grid-like UI data.
- Risks: `SortableValue` includes `bigint`, but `compareUniversal` has no bigint-specific same-type branch; bigint falls through to mixed-kind ordering. `columnTypeKind` also treats bigint as the final catch-all bucket with `Uint8Array`.
- Study notes: `compareUniversal` imposes a type ordering: `undefined < null < number < string < Uint8Array/other`.
