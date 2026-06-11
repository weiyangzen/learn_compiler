# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/heap_dump_page.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/heap_dump_page.ts`
Purpose: top-level Mithril page shell for Heap Dump Explorer, handling dump selection, tab construction, route sync, and loading state. Important symbols: `fgTabKey`/`instanceTabKey` and parsers encode closable dynamic tab identity; `activeTabKey`, `handleTabChange`, `handleTabClose`, `buildTabs`, `renderDumpSelector`, `HeapDumpPage.oncreate/onremove/view`. Dependencies: session APIs (`navigate`, tab/open/close methods, overview cache, flamegraph state), many view components, `Tabs`, `PopupMenu`, `Spinner`, `Time`, `formatDuration`. Integration role: bridges URL subpage/session state into concrete tabs and ensures Mithril remounts SQL-backed views on dump change via `tabsKey = upid:ts`. Risks/study notes: `syncFromSubpage` is called every render so route/session divergence handling matters; dump switches reset keyed tab subtree intentionally; dynamic object/flamegraph tabs depend on session consistency for labels/counts and may navigate to fallback views if active ids go stale.
