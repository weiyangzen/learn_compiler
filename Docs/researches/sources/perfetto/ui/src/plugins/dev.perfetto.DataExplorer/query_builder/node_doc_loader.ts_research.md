# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_doc_loader.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_doc_loader.ts`
- Purpose: lazy-loads Markdown documentation assets for node types, caches them, and renders safe HTML via Markdown-It.
- Important symbols: configured `md`, `markdownCache`, `loadingStates`, `loadNodeDoc`, `preloadNodeDoc`, `clearNodeDocCache`.
- Dependencies: Mithril, `markdown-it`, `assetSrc`, browser `fetch`.
- Integration role: asynchronous documentation provider for node info panels.
- Risks: on fetch failure it sets state to `'error'` but also caches empty string; `loadNodeDoc` checks cache before error state, so subsequent calls render empty markdown instead of the explicit error UI. No cache eviction or request cancellation.
- Study notes: HTML is disabled in source markdown; URLs are linkified and typography replacements enabled.
