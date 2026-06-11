# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.ts`
- Purpose: implements searchable/filterable table browsing and card rendering for SQL modules/tables.
- Important symbols: `TableList`; `TableCard`; `SearchBar`; `TableListAttrs`; `TableWithModule`; `MatchType`; `isTimestampedTable`; `getImportanceLabel`; `searchTables`.
- Dependencies: Mithril, `FuzzyFinder`, `SqlModules`/`SqlTable` helpers, card/empty-state/chip/switch/icon/tooltip widgets, `classNames`, `Intent`, `markdown-it`.
- Integration role: serves as the table-source discovery UI for the query builder, including tag filtering, hide-disabled/timestamp-only toggles, fuzzy name search, and description rendering.
- Risks: descriptions are rendered through `markdown-it` then injected with `m.trust`, so safety depends on the provenance/sanitization of table metadata; disabled-tag computation uses `allModules` and may diverge from the visible filtered set; search is fuzzy only for table names and plain substring matching elsewhere.
- Study notes: result ranking is by match source first (table name, then column name, then descriptions) and by table importance within each group; `prelude` module labels are hidden in the card body; selected tables are tracked externally via `selectedTables`.
