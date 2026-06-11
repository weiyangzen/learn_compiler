# Research: sources/perfetto/src/traced/probes/ftrace/cpu_reader_benchmark.cc

Source group: `group-007547-5860dc22301c`
Grouped report: `Docs/researches/groups/group-007547-5860dc22301c_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader_benchmark.cc`
- Purpose: microbenchmarks `CpuReader` on synthetic one-page ftrace payloads, both at low level (`ParsePageHeader` + `ParsePagePayload`) and higher level (`ProcessPagesForDataSource`).
- Important symbols/config:
  - `g_full_page_sched_switch`, `g_full_page_print`, `g_full_page_atrace_print`: embedded hex fixtures for dense single-page workloads.
  - `ConfigForTesting(...)`: builds a minimal `FtraceDataSourceConfig` with compact sched disabled, no symbolization, no print filter by default, and a placeholder `kprobes` map.
  - `DoParse(...)`: sets up `NullTraceWriter`, `FtraceMetadata`, `CpuReader::Bundler`, loads a `ProtoTranslationTable` via `GetTable(test_case.name)`, enables selected events, optionally compiles a `FtracePrintFilterConfig`, then repeatedly parses one page.
  - `DoProcessPages(...)`: repeats a page `state.range(0)` times into a contiguous buffer and benchmarks `CpuReader::ProcessPagesForDataSource`.
  - Bench registrations use `DenseRange(0, 16, 1)` for filter-rule scaling and `Range(1, 64)` for page-count scaling.
- Dependencies: google benchmark, `cpu_reader.h`, `ftrace_config_muxer.h`, `ftrace_print_filter.h`, `proto_translation_table.h`, `cpu_reader_support.h`, `NullTraceWriter`, `CompactSchedBuffer`, `FtraceMetadata`, `GroupAndName`, and synthetic page/table helpers.
- Integration role: performance guardrail for parser hot paths in Perfetto’s ftrace probe pipeline; the fixtures target common expensive cases like `sched_switch`, raw `ftrace/print`, and atrace-style `print`.
- Risks:
  - `BM_ParsePageFullOfAtracePrintWithFilterRules` calls `DoParse(g_full_page_print, ...)` instead of `g_full_page_atrace_print`, so the named atrace benchmark does not appear to exercise atrace payloads.
  - `DoParse(...)` allocates `std::unique_ptr<CompactSchedBuffer> compact_buffer(...)` inside the loop but never uses it; that extra allocation can skew the low-level benchmark.
  - Results are intentionally narrow: null writer, null symbolizer, compact sched disabled, and synthetic one-page inputs, so they are not full pipeline throughput numbers.
  - Page-size assumptions are implicit when cloning fixtures into `base::GetSysPageSize()` buffers; no visible assertion checks fixture length.
- Study notes: the useful call graph is `GetTable` -> `PageFromXxd` -> config/event enablement -> `ParsePageHeader`/`ParsePagePayload` or `ProcessPagesForDataSource`. The filter benchmarks are designed so rules never match (`prefix("X")`) and mainly measure rule-walk overhead.
