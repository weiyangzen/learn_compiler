# Research: sources/perfetto/ui/src/core/search_result_utils.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/search_result_utils.ts`
- Purpose: compare two search result sets and format differences for diagnostics.
- Important symbols/config: `compareSearchResults`, `searchResultsAreEqual`, `formatSearchResultDifference`, plus `SearchResultEvent` and `SearchResultDifference`.
- Dependencies/integration: standalone utility, likely for validating dataset search vs SQL search.
- Risks/study notes: comparisons key solely by numeric `id`; duplicate ids in one result set would be collapsed by the map-based comparison.
