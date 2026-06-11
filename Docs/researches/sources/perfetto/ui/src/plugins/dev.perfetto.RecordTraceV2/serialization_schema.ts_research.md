# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/serialization_schema.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/serialization_schema.ts`
Purpose: zod schemas for persisted plugin state, session configs, targets, saved sessions, and loose probe-setting storage. Important symbols: `PROBES_SCHEMA`, `PROBES_SESSION_SCHEMA`, `CUSTOM_SESSION_SCHEMA`, `RECORD_SESSION_SCHEMA`, `TARGET_SCHEMA`, `SAVED_SESSION_SCHEMA`, and `RECORD_PLUGIN_SCHEMA`. Dependencies/integration: used by `RecordingManager` for localStorage restore/save and share/import flows. Risks/study notes: probe setting payloads are intentionally `z.unknown()`, so validation is shallow by design; behavior depends on `default`/`prefault` semantics, which are subtle and worth testing when zod changes.
