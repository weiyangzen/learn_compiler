# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_track.ts`
- Purpose: renderer for jank-interval slices.
- Important symbols: `UNKNOWN_SLICE_NAME`, `JANK_SLICE_NAME`, SQL name construction combining cause and subcause, color selection based on substage if present.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, `JANK_COLOR`, `getColorForSlice`, and `ScrollJankV3DetailsPanel`.
- Risks/study notes: string parsing for color choice depends on the `"::"` separator and `" Jank"` suffix, so naming convention changes would break coloring semantics.
