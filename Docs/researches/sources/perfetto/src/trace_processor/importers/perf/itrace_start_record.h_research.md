# Research: sources/perfetto/src/trace_processor/importers/perf/itrace_start_record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/itrace_start_record.h`
Purpose: declares the typed ITRACE-start record. Important symbols: `time()` convenience accessor over `sample_id`. Dependencies/integration: supports AUX decoders that need to know when instruction tracing began. Risks/study notes: if no sample ID exists, `time()` is `nullopt`, so downstream code must tolerate missing timestamps.
