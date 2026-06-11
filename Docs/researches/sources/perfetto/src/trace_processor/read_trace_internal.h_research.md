# Research: sources/perfetto/src/trace_processor/read_trace_internal.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/read_trace_internal.h`
Purpose: declares `ReadTraceUnfinalized`, the internal “read without final flush” API. Integration role is shared by public `ReadTrace` and potentially other ingestion entrypoints. Risks/study: callback defaulting to empty is relevant because the `.cc` mmap path does not consistently guard invocation.
