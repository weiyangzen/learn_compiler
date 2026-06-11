# Research: sources/perfetto/ui/src/components/sql_utils/core_types.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/core_types.ts`
- Purpose: branded numeric aliases for Perfetto ids and helper cast functions.
- Important symbols: `Upid`, `Utid`, `SliceSqlId`, `SchedSqlId`, `ThreadStateSqlId`, `ArgSetId`, `ArgsId`, and `asXxx()` helpers.
- Dependencies/integration: uses the generic `Brand` utility for compile-time type separation.
- Risks/study notes: these are unchecked casts at runtime; they prevent accidental mixing in TypeScript but do not validate values.
