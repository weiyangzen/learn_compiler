# Research: sources/perfetto/include/perfetto/public/data_source.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/data_source.h`
- Purpose: C convenience wrapper over the data-source ABI, including registration, fast-path enabled checks, active-instance iteration, and trace-packet helpers.
- Key symbols: `PerfettoDs`, `PERFETTO_DS_INIT`, `PerfettoDsParams` and `PerfettoDsParamsDefault`, `PerfettoDsRegister`, `PerfettoDsTracerIterator`, `PERFETTO_DS_TRACE`, packet begin/end helpers.
- Dependencies/integration: serializes a `DataSourceDescriptor` with heap-buffer + protobuf helpers; wraps ABI iteration and packet APIs with inline ergonomics.
- Risks/study notes: registration allocates and copies a serialized descriptor via heap buffer; enabled fast path uses relaxed atomic load; macro loop must not be exited with raw `break` because iterator cleanup requires `PERFETTO_DS_TRACE_BREAK`.
