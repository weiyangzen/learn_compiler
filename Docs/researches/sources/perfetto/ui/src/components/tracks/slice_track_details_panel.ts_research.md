# Research: sources/perfetto/ui/src/components/tracks/slice_track_details_panel.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/slice_track_details_panel.ts`
- Purpose: fallback details panel for `SliceTrack` when callers do not provide a custom panel.
- Important symbols/config: `SliceTrackDetailsPanel<T extends RowSchema>` renders `ID`, `Start time`, and `Duration` specially, then iterates `dataset.schema` keys excluding `id/ts/dur` and formats values with `sqlValueToReadableString`.
- Dependencies: Mithril UI widgets (`DetailsShell`, `GridLayout`, `Section`, `Tree/TreeNode`), trace-aware time/duration widgets (`Timestamp`, `DurationWidget`), `Time.fromRaw`, and `exists`.
- Integration role: used by `SliceTrack.detailsPanel()` as the default inspector surface for arbitrary dataset-backed tracks.
- Risks: only schema-declared fields are listed in the generic loop, so computed/extra row properties outside `dataset.schema` are ignored. Ordering is schema key order, not curated UX order.
- Study notes: the panel is intentionally “better than nothing”; it preserves dataset genericity rather than domain semantics.
