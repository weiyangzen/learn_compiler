# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/types.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/types.ts`
Purpose: shared domain model for heap explorer data returned by queries and consumed by views. Important symbols: `OverviewData`, `InstanceRow`, `InstanceDetail`, `PrimOrRef`, `BitmapListRow`, `StringListRow`, duplicate-group interfaces. Dependencies: none beyond TS typing. Integration role: stabilizes data contracts across the plugin, especially nullable enrichment fields (`reachable*`) and rich object-detail payloads. Risks/study notes: many fields are optional or nullable because enrichment is asynchronous and source formats differ; callers must handle absent bitmap/string/array data and not assume HPROF-only fields exist.
