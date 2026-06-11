# Research: sources/perfetto/ui/src/base/zod_utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/zod_utils.ts`
Purpose: introspect a Zod schema into a small discriminated union usable by UI controls. Important symbols: `ZodSchemaInfo`, local `JSONSchema` subset, and `getZodSchemaInfo()` based on `schema.toJSONSchema()`. Dependencies/integration: depends on Zod public API, not internal schema internals. Risks/study notes: only booleans, strings, numbers/integers, and string enums are recognized; everything else intentionally collapses to `unknown`.
