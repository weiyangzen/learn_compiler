# Research: sources/perfetto/ui/src/components/sql_utils/slice.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/slice.ts`
- Purpose: loads slice rows, enriches them with thread/process/args metadata, and can reconstruct descendant trees.
- Important symbols: `SliceDetails`, `getSliceFromConstraints()`, `getSlice()`, `SliceTreeNode`, `getDescendantSliceTree()`, `getUtidAndUpid()`.
- Dependencies/integration: queries `slice`, resolves track-linked `utid`/`upid` via `track.dimension_arg_set_id`, and calls `getArgs()`, `getThreadInfo()`, `getProcessInfo()`.
- Risks/study notes: enrichment is query-heavy and per-row async; descendant-tree assembly assumes parent slices are present in the filtered descendant set; negative duration slices skip the upper-bound time filter.
