# Research: sources/perfetto/protos/perfetto/trace/ps/process_stats.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/ps/process_stats.proto`
Purpose: periodic sampled per-process and per-thread stats, separate from structural process metadata. Important symbols: `ProcessStats.Process`, `Thread`, `FDInfo`, memory counters, `oom_score_adj`, Chrome footprint fields, smaps-rollup fields, runtime user/kernel counters, and `collection_end_timestamp`. Integration role: `TracePacket.process_stats`. Risks/study: samples are sparse/delta-like at field level because unchanged counters may be omitted; trace processor comments indicate downstream counter-size coupling.
