# Research: sources/perfetto/src/trace_redaction/collect_clocks.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_clocks.cc`
- Purpose: collects clock-domain conversion metadata needed to relate perf-sample timestamps to trace time without rewriting packet timestamps in-place.
- Important symbols: `CollectClocks::Collect`, `ParseClockSnapshot`, `ParseTracePacketDefaults`, `ParseClock`, `OnTracePacketDefaults`.
- Dependencies: `RedactorClockConverter`, `ClockId/ClockTimestamp` from `trace_processor`, `TracePacket`/`ClockSnapshot`/`TracePacketDefaults` pbzero.
- Integration role: populates `context.clock_converter`, later consumed by perf-event pruning and any time-normalized redaction logic.
- Risks/study notes: mutable member `clock_snapshot_` is reused for performance and implicitly assumes single-threaded collector execution; missing `trusted_packet_sequence_id` or clock fields is fatal for relevant packets.
