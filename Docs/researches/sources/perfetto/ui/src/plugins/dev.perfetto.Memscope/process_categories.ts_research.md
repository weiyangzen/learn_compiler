# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/process_categories.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/process_categories.ts`
Purpose: classify Android/Linux process names into dashboard categories with stable palette-driven colors. Important symbols are `ProcessCategory`, `CATEGORIES`, `PROCESS_TO_CATEGORY`, `CategoryId`, and `categorizeProcess()`. Dependencies are only internal constants plus CSS color vars; matching uses ordered string-prefix or regex checks, then heuristic fallbacks. Integration role: drives process chart grouping, category chips, and category filter menus. Risks/study notes: order is semantic and first-match wins, so specific entries must stay above broad ones; category lookup elsewhere sometimes reverses from `name` back to `CategoryId`, which assumes category names stay unique.
