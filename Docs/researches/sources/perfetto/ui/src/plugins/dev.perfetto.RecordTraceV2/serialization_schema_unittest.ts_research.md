# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/serialization_schema_unittest.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/serialization_schema_unittest.ts`
Purpose: unit-tests defaulting and basic parsing for the serialization schemas. Important symbols: tests around `RECORD_SESSION_SCHEMA`, `SAVED_SESSION_SCHEMA`, `TARGET_SCHEMA`, and `RECORD_PLUGIN_SCHEMA`. Dependencies/integration: validates that omitted fields hydrate to the expected defaults that `RecordingManager` relies on. Risks/study notes: coverage is limited to happy-path/default cases; there is no invalid-input, round-trip, or backward-compat test for legacy/stale probe payloads.
