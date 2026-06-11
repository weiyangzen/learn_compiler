# Research: sources/perfetto/src/shared_lib/test/benchmark.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/test/benchmark.cc`
Purpose: Google Benchmark coverage for the shared-library C tracing APIs, comparing disabled/enabled custom data source paths, high-level `PERFETTO_TE` macros, and low-level track-event emission. Key symbols are `Initialize/EnsureInitialized`, `DecodePacketSizes`, `TracingSession`, `custom`, and the `BM_Shlib_*` benchmarks; dependencies are Perfetto public ABI/proto headers plus test utils; integration role is performance regression measurement for packet size, interning, debug-annotation, and manual LL serialization paths; risk/study note: `DecodePacketSizes` hard-aborts on unexpected protobuf layout and assumes `for_testing` is present exactly once.
