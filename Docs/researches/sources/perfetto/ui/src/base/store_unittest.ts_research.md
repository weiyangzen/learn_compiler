# Research: sources/perfetto/ui/src/base/store_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/store_unittest.ts`
Purpose: specifies root/sub-store mutation, immutability behavior, missing-path handling, migration, and chained sub-store behavior. Important coverage: batch edits, large edit counts, root-to-substore synchronization, undefined backing state, and write-through failure tolerance. Study note: one skipped test documents a known limitation around preserving unrelated nested references after root-level updates.
