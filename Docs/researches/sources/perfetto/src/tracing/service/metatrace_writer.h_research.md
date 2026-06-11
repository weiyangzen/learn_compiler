# Research: sources/perfetto/src/tracing/service/metatrace_writer.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/metatrace_writer.h`
- Purpose: declaration of reusable metatrace-to-trace-writer adapter.
- Important symbols: `kDataSourceName = "perfetto.metatrace"`, `Enable`, `Disable`, `WriteAllAndFlushTraceWriter`, thread checker, and weak-pointer factory.
- Dependencies/integration: designed for reuse outside the main service, e.g. other Perfetto components needing metatrace emission.
- Risks/study notes: class is explicitly non-copyable/non-movable and thread-affine.
