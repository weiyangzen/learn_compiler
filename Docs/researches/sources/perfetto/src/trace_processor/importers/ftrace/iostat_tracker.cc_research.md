# Research: sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.cc`
- Purpose: converts F2FS iostat and iostat-latency tracepoints into per-device counters.
- Important symbols: `GetRawDeviceName` derives `major:minor` from `dev`; `ParseF2fsIostat` and `ParseF2fsIostatLatency` each define a `CounterBlueprint` and emit many named counters through a shared `push_counter` lambda.
- Dependencies/integration: uses pbzero `f2fs` events, `TrackTracker`, `EventTracker`, and string formatting helpers. Counter track names are generated from device plus semantic counter key.
- Risks/study notes: device extraction only uses low/high 8-bit chunks, matching the visible implementation but potentially lossy for wider Linux device encodings. Every metric becomes an independent counter series; cardinality can grow with device count.
