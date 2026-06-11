# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/index.ts`
- Purpose: experimental search-utility plugin that always adds a Search Results tab and conditionally exposes a benchmark page.
- Important symbols/config: feature flag `searchBenchmarkPage`; tab URI `dev.perfetto.SearchResultsTab`; benchmark page route `/search_benchmark`.
- Dependencies/integration/risks: integrates with trace tabs/pages/sidebar and `featureFlags`. Risk: benchmark page is intentionally temporary and dev-only.
