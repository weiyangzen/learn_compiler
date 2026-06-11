# Research: sources/perfetto/src/trace_processor/importers/perf/auxtrace_record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/auxtrace_record.h`
Purpose: declares the parsed AUXTRACE metadata record. Important symbols: fields `size`, `offset`, `reference`, `idx`, `tid`, `cpu`, `reserved`, and `end()`. Dependencies/integration: `cpu` selects the stream in `AuxStreamManager`; `offset`/`size` drive reconstruction. Risks/study notes: unset CPU handling is deferred to the manager, which currently rejects non-CPU streams.
