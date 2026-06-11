# Research: sources/perfetto/src/tracing/api_benchmark.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/api_benchmark.cc`
- Purpose: Google Benchmark suite for tracing API overhead in disabled/enabled cases for custom data sources and track events.
- Important symbols: `BenchmarkDataSource`; `StartTracing`; benchmarks `BM_TracingDataSourceDisabled`, `BM_TracingDataSourceLambda`, `BM_TracingDataSourceLambdaDifferentPacketSize`, `BM_TracingTrackEvent*`; helper `GetForTestingPacketSizeFromTrace`.
- Dependencies: in-process backend initialization, track event registration, trace/test protos, Google Benchmark.
- Integration role: measures API/runtime costs and packet-size sensitivity while using actual tracing session setup.
- Risks: `Tracing::Initialize` and registration happen in helper calls, so benchmark isolation depends on Perfetto’s internal idempotence; packet-size benchmark stops and reads trace each run, mixing write cost with teardown/read cost.
