# Research: sources/perfetto/ui/src/base/resizable_array_buffer_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/resizable_array_buffer_unittest.ts`
Purpose: validates append/clear correctness and deterministic bulk merging under varied batch sizes. Important coverage: random-but-reproducible data assembly via `pseudoRand`. Study note: tests emphasize logical concatenation correctness more than capacity-growth internals.
