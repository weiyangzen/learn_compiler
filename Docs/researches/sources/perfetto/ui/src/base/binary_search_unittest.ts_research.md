# Research: sources/perfetto/ui/src/base/binary_search_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/binary_search_unittest.ts`
- Purpose: verifies the exact semantics of the four binary-search APIs.
- Important coverage: empty arrays, singletons, insertion edges, duplicate ranges, `Float64Array` support, and `searchSegment` behavior on repeated values.
- Dependencies: imports `search`, `searchEq`, `searchRange`, `searchSegment`.
- Integration role: locks down the nonstandard return semantics, especially half-open range behavior and “last `<= needle`” indexing.
- Risks: no bigint cases despite bigint support in implementation; no explicit optRange tests for `searchEq`/`searchRange`.
- Study notes: for duplicates, `searchSegment([1,2,2,3],2)` returns `[2,3]`, i.e. last equal and next larger, not first equal.
