# Research: sources/perfetto/include/perfetto/ext/trace_processor/trace_processor_shell.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/trace_processor_shell.h`
Embedder-facing shell wrapper with pluggable `TraceProcessorShell_PlatformInterface`. Important extension hooks are `DefaultConfig`, `OnTraceProcessorCreated`, and `LoadTrace`, plus convenience constructors and exported `TraceProcessorShellMain`. Integration role is thin orchestration around `TraceProcessor`; risk is that platform hooks own substantial behavior, so this header alone does not define CLI semantics.
