# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/json_handler.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/json_handler.ts`
- Purpose: canonical serializer/deserializer for Data Explorer graph state, including node graph topology, node attrs, layout/labels, backward-compat migrations, and JSON export/download helpers.
- Important symbols: serialized types `SerializedNode`, `SerializedGraph`; helpers `serializeNode`, `normalizeLayoutCoordinates`, `legacyDeserializeType`, `migrateColumnList`, `migrateNodeState`, `createNodeInstance`; main APIs `serializeState`, `deserializeState`, `downloadJsonFile`, `exportStateAsJson`, `importStateFromJson`.
- Dependencies: graph/node core (`QueryNode`, `NodeType`, `ensureCounterAbove`, `getAllNodesUtil`, `nodeRegistry`, `restoreLegacySecondaryInputs`), SQL-type parsing (`parsePerfettoSqlTypeFromString`), and runtime dependencies `Trace`/`SqlModules`.
- Integration role: foundational persistence mechanism reused by history snapshots, file import/export, tab duplication, localStorage/permalink persistence, and graph loading. It also embeds migration logic so old saved graphs can still hydrate against current node schemas.
- Risks: serialization stores raw `node.attrs`, so node classes must keep attrs JSON-safe except for special-cased `_trace` and `bigint`. `bigint` values are stringified during `serializeState`, but other code paths sometimes coerce them to `Number`, so type consistency across persistence surfaces may vary. Deserialization trusts node descriptors heavily; malformed but shape-valid node state can still fail later in node-specific hooks.
- Study notes: connection restoration is deliberately graph-level now (`primaryInputId`, `secondaryInputIds`, `innerNodeIds`) with fallbacks for legacy per-node fields. The two-phase `postDeserialize` / `postDeserializeLate` pass is central to restoring nodes whose derived state depends on other nodes already being fully reconstructed.
