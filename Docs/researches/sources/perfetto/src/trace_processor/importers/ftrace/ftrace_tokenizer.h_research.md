# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.h`
- Purpose: declares the tokenizer surface and the special-case helpers used to normalize raw ftrace bundle/event bytes before full parsing.
- Important symbols: `TokenizeFtraceBundle` is the public entry; private helpers split generic event tokenization, compact sched decoding, clock snapshot handling, and per-tracepoint timestamp extraction. `DlogWithLimit` rate-limits debug logging via a static atomic counter.
- Dependencies/integration: stores `TraceProcessorContext`, `ProtoImporterModuleContext`, and `GenericFtraceTracker` pointers, plus tokenizer state `latest_ftrace_clock_snapshot_ts_` and `per_cpu_seen_first_bundle_`.
- Risks/study notes: header exposes stateful behavior; the per-instance vectors/counters mean ordering matters and reuse across traces would need reinitialization.
