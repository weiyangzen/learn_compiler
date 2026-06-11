# Research: sources/perfetto/include/perfetto/trace_processor/BUILD.gn

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/BUILD.gn`
GN packaging for trace-processor public headers, split into `trace_processor`, `storage`, `util`, and `basic_types` source sets. Important configuration is the dependency layering: `trace_processor` publicly depends on `basic_types` and `storage`; `storage` depends on `util`; `basic_types` depends on `../base`. This file expresses intended API granularity and build-time isolation rather than runtime behavior. Study note: `summarizer.h` is already surfaced in the main `trace_processor` target, so the experimental summarizer API is treated as public.
