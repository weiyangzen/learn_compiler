# Research: sources/perfetto/examples/sdk/example_custom_data_source.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/example_custom_data_source.cc`
Demonstrates defining and registering a typed custom `perfetto::DataSource`, enabling it in `TraceConfig`, writing a packet via `TraceContext::NewTracePacket()`, and flushing before stop. Important symbols are `CustomDataSource`, `DataSourceDescriptor`, and the generated `test_event.pbzero` API used to populate `for_testing.str`. Risks are mostly around build mode split (`PERFETTO_SDK_EXAMPLE_USE_INTERNAL_HEADERS` vs `<perfetto.h>`) and the fact that lifecycle hooks are empty, so the example focuses purely on write-path mechanics.
