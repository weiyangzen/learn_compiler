# Research: sources/perfetto/ui/src/public/workspace.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/workspace.ts`
- Purpose: in-memory workspace/tree model for track layout, grouping, indexing, pinning, and cloning.
- Important symbols: `WorkspaceManager`, `TrackNode`, `Workspace`, session-unique id generation, child insertion/removal/index propagation methods.
- Integration role: underpins the visible track hierarchy and pinned-track area; many plugins build `TrackNode` trees against this API.
- Risks: mutable tree/index bookkeeping is intricate. `Workspace.getTrackByUri` uses a linear search over `tracks.flatTracks` rather than the URI map used inside `TrackNode`, which may matter at scale. Comments contain a few direction/name mismatches (`addChildLast`/`start`, `addChildFirst`/`end`).
