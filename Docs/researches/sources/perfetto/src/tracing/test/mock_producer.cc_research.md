# Research: sources/perfetto/src/tracing/test/mock_producer.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/mock_producer.cc`
Producer-side test harness around `TracingService::ProducerEndpoint`, with helpers for registration, track-event descriptors, trace writers, lifecycle waits, and flush expectations. It records enabled data sources in `data_source_instances_` from `SetupDataSource`/`StartDataSource`, and can auto-flush writers then optionally reply via `NotifyFlushComplete`; key risk is tight coupling to callback order and config semantics.
