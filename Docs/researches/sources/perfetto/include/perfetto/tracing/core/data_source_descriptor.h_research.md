# Research: sources/perfetto/include/perfetto/tracing/core/data_source_descriptor.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/data_source_descriptor.h`
Same pattern as other core wrappers: includes `forward_decls.h` and the generated `data_source_descriptor.gen.h`. It exists so code can refer to `perfetto::DataSourceDescriptor` without directly depending on generated namespaces. Integration role is descriptor typing for data-source registration. Risk is low.
