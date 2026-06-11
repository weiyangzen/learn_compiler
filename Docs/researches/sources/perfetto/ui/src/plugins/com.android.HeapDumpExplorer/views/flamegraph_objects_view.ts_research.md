# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/flamegraph_objects_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/flamegraph_objects_view.ts`
Purpose: object list for a selected flamegraph path-hash set, reused both as tab content and count source. Important symbols: exported `flamegraphQuery`, `initDataSource`, `lastPathHashes` change detection, fallback empty-state copy when no selection exists. Dependencies: path-hash helper tables, `SQL_PREAMBLE`, DataGrid SQL widgets, shared renderers. Integration role: bridge from flamegraph class-tree selection into concrete heap objects; `session.openFlamegraph` also uses `flamegraphQuery` to precompute tab counts. Risks/study notes: query does not dump-filter directly and assumes selected path hashes correspond to the active dump/tree; `pathHashes` changes recreate the data source, but other prop changes do not.
