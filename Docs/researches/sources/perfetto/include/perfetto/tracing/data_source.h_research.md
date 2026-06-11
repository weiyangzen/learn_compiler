# Research: sources/perfetto/include/perfetto/tracing/data_source.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/data_source.h`
Large foundational C++ template API for defining/registering custom tracing data sources and emitting packets through `Trace()`. Important pieces are `DataSourceBase` callback contracts (`OnSetup/Start/Stop/Flush/WillClearIncrementalState`), `DefaultDataSourceTraits`, `DataSourceHelper`, templated `DataSource` with `TraceContext`, fast-path enable checking, TLS/incremental-state creation hooks, buffer exhaustion policy knobs, and static-member declaration/definition macros. Dependencies span config/backend/flush internals, muxer/type state, protozero message handles, and trace writer infrastructure; integration role is the main producer-side instrumentation abstraction beneath higher-level track-event APIs. Risks/study notes: the file is heavily template/macro/TLS driven, so ODR/export correctness matters; asynchronous stop/flush handling has strict timing semantics; and the fast path depends on subtle memory-order guarantees around `valid_instances` bitmaps.
