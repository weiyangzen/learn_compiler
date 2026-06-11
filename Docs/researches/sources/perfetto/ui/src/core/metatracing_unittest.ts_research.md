# Research: sources/perfetto/ui/src/core/metatracing_unittest.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/metatracing_unittest.ts`
- Purpose: unit coverage for `flattenArgs()`.
- Important symbols/config: tests nested objects, scalars, arrays, and arrays of objects.
- Dependencies/integration: validates argument-shaping used by metatracing helpers.
- Risks/study notes: tests only flattening, not trace packet encoding or metatrace enable/disable flows.
