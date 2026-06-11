# Research: sources/perfetto/src/trace_processor/importers/perf/sample.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/sample.cc`
- Purpose: decodes `PERF_RECORD_SAMPLE` payloads according to `PerfEventAttr::sample_type()` and `read_format()`.
- Key symbols: `ParseSampleRead`/`ParseSampleReadGroup` handle `PERF_SAMPLE_READ`; `PerfCallchainContextToCpuMode` and `ParseSampleCallchain` translate callchain context markers into per-frame CPU modes; `Sample::Parse` reads optional fields in perf-defined order and reconciles `IDENTIFIER` vs `ID`.
- Dependencies/integration: uses `Reader`, perf event bit constants, `PerfEventAttr`, `PerfInvocation`, and profiling proto CPU mode enums.
- Risks/study notes: parser assumes field ordering exactly matches kernel perf ABI; callchain context markers mutate current CPU mode state mid-stream; empty `PERF_SAMPLE_READ` is treated as an error instead of silently ignored.
