# Research: sources/perfetto/src/shared_lib/test/utils.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/test/utils.cc`
Purpose: implementation of test helpers for building in-process tracing sessions, materializing `TraceConfig` protobuf bytes, reading traces, and pretty-printing decoded protobuf fields. Key symbols are `TracingSession::Builder::BuildProtoConfig/Build`, `TracingSession::Adopt`, `FlushBlocking`, `ReadBlocking`, and `PrintTo`; dependencies are Perfetto tracing session/public proto config headers and `WaitableEvent`; integration role is reusable harness code for shared-lib unit tests/benchmarks; risks/study notes: `BuildProtoConfig` silently proceeds even if consumers never set a data source name, and `FlushBlocking` uses heap-allocated callback state plus synchronous waiting.
