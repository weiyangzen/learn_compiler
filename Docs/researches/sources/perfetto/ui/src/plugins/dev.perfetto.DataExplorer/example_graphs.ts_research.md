# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/example_graphs.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/example_graphs.ts`
- Purpose: static manifest of bundled example graphs for the UI.
- Important symbols: interface `ExampleGraph`; exported constant `EXAMPLE_GRAPHS` with `name`, `description`, `jsonPath`.
- Dependencies: none beyond TypeScript typing.
- Integration role: data source for the examples modal and any other UI that needs a curated list of built-in sample graphs.
- Risks: `jsonPath` values are stringly typed asset paths; there is no visible validation that the referenced files exist. One description string has a trailing space, suggesting the list is maintained manually.
- Study notes: the manifest is intentionally small and human-curated rather than discovered dynamically.
