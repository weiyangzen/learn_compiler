# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/BUILD.gn

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/BUILD.gn`
- Purpose/config: defines the `experimental` SQL source set.
- Important symbols: source list includes Chrome dropped-frame/latency metrics, frame times, media metric, and page-reported telemetry.
- Dependencies/integration: build-only manifest; experimental metrics are packaged behind the same SQLite-enabled guard.
- Risks/study notes: “experimental” here is organizational, not a runtime flag in visible GN.
