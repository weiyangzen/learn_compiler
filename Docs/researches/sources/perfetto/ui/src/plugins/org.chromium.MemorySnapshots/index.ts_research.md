# Research: sources/perfetto/ui/src/plugins/org.chromium.MemorySnapshots/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.MemorySnapshots/index.ts`
- Purpose: plugin that opens a persistent tab showing hierarchical memory snapshot nodes in a `DataGrid`.
- Important symbols: `UI_SCHEMA`, `createMemorySnapshotSchema(snapshotId)`, `SnapshotTab`, `MemorySnapshotsTab`, `renderSize()`, tab URI `org.chromium.MemorySnapshotsTab`.
- Dependencies/integration: uses `SQLDataSource`, datagrid schema APIs, `DetailsShell`, `Select`, and trace tabs API; queries `process_memory_snapshot`, `memory_snapshot_node`, `process`, and raw `args`.
- Risks/study notes: `loadSnapshots()` is invoked from `view()` and mutates component state asynchronously without visible redraw coordination, which may be fragile depending on Mithril integration. Snapshot-specific SQL schema is recreated per selected snapshot and supports parameterized arg extraction, which is the main implementation idea to study.
