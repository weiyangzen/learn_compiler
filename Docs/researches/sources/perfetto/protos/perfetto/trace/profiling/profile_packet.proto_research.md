# Research: sources/perfetto/protos/perfetto/trace/profiling/profile_packet.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/profile_packet.proto`
Purpose: main schema for heap profiling, streaming allocation/free, streaming stack sampling, and perf-event sampling. Important symbols: `ProfilePacket` with `HeapSample`, `ProcessHeapSamples`, `ProcessStats`, `continued/index`; `StreamingAllocation`, `StreamingFree`, `StreamingProfilePacket`, `PerfSample`, `PerfSampleDefaults`, and profiling enums in `Profiling`. Dependencies: imports `perf_events.proto` and `profile_common.proto`. Integration role: multiple `TracePacket` fields (`profile_packet`, `streaming_allocation`, `streaming_free`, `streaming_profile_packet`, `perf_sample`). Risks/study: this file mixes several distinct producer protocols; sequence continuity, interning fallbacks, and “status packet vs real sample” variants are easy places to misread.
