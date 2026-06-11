# Research: sources/perfetto/ui/src/trace_processor/sql_utils_unittest.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/sql_utils_unittest.ts`
- Purpose: Verifies formatting of `WHERE`, `GROUP BY`, `ORDER BY`, `LIMIT`, and omission of undefined constraints.
- Important symbols/config: Uses whitespace normalization to keep tests stable against formatting changes.
- Dependencies/integration/risk: This is a small but useful contract for query-builder output ordering.
