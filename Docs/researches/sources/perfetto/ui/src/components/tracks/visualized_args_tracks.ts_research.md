# Research: sources/perfetto/ui/src/components/tracks/visualized_args_tracks.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/visualized_args_tracks.ts`
- Purpose: enumerates relevant tracks for an argument and inserts corresponding visualized-arg tracks into the workspace.
- Important symbols/config: `addVisualizedArgTracks()` queries distinct `track_id`, registers each renderer, creates `TrackNode` labeled with the arg and chip `arg`, and wires `onClose` to remove all tracks added for that argument.
- Dependencies: `uuidv4`, `Trace`, `TrackNode`, `SLICE_TRACK_KIND`, `createVisualizedArgsTrack`.
- Integration role: workspace orchestration layer around the track factory above.
- Risks: SQL also interpolates `argName` directly. Track insertion depends on finding an existing slice track with matching `trackIds`; if none exists, the renderer is still registered but no workspace node is added. `onClose` removes UI nodes, but renderer lifecycle cleanup is not shown here.
- Study notes: insertion is “before corresponding thread slice track”, so the UX is intentionally contextual rather than adding tracks to a global group.
