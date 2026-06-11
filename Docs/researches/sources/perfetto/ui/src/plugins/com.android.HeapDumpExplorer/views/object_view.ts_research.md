# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/object_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/object_view.ts`
Purpose: detailed inspector for one object, including bitmap preview/download, paths to root, size summary, class metadata, fields/array elements, reverse refs, dominated children, and flamegraph pivot actions. Important symbols: row adapters (`instanceRowToRow`, `fieldRowToRow`, `arrayElemToRow`), schemas for size/instance/field/array tables, async `fetchData` with `fetchSeq` staleness guard, `openInFlamegraph`, class-hierarchy helpers. Dependencies: heavy use of `queries.getInstance` and enrichment helpers, shared UI components (`Section`, `InstanceLink`, `PrimOrRefCell`, `BitmapImage`), clipboard/download/browser APIs. Integration role: deepest drilldown surface in the explorer and the place where most query richness becomes user-visible. Risks/study notes: many sections render partially before enrichment completes; `getInstance` result shape must stay consistent with multiple derived grids/actions; array byte download only works for raw primitive-array blobs, while bitmap download uses already-decoded image payloads.
