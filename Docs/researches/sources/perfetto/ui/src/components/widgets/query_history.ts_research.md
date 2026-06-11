# Research: sources/perfetto/ui/src/components/widgets/query_history.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/query_history.ts`
- Purpose: query-history UI plus localStorage-backed history management with starring, editing, rerunning, and deletion.
- Key symbols: `QueryHistoryComponent`, `HistoryItemComponent`, internal `HistoryStorage`, `QUERY_HISTORY_SCHEMA` (`zod`), and singleton `queryHistoryStorage`.
- Integration: UI reads singleton state directly; `runQuery`/`setQuery` are injected callbacks; persistence key is fixed as `queryHistory`.
- Risks / study notes: storage singleton is module-global and mutable, which simplifies sharing but complicates isolation; ordering mixes starred and unstarred by rendering starred first while preserving overall stored recency indexes.
