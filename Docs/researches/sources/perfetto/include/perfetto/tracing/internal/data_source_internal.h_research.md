# Research: sources/perfetto/include/perfetto/tracing/internal/data_source_internal.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/data_source_internal.h`
- Purpose: core internal storage model for registered data sources, live instances, and per-thread/per-instance tracing state.
- Important symbols: `DataSourceState`, `DataSourceStaticState`, `DataSourceInstanceThreadLocalState`, `DataSourceThreadLocalState`, `trace_lambda_enabled`, `valid_instances`, `incremental_state_generation`, `interceptor`, `trace_writer`.
- Dependencies/integration: bridges public `DataSource` APIs to muxer/backend plumbing; stores `DataSourceConfig`, `BufferExhaustedPolicy`, backend/buffer ids, startup tracing fields, and interceptor session state.
- Risks/study notes: concurrency model is explicit: fast-path reads use atomics and static storage, while user state/interceptor access requires `lock`. `valid_instances` is a bitmap, so `kMaxDataSourceInstances` must fit its width. TLS objects cache connection-specific fields and can become stale across backend reconnects.
