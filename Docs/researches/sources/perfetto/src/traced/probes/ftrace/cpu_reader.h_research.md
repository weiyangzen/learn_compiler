# Research: sources/perfetto/src/traced/probes/ftrace/cpu_reader.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader.h`
Declares `CpuReader`, reusable `ParsingBuffers`, `FtraceClockSnapshot`, lazy-proto `Bundler`, page-header parsing helpers, and the static parsing API used by tests and frozen-trace consumers. Important dependencies are `ProtoTranslationTable`, `FtraceMetadata`, `CompactSchedBuffer`, and `TraceWriter`; typed helpers encode kernel-native values into trace-friendly forms, including block-device translation and address mangling via metadata interning. Study note: the header exposes many static internals because this module is heavily unit-tested and shared between live and frozen trace-reading paths.
