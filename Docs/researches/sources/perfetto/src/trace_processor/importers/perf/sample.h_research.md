# Research: sources/perfetto/src/trace_processor/importers/perf/sample.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/sample.h`
- Purpose: POD-style decoded representation of one perf sample before storage interning.
- Key fields: transport/context (`trace_ts`, `cpu_mode`, `perf_invocation`, `attr`), scalar sample fields (`ip`, `pid_tid`, `time`, `cpu`, `period`, etc.), plus `read_groups` and `callchain`.
- Integration role: `RecordParser` consumes this struct after `Parse`; `Frame`, `PidTid`, and `ReadGroup` make later logic independent of raw binary layout.
- Study notes: optional-heavy layout mirrors the fact that perf sample fields are presence-bit driven.
