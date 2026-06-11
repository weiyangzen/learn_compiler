# Research: sources/perfetto/protos/perfetto/trace/profiling/art_process_metadata.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/art_process_metadata.proto`
Purpose: stores Java/ART process metadata, especially OOM-triggered heap-dump context. Important symbols: `JavaFrame`, `JavaStack`, `ArtProcessMetadata` with `pid`, `uid`, process/package names, and OOM size/free-memory fields plus `oom_thread_java_stack`. Integration role: `TracePacket.art_process_metadata`. Risks/study: this is point-in-time metadata, not a streaming profile; consumers should not assume all heap dumps have OOM fields populated.
