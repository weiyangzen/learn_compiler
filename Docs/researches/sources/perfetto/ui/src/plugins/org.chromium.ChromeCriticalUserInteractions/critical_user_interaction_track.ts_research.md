# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/critical_user_interaction_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/critical_user_interaction_track.ts`
- Purpose: builds a slice track over the `chrome_interactions` table with type-specific details panels.
- Important symbols: `createCriticalUserInteractionTrack(trace, uri)`, `SourceDataset` schema (`id`, `ts`, `dur`, `name`, `scopedId`, `type`), SQL `hash(type, scoped_id) AS id`, `detailsPanel` switch on `row.type`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, Chrome CUI details panels, and trace-processor SQL tables.
- Risks/study notes: synthetic `id` is required because `scoped_id` is not unique; any hash collision would misidentify slices, though likely rare. Fallback uses generic table-backed details.
