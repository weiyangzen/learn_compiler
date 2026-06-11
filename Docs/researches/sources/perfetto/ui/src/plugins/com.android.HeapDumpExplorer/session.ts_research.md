# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/session.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/session.ts`
Purpose: mutable controller for per-trace Heap Dump Explorer state: active dump, nav state, overview cache, dynamic tabs, and flamegraph panel state. Important symbols: `HeapDumpExplorerSession`, `navigateWithTabs`, `syncFromSubpage`, `openFlamegraph`, `syncInstanceTabFromNav`, `openFlamegraphPivotedAt`, `loadOverview`, internal reset/switch methods, `autoNavigated` hint flag. Dependencies: Mithril redraws, `Trace`/`Engine`, setting object, query helpers, flamegraph metric constants, `flamegraphQuery`. Integration role: owns UX behavior across all HDE views and is the only place coordinating dump switching with tab invalidation and route updates. Risks/study notes: many methods mutate arrays/ids directly and rely on redraw side effects; flamegraph tab identity ignores dump in duplicate detection after optional dump switch, which is intentional but worth understanding; `loadOverview` pins active dump at fetch start to avoid stale display, a pattern missing from some other async paths.
