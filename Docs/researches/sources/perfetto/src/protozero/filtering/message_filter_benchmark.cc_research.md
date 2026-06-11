# Research: sources/perfetto/src/protozero/filtering/message_filter_benchmark.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter_benchmark.cc`
- Purpose: Google Benchmark harness for end-to-end message filtering throughput on a real trace file and a precomputed full-trace filter.
- Important logic: reads `example_android_trace_30s.pb` and `full_trace_filter.bytecode`, loads them into `MessageFilter`, repeatedly filters the whole trace, and reports bytes processed.
- Dependencies: benchmark library, Perfetto file utilities/test-data locator, `MessageFilter`.
- Integration role: performance guardrail for the hot-path filter implementation under realistic load.
- Risks: benchmark uses a full-trace allowlist and contiguous input only; it does not isolate string filtering cost or fragmented-slice overhead.
- Study notes: if performance changes, compare with tokenizer/string-filter benchmarks to localize regressions.
