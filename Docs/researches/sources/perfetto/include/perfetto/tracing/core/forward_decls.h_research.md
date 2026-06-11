# Research: sources/perfetto/include/perfetto/tracing/core/forward_decls.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/forward_decls.h`
Forward declarations plus namespace aliases for generated config/common proto classes historically expected in `::perfetto`. Important symbols are the `protos::gen` class declarations and `using` aliases like `TraceConfig`, `DataSourceConfig`, `TracingServiceState`, etc. It depends on no generated headers and is the basis for reducing compile-time/generated-header coupling across public headers. Study note: comments clearly document the historical namespace migration and why aliases cannot themselves be forward-declared in C++.
