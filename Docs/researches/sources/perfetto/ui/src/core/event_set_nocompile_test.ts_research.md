# Research: sources/perfetto/ui/src/core/event_set_nocompile_test.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/event_set_nocompile_test.ts`
- Purpose: compile-time type tests ensuring `Event` and `materialise()` typing rejects malformed usage.
- Important symbols: `@ts-expect-error` cases for missing keys, extra keys, and invalid materialization schemas.
- Dependencies/integration: exercises public generic types from `event_set.ts`.
- Risks/study notes: this file is intended not to compile cleanly under normal rules; value is in TypeScript checker behavior, not runtime execution.
