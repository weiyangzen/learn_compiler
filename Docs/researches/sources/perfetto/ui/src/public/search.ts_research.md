# Research: sources/perfetto/ui/src/public/search.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/search.ts`
- Purpose: public search-provider API for plugin/extensible event search.
- Important symbols: `SearchSource`, `SearchResult`, `FilterExpression`, `SearchProvider`, `SearchManager`.
- Integration role: providers choose relevant tracks and return SQL filter/join fragments that the core can compile into search queries.
- Risks: SQL clauses are string-based, so correctness and safety are delegated to provider implementations. `FilterExpression.columns` is flexible but easy to misuse.
