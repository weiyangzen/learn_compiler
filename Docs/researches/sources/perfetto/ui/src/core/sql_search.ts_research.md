# Research: sources/perfetto/ui/src/core/sql_search.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/sql_search.ts`
- Purpose: SQL-backed search implementation across sched slices, generic slices/args, and Android logs.
- Important symbols/config: `executeSqlSearch`, track lookup maps `trackUrisByCpu` and `trackUrisByTrackId`, use of `escapeSearchQuery` and `sqliteString`.
- Dependencies/integration: depends on engine SQL queries and track metadata (`cpu`, `trackIds`, track kinds). Returns `CurrentSearchResults` consumed by `SearchManagerImpl`.
- Risks/study notes: if no matching `utid`s are found, the generated `where utid in (...)` clause needs engine tolerance for empty lists. Results are preallocated to `res.numRows()` but `totalResults` may be smaller after skipping rows with unresolved tracks; callers must respect `totalResults`.
