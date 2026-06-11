# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/slice_tracks.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/slice_tracks.ts`
- Purpose: declarative schema map for trace-processor slice-track types, with grouping, optional display-name rewriting, and rich descriptions.
- Important symbols: `SLICE_TRACK_SCHEMAS`, `SliceTrackGroupSchema`, optional `displayName` and `description` hooks.
- Dependencies: `StandardGroup` typing, Mithril, `Anchor`/`Icons` for ART docs link.
- Integration role: consumed by `TraceProcessorTrackPlugin.addSlices()` to decide which slice-like tracks to create and how to present them.
- Risks: display/description text is hardcoded and may drift from engine semantics. The ART description notes performance distortion; useful domain guidance is embedded here rather than in docs.
