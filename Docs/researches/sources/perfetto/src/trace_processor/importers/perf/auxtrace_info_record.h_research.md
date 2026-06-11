# Research: sources/perfetto/src/trace_processor/importers/perf/auxtrace_info_record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/auxtrace_info_record.h`
Purpose: declares the typed wrapper for `PERF_RECORD_AUXTRACE_INFO`. Important symbols: fields `type`, `reserved`, `payload`, and `Parse`. Dependencies/integration: passed unchanged into AUX-tokenizer factories. Risks/study notes: the payload is a `TraceBlobView`, so downstream consumers must handle lifetime/slicing correctly.
