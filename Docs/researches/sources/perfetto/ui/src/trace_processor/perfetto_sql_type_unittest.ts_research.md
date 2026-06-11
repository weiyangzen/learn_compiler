# Research: sources/perfetto/ui/src/trace_processor/perfetto_sql_type_unittest.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/perfetto_sql_type_unittest.ts`
- Purpose: Tests parsing and formatting of simple types, `ID(...)`, `JOINID(...)`, unknown types, and serialization via `perfettoSqlTypeToString`.
- Important symbols/config: Uses `okResult`/`errResult` equality assertions and mixed-case inputs to validate case-insensitive parsing.
- Dependencies/integration/risk: Acts as compatibility lock for legacy aliases and contextual plain-`id` parsing behavior.
