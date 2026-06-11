# Research: sources/perfetto/protos/perfetto/trace/clock_snapshot.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/clock_snapshot.proto`
Purpose: clock-alignment snapshot schema. Key symbols: `ClockSnapshot`, nested `Clock` with `clock_id`, absolute timestamp, incremental flag, optional unit multiplier, deprecated local `BuiltinClocks`, and `primary_trace_clock`. Dependencies: imports `common/builtin_clock.proto`. Integration role: authoritative mechanism for converting event timestamps across clock domains during import. Risks/study: user-defined clock IDs are sequence-scoped; `unit_multiplier_ns` is unsupported for `primary_trace_clock`, and legacy traces may fall back differently if `primary_trace_clock` is absent.
