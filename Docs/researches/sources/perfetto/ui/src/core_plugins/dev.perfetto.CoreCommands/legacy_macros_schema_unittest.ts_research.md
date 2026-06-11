# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/legacy_macros_schema_unittest.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/legacy_macros_schema_unittest.ts`
- Purpose: unit coverage for the legacy macros schema parser.
- Important symbols/config: validates success for normal, empty-object, and empty-array cases; validates rejection for non-string `id` and non-array `args`.
- Dependencies/integration/risks: tests only schema parsing, not migration logic in `CoreCommands`. Study note: useful as the executable contract for acceptable legacy settings payloads.
