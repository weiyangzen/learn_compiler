# Research: sources/perfetto/ui/src/components/tracks/range_sharer.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/range_sharer.ts`
- Purpose: per-trace cache for sharing y-axis min/max ranges across related counter tracks.
- Important symbols: `RangeSharer.getRangeSharer()`, `share()`, `RangeSharingParams`, `traceToRangeSharer`.
- Dependencies/integration: keyed by `yRangeSharingKey` plus `yMode`, `yDisplay`, and `chartHeightSize`, and used by `CounterTrack`.
- Risks/study notes: shared ranges only expand over time and are never explicitly cleared except when the `Trace` is garbage-collected; `yDisplay` is typed as generic `string`, so compile-time strictness is looser than in `CounterTrack`.
