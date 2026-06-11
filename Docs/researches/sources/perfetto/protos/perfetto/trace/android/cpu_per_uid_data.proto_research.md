# Research: sources/perfetto/protos/perfetto/trace/android/cpu_per_uid_data.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/cpu_per_uid_data.proto`
Purpose: compressed per-UID CPU time by cluster. Key symbols: `CpuPerUidData.cluster_count`, packed `uid`, packed `total_time_ms` ordered by UID/cluster. Dependencies: self-contained. Integration role: periodic CPU attribution payload optimized for delta encoding. Risks/study: decoding depends on `cluster_count` and tuple ordering; omission of zero-delta UIDs means consumers cannot assume dense UID continuity.
