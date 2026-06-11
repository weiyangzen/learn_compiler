# Research: sources/perfetto/src/trace_processor/trace_processor_benchmark.cc

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_benchmark.cc`
Purpose: benchmark for `TraceProcessor::CreateInstance()` cold-start cost. Important symbols: `BM_TraceProcessor_CreateInstance` loops over `benchmark::State`, constructs a TP with default `Config()`, and prevents optimization with `benchmark::DoNotOptimize`. Dependencies: Google Benchmark and the public TP API. Integration role: guards startup-path performance, with comments naming specific optimization targets such as static-table creation and parser caching. Risks/study notes: benchmark isolates instantiation only, not parsing/query cost; the 2026 copyright year stands out and may indicate a recently added or forward-dated file.
