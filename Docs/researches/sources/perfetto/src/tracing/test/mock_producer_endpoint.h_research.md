# Research: sources/perfetto/src/tracing/test/mock_producer_endpoint.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/mock_producer_endpoint.h`
Pure mock of the `TracingService::ProducerEndpoint` interface. It is useful for unit tests above the service boundary; the surface includes registration, commit, shared-memory access, flush/data-source notifications, triggers, and sync, so it covers most producer-service ABI touchpoints.
