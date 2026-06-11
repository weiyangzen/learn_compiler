# Research: sources/perfetto/ui/src/plugins/com.google.PixelCpmTrace/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PixelCpmTrace/index.ts`
Purpose: materializes counter tracks for Pixel Central Power Manager tracks and groups them in the workspace. Key symbols: query over `track` with `type = 'pixel_cpm_trace'`, `CounterTrack.createMaterialized(...)`, and group node `Central Power Manager`. Dependencies/integration: uses `COUNTER_TRACK_KIND`, track tags, and `extract_arg(dimension_arg_set_id, 'name')` for display names. Risks/study notes: URI names come from raw track names; no special handling for duplicate names or empty result sets beyond not adding the group.
