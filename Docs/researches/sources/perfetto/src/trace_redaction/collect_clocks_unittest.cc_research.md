# Research: sources/perfetto/src/trace_redaction/collect_clocks_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_clocks_unittest.cc`
- Purpose: validates collection of primary trace clock, per-sequence perf default clocks, and trace-time conversion math.
- Important symbols: `AddPerfTraceDefaultsToPacket`, tests for single and multiple trusted sequences.
- Dependencies: generated `gen` protobuf classes, status macros/matchers, builtin clock proto enum.
- Integration role: demonstrates the required packet ordering/data dependencies: defaults + snapshot must both be seen before conversion queries succeed.
- Risks/study notes: tests only exercise perf data source handling; they do not cover missing-field failures or packet-level override clocks.
