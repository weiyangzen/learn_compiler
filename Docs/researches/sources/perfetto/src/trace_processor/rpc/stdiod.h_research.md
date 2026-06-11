# Research: sources/perfetto/src/trace_processor/rpc/stdiod.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/stdiod.h`
Purpose: declares `RunStdioRpcServer`. Integration role is a blocking transport bootstrap for protobuf-over-stdio. Risks/study: header is thin; runtime semantics are entirely in the `.cc` implementation.
