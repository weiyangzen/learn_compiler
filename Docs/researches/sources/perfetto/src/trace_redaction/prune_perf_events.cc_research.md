# Research: sources/perfetto/src/trace_redaction/prune_perf_events.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/prune_perf_events.cc`
- Purpose: removes `perf_sample` entries not belonging to the target package, converting sample timestamps into trace time when necessary.
- Important symbols: `PrunePerfEvents::Transform`, `OnPerfSample`, `filter_`, handling of `timestamp_clock_id` override vs per-sequence defaults.
- Dependencies: `RedactorClockConverter`, `ClockId`, `proto_util`, `PerfSample`/`TracePacket` pbzero, `PidFilter`.
- Integration role: perf-specific transform bridging clock normalization with package connectivity filtering.
- Risks/study notes: retains perf service packets without pid only for `kernel_records_lost` and `producer_event`; `filter_` is dereferenced without null-check in `OnPerfSample`, so pipeline assembly must always install one.
