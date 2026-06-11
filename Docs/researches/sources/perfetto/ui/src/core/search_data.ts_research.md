# Research: sources/perfetto/ui/src/core/search_data.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/search_data.ts`
- Purpose: shared type definitions for search summaries and result buffers.
- Important symbols/config: `SearchSource`, `SearchSummary`, `CurrentSearchResults`.
- Dependencies/integration: used by `search_manager.ts` and `sql_search.ts`.
- Risks/study notes: typed arrays imply fixed, columnar result storage; track URIs and sources remain JS arrays.
