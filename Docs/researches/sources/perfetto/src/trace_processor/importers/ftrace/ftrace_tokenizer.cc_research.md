# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_tokenizer.cc`
- Purpose: front-end tokenizer for `FtraceEventBundle`; validates bundle CPU/clock metadata, tokenizes compact sched data and individual ftrace events, and forwards normalized `FtraceData` into `ProtoImporterModuleContext`.
- Important symbols: `TryFastParseFtraceEventId` is a hot-path varint parser that speculates on `timestamp -> pid -> event tag` layout; `TokenizeFtraceBundle` handles CPU bounds, loss stats, generic descriptors, and first-bundle metadata; `TokenizeFtraceEvent` fast-parses timestamp/event id, converts clock time once, then dispatches special cases (`gpu_work_period`, `thermal_exynos_acpm_bulk`, `param_set_value_cpm`, `fwtp_perfetto_counter`, `fwtp_perfetto_slice`) or the generic queue path. `HandleFtraceClockSnapshot` maps `FtraceClock` to `ClockTracker::ClockId`, including sequence-scoped clocks for `GLOBAL`/`LOCAL`.
- Dependencies/integration: tightly coupled to `ClockTracker`, `MetadataTracker`, `StatsTracker`, `TraceStorage`, `PacketSequenceStateGeneration`, `GenericFtraceTracker`, and pbzero decoders for ftrace bundle/event payloads. Compact sched paths emit `InlineSchedSwitch/Waking` directly via `module_context_`.
- Risks/study notes: correctness depends on clock conversion and nested-event timestamp overrides; some special handlers trust embedded timestamps without additional conversion. Error handling is mostly stat increments plus early return, so malformed traces can silently drop events. First-bundle metadata only updates on earliest per-CPU observation visible here.
