# Research: sources/perfetto/src/trace_processor/shell/metrics.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/metrics.cc`
Purpose: helper layer for deprecated v1 metrics: parsing extension paths, loading SQL/protos, extending descriptor pools, and emitting metric results.

Important symbols/configuration: `MetricExtension` normalizes trailing slashes. `RegisterMetric` loads a `.sql` file into `TraceProcessor::RegisterMetric` under `shell/`. `ExtendMetricsProto` parses a `.proto`, builds a `FileDescriptorSet`, extends both the local pool and trace processor. `RunMetrics` emits binary proto, JSON, text proto, or nothing. Extension helpers parse `disk@virtual`, reject duplicates, and load `protos/` before `sql/`. `PopulateDescriptorPool` seeds the pool from built-in descriptor blobs while skipping overridden prefixes. `LoadMetrics` treats names without extensions as builtins, otherwise expects sibling `.proto` and `.sql`.

Dependencies/integration: tightly coupled to protobuf parser APIs, built-in metric descriptors, and trace processor metric registration APIs.

Risks/study notes: `ParseToFileDescriptorProto` ignores parser success return and always returns `OkStatus`; some callers also ignore its return. Error text still says `--metric-extension-dir` while the actual flag in `common_flags` is `--metric-extension`. File-path heuristics assume paired `.proto`/`.sql` naming.
