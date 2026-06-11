# Research: sources/perfetto/ui/src/test/json_sort_index.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/json_sort_index.test.ts`
- Purpose: Verifies JSON trace metadata `sort_index` affects process/thread ordering in the viewer.
- Important symbols/config: Serial suite with shared `page`/`PerfettoTestHelper` via `beforeAll`; tests `HighPriorityProcess 100` expansion and screenshots for process/thread ordering.
- Dependencies/integration/risk: Coupled to fixture `json_sort_index_test.json` and visible ordering rather than explicit DOM assertions; failures can come from naming/order changes or screenshot drift.
