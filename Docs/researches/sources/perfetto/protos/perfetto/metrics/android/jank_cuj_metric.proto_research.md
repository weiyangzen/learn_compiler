# Research: sources/perfetto/protos/perfetto/metrics/android/jank_cuj_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/jank_cuj_metric.proto`
High-detail CUJ jank metric importing `process_metadata.proto`, with repeated CUJs, nested per-frame records, and three different metric derivations (`counter_metrics`, `timeline_metrics`, `trace_metrics`). It is a major Android UX-performance ABI and combines identity, timing, missed-frame counts, duration percentiles, callback-miss counts, and optional `layer_name`. Risks are semantic overlap between the three metric sources and correctly interpreting app-vs-SF misses and weighted scores.
