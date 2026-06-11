# Research: sources/perfetto/src/trace_processor/importers/perf/itrace_start_record.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/itrace_start_record.cc`
Purpose: parses `PERF_RECORD_ITRACE_START`. Important symbols: `ItraceStartRecord::Parse`, which captures `attr`, `pid`, `tid`, and optional trailing `sample_id`. Dependencies/integration: `PerfDataTokenizer` uses it both to update thread identity and to notify `AuxStreamManager`. Risks/study notes: only minimal fields are parsed here; any time correlation depends on the optional sample ID being present and correctly configured.
