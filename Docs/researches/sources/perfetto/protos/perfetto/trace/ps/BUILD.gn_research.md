# Research: sources/perfetto/protos/perfetto/trace/ps/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/ps/BUILD.gn`
Purpose: declares the process-stats/tree proto library. Important config: no explicit deps, sources are `process_stats.proto` and `process_tree.proto`. Integration role: exposes periodic process metrics and inventory snapshots to `TracePacket`. Risk/study note: minimal build file; most semantics live in the proto comments.
