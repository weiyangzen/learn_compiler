# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/index.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/index.ts`
Purpose: Perfetto plugin entrypoint registering Heap Dump Explorer only when heap-graph tables exist. Important symbols/config: plugin `id`, dependency on `HeapProfilePlugin`, trace setting `com.android.HideHeapDumpExplorerDefaultChangedHint`, `onTraceLoad`, default-open gate using `HeapProfilePlugin.openHeapDumpExplorerByDefaultFlag` plus `traceHasTimelineData`. Dependencies: `Trace`, `zod`, query-result decoder `NUM`, shared `HeapDumpExplorerSession`, page/sidebar/plugin APIs. Integration role: creates a single per-trace session, loads dumps, registers `/heapdump` page, wires flamegraph node-selection callbacks from heap profile plugin, and adds sidebar navigation. Risks/study notes: feature silently disables if `heap_graph_object` is empty; default navigation behavior depends on another plugin’s flag and timeline availability; session lifetime is trace-scoped, so cross-trace state persistence is intentionally absent.
