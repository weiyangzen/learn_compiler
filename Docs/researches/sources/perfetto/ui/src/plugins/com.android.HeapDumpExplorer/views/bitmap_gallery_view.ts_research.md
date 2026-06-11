# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/bitmap_gallery_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/bitmap_gallery_view.ts`
Purpose: richer bitmap-focused view combining summary stats, lazily loaded image cards, optional root-path overlays, and tabular breakdowns for bitmaps with/without pixel data. Important symbols: `bitmapRowToRow`, `makeBitmapListSchema`, `BitmapCard` with `IntersectionObserver`, `PathMode`, `fetchPaths`, nav filter `filterKey`. Dependencies: `queries.getBitmapList/getBitmapPixels/fetchShortestPaths/fetchDominatorPaths/enrichWithReachable`, `BitmapImage`, `Select`, `Spinner`, `EmptyState`, DataGrid helpers. Integration role: receives duplicate-bitmap deep links from overview and provides the main visual inspection workflow for bitmap heap data. Risks/study notes: lazy image fetch is viewport-driven and per-card; path fetching is batch-on-demand and cached per mode; retained/reachable numbers on cards depend on async enrichment, so early renders may be incomplete; pixel data availability is format- and dump-dependent.
