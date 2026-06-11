# Research: sources/perfetto/src/trace_redaction/redactor_clock_converter.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redactor_clock_converter.h`
- Purpose: declares the clock-conversion helper used by the redaction framework context.
- Important symbols: `DataSourceType` enum, per-sequence `SequenceClocks` cache, aliases for `SequenceId`, `ClockId`, and `ClockTimestamp`.
- Dependencies: uses `base::FlatHashMap`, `status_or`, and trace processor clock sync types.
- Integration role: embedded in `Context` so collectors can register snapshots/defaults and later transforms can request normalized timestamps.
- Study notes/risk: current enum has only `kPerfDataSource` and `kUnknown`, so new datasource support requires code changes in both global default mapping and packet collection paths.
