# Research: sources/perfetto/src/trace_processor/plugins/perf_counter/perf_counter.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/perf_counter/perf_counter.h`
Declares `PerfCounterForSampleFunction` and a `Context` that owns `TraceStorage*` and a forward-declared `PerfCounterExtractor` via `unique_ptr`. Integration role: hides extractor implementation in `.cc` while keeping function registration ABI clean. Study note: destructor is out-of-line specifically because `PerfCounterExtractor` is incomplete in the header.
