# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/charts_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/charts_demo.ts`
- Purpose: large showcase for chart widgets and data loaders: static demos plus SQL-backed demos gated on `app.trace`.
- Important symbols/config: `renderCharts(app)`, `renderSQLDemos(app)`, many demo components (`LineChartDemo`, `HistogramDemo`, `SQLBarChartDemo`, etc.), helper data generators (`generateNormalData`, `seededRandom`), `toGridLines`, shared sample datasets, and many loader config types (`BarChartLoaderConfig`, `HeatmapLoaderConfig`, `SingleValueLoaderConfig`, etc.).
- Dependencies/integration: pulls from `components/widgets/charts/*`, SVG chart variants, `App`/`Trace`, SQL loader classes, and the widgets-page option system. Static demos mostly use in-memory/sample data; SQL demos construct loaders against `trace.engine` and call `loader.use(config)`.
- Integration role: this file is effectively the coverage map for Perfetto’s chart API surface, including brush-selection, select-vs-filter semantics, legend/grid options, aggregation selection, and cleanup via `loader.dispose()` in `onremove`.
- Risks: heavy use of module-level mutable sample data and closure state; many demos use `Math.random()`, so some static views are non-reproducible except where `seededRandom` is used. `SQLHeatmapDemo` calls `loader.use(config)` twice per render to extract `data` and `isPending`, which may be redundant depending on loader semantics.
- Study notes: brush handling follows a consistent pattern: in `filter` mode, selection mutates the loader/query or client-side filtered data; in `select` mode, selection is visual only. One visible inconsistency exists in `SQLSankeyDemo`: loader construction uses `utid` as `sourceColumn`, but the displayed debug text says `upid`.
