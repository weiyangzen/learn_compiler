# Research: sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/BUILD.gn`
Builds `counter_mipmap_operator` only when `enable_perfetto_trace_processor_sqlite` is on. The source set exposes the vtable/operator implementation and pulls in SQLite, plugin infrastructure, `ImplicitSegmentForest`, SQL engine, and `galloping_search`, which matches the implementation’s indexed-range aggregation design.
