# Research: sources/perfetto/ui/src/components/tracks/visualized_args_track.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/visualized_args_track.ts`
- Purpose: specialized slice track factory for “visualized args” overlays derived from `slice` + `args`.
- Important symbols/config: `createVisualizedArgsTrack()` builds a materialized `SliceTrack` querying `args.display_value as name`, filters by `track_id`, uses `ThreadSliceDetailsPanel`, and computes `fillRatio` from `thread_dur / dur`.
- Dependencies: `SliceTrack.createMaterialized`, `SourceDataset`, `BigintMath.ratio`, `clamp`, `Button`, `Icons.Close`.
- Integration role: converts an argument key into a reusable per-track visualization inserted near existing thread slice tracks.
- Risks: SQL interpolates `argName` directly into the query string; safety depends on trusted upstream values. `fillRatio` only handles positive `dur` and non-null `thread_dur`, otherwise defaults to 1.
- Study notes: materialization is sensible here because the raw query joins `slice` and `args`; precomputing avoids repeated join cost during timeline rendering.
