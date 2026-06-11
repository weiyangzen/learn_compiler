# Research: sources/perfetto/include/perfetto/tracing/core/data_source_config.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/data_source_config.h`
Wrapper header exporting the generated `DataSourceConfig` proto type through the historical `perfetto` namespace. It depends on `forward_decls.h` and `data_source_config.gen.h` and is marked with IWYU export pragmas because many public headers transitively rely on it. Integration role is the typed config object visible in data-source callbacks. Study note: it is pure alias/include glue, not behavior.
