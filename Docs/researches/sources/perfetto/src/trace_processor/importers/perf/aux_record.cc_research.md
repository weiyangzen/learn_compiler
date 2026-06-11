# Research: sources/perfetto/src/trace_processor/importers/perf/aux_record.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_record.cc`
Purpose: parses `PERF_RECORD_AUX` records into a typed structure. Important symbols: `AuxRecord::Parse`, fields `attr`, `offset`, `size`, `flags`, and optional `sample_id`. Dependencies/integration: consumed by `PerfDataTokenizer` and then `AuxStreamManager`; uses `Reader`, `Record`, and `SampleId`. Risks/study notes: it explicitly guards `offset + size` overflow, but otherwise trusts the record layout chosen by the file’s `perf_event_attr`.
