# Research: sources/perfetto/src/traced/probes/ftrace/cpu_reader_fuzzer.cc

Source group: `group-007547-5860dc22301c`
Grouped report: `Docs/researches/groups/group-007547-5860dc22301c_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader_fuzzer.cc`
- Purpose: fuzz harness for `CpuReader::ProcessPagesForDataSource`, feeding arbitrary bytes into a single synthetic ftrace page.
- Important symbols/config:
  - `FuzzCpuReaderProcessPagesForDataSource(...)`: loads the `"synthetic"` `ProtoTranslationTable`, copies fuzz input into a zeroed static page buffer of `base::GetSysPageSize()`, enables only `sched/sched_switch` and `ftrace/print`, then calls `CpuReader::ProcessPagesForDataSource`.
  - `LLVMFuzzerTestOneInput(...)`: libFuzzer entry point forwarding to the helper.
  - `FtraceDataSourceConfig` is built inline with print filtering disabled, compact sched disabled, null symbolizer, null trace writer, and a placeholder `kprobes` map.
- Dependencies: `cpu_reader.h`, `ftrace_config_muxer.h`, `cpu_reader_support.h`, `ProtoTranslationTable`, `NullTraceWriter`, `FtraceMetadata`, `CompactSchedBuffer`, `FlatSet<FtraceParseStatus>`, and libFuzzer’s C ABI.
- Integration role: robustness test for the high-level page-processing entrypoint using the same synthetic translation-table/test support as the benchmarks.
- Risks:
  - Coverage is intentionally shallow: only one page, only two enabled event types, no print filters, no symbolizer, and no multi-page/stateful parsing. The TODO explicitly calls out missing multi-page generation.
  - Harness depends on finding the synthetic translation table from the repository root; otherwise it aborts with `PERFETTO_FATAL`, making execution environment-sensitive.
  - Direct aggregate initialization of `FtraceDataSourceConfig` is brittle against field-order/API churn.
- Study notes: this fuzz target is aimed at crash resistance of the end-to-end parser entrypoint, not semantic validation. The `static` heap page is reused across invocations to avoid repeated allocation and is fully zero-filled before each copy, which helps keep trailing bytes deterministic.
