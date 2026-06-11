# Research: sources/perfetto/ui/src/trace_processor/query_utils_unittest.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/query_utils_unittest.ts`
- Purpose: Locks escaping behavior for plain queries, search queries, and globs across quotes and special pattern characters.
- Important symbols/config: Tests exact output strings for `*`, `?`, `[`, and `'`.
- Dependencies/integration/risk: High-value because escaping regressions can become correctness or injection bugs elsewhere.
