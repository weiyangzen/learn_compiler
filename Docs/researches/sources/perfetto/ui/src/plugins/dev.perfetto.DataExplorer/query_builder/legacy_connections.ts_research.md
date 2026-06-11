# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/legacy_connections.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/legacy_connections.ts`
- Purpose: backward-compatibility adapter for old serialized graphs where secondary-input IDs lived inside node-local state instead of graph-level fields.
- Important symbols: `LegacyConnectionSpec`, `LEGACY_SECONDARY_INPUT_SPECS`, `restoreLegacySecondaryInputs`.
- Dependencies: `NodeType`, `QueryNode`, caller-provided `allNodes` map.
- Integration role: deserialization helper for migration from older save formats.
- Risks: only secondary inputs are restored here; if legacy shapes drifted beyond these known field names, restoration silently skips unknown data. It clears existing secondary connections before restoring.
- Study notes: supports three legacy patterns: sequential arrays, single named field, or multiple named fields bound to fixed ports.
