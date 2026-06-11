# Research: sources/perfetto/src/trace_processor/importers/perf/aux_record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_record.h`
Purpose: declares the typed representation of a parsed AUX record. Important symbols: `end()` helper and optional `sample_id`. Dependencies/integration: the stream manager uses `offset`, `end()`, and `flags` to reconstruct the AUX byte stream. Risks/study notes: `end()` assumes `Parse` already enforced non-overflow.
