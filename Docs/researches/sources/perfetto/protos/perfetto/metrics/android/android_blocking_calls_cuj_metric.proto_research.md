# Research: sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_metric.proto`
Aggregated blocking-call metric per Android CUJ, importing `android_blocking_call.proto` and `process_metadata.proto`. Key structure is repeated `Cuj` entries holding identity, timing, process metadata, and repeated `blocking_calls`. Integration role is trace-processor output for jank/CUJ analysis; risk is correlating CUJ IDs/names correctly across traces and keeping per-CUJ timestamps in ns.
