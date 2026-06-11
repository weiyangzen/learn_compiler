# Research: sources/perfetto/ui/src/core/state_serialization_schema.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/state_serialization_schema.ts`
- Purpose: zod schema and types for serialized app state, including bigint-as-string coercion.
- Important symbols/config: `SERIALIZED_STATE_VERSION = 1`, `zTime`, `SELECTION_SCHEMA`, `NOTE_SCHEMA`, `STORE_SCHEMA`, `APP_STATE_SCHEMA`.
- Dependencies/integration: shared contract for state serialization/parsing.
- Risks/study notes: version bumps are reserved for breaking changes that cannot be handled compatibly. `eventId` remains a string in serialized track-event selections; conversion happens later.
