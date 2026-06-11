# Research: sources/perfetto/ui/src/plugins/com.android.CreateTrackHierarchyFromNames/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.CreateTrackHierarchyFromNames/index.ts`
- Purpose: duplicates tracks whose names contain ` -> ` into a synthetic hierarchical tree based on the name path.
- Key symbols: `NESTING_SEPARATOR`, `createTrackHierarchyFromNames()`, `organizeTrack()`, `_nodeCache`, `lookupTrackGroupOrCreate()`.
- Dependencies: `TrackNode`, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`.
- Integration role: post-processes the existing workspace tree to make flat name conventions navigable without altering original track registrations.
- Risks/study notes: it clones nodes instead of moving them, so tracks appear twice; cloned nodes reuse the same `uri`; cache is per start node plus joined path string, which is sufficient for this naming scheme but does not dedupe across parents.
