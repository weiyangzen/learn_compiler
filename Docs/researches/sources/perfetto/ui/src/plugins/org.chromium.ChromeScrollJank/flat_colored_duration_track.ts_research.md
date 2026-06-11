# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/flat_colored_duration_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/flat_colored_duration_track.ts`
- Purpose: generic helper to visualize intervals as flat slices colored by duration magnitude.
- Important symbols: `createFlatColoredDurationTrack(trace, uri, sqlSrc)`, log2-based color normalization over approximately 4–32 ms, inline anonymous details panel.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, color utilities, and common tree/timestamp/duration widgets.
- Risks/study notes: input SQL must return `id`, `ts`, `dur`; negative/null durations are not explicitly guarded before `Math.log2`, only clamped after `Math.max(..., 1)`. Reused for VSync/input delta tracks in the main plugin.
