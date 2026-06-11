# Research: sources/perfetto/ui/src/base/binary_search.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/binary_search.ts`
- Purpose: generic binary-search helpers over sorted `ArrayLike<number | bigint>` inputs.
- Important symbols: `search` returns last index `<= needle`; `searchEq` returns exact-match half-open range; `searchRange` returns enclosing half-open range; `searchSegment` returns neighbor indices around a needle.
- Dependencies: no external imports; relies on recursive private helpers `searchImpl` and `searchRangeImpl`.
- Integration role: reusable lookup primitive for sorted trace/timeline arrays and typed arrays.
- Risks: assumes sorted ascending input and homogeneous numeric type; `searchRangeImpl` linearly expands duplicate runs after an equality hit, so worst-case duplicate blocks degrade from logarithmic to linear.
- Study notes: `Range` is typed as `[number, number]` but semantically varies between half-open ranges and neighbor pairs depending on API.
